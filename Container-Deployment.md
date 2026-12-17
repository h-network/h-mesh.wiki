# Container Deployment

Running `h-mesh` in Docker gives you **one isolated container per office (`pod`/`tenant`)** with Redis, `h-agent`, all vendor CLIs, and `h-mesh` pre-baked into the image — nothing required on the host except Docker Compose v2.

---

## 1. Bootstrap a container office

```console
$ ./setup.sh --container
```

Or scripted with no prompts:

```console
$ POD=lab TENANT=ops AGENTS=pm,coder DEFAULT_CLI=claude \
  ./setup.sh --container --non-interactive
```

Each office gets its own gitignored directory under `offices/<pod>/<tenant>/` containing:
- `.env` (mode `0600` — tokens & settings)
- `attach.sh` (executable one-liner to attach into the container's tmux session)
- `SUMMARY.md` (safe operator cheat sheet with attach/start/stop/logs/upgrade commands; zero secrets)
- `compose.network.yaml` / `tls/` (when shared office network or TLS is enabled)

Compose always runs with explicit project name `h-mesh-<pod>-<tenant>` and container name `h-mesh-<pod>-<tenant>`, so multiple offices on the same Docker host never collide.

---

## 2. Attach, inspect logs, stop/start

```console
# Attach directly to the office's tmux session
$ ./offices/lab/ops/attach.sh
# or:
$ ./container/bootstrap.sh --pod lab --tenant ops --attach

# Tail all office daemon logs
$ docker compose -p h-mesh-lab-ops -f container/compose.yaml \
    --env-file offices/lab/ops/.env logs -f
```

---

## 3. Shared office network (same-host federation without host ports)

When running multiple container offices on the same Docker host, attach them to a labelled `h-mesh` Docker network (`io.h-mesh.office-network=1`):

```console
$ ./container/bootstrap.sh --pod lab --tenant alpha --office-network mesh-net --non-interactive
$ ./container/bootstrap.sh --pod lab --tenant beta  --office-network mesh-net --non-interactive
```

- Each container gets a stable DNS alias `<pod>-<tenant>` (e.g. `lab-alpha`, `lab-beta`).
- Host ports stay closed by default (`H_MESH_BIND_PORTS=0`); pass `--bind-ports` if you also want host port publishing.
- Sibling offices pair by name (`h-mesh-office office-add lab-beta --token-stdin`) without exposing anything outside Docker.

---

## 4. TLS & API port publishing

Inside the container, `h-mesh-api` always listens on internal port `8080` and `h-mesh-session` on `8081`. Host-side ports are controlled via `API_PORT`/`SESSION_PORT` and `container/compose.ports.yaml`.

To expose the API outside the container over HTTPS, supply host PEM certificate paths (staged read-only to `/run/h-mesh/tls`):

```console
$ API_TLS_CERT=/host/certs/office.crt \
  API_TLS_KEY=/host/certs/office.key \
  H_MESH_CA_CERT=/host/certs/peer-ca.crt \
  ./container/bootstrap.sh --pod lab --tenant ops --non-interactive
```

For isolated lab testing without TLS, you must opt in explicitly with `H_MESH_ALLOW_PLAINTEXT=1`; without TLS or that opt-in, the API stays bound to container loopback.

---

## 5. Persistent volumes

Three named Docker volumes per office survive container recreates and upgrades:
- `$HOME/.h-mesh` — Redis AOF persistence, tenant config, daemon logs/pidfiles
- `$HOME/.claude` — Claude local state and session history
- `$HOME/.codex` — Codex local state and session history

`docker compose down` preserves all three volumes; `docker compose down -v` deletes them permanently.

For the full flag/env reference and UID/TLS staging rules, see [`docs/container.md`](https://github.com/h-network/h-mesh/blob/develop/docs/container.md).
