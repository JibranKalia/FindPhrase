# Deploying FindPhrase

## How deploys work

Every push to `main` deploys from GitHub Actions. The `deploy` job in `.github/workflows/ci.yml` runs after `scan_ruby`, `scan_js`, `lint` and `test` all pass, on a GitHub-hosted `ubuntu-latest` runner (amd64), in the `production` environment:

1. It checks that the commit it tested is still the head of `main`, so a rerun or a slow older run never rolls production back.
2. It writes the deploy key to `~/.ssh/id_ed25519` and the server's host keys, pinned in the workflow, to `~/.ssh/known_hosts`.
3. `bin/kamal deploy` builds the amd64 image on the runner with Docker Buildx (cached in the GitHub Actions cache), pushes it to Docker Hub as `jibrankalia/find-phrase`, and rolls it out over SSH as the `app` user on `5.78.67.11`.

Deploys share the `production` concurrency group and never cancel each other. Pull requests run the checks but never deploy.

The `production` GitHub environment has a deployment branch policy that admits only `main`, so the deploy key is out of reach of any other branch's workflow, even one that edits `ci.yml`.

The production server no longer builds images: `config/deploy.yml` has no `builder.remote`, so deploys need no root SSH and run no BuildKit container on the host. The gha build cache is switched on only when `GITHUB_ACTIONS=true`; a local `bin/kamal deploy` still works, building with the laptop's own Docker, which must be able to build amd64 images.

The host keys in the workflow were taken from a trusted connection's `known_hosts`. If the server is rebuilt, replace them with the new keys (`ssh-keygen -F 5.78.67.11` after verifying the fingerprint) rather than trusting an `ssh-keyscan` during the job.

## GitHub secrets

The deploy job needs these Actions secrets on `JibranKalia/FindPhrase`. `SSH_PRIVATE_KEY` is a secret of the `production` environment; the other three are repository secrets. `.kamal/secrets` reads the generic names in CI and the prefixed names in a local shell.

| Secret | Value | Local source |
| --- | --- | --- |
| `KAMAL_REGISTRY_PASSWORD` | Docker Hub access token for `jibrankalia` | `$KAMAL_REGISTRY_PASSWORD` |
| `RAILS_MASTER_KEY` | The production credentials key | `config/credentials/production.key` (ignored), or the running app's Kamal env file on the server |
| `POSTGRES_PASSWORD` | Password of the `find_phrase` Postgres user | `$FIND_PHRASE_POSTGRES_PASSWORD` |
| `SSH_PRIVATE_KEY` (environment `production`) | Private half of the CI deploy key for `app@5.78.67.11` | Generated once, below |

`GITHUB_TOKEN`, listed in `builder.secrets`, needs no secret: the job passes the Actions token. The Dockerfile doesn't read it today.

### Setting them

Run from the FindPhrase checkout. Set values with `printf '%s'`, never `gh secret set < file` or `printenv VAR | gh secret set`: those keep a trailing newline, and a master key with a newline fails to decrypt the credentials when the container boots.

```bash
R=JibranKalia/FindPhrase

printf '%s' "$KAMAL_REGISTRY_PASSWORD" | gh secret set KAMAL_REGISTRY_PASSWORD -R "$R"
printf '%s' "$FIND_PHRASE_POSTGRES_PASSWORD" | gh secret set POSTGRES_PASSWORD -R "$R"

# From the key file when this checkout has it:
printf '%s' "$(cat config/credentials/production.key)" | gh secret set RAILS_MASTER_KEY -R "$R"
# Otherwise from the env file Kamal wrote for the running app:
printf '%s' "$(ssh app@5.78.67.11 "sed -n 's/^RAILS_MASTER_KEY=//p' .kamal/apps/find-phrase/env/roles/web.env")" \
  | gh secret set RAILS_MASTER_KEY -R "$R"
```

### The CI deploy key

CI uses its own ed25519 key, not a workstation key. Its public half goes into the `app` user's `authorized_keys`; its private half exists only as the `production` environment's `SSH_PRIVATE_KEY` secret. Key material tolerates a trailing newline, so this one is set from the file.

```bash
R=JibranKalia/FindPhrase
dir=$(mktemp -d)
ssh-keygen -t ed25519 -N '' -C findphrase-ci-deploy -f "$dir/key"
ssh root@5.78.67.11 'cat >> /home/app/.ssh/authorized_keys' < "$dir/key.pub"
# Check the key gets in as app and can reach Docker:
ssh -i "$dir/key" -o IdentitiesOnly=yes app@5.78.67.11 'docker ps --format "{{.Names}}"'
gh secret set SSH_PRIVATE_KEY --env production -R "$R" < "$dir/key"
rm -f "$dir/key" "$dir/key.pub" && rmdir "$dir"

gh secret list -R "$R"                   # expect the three repository secrets
gh secret list --env production -R "$R"   # expect SSH_PRIVATE_KEY
```

To rotate the key, delete the `findphrase-ci-deploy` line from `/home/app/.ssh/authorized_keys` and run the block again.

## After the first CI deploy

The old remote builder left a BuildKit container on the server and a `kamal-remote-ssh---root-5-78-67-11` builder on the laptop. Once a CI deploy has succeeded, and if no other app on the server still builds with `remote: ssh://root@5.78.67.11`, remove them: on the server, the `buildx_buildkit_kamal-remote-ssh---root-5-78-67-110` container, its `_state` volume and the `moby/buildkit` image; on the laptop, the builder (`docker buildx rm kamal-remote-ssh---root-5-78-67-11`) and its Docker context (`docker context rm kamal-remote-ssh---root-5-78-67-11-context`).
