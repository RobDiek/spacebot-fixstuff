# BLACKBOX.md — Spacebot Workspace Context

## Project Overview
- **Name:** `spacebot`
- **Type:** Rust monorepo / single-binary agent harness with supporting frontend/docs/tooling.
- **Purpose:** Multi-channel autonomous agent infrastructure for teams/communities (Discord, Slack, Telegram, Twitch), with structured memory, task/goal execution, and worker/channel/branch process model.
- **Primary language/runtime:** Rust (edition 2024), Tokio async runtime.
- **Primary package/build manager:** Cargo.

## High-Signal Architecture Notes
- Spacebot is process-oriented (channel, branch, worker, compactor, cortex concepts documented in `README.md` and `ARCHITECTURE.md`).
- Data/storage stack includes:
  - SQLite (`sqlx`) for relational/stateful data.
  - LanceDB for vector/FTS/hybrid search.
  - redb for key-value/secrets/settings.
- LLM/tooling framework centered around `rig-core`.
- Messaging adapters include Discord (`serenity`), Slack (`slack-morphism`), Telegram (`teloxide`), Twitch (`twitch-irc`).
- Embedded/control HTTP surfaces use Axum.

## Repository Landmarks
Top-level important dirs/files (non-exhaustive):
- `src/` — core Rust source.
- `tests/` — integration test surface.
- `migrations/` — DB migrations.
- `interface/` — frontend/control UI package (bun ecosystem).
- `docs/` — docs app + MDX docs.
- `scripts/` — preflight/gate/build helper scripts.
- `skills/` — workspace skills and instructions.
- `Cargo.toml` — canonical dependency + feature graph.
- `justfile` — standardized dev/test/gate commands.
- `docker-compose.yml`, `Dockerfile`, `docker-entrypoint.sh` — container workflow.
- `README.md`, `CONTRIBUTING.md`, `RUST_STYLE_GUIDE.md`, `AGENTS.md` — conventions/process docs.

## Build / Run / Validate (Core)
### Local binary lifecycle
```bash
cargo build --release
spacebot
spacebot start --foreground
spacebot stop
spacebot status
```

### Recommended project gates (from `justfile`)
```bash
just preflight
just gate-pr
```

### Additional useful checks
```bash
cargo fmt --all -- --check
cargo check --all-targets
cargo clippy --all-targets
cargo test --lib
cargo test --tests --no-run
```

## Docker Operation Notes
`docker-compose.yml` currently defines service:
- `spacebot` (`container_name: spacebot_server_1`)
- Image/build: `spacebot:latest` from local `Dockerfile`
- Ports exposed: `19898`, `18789`, `9090`
- Volume: `spacebot_data:/data`
- Healthcheck endpoint: `http://localhost:19898/api/health`

Common ops:
```bash
docker compose ps
docker logs spacebot_server_1 --tail 300
docker compose build --no-cache
docker compose up -d --force-recreate
```

## Conventions & Quality Expectations
- Follow `RUST_STYLE_GUIDE.md` and existing module patterns.
- Prefer root-cause fixes with targeted tests.
- Avoid introducing new dependencies unless necessary.
- Keep secrets out of logs and code.
- Preserve adapter parity when touching messaging behavior.
- Use small, reviewable diffs unless broad refactor is explicitly required.

## Workflow Expectations for Agent Sessions
1. Read only task-relevant files first.
2. Propose a concrete plan before code edits.
3. Track execution with TODO steps.
4. Implement + run project gates/tests.
5. If dockerized deployment is requested: rebuild/restart containers and verify health/logs.

## High-Value References
- `README.md` — system concepts + quickstart.
- `ARCHITECTURE.md` — deeper process/memory/tooling design.
- `CONTRIBUTING.md` — contribution workflow.
- `justfile` + `scripts/` — authoritative CI-like checks.
- `docker-compose.yml` — runtime service contract.

## Notes for Future Work in This Workspace
- This repo is large; prefer targeted scans (`glob`/`search`) over broad reads.
- For bugfixing active deployments, collect:
  - container status,
  - service logs,
  - failing endpoint/feature repro,
  - then patch + verify with `just preflight`/relevant tests,
  - then redeploy containers.
