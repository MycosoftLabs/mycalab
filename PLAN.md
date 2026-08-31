# MYCA Lab — Completion Plan (2026-08-31)

## Goal

Stand up the first working slice of the MYCA Autonomous Lab System: a
minimal runtime that can ingest real sensor data, persist it, and expose
it to MYCA for decision-making — deployed in a Mycosoft lab environment.

## Current state

The repository is an empty scaffold. It contains:

- A proprietary license, copyright notice, and security policy.
- A README describing intent.
- This plan.
- A `.gitignore`.

There is no application code, no CI, no infrastructure config, and no
dependency manifest.

## Phases

### Phase 0 — Repository hygiene (this PR)

Establish the files needed for a contributor to understand the project
and start working.

- [x] Real README with scope, status, and security references.
- [x] This plan (`PLAN.md`).
- [x] `.gitignore` for Python / lab-automation tooling.

### Phase 1 — Project skeleton

Set up the development environment and CI so that future changes land
with quality gates in place.

- Choose a primary language/runtime (Python 3.12+ is the likely default
  given Mycosoft's stack and the scientific-computing ecosystem).
- Add `pyproject.toml` (or equivalent) with pinned dependencies.
- Add a `Dockerfile` and `docker-compose.yml` for local development.
- Configure GitHub Actions: lint, type-check, unit tests.
- Add `CONTRIBUTING.md`.

### Phase 2 — Sensor ingestion

Build the first real feature: reading data from lab sensors.

- Define a sensor-data schema (timestamps, device IDs, measurement
  types, values, units).
- Implement an ingestion service that accepts readings over MQTT or
  HTTP.
- Persist readings to a time-series-friendly store (e.g., TimescaleDB,
  InfluxDB, or plain PostgreSQL with partitioning).
- Write integration tests against a local containerized database.

### Phase 3 — MYCA integration

Connect the lab system to MYCA so the AI assistant can query and act on
lab data.

- Expose a query API (REST or gRPC) for MYCA to retrieve current and
  historical sensor data.
- Define an actuator-command interface (schema + safety validation)
  so MYCA can issue control actions.
- Implement at least one actuator driver (e.g., climate-controller
  relay) behind a hardware-abstraction layer.
- Add guardrails: rate limits, range checks, kill-switch override.

### Phase 4 — Experiment orchestration (v0 stretch)

Let MYCA run multi-step lab protocols.

- Protocol definition format (YAML or similar declarative spec).
- Scheduler that sequences steps, waits for sensor conditions, and
  logs outcomes.
- Rollback / safe-stop semantics if a step fails or a threshold is
  breached.

## Next 5 steps

These are the immediate actions to move from scaffold to Phase 1.

1. **Pick the runtime and add `pyproject.toml`.**
   Create the Python project manifest with dev dependencies (pytest,
   ruff, mypy). No application code yet — just the skeleton.

2. **Add a `Dockerfile` and `docker-compose.yml`.**
   A minimal dev container that installs dependencies, so any
   contributor can `docker compose up` and get a working shell.

3. **Set up GitHub Actions CI.**
   A workflow that runs lint (`ruff`), type-check (`mypy`), and tests
   (`pytest`) on every push and PR. Initially the test suite will be
   empty, but the pipeline should exist.

4. **Add `CONTRIBUTING.md`.**
   Branch naming, commit conventions, review expectations, and how to
   run the dev environment locally.

5. **Implement a "hello sensor" integration test.**
   A trivial test that starts a containerized datastore, writes one
   sensor reading, reads it back, and asserts correctness. This proves
   the dev loop works end-to-end before real feature work begins.

## Definition of done — v0

v0 is reached when all of the following are true:

- [ ] A contributor can clone the repo, run one command, and get a
      working development environment.
- [ ] CI is green and enforces lint + type-check + tests on every PR.
- [ ] The system can ingest sensor readings from at least one real
      device and persist them.
- [ ] MYCA can query current sensor values through a documented API.
- [ ] At least one actuator can be controlled through the command
      interface with safety validation.
- [ ] The system runs in a Docker Compose stack suitable for a single
      lab deployment.
- [ ] All export-control and security obligations documented in
      `SECURITY.md` are met.
