---
pr: petr-muller/wetware#244
title: "build(deps): bump clap from 4.6.5 to 4.6.6"
head_sha: 2584f1712437376bc1c09f296d37aab74a239a11
base: main
reviewed_at: 2026-08-17T22:55:17Z
verdict: approve
---

## Summary

Dep-only dependabot PR. Only `Cargo.lock` changes, bumping `clap` and `clap_builder` from 4.6.5 to 4.6.6. No project source touched.

`clap` is a direct dependency (`Cargo.toml:14`, `version = "4.6.1"`, feature `derive`), imported in `src/main.rs`, `src/cli/mod.rs`, `src/services/color_mode.rs`.

Release `v4.6.6` tagged 2026-08-06 (commit `88a93f9`), 11 days old at review time — under the 2-week freshness threshold, not flagged. Real tagged release, not a pseudo-version.

Compared `v4.6.5...v4.6.6` upstream (clap-rs/clap). The only change landing in the `clap` crate itself is an internal, `pub(crate)`-only field rename (`Arg::blacklist` → `Arg::conflicts`); only externally visible effect is `Arg`'s `Debug` output. All other changes in the compare range are in `clap_mangen` / `clap_complete`, which this project does not depend on. No CVEs, no behavior change reachable from our usage.

## Findings

(none)

## Checked
- Diff scope: `Cargo.lock` only, no source changes — confirmed dep-only classification.
- `clap` direct-dependency import surface: 3 files, none touching mangen/complete features.
- Upstream changelog `v4.6.5...v4.6.6`: only substantive `clap`-crate change is an internal non-public rename.
- Release freshness: 11 days old, real tag, not a pseudo-version.

## Open questions
(none)
