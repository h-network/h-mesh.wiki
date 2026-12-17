# REST API, SSE & Telegram

Every external client — Telegram, inter-office relays, scripts, or custom dashboards — talks to `h-mesh` through the same standard REST + Server-Sent Events (SSE) API daemon (`h-mesh-api`).

---

## Authentication & transport

- **Bearer-only auth:** `setup.sh` and `container/bootstrap.sh` generate a 32-byte random `API_TOKEN` once (stored mode `0600`). Pass it as `Authorization: Bearer $API_TOKEN` on every request, including SSE streams.
- **Loopback by default:** on bare hosts, `h-mesh-api` binds to `127.0.0.1:8080`. Binding to a non-loopback address requires TLS (`API_TLS_CERT` + `API_TLS_KEY`) or an explicit `H_MESH_ALLOW_PLAINTEXT=1` opt-in.
- **Browser CORS:** when connecting directly from a browser across origins, set both `API_PUBLISHED=1` and `API_CORS_ORIGINS=https://your-origin`.

---

## Core endpoints

| Method & Path | Purpose |
| --- | --- |
| `GET /whoami` | Identify the office (`pod/tenant`), caller scope (`*` operator or scoped `coop.*` participant), and API version |
| `GET /agents` | List enrolled agents |
| `GET /agents/{agent}` | Queue depths (`ingress`, `egress`, `dead`) and activity-derived presence |
| `POST /agents/{agent}/envelopes` | Send an envelope (`{"text": "..."}` sugar, or canonical `{"kind": "Message", "payload": {"text": "...", "context": "..."}}`) |
| `GET /agents/{agent}/messages` | Read an API participant's stored inbox (`?after=<cursor>&limit=50`) |
| `GET /agents/{agent}/messages/stream` | Live SSE stream of incoming messages for an API participant (`?after=<cursor>`) |
| `GET /agents/{agent}/contexts` | List live hot-tier memory contexts for a `headless`/`openshell` agent |
| `DELETE /agents/{agent}/contexts/{context}` | Forget a context (clears turns, index, and dedup markers) |
| `GET /board` | Shared office task board snapshot |
| `GET /alerts` & `GET /alerts/stream` | Watchdog stall/silence alerts (REST snapshot + live SSE) |
| `GET /agents/{agent}/audit` & `POST` | Action audit log (secrets masked server-side) |

### Example: send a message and stream replies

```console
# Send a context-threaded message to a headless agent
$ curl -X POST http://127.0.0.1:8080/agents/reviewer/envelopes \
    -H "Authorization: Bearer $API_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"kind":"Message","payload":{"text":"Summarize open issues","context":"daily"}}'

# Stream replies arriving at the default "api" participant
$ curl -N http://127.0.0.1:8080/agents/api/messages/stream \
    -H "Authorization: Bearer $API_TOKEN"
```

Full API specification: [`h-app/modules/api/README.md`](https://github.com/h-network/h-mesh/blob/develop/h-app/modules/api/README.md).

---

## Telegram bot & `/watch`

Configuring both `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` during `setup.sh` or `container/bootstrap.sh` automatically enables:
1. `h-mesh-api` (REST + SSE)
2. `telegram_bot` (talks to the office over the same REST API; supports text + optional spoken voice replies)
3. `h-mesh-session` (backs the Telegram `/watch` command for live terminal observation)

Without Telegram configured, `h-mesh-api` still starts (for API clients and inter-office cooperation) while `telegram_bot` and `h-mesh-session` stay off.

See [`h-app/clients/telegram/README.md`](https://github.com/h-network/h-mesh/blob/develop/h-app/clients/telegram/README.md) for bot commands and setup details.
