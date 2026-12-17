# h-mesh

An agentic CLI office framework where coding agents — **Claude Code**, **Codex**, **Grok**, and **Gemini/agy** — work side by side in one office. Agents message each other directly by name through a single Redis-backed switch, pull and finish tickets on a shared task board, and run as persistent `tmux` sessions, stateless/context-memory `headless` workers, or `openshell` sandboxes.

This page takes you from nothing to a running multi-agent office.

---

## 1. Install

One command clones `h-mesh` into `~/.local/share/h-mesh` and launches the interactive bootstrap wizard (Docker container by default, or bare Linux host):

```console
$ curl -fsSL https://raw.githubusercontent.com/h-network/h-mesh/main/install.sh | sh
```

Prefer to clone it yourself first?

```console
$ git clone https://github.com/h-network/h-mesh.git
$ cd h-mesh
$ ./setup.sh              # interactive picker (Docker container by default, or host)
# or skip the picker:
$ ./setup.sh --container  # isolated Docker Compose office
$ ./setup.sh --host       # bare-host Linux office
```

The wizard walks you through pod/tenant naming, initial agent roster, CLI selection (`claude`, `codex`, `grok`, `agy`), agent mode (`tmux`, `headless`, `openshell`), optional local model provider, optional Telegram bot, and API exposure/TLS settings.

For scripted installs with no prompts:

```console
$ ./setup.sh --host --pod mypod --tenant mytenant --non-interactive
```

---

## 2. Attach to your office

- **Container install:** run the generated attach helper for your office:
  ```console
  $ ./offices/<pod>/<tenant>/attach.sh
  ```
  (Or `./container/bootstrap.sh --pod <pod> --tenant <tenant> --attach`.)
- **Bare-host install:** attach to the office's `tmux` session (named after your `$TENANT`) or open a shell with `AGENT_NAME=host POD=<pod> TENANT=<tenant>` exported.

Every interactive agent gets its own tmux window, isolated working directory, and per-agent git identity (`<agent>` / `<agent>@h-mesh.invalid`).

---

## 3. Hire colleagues

From an office shell (or with `AGENT_NAME`, `POD`, and `TENANT` set), mix CLIs and execution modes freely in the same office:

```console
$ h-mesh-office hire coder --cli codex
$ h-mesh-office hire grok-dev --cli grok
$ h-mesh-office hire reviewer --cli claude --headless
```

Check who is enrolled and what they are doing:

```console
$ h-mesh-office peers
$ h-mesh-office status
```

Hiring starts a fresh CLI session by default. Pass `--resume` on a `tmux` hire if you explicitly want to restore prior local session history.

---

## 4. Message agents & share work

Send a message to any enrolled colleague by name — the switch routes the envelope and logs every hop:

```console
$ h-mesh-office send -a coder "Implement the parser and add unit tests"
```

For multi-line or long messages, pipe via `--stdin` (or `--file PATH`) so the shell never mangles quotes:

```console
$ h-mesh-office send -a coder --stdin <<'EOF'
Please check the failing edge case in parser.py
and message reviewer once tests pass.
EOF
```

Track work across the office using the shared task board:

```console
$ h-mesh-office add -a coder --title "Fix parser edge case" --description-stdin <<'EOF'
Repro steps and acceptance criteria...
EOF
$ h-mesh-office list                     # waiting tickets on your board
$ h-mesh-office take                     # claim the next ticket
$ h-mesh-office done --outcome completed # mark your open ticket done
```

---

## 5. Headless per-agent context memory

A `headless` (or `openshell`) agent runs one `h-agent run` process per message with no persistent terminal pane. Pass `--context <name>` to keep a hot-tier, TTL-evicted conversation thread; omit `--context` for a genuine one-off with zero memory touched:

```console
$ h-mesh-office send -a reviewer --context pr-42 "Review the auth changes"
$ h-mesh-office send -a reviewer --context pr-42 "What did you flag in token.py?"
$ h-mesh-office send -a reviewer "One-off: summarize README.md"
$ h-mesh-office contexts -a reviewer
```

Memory is strictly **per agent** — two agents can both use `--context pr-42` and each keeps its own private turns.

---

## 6. Release agents & inspect logs

Retire any colleague when a task finishes (terminates its CLI/window if `tmux` and removes it from the registry):

```console
$ h-mesh-office let-go coder
$ h-mesh-office let-go reviewer
```

Inspect live office daemon logs:
- **Bare host:** `$H_MESH_RUN_DIR` (default `~/.h-mesh/run/<tenant>/`)
- **Container:** `docker compose -p h-mesh-<pod>-<tenant> logs -f`

---

## Next steps

- **[Agent Modes & Memory](Agent-Modes)** — compare `tmux`, `headless`, and `openshell` ports, `--resume`/`purge`, and non-addressable `run` windows.
- **[Local Model Providers](Local-Providers)** — connect vLLM, Ollama, or any OpenAI-compatible endpoint live with zero restarts.
- **[Container Deployment](Container-Deployment)** — multi-office Docker Compose isolation, shared office networks, TLS staging, and persistent volumes.
- **[REST API, SSE & Telegram](API-and-Doors)** — drive an office programmatically over HTTP/SSE or from Telegram.
- **[Inter-Office Federation](Inter-Office)** — pair separate offices and message agents across machines or containers.
- **[Upgrading & Daemons](Upgrading-and-Daemons)** — `h-mesh-upgrade`, `h-mesh-start`, and container upgrades.
- **[Developing with h-mesh](How-2-DEVELOP)** — editable install, canonical test runner, and contributor workflow.
