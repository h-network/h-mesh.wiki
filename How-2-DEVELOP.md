# Developing for and with h-mesh

---

## 1. Local editable install

Use an isolated virtual environment from the repository root:

```console
$ git clone https://github.com/h-network/h-mesh.git
$ cd h-mesh
$ python3 -m venv .venv
$ .venv/bin/python -m pip install -e '.[test]'
```

All packages (`core`, `lib`, `modules`, `services`) become importable regardless of working directory, and the `h-mesh-*` console entry points are installed in `.venv/bin`.

---

## 2. Running the test suite

Always run the canonical test runner from the project virtual environment:

```console
$ .venv/bin/python -m tools.run_tests
```

Key testing rules (see [`docs/ci.md`](https://github.com/h-network/h-mesh/blob/develop/docs/ci.md)):
- **Manifest-checked discovery:** `tools.run_tests` compares collected tests against `h-app/tools/test_nodeids.txt`. Whenever you add, remove, or rename a test, update `h-app/tools/test_nodeids.txt` in the same PR.
- **No narrowed paths as full-suite proof:** `pytest tests/` is fine for quick iteration, but only `python -m tools.run_tests` (and GitHub Actions `Authoritative CI`) validates the complete suite across all of `h-app/`.
- **Legacy-name guard:** verify `python3 h-app/tools/legacy_names.py` passes cleanly.
- **Don't run the test suite inside a live office host** that shares your active Redis/tmux environment — run tests in an isolated environment or let Authoritative CI run on your PR.

---

## 3. Repository layout

```text
h-mesh/
├── setup.sh                  # Interactive/scripted host & container entry point
├── install.sh                # One-command installer
├── container/                # Dockerfile, Compose overlays, bootstrap.sh
├── docs/                     # Operational guides, inter-office guide, demo scripts, CI policy
└── h-app/
    ├── core/                 # Redis bus, envelopes, switch daemon, hop logging
    ├── lib/                  # ChatMemory, provider_config, git_identity, h_agent_contract, lifecycle
    ├── modules/              # Edge ports: office, tmux, headless, openshell, api, interoffice, session, watchdog
    ├── services/             # Daemon entrypoints, upgrade, reconciler, watchdog, relay
    ├── clients/              # External clients (Telegram, etc.)
    ├── tests/                # Full pytest suite + fake_h_agent.py test harness
    └── tools/                # Canonical run_tests.py, test_nodeids.txt, legacy_names.py
```

---

## 4. Branch & PR conventions

- Target `develop` for normal changes (`main` advances from `develop` on release cadence).
- Use focused topic branches (`<name>/short-description`) — one issue, one branch, one focused change.
- Ship documentation updates in the same PR as any behavior change.
- Verify exact-head **Authoritative CI** is green before merging.
