# Inter-Office Federation

Separate `h-mesh` offices — across different servers, VMs, or Docker containers — can cooperate without sharing a Redis instance. Each office keeps its own private registry, board, and credentials, and exposes only scoped cooperation tokens.

---

## How it works

- **Scoped tokens (`coop.*`):** the receiving office's lead mints a cooperation token bound to a single named API participant (`coop-grant`). That token cannot manage agents, inspect providers, or impersonate another participant.
- **Always-on reply relay:** `interoffice_relay` stays idle until the lead adds at least one peer office (`office-add`). Once paired, it streams replies back from the remote office and admits them locally as `[message from relay] [from <office>/<agent>] ...`.
- **Verified HTTPS by default:** TLS certificate and hostname verification are always enabled (`--ca-cert` or `H_MESH_CA_CERT` for private CAs). Plaintext lab HTTP requires explicit `--allow-plaintext` opt-in.

---

## Quick pairing walkthrough

Suppose **Office A** wants to message agents in **Office B** (`https://office-b.example:8080`).

### 1. On Office B (lead): grant a cooperation token

```console
$ h-mesh-office coop-grant office-a
# Prints the cooperation token once — copy it securely.
```

### 2. On Office A (lead): add Office B to the address book

```console
$ printf '%s' "$COOP_TOKEN" | h-mesh-office office-add office-b https://office-b.example:8080 --token-stdin
```

(If both offices are containers on a shared `h-mesh` Docker network, omit the URL and pair by DNS alias: `h-mesh-office office-add lab-beta --token-stdin`.)

### 3. Send a cross-office message

```console
$ h-mesh-office offices
$ h-mesh-office send --office office-b -a pm "Can your team run the integration check?"
```

Exit codes on cross-office `send`:
- `0` — accepted by the remote office (queued)
- `1` — refused; nothing sent
- `3` — outcome unknown (do not blindly resend)

### 4. Revoke or remove

```console
# On Office B (revoke token)
$ h-mesh-office coops
$ h-mesh-office coop-revoke <id>

# On Office A (remove from address book)
$ h-mesh-office office-rm office-b
```

For full TLS setup, bidirectional pairing, and troubleshooting, see the [Inter-Office Communication Guide](https://github.com/h-network/h-mesh/blob/develop/docs/inter-office.md) and [`h-app/modules/interoffice/README.md`](https://github.com/h-network/h-mesh/blob/develop/h-app/modules/interoffice/README.md).
