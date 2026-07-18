---
pr: petr-muller/wetware#231
title: "docs: add repo-local documentation system"
head_sha: 5d967ef28a7cf77213a81524da0bb569a10cfe5b
base: main
reviewed_at: 2026-07-17T18:58:44Z
verdict: request-changes
---

## Summary

Adds a repo-local docs knowledge base (`docs/systems/`, `docs/flows/`, `docs/architecture/` + ADRs
0001-0011, `docs/glossary.md`), routed through new root `AGENTS.md`. Migrates all 11 `specs/*.md` into
ADRs, deletes `specs/`, removes orphaned `src/storage/sqlite.rs`, fixes two stale `README.md` claims. Pure
docs/dead-code PR, no behavioral changes. 46 files, +2631/-767. CI green (build/lint/coverage all SUCCESS).

Fact-checked via a verification pass against current source: `ThoughtError`'s 11 variants, `main.rs`
(79 lines)/`lib.rs` (12 lines) and the startup sequence, the full SQL schema block, and several specific
implementation claims (TUI's unwired `?` key, CLI/TUI color-assignment inconsistency) all matched the real
code exactly. `src/storage/sqlite.rs` confirmed genuinely dead: referenced `crate::model::Thought` /
`super::Storage` (neither exists in current layout) and `anyhow` (not a current dependency), never
declared in `storage/mod.rs`.

## Findings

None currently open from this reviewer. See Resolved below for history.

## Resolved

### [blocking] Docs omit the entity-relate feature already in the PR's base branch — RESOLVED in `24f31ba5`
- where: `docs/systems/cli.md`, `docs/architecture/README.md`, `docs/systems/storage.md`, `docs/systems/tui.md`, `docs/flows/tui-entity-filter.md`
- concern (original): This PR's branch (head `5d967ef`) was forked from `8af1cb4`, but its GitHub merge base
  (`baseRefOid`) is `e28b941` — current `main` tip, which already merged #230 ("add directed parent/child
  relations between entities": `wet entity relate`/`unrelate`, DAG child relations, recursive-CTE-based
  transitive thought filtering used by `--on`, `entity show`, and the TUI entity picker). Confirmed via
  GitHub API that `src/cli/entity_relate.rs` exists at the base commit but not at the PR head; grepped the
  full diff for `relate`/`unrelate`/`parent`/`child` with zero hits outside template boilerplate.
- resolution: Commit `24f31ba5` ("docs: rebase onto entity-relations, fold delete-thought into cli/tui
  docs") rebased onto main and added `docs/architecture/decisions/0012-entity-relations.md`, plus updates
  to `cli.md` (new `entity relate`/`entity unrelate` subcommand rows + notes on `SelfRelation`/
  `RelationCycle`), `storage.md` (`entity_relations` schema, `EntityRelationsRepository`, recursive CTE
  reachability query), `tui.md`, `errors.md`, and `flows/tui-entity-filter.md` (transitive filtering).
  Verified directly against repo contents at head `11cdd774`.

### [nit] `tui.md` restore() attribution — RESOLVED in `24f31ba5`
- where: `docs/systems/tui.md:1`
- concern (original): Doc attributed the unconditional `ratatui::restore()` call to `App::run`; it's
  actually `cli/tui.rs::execute` that calls `restore()` after `run()` returns.
- resolution: `docs/systems/tui.md` now reads "`cli/tui.rs::execute` (not `App::run` itself) always calls
  `ratatui::restore()` after `App::run`". Verified directly against repo contents at head `11cdd774`.

### [question] Docs too specific / prefer conceptual language (raised by human reviewer petr-muller, review 4725390396) — RESOLVED in `11cdd774`
- where: general, no single file anchor
- concern: petr-muller (human, `CHANGES_REQUESTED`, 2026-07-17T19:04:55Z): fact-checking against exact
  line counts/specifics indicates the docs are written too specifically and will maintain poorly; asked
  for more abstract, concept-level language throughout.
- resolution: Author (issue comment, 2026-07-17T19:15:39Z) added an explicit `docs/STYLE.md` rule
  distinguishing incidental structural facts (line/byte counts, "N things" framing — drift on every
  unrelated edit, no explanatory value) from actual behavioral constants (size limits, display caps —
  explain real behavior, belong in the doc). Dropped the `main.rs`/`lib.rs` line-count mentions from
  `docs/systems/entry-points.md` (verified absent at head `11cdd774`). Audited the rest of the docs and
  found no other pure code-shape framing; kept behavioral constants (10,000-char thought limit, 5-latest
  cap, `MIN_PREVIEW_WIDTH`, schema DDL, command tables, error variant lists) as legitimate reference
  material, with an open invitation for the reviewer to flag specific remaining spots.
- note: this was a human reviewer's `CHANGES_REQUESTED` review with no inline anchor — I (the automated
  reviewer) judged the response substantive and reasonable, but petr-muller has not yet re-reviewed/
  approved. Their review still shows as `CHANGES_REQUESTED` on GitHub as of this update; not treating this
  as human-confirmed until they act.

