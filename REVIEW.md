---
pr: petr-muller/wetware#243
title: "build(deps): bump thiserror from 2.0.19 to 2.0.20"
head_sha: c4b6f8e842c6afbaf0ec04967eb1f11871d39e4d
base: main
reviewed_at: 2026-08-17T22:47:42Z
verdict: approve
---

## Summary

Dep-only PR (Dependabot). Only `Cargo.lock` changes (10/10 lines); `Cargo.toml` unchanged (`thiserror = "2.0"` at `Cargo.toml:17`). `thiserror` is a direct dependency, used for the project's `ThoughtError` types in `src/errors/`. Bump also moves the lockstep `thiserror-impl` and several transitive re-pins (`ratatui`, `nucleo-matcher`, etc.) to the same version.

Upstream diff (dtolnay/thiserror 2.0.19...2.0.20): single substantive change is #454, suppressing a `redundant_field_names` clippy lint in derive-generated code, plus CI/test maintenance (raised MSRV for tests, updated UI test fixtures). No behavior change, no API change, no CVE.

Release is 9 days old as of review (published 2026-08-08), not yanked, real tagged release (not a pseudo-version).

## Findings

None.

## Checked
- Classified as dep-only: confirmed only `Cargo.lock` in diff via `git diff --stat`.
- Freshness: crates.io publish timestamp for 2.0.20 is 2026-08-08T06:22:23Z; not yanked.
- Direct vs indirect: `thiserror` is a direct dependency of the main crate (`Cargo.toml:17`), used in `src/errors/`.
- Changelog: compared 2.0.19...2.0.20 via `gh api repos/dtolnay/thiserror/compare` and `gh release view 2.0.20` — only a clippy-lint suppression in generated code, no functional change.

## Open questions
None.
