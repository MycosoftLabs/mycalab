# MYCA Autonomous Lab System

**Owner:** Mycosoft, Inc. ([mycosoft.org](https://mycosoft.org))
**Status:** Scaffold — no application code yet

MYCA Lab is the planned autonomous laboratory system for Mycosoft Labs.
It will enable MYCA — Mycosoft's AI assistant — to monitor, control, and
automate physical lab processes for mycological and nature-tech research.

## What this repository contains today

| File | Purpose |
|------|---------|
| `LICENSE` | Proprietary license (Mycosoft, Inc.) |
| `NOTICE` | Copyright, confidentiality, and export-control notice |
| `SECURITY.md` | Security policy, CUI handling, vulnerability reporting |
| `PLAN.md` | Completion plan: phases, next steps, definition of done for v0 |
| `.gitignore` | Standard ignores for a Python / lab-automation project |
| `README.md` | This file |

No application code, configuration, or CI pipelines exist yet.
See [`PLAN.md`](PLAN.md) for the roadmap from scaffold to v0.

## Intended scope

MYCA Lab is expected to cover:

- **Sensor ingestion** — collect readings from lab instruments and
  environmental sensors (temperature, humidity, CO₂, etc.).
- **Actuator control** — drive lab equipment (grow-chamber climate,
  lighting, irrigation) through a safe command interface.
- **Experiment orchestration** — let MYCA plan, execute, and log
  multi-step lab protocols autonomously.
- **Data pipeline** — store, validate, and expose lab telemetry for
  analysis and audit.

These are directional goals. Actual architecture will be defined during
the design phase described in `PLAN.md`.

## Security and export control

This repository may contain technical data subject to U.S. export-control
laws (EAR / ITAR). Read [`SECURITY.md`](SECURITY.md) before handling any
materials. Report vulnerabilities or suspected unauthorized access to
**security@mycosoft.org**.

## Contributing

There is no contribution workflow yet — the repo has no code to build or
test. Once the first application code lands:

1. A `CONTRIBUTING.md` will be added with branching, review, and CI
   guidelines.
2. Development environment setup will be documented here.
3. A code-of-conduct and CLA (if applicable) will be published.

Until then, internal Mycosoft contributors should coordinate through the
team's existing channels before pushing changes.

## License

Proprietary. All rights reserved by Mycosoft, Inc. See [`LICENSE`](LICENSE)
and [`NOTICE`](NOTICE). No third-party license is granted.

## Contact

- Legal / licensing: **legal@mycosoft.org**
- Security: **security@mycosoft.org**
