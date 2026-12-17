# Agent Modes & Memory

Every colleague in an `h-mesh` office runs through one of three interchangeable edge ports. You can mix all three in the same office and message them identically with `h-mesh-office send`.

---

## Comparison

| Mode | Flag | How it runs | Conversation memory | Best for |
| --- | --- | --- | --- | --- |
| **`tmux`** (default) | `--port tmux` | Persistent interactive CLI TUI inside a tmux window | Native vendor CLI session (`--continue` / `--resume`) | Interactive coding leads, live visual inspection, long-lived sessions |
| **`headless`** | `--headless` (or `--port headless`) | One `h-agent run` subprocess per delivered message; no pane | `h-mesh` hot-tier `ChatMemory` per `--context` (or stateless one-off) | Lightweight workers, API/Web UI chat, high-fanout automation |
| **`openshell`** | `--port openshell` | One `h-agent run` per message inside an OpenShell sandbox gateway | Same `ChatMemory` per `--context` as `headless` | Sandboxed / untrusted execution |

---

## Supported CLIs

All four vendor CLIs work across `tmux` and `headless`:

- `claude` (Claude Code)
- `codex` (OpenAI Codex CLI)
- `grok` (Grok CLI)
- `agy` (Antigravity / Gemini CLI)

```console
$ h-mesh-office hire architect --cli claude
$ h-mesh-office hire builder --cli codex
$ h-mesh-office hire scout --cli grok --headless
$ h-mesh-office hire analyst --cli agy --headless --effort medium
```

---

## Headless & OpenShell options

`headless` and `openshell` hires accept per-agent `--model` and `--effort` overrides (`--cwd` is supported for `headless`):

```console
$ h-mesh-office hire worker --cli claude --headless --model sonnet --effort high
```

> **Local provider precedence:** When an agent is bound to a local `--provider`, the provider's configured model wins and no vendor `--model` flag is passed.

---

## Context memory (`ChatMemory`)

For `headless` and `openshell` agents, `h-mesh` owns conversation memory rather than relying on vendor-side `--session` state:

- **Threaded conversation:** include `--context <name>` on `h-mesh-office send` (or `payload.context` on `POST /agents/{agent}/envelopes`). Recent complete user/assistant turns are passed to `h-agent run --input-format json` and committed back once the run completes.
- **Genuine one-off:** omit `--context` — plain-text stdin is used, with zero memory read or write.
- **Per-agent isolation:** two agents can use the same `--context` name without sharing turns.

```console
$ h-mesh-office send -a worker --context sprint-1 "Remember token BLUE-42"
$ h-mesh-office send -a worker --context sprint-1 "What token did I give you?"
$ h-mesh-office contexts -a worker
```

External clients can list and forget contexts over the REST API (`GET /agents/{agent}/contexts`, `DELETE /agents/{agent}/contexts/{context}`).

---

## Session history (`--resume` and `purge`)

On `tmux` hires:
- **Fresh by default:** `h-mesh-office hire <agent>` starts a clean CLI session even if prior on-disk session history exists for that agent name.
- **Opt-in resume:** pass `--resume` to restore prior local session history.
- **Permanent purge:** delete a retired agent's saved CLI history with:
  ```console
  $ h-mesh-office purge <agent> --cli <claude|codex|agy|grok> [--profile <account>] --confirm <agent>
  ```
  (Refused while the agent is still enrolled.)

---

## Non-addressable process windows (`run`)

Need a plain shell, watcher, or build command inside the office's tmux session without enrolling an agent?

```console
$ h-mesh-office run scratch
$ h-mesh-office run monitor -- top
$ h-mesh-office run-rm monitor    # lead only
```

`run` windows are not agents — messages are never routed or pasted into them, and exited command output stays visible until you remove the window.

---

## Setup wizard defaults

Configure defaults for the entire roster at bootstrap time using `DEFAULT_PORT`, `AGENT_PORTS`, `DEFAULT_MODEL`, `AGENT_MODELS`, `DEFAULT_EFFORT`, and `AGENT_EFFORTS` — see [Setup Reference](https://github.com/h-network/h-mesh/blob/develop/docs/setup.md#agent-mode-effort-and-openshell) for full details.
