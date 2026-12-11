# AGENTS.md - Log2Dyno: build & deployment

This app is deployed to a homelab Docker platform that is managed in a separate, private
infrastructure repo (`nshobe/homelab`, `apps/log2dyno/`). **This repo only builds and publishes a
container image.** Nothing in this repo deploys, opens ports, or obtains certificates.

## This app

| | |
|---|---|
| Image | `ghcr.io/nshobe/log2dyno` (public package) |
| Listens on | HTTP, port `3300` (`PORT`) |
| Writable paths | `/app/data` - user garage `cars.json` (`CARS_FILE`) |
| Runs as | uid `1000` (the image's `node` user) |
| Config (env) | `PORT`, `CARS_FILE`, `CARS_CATALOG_DIR`; `FORCE_HTTPS=false` in deployment |
| Secrets (files) | none |
| Exposure | public at `https://dyno.shobe.space` |

The server also contains optional built-in HTTPS/ACME support for standalone use; it is
**off** in the platform deployment (TLS is terminated by the proxy) and must stay optional.
Tests: `npm test` (Node's built-in runner, no dependencies).

## The deployment contract

The platform runs every app the same way. Changes here must keep these true:

1. **Plain HTTP on one port.** A reverse proxy terminates TLS (wildcard certificate) and
   handles HTTP->HTTPS redirects. Don't add TLS, ACME clients, or certificate handling.
   Trust `X-Forwarded-Proto`/`X-Forwarded-For` if you need the original scheme/client IP.
2. **No published ports.** The proxy reaches the container over a Docker network. Ports
   other than the HTTP one aren't reachable.
3. **Non-root.** The container runs as a fixed uid (default 1000), with all Linux capabilities
   dropped and `no-new-privileges`.
4. **Read-only root filesystem.** Only declared data directories (bind mounts) and `/tmp`
   (tmpfs) are writable. Put persistent state in one well-known directory and say which.
   The app must start with an empty or pre-existing data directory.
5. **Config via environment variables; secrets via files.** Secrets are mounted at
   `/run/secrets/<name>`. Prefer `FOO_FILE=/run/secrets/foo` support over plain `FOO=`.
   Never bake secrets into the image or commit them.
6. **Logs to stdout/stderr.** Exit cleanly on SIGTERM.
7. **CPU: x86-64-v2 / amd64.** The host has AVX but **no AVX2** - dependencies built for
   x86-64-v3 (e.g. MongoDB 5+, some ML/vector libraries) crash with `illegal instruction`.
8. **Immutable, versioned images.** Deployments pin exact tags; `latest`/`edge` are refused.

## Publishing an image

CI (`.github/workflows/container.yml` on GitHub, or the GitLab equivalent) runs tests, then
publishes:

| Trigger | Tags | Use |
|---|---|---|
| git tag `vX.Y.Z` | `X.Y.Z`, `X.Y`, `sha-<short>` | **deploy these** |
| push to `main` | `edge`, `sha-<short>` | testing only |
| pull request | build only | - |

Release: bump the version, `git tag vX.Y.Z && git push --tags`, wait for CI to go green.
Public packages need no pull credentials; private ones need a read-only token on the platform
side (ask the operator).

## Getting it deployed

Deployment is a change in the infra repo, not here. Hand the operator (or an agent working in
that repo) this information - it maps 1:1 onto `apps/log2dyno/app.yml`:

- `name` (lowercase, `a-z0-9-`), `image`, `tag` (the released `X.Y.Z`)
- `host` label (-> `<label>.<domain>`), `exposure` (`public` or `internal`/LAN-only)
- `port`, `uid`, writable `dirs`, required env vars, required secrets (names only - values
  go straight into the infra vault)
- extra services (database, cache) if any - they run on a private network next to the app

Upgrades: release a new tag here, then the infra repo bumps `tag:` and redeploys.

## Checking a change locally

```bash
docker build -t log2dyno:dev .
mkdir -p tmp-data && chmod 777 tmp-data
docker run --rm --user 1000:1000 --read-only --tmpfs /tmp --cap-drop ALL \
  --security-opt no-new-privileges:true -v "$PWD/tmp-data:/app/data" -p 127.0.0.1:8080:3300 log2dyno:dev
```

If it works under those flags, it will work on the platform.
