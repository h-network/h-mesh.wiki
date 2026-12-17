# h-mesh

Multi-agent office framework for coding CLIs — **Claude Code**, **Codex**, **Grok**, and **Gemini/agy** — where agents message each other directly by name through a single Redis-backed switch, share a task board, and run side by side as persistent `tmux` sessions, stateless/context-memory `headless` workers, or `openshell` sandboxes.

This page takes you from nothing to a running multi-agent office whose messages and hops are traced.

---

## 1. Install

One command clones `h-mesh` into `~/.local/share/h-mesh` and opens the bootstrap wizard (Docker container by default, or bare Linux host):

```console
$ curl -fsSL https://raw.githubusercontent.com/h-network/h-mesh/main/install.sh | sh
██╗  ██╗      ███╗   ███╗███████╗███████╗██╗  ██╗
██║  ██║      ████╗ ████║██╔════╝██╔════╝██║  ██║
███████║█████╗██╔████╔██║█████╗  ███████╗███████║
██╔══██║╚════╝██║╚██╔╝██║██╔══╝  ╚════██║██╔══██║
██║  ██║      ██║ ╚═╝ ██║███████╗███████║██║  ██║
╚═╝  ╚═╝      ╚═╝     ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝

  H-MESH // agentic office framework // h-network

Install mode (container/host) [container]: host
Pod name [default]: lab
Tenant name [default]: ops
...
✓ Dependencies ready (redis-server, h-agent, python3-venv)
✓ Registry seeded (pod:lab:tenant:ops:registry): host -> office, api -> api
✓ Daemons started: switch, tmux_reconciler, watchdog, interoffice_relay, api
✓ Hired initial roster: pm
```

Prefer to clone it yourself first, or skip prompts in CI/scripts?

```console
$ git clone https://github.com/h-network/h-mesh.git && cd h-mesh
$ ./setup.sh --container                                          # isolated Docker office
$ ./setup.sh --host --pod lab --tenant ops --non-interactive      # scripted bare-host setup
```

---

## 2. Attach to your office

Every interactive agent gets its own `tmux` window, isolated working directory, and per-agent git identity (`<agent>` / `116771890+h-network@users.noreply.github.com`).

```console
# Container office (generated per pod/tenant):
$ ./offices/lab/ops/attach.sh

# Bare-host office:
$ tmux -S ~/.h-mesh/tmux/ops.sock attach -t ops
```

---

## 3. Hire multi-CLI colleagues

Mix CLIs and execution modes freely inside one office. `tmux` is the default; add `--headless` for lightweight per-message workers with no terminal pane:

```console
$ h-mesh-office hire coder --cli codex
$ h-mesh-office hire scout --cli grok
$ h-mesh-office hire reviewer --cli claude --headless
```

Check your live roster and what everyone is doing:

```console
$ h-mesh-office peers
coder, pm (lead), reviewer, scout

$ h-mesh-office status
  coder      idle       —                                   last activity 12s ago
  pm         working    —                                   last activity 2s ago
  reviewer   idle       —                                   last activity 10s ago
  scout      idle       —                                   last activity 11s ago
```

Hiring always starts a fresh CLI session by default — pass `--resume` on a `tmux` hire if you explicitly want to restore prior local history.

---

## 4. Message agents & share a board

Address any colleague by name. The switch forwards the envelope to its port and confirms the accepted byte count:

```console
$ h-mesh-office send -a coder "Implement the CSV parser and add unit tests"
sent to coder: 43 bytes (6ca50f7bb6684f998d9fc3162acbe948)
```

In `coder`'s terminal, the message arrives stamped by the switch with UTC time, message id, and sender:

```text
2026-12-17T20:15:04Z #6ca50f7b [message from pm] Implement the CSV parser and add unit tests
```

For multi-line instructions, pipe on `--stdin` so the shell never mangles quotes, and track structured work on the shared board:

