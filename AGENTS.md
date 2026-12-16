# AGENTS.md — VireoNet

Guidance for any AI agent or contributor working in this repo.
Keep this file under 200 lines. Detail lives in `README.md`,
`docs/USER_MANUAL.md`, `docs/ADAPTERS.md`, `docs/SDLC.md`, and
`docs/runbook.md` — read the relevant doc before changing an area.

## What VireoNet is

A thin, network-aware change orchestrator with a web UI. It takes a change
request from ServiceNow, validates it against NetBox (the source of truth)
and YAML policy, renders config from Git templates, gates it through
Batfish in CI, gets human approval, and applies it with AWX + Ansible —
pre-check and post-check at every stage, dry-run by default, automatic
rollback on failure. It also does zero-touch provisioning (ZTP).
Linux only. It orchestrates the systems you already have; it does not
replace ServiceNow, NetBox, AWX, or Git.

## Repo map

- `src/vireonet/` — FastAPI API, Temporal workflows (`ChangeWorkflow`,
  `ZtpWorkflow`), state machine, adapters (ServiceNow, NetBox, Git, AWX,
  Batfish, Vault, EVE-NG, DHCP), checks, config store, controllers.
- `frontend/` — React 18 + TypeScript + Vite UI, served by nginx.
- `ansible/playbooks/` — backup, pre-check, dry-run, apply, post-check,
  rollback, ztp-day1; `ansible/awx/job_templates.yaml` names the AWX
  job templates the adapter looks up.
- `policies/` — change policy YAML (limits, protected devices/VLANs,
  change window) and config-store layout.
- `alembic/` + `alembic.ini` — database migrations.
- `scripts/` — seed admin, Gitea setup, render intent, EVE-NG smoke.
- `docker-compose.yml` / `Dockerfile` — postgres, Temporal, API, worker,
  frontend. `docs/`, `examples/`, `topologies/`, `deployments/`.

## Build and test

```bash
pip install -e ".[dev]"        # Python 3.12
pytest -q                      # backend, fake adapters, no network needed
cd frontend && npm run build   # tsc strict + Vite (Node 20)
npm test                       # Vitest
npm run lint
docker compose up --build -d   # full stack; then curl localhost:8000/healthz
```

Playwright e2e (`npm run test:e2e`) needs a browser plus a running API.
State exactly what ran; known pre-existing debt (lint/type errors,
environmental Temporal test failures) is not yours to hide or to claim.

## Non-negotiable rules

1. **AWX is the ONLY component that touches production devices.**
   Playbooks run INSIDE AWX job templates in the custom execution
   environment. The VireoNet core never opens a device session, never
   SSHes to a device, and no parallel device-access path may be added.
2. **Every job, every time:** device locks, backup-before-apply,
   dry-run-first with diff, apply in waves, abort thresholds,
   post-check, and auto-rollback on failure. No shortcut path that
   skips any of these, for any caller.
3. **Only the orchestrator writes Git/NetBox, and only after
   post-check passes.** NetBox is the source of truth; Git holds intent
   and templates, not device state. Templates, vars, per-device config
   repos, and the read-only NetBox export stay separate stores.
4. **State machine is law.** Transitions are enforced and append-only
   audited (timestamp, actor, reason, evidence); illegal transitions
   are rejected. Temporal Workflow ID = ticket number, so duplicate
   webhook delivery is idempotent — keep it that way.
5. **Fake/Real adapter parity.** Every adapter has a deterministic Fake
   (tests/local dev) and a Real implementation behind the same
   interface, switched by `VIREONET_ADAPTER_MODE`. New adapter behaviour
   lands in both, with tests on the Fake.
6. **Secrets in Vault only.** Never in code, Git, logs, or chat; never
   echo a credential value. Every adapter call carries the correlation
   ID (ticket number) and a timeout.
7. **Linux only.** POSIX/Linux transport and tooling; no Windows/macOS
   paths. Env vars use the `VIREONET_` prefix (the old prefix is gone).
8. **Real or honestly labelled.** Fake-mode, mocked-HTTP, and lab
   results are labelled as such — never presented as live-verified
   against real ServiceNow/NetBox/AWX/devices.

## Workflow

- Plan first for anything non-trivial: tree untouched while planning,
  plan outside the repo, "verified" vs "to verify" separated.
- Parent verifies before anything is pushed. Small logical commits.
- Finish what is running before starting something new; one issue at a
  time. Report progress while long work runs — silence reads as stuck.
- Before closing work, write a step-by-step replication guide in simple
  language so the owner can redo it alone.
- GUI work is verified in the GUI: open the real URL, screenshot, click
  the button, see the result. Health-200 alone is not "working".
- Approvals and CI/merge arrive as Temporal signals, not polling —
  keep new waits signal-based and idempotent.

## Deterministic hooks

Rules that must never break are enforced by `scripts/hooks/check.py`
(stdlib only, no network), not left to prose:

- `--staged` — blocks staged credential material (private keys, tokens,
  hardcoded password/secret assignments) and forbidden files
  (`.env`, `*.pass`, `*.pem`, `*.key`).
- `--docker-copy` — every production `include_str!`/`include_bytes!`
  file must be in the COPY set of every Dockerfile that copies its
  source tree; every COPY source must exist.
- `--agents` — this file stays ≤200 lines; `CLAUDE.md` imports it.
- `--pretooluse` — Claude Code hook (`.claude/settings.json`): blocks
  commands that echo credentials or write `credential.helper` into
  `.git/config`; after edits it re-runs the COPY/AGENTS checks.

Install the git hook once per clone:
`git config core.hooksPath scripts/hooks`. Run manually any time:
`python3 scripts/hooks/check.py --all`.

## Gotchas

- The Dockerfile must COPY `src/`, `alembic/`, `alembic.ini`,
  `policies/`, and `scripts/` — missing copies have broken API/worker
  startup more than once. Audit COPY sets when adding top-level dirs.
- Host Postgres port is 5433 (5432 is commonly taken); do not stop
  another service to free a port — move ours.
- `docker compose exec` env vars need `-e` flags to reach inside the
  container; host-side env placement silently does nothing.
- Never import test-only setup into production frontend entry points;
  it has blank-screened the UI. Hard-refresh after frontend rebuilds.
- Temporal/Postgres integration and live adapter connections are not
  proven by unit tests; label that scope honestly in every report.
