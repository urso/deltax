---
title: Docker image structure
type: discovery-ticket
tags:
- discovery
- ticket
id: t-0024
status: done
parents:
- t-0006
intention: How are the Docker images (dev, prod, coverage) organized? What are the build stages? What gets installed?
created: "2026-05-22"
updated: "2026-05-22"
---
## Relations

- Parent: [[t-0006-build-test-workflow]]

## Findings

Three Dockerfiles in `docker/`:

### Dockerfile.dev (Development Image)
- Base: `rust:1-bookworm`
- Installs from PGDG: `postgresql-${PG_MAJOR}`, `postgresql-server-dev-${PG_MAJOR}`
- Build tools: `pkg-config`, `libssl-dev`, `libclang-dev`, `clang`
- Rust components: `clippy`, `rustfmt`, `llvm-tools-preview`
- Cargo installs: `cargo-pgrx@0.17.0`, `cargo-llvm-cov`
- Creates non-root `builder` user (initdb refuses root)
- Runs `cargo pgrx init` as builder
- Uses `gosu` in entrypoint to drop privileges and fix volume ownership

### Dockerfile (Production Image)
Two-stage build:
1. **Builder stage**: Uses `pg_deltax-dev:pg${PG_MAJOR}` image, runs `cargo pgrx package`
2. **Runtime stage**: Base `postgres:${PG_MAJOR}-bookworm`, copies only the packaged extension files from `/build/pg_deltax/target/release/pg_deltax-pg${PG_MAJOR}/`

Minimal runtime image - just PostgreSQL + extension artifacts.

### Dockerfile.coverage (Coverage Image)
- Base: `postgres:${PG_MAJOR}-bookworm`
- Expects pre-built instrumented extension in `coverage/pkg/` (built by Makefile in dev container)
- Sets `LLVM_PROFILE_FILE=/coverage/integration-%p-%m.profraw` for collecting coverage data

### Key Files
- `docker/Dockerfile.dev` (lines 1-46): Full dev environment
- `docker/Dockerfile` (lines 1-22): Two-stage prod build
- `docker/Dockerfile.coverage` (lines 1-13): Coverage runtime
- `docker/entrypoint.sh` (lines 1-9): Volume ownership fix + privilege drop

## Log

- 2026-05-22: Auto-started by exec-next
- 2026-05-22: Investigation complete