## Checked
- `src/storage/sqlite.rs` deletion: genuinely orphaned (unreferenced module, stale `crate::model`/`super::Storage`/`anyhow` usage incompatible with current crate layout).
- `docs/systems/errors.md` variant list vs `src/errors/thought_error.rs`: exact match, 11/11 variants, correct shapes.
- `docs/systems/entry-points.md` line counts and startup sequence vs `src/main.rs`/`src/lib.rs`: exact match.
- SQL schema in `docs/architecture/README.md`/`docs/systems/storage.md` vs `src/storage/migrations/*.rs`: exact match (columns, CHECK constraints, both indexes).
- `specs/` fully removed; zero stray `specs/` references anywhere in the tree.
- Spot-checked `docs/systems/tui.md`/`docs/systems/services.md` claims (dead `?` key, CLI/TUI color-assignment mismatch, `PRAGMA foreign_keys`, 10,000-char limit): all accurate against source.
- CI status: build/lint/coverage all green.

## Open questions
- None outstanding from this reviewer. petr-muller's `CHANGES_REQUESTED` review (4725390396) has not been
  re-reviewed/approved by them yet despite the author's response — awaiting their action, not mine.

## Autopilot log
- 2026-07-17T19:02:09Z: posted review as `REQUEST_CHANGES` (review id 4725371156), 2 inline comments (blocking on `docs/systems/cli.md:1`, nit on `docs/systems/tui.md:1`), at head `5d967ef28a7cf77213a81524da0bb569a10cfe5b`.
- 2026-07-17T19:04:55Z: human reviewer petr-muller posted a separate `CHANGES_REQUESTED` review (4725390396, no inline anchor) — "docs too specific, prefer abstract language" — folded in as a new [question] finding.
- 2026-07-17T19:11Z: author pushed `24f31ba5` ("docs: rebase onto entity-relations, fold delete-thought into cli/tui docs") — rebased onto main, added ADR 0012, updated cli.md/storage.md/tui.md/errors.md/flows/tui-entity-filter.md/architecture/README.md for entity relations; fixed tui.md's `restore()` attribution; folded `flows/delete-thought.md` into cli.md/tui.md (file now 404s, confirmed intentional per commit message).
- 2026-07-17T19:15:39Z: author posted issue comment addressing the specificity concern — added `docs/STYLE.md` rule (structural facts vs. behavioral constants) and dropped `main.rs`/`lib.rs` line counts from `entry-points.md`. Author pushed `11cdd774` with this change.
- 2026-07-18T00:24Z: verified all three items directly against repo contents at head `11cdd774` — all confirmed resolved (see Resolved section). Replied on both inline threads (`docs/systems/cli.md:1` comment 3607094721, `docs/systems/tui.md:1` comment 3607094804) confirming resolution. Attempted to resolve both GitHub conversation threads via GraphQL `resolveReviewThread` — failed with `FORBIDDEN` (the `petr-muller-reviewer` identity lacks the repo permissions needed for that mutation on this fork-based PR); threads remain programmatically unresolved on GitHub despite being substantively addressed. Not approving yet: petr-muller's (human) `CHANGES_REQUESTED` review still stands unaddressed by their own re-review.
- 2026-07-18T00:34:04Z: petr-muller posted another `CHANGES_REQUESTED` review (4727098563, body "OK") at head `11cdd774`, then 22s later at 00:34:26Z posted an `APPROVED` review (4727099301, body "OK 😅"). No new commits between these two reviews — this reads as the human reviewer's own re-review/self-correction converging to approval.
- 2026-07-18T00:35:06Z: PR merged (merge commit `1c010dc1a59bcb16e10ee610f83796f57bf55cf1`) at head `11cdd774`. No approval from this automated reviewer was needed or posted — the human reviewer's own approval unblocked the merge. Autopilot loop stopped.