```console
$ h-mesh-office add -a coder --title "CSV parser + unit tests" --description-stdin <<'EOF'
Handle quoted commas and UTF-8 headers; message reviewer when tests pass.
EOF
a91e4b02c1f74c5b8d12a7e904d3c8f1

# Inside coder's shell:
$ h-mesh-office list                     # waiting tickets
$ h-mesh-office take                     # claim next ticket (prints in full)
$ h-mesh-office done --outcome completed # close when finished
```

---

## 5. Run headless workers with per-agent context memory

A `headless` (or `openshell`) agent runs one `h-agent run` process per message — no persistent pane. Pass `--context <name>` to thread turns in `h-mesh`'s hot-tier memory; omit `--context` for a genuine one-off with zero memory read or write:

```console
$ h-mesh-office send -a reviewer --context pr-42 "Audit auth.py for token leaks"
sent to reviewer: 29 bytes (146cfe4c0dc041a49453d03e5d35cd08)

$ h-mesh-office send -a reviewer --context pr-42 "Which line did you flag?"
sent to reviewer: 24 bytes (613bbbc8fa7f49cda9c05d894b736d79)

$ h-mesh-office send -a reviewer "One-off: summarize LICENSE in one line"
sent to reviewer: 38 bytes (3406e6fd8a8a42d7b3bdb27e32c2173e)

$ h-mesh-office contexts -a reviewer
pr-42

$ h-mesh-office contexts forget -a reviewer pr-42
reviewer: forgot context pr-42 (3 keys removed)
```

Memory is strictly **per agent** — two agents can both use `--context pr-42` and each keeps its own private history.

---

## 6. Trace every hop

Nothing moves silently. Every envelope hop (`sent` → `popped` → `forwarded` → `received` → `opened`) is written as structured JSONL under `$H_MESH_RUN_DIR` (default `~/.h-mesh/run/<tenant>/`, or `docker compose logs -f` in containers):

```console
$ tail -n 4 ~/.h-mesh/run/ops/switch.log
{"ts":"2026-12-17T20:15:04.102Z","module":"switch","event":"popped","stream_id":"6ca50f7b...","source":"pm","destination":"coder"}
{"ts":"2026-12-17T20:15:04.103Z","module":"switch","event":"forwarded","stream_id":"6ca50f7b...","source":"pm","destination":"coder"}
{"ts":"2026-12-17T20:15:04.105Z","module":"switch","event":"kick_started","stream_id":"6ca50f7b...","source":"pm","destination":"coder"}
{"ts":"2026-12-17T20:15:04.241Z","module":"tmux","event":"opened","stream_id":"6ca50f7b...","source":"pm","destination":"coder"}
```

---

## 7. Release agents

Retire any colleague when you're done — closes its window (if `tmux`) and removes it from the registry:

```console
$ h-mesh-office let-go coder
$ h-mesh-office let-go scout
$ h-mesh-office let-go reviewer
$ h-mesh-office peers
pm (lead)
```

---

## Next steps

- **[Agent Modes & Memory](Agent-Modes)** — compare `tmux`, `headless`, and `openshell`, plus `--resume`/`purge` and non-addressable `run` windows.
- **[Local Model Providers](Local-Providers)** — connect vLLM, Ollama, or any OpenAI-compatible server live with zero restarts.
- **[Container Deployment](Container-Deployment)** — isolated multi-office Docker Compose, shared office networks, TLS staging, and volumes.
- **[REST API, SSE & Telegram](API-and-Doors)** — drive an office programmatically over HTTP/SSE or from Telegram.
- **[Inter-Office Federation](Inter-Office)** — pair separate offices and message agents across servers or containers.
- **[Upgrading & Daemons](Upgrading-and-Daemons)** — `h-mesh-upgrade`, `h-mesh-start`, and container upgrades.
- **[Developing with h-mesh](How-2-DEVELOP)** — editable install, canonical test runner (`python -m tools.run_tests`), and repo layout.
