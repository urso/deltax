---
title: Coverage tooling
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0029
status: done
parents:
- t-0006
intention: How is code coverage instrumented? How are Dockerfile.coverage and coverage targets configured? What tools are used?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0006-build-test-workflow]]

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete

## Findings

### Tool: cargo-llvm-cov

Coverage uses **cargo-llvm-cov** (LLVM source-based coverage). Key commands:
- `cargo llvm-cov show-env --export-prefix` — sets LLVM instrumentation env vars
- `cargo llvm-cov clean --workspace` — clears previous profraw data
- `cargo llvm-cov report --html` — generates HTML report

### Makefile Targets

**`make coverage`** (Makefile:62-71) — unit tests only:
1. Runs in dev container with llvm-cov env
2. Executes `cargo pgrx test pg$(PG_MAJOR)`
3. Generates report to `coverage/html/index.html`

**`make coverage-all`** (Makefile:81-128) — unit + integration:
1. Instrumented build + unit tests in dev container
2. Installs instrumented .so via `cargo pgrx install`
3. Packages .so to `coverage/pkg/` for runtime image
4. Builds `Dockerfile.coverage` runtime image with instrumented binary
5. Runs integration tests (pytest) against container on port 15433
6. Collects profraw from `/coverage` volume mount
7. Merges unit + integration profraw, generates combined report

### Dockerfile.coverage (docker/Dockerfile.coverage)

Minimal runtime image for instrumented extension:
- Base: `postgres:${PG_MAJOR}-bookworm`
- Copies pre-built instrumented extension from `coverage/pkg/`
- Sets `LLVM_PROFILE_FILE=/coverage/integration-%p-%m.profraw`
- Mount `/coverage` as volume to collect profraw files

### Key Design

The same instrumented `.so` is used for both unit tests and integration tests, ensuring profraw files are compatible for merged coverage. The dev container compiles with instrumentation, then the binary is packaged into a lightweight runtime image for integration testing.
