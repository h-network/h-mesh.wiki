# Local Model Providers

`h-mesh` lets you bind any agent — `tmux`, `headless`, or `openshell` — to a local or private OpenAI-compatible inference endpoint (vLLM, Ollama, llama.cpp, LiteLLM, etc.) alongside vendor-authenticated colleagues in the same office.

---

## 1. Configure during setup

Both `./setup.sh --host` and `./setup.sh --container` offer an interactive local model provider prompt and probe the endpoint before accepting it.

Non-interactive example:

```console
$ AGENTS=architect,worker \
  PROVIDER_LOCAL_URL=http://192.168.1.50:8000 \
  PROVIDER_LOCAL_MODEL=qwen-35b \
  AGENT_PROVIDERS=worker=local \
  ./setup.sh --host --non-interactive
```

### Register-only mode (no agent bound yet)

To register a provider in the office config without binding any initial agents to it, set `AGENT_PROVIDERS=none` (or leave "Which agents use it?" blank in the wizard; `--provider-agents none` in `container/bootstrap.sh`). Agents remain on vendor logins until you explicitly hire with `--provider <name>`.

---

## 2. Manage providers live (no daemon restart)

The office lead can add, list, and remove named providers at any time. Changes take effect immediately for subsequent hires and headless/OpenShell runs — no daemon restart needed.

```console
# Add a provider (pass token via stdin or --token-file; never as a CLI argument)
$ printf '%s' "$MY_TOKEN" | h-mesh-office provider-add gpu-lab \
    --url http://192.168.1.50:8000 \
    --model qwen-35b \
    --token-stdin

# Or without a token:
$ h-mesh-office provider-add ollama \
    --url http://127.0.0.1:11434 \
    --model qwen2.5-coder:32b

# List configured providers (never prints token values)
$ h-mesh-office providers

# Remove a provider
$ h-mesh-office provider-rm ollama
```

---

## 3. Hire an agent against a provider

```console
$ h-mesh-office hire local-coder --cli codex --provider gpu-lab
$ h-mesh-office hire local-reviewer --cli claude --headless --provider gpu-lab
```

---

## Security & fail-closed guarantees

- **Private storage:** provider configs are written atomically to mode-`0600` `providers.json` in the tenant's private config directory.
- **No secret leakage:** provider tokens are accepted only via `--token-stdin` or `--token-file`, never via command-line arguments, and are never echoed by `h-mesh-office providers`, `SUMMARY.md`, logs, or the REST API.
- **Fail-closed on typos or removal:** malformed `AGENT_PROVIDERS` entries are hard errors at setup time (preventing accidental fallback to paid vendor APIs). If an enrolled agent's provider is removed or missing, the reconciler and headless/OpenShell ports refuse to launch it against a vendor API instead of failing open.
- **URL validation:** endpoint URLs are normalized and validated (no trailing `/v1`, no embedded userinfo/credentials in the URL).
