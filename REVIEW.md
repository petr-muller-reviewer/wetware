---
pr: petr-muller/wetware#242
title: "build(deps): bump rusqlite from 0.40.1 to 0.40.2"
head_sha: bf1e97120fcdfa859089f7d1ab09c2710135f178
base: main
reviewed_at: 2026-08-17T22:51:59Z
verdict: approve
---

## Summary

Dep-only PR (Cargo.lock only). Bumps direct dependency `rusqlite` 0.40.1 -> 0.40.2, and transitively `libsqlite3-sys` 0.38.1 -> 0.38.2 (same upstream repo, released together).

## Dependency analysis

- rusqlite is direct (`Cargo.toml:15`, bundled feature), used across 18 source files (storage/, services/, cli/, tui/) — core persistence layer.
- New release v0.40.2 tagged 2026-08-08 (9 days old at review time), real tagged release (not pseudo-version).
- Changelog `v0.40.1...v0.40.2`: single substantive commit "Lower MSRV to 1.88.0" + CI workflow tweak + release-prep commit. No API changes, no behavior changes, no CVE/security fix.
- Exposure: despite heavy import surface, exposure is nil — no changed code path exists to be exposed to.

## Findings

None.

## Checked
- Cargo.lock diff limited to rusqlite/libsqlite3-sys version+checksum bumps, no other manifest/lockfile churn.
- Import surface of rusqlite across the codebase (grep, 18 files).
- Upstream compare v0.40.1...v0.40.2 and release notes via `gh api`/`gh release view`.

## Open questions
None.
