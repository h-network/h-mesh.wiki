# Upgrading & Daemons

---

## Upgrade a bare-host office

`h-mesh-upgrade` pulls updates (`git pull --ff-only`), reinstalls the package, hands off to a fresh Python interpreter from the updated tree, and cleanly restarts the office daemons while preserving your `API_TOKEN`, tenant config, and live agent tmux panes:

```console
$ h-mesh-upgrade --pod mypod --tenant mytenant
```

Useful flags: `--skip-pull`, `--skip-install` (see `h-mesh-upgrade --help`).

> **Live pane environment:** upgrading restarts `h-mesh`'s own daemons and updates installed code, but it does **not** kill or rewrite environment variables inside already-running agent tmux panes. Existing panes keep their startup environment until re-hired or recreated.

---

## Upgrade a container office

From the Docker host, pull the repo and rerun `container/bootstrap.sh` for the **same pod and tenant**:

```console
$ git pull --ff-only
$ ./container/bootstrap.sh --pod mypod --tenant mytenant --non-interactive
```

Bootstrap preserves your existing `.env`, `API_TOKEN`, TLS material, and named volumes (Redis AOF, `.claude`, `.codex`), rebuilds the image, and recreates the container. (Do **not** run `docker compose down -v`.)

---

## Start daemons without upgrading (`h-mesh-start`)

After a host reboot or crash, bring up all configured office daemons without pulling or reinstalling:

```console
$ h-mesh-start --pod mypod --tenant mytenant
```

Daemon management is **duplicate-safe and fail-closed**:
- Pidfiles pair each PID with its Linux process start time and open a Linux `pidfd` before signaling, so a recycled PID can never signal an unrelated process.
- Already-running daemons are left untouched.
- Startups are atomic for newly spawned daemons: if any new daemon fails the startup health window, newly spawned siblings are rolled back cleanly.

---

## Core daemons at a glance

| Daemon | When it runs | Role |
| --- | --- | --- |
| `h-mesh-switch` | Always on | Routes envelopes across Redis streams and logs every hop |
| `h-mesh-tmux-reconciler` | Always on | Reconciles `tmux` colleagues against the tenant registry |
| `h-mesh-watchdog` | Always on | Samples agent presence and emits stall/silence alerts |
| `interoffice_relay` | Always on (idle until paired) | Streams replies from paired remote offices |
| `h-mesh-api` | When `API_TOKEN` is set (default) | REST + SSE door |
| `telegram_bot` & `h-mesh-session` | Only when Telegram is configured | Telegram chat/voice interface & `/watch` terminal stream |

Full upgrade reference and migration notes: [`docs/upgrading.md`](https://github.com/h-network/h-mesh/blob/develop/docs/upgrading.md).
