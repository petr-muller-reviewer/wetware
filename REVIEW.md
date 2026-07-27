---
pr: petr-muller/wetware#232
title: "feat: add known aliases for entities"
head_sha: 59bf7d8e67283ad86bdab022d510d6a4be0fb57f
base: main
reviewed_at: 2026-07-21T00:41:26Z
verdict: approve
---

## Summary

Adds a persisted, per-entity alias registry (`entity_aliases` table). Resolution centralized in
`EntitiesRepository::resolve` (canonical name wins, then alias fallback; ambiguous alias ->
`AmbiguousAlias`). New `entity_resolution::resolve_or_create_entity` helper handles the `[bracket]`-mention
path (ambiguous -> warn to stderr + skip link, not a hard failure). New `RenameCollidesWithAlias` guard on
`entity rename`. New CLI subcommands `entity alias`/`entity unalias`. Extensive doc updates (ADR 0013, new
flow doc, storage/services/cli/models docs, glossary).

Verified: `cargo build` clean, `cargo clippy --all-targets` only pre-existing warnings in untouched files
(`editor.rs`, `tui/input.rs`, `config.rs`), `cargo fmt --check` clean, `cargo nextest run` 463/463 passed.

## Findings

### [nit] Unalias error hint suggests creating via `wet add`
- where: `src/cli/entity_alias.rs:9-16`
- status: declined-with-rationale (open) — author reply on 2026-07-21T00:32:06Z: pre-existing shared pattern
  copied verbatim from `entity_relate.rs`/`entity_rename.rs`'s `resolve_entity`/`require_entity`, used
  identically by other commands with the same slight mismatch (e.g. `unrelate`). Fixing it here would
  either diverge the wording from its siblings or require a broader pre-existing cleanup across all these
  commands — left as a followup, not folded into this PR. No further action.
- concern: `require_entity`'s not-found hint always prints `wet add "Learning about [{name}] today"`, which
  reads oddly when the command being run is `unalias` (removing something). Pre-existing shared pattern
  copied from `entity_relate.rs`/`entity_rename.rs`, not new to this PR.
- excerpt: |
    fn require_entity(conn: &Connection, name: &str) -> Result<crate::models::entity::Entity, ThoughtError> {
        EntitiesRepository::resolve(conn, name)?.ok_or_else(|| {
            eprintln!("Error: Entity '{}' not found", name);
            eprintln!("Hint: Create the entity first by referencing it in a thought:");
            eprintln!("  wet add \"Learning about [{}] today\"", name);

### [nit] Redundant alias row after renaming to own alias
- where: `src/cli/entity_rename.rs` (rename-collision guard), covered by `tests/contract/test_entity_rename_command.rs:82-90`
- status: declined-with-rationale (open) — author reply on 2026-07-21T00:32:08Z: intentional, mirrors ADR
  0013's existing precedent of not guarding the old canonical name becoming "free" after a plain rename
  either. Since the alias equals the entity's own new canonical name, `resolve()` short-circuits on the
  canonical match before ever reaching the alias table, so the row is permanently inert. No further action.
- concern: `test_entity_rename_to_own_alias_succeeds` renames an entity to a string that's already its own
  alias. This is allowed (correctly, since it's not a collision with a *different* entity), but leaves a
  now-redundant `entity_aliases` row identical to the new canonical name. Harmless since `resolve()` always
  checks canonical names first, just unswept state.
- excerpt: |
    fn test_entity_rename_to_own_alias_succeeds() {
        run_wet_command(&["entity", "alias", "sarah", "--alias", "boss"], Some(&temp_db));
        let result = run_wet_command(&["entity", "rename", "sarah", "boss"], Some(&temp_db));
        assert_eq!(result.status, 0, ...);

## Resolved

### [nit] Alias values stored without trimming
- where: `src/storage/entity_aliases_repository.rs:21-30` (pre-fix)
- resolved-by: `59bf7d8e` ("fix: trim alias text before storing/matching in entity_aliases_repository")
- verified: checked out `59bf7d8e`, `cargo build` clean, `cargo nextest run entity_aliases` 16/16 passed
  including new `test_add_alias_trims_surrounding_whitespace`/`test_remove_alias_trims_surrounding_whitespace`.
  `add_alias`/`remove_alias` now trim before storing/matching, so storage and lookup agree.
- concern (original): `add_alias` rejected whitespace-only input but stored the raw, untrimmed string. A
  stored `" sar"` wouldn't match a later lookup for `"sar"` since resolution is case-insensitive but not
  whitespace-insensitive.

## Checked
- `EntitiesRepository::resolve` canonical-wins-first logic and ambiguity handling (unit tests cover all four
  outcomes: canonical match, canonical-over-conflicting-alias, unambiguous alias, no match, ambiguous alias)
- `thoughts_repository.rs::list_by_entity`/`list_latest_by_entity` CTE reseed from `WHERE name = ?1` to a
  pre-resolved id (`SELECT ?1`) — preserves "unresolved -> empty result" contract, correctly propagates
  `AmbiguousAlias`
- `entity_rename.rs` alias-collision guard runs before the transaction opens, excludes the entity's own
  alias via `e.id != entity.id`, positive/negative contract tests present
- `entity_edit.rs` threads the *resolved* canonical name into `update_description` (which does an
  exact/non-alias-aware lookup) — without this the edit-by-alias path would 404
- `entity_aliases` FK `ON DELETE CASCADE` + cascade-delete test
- All queries parameterized, no SQL injection surface
- Full test suite green, clippy/fmt clean

## Open questions
- Should registering an alias equal to another entity's existing canonical name be rejected outright at
  `entity alias` time, rather than silently allowed and permanently shadowed by `resolve()`'s
  canonical-wins rule? — answered by author (issue comment, 2026-07-21T00:32:17Z): intentional per ADR
  0013, allowed and permanently shadowed by design, same as an alias equal to its own entity's canonical
  name. Rejecting it outright would require `entity alias` to know every other entity's canonical name at
  registration time; failure mode is a harmless no-op, discoverable via `entity show`'s `Aliases:` line.
  Not revisiting unless it trips someone up in practice.
- Is TUI alias-awareness (explicitly deferred in the ADR's Consequences section) tracked as a follow-up
  issue, or just a known gap for now? — answered by author (issue comment, 2026-07-21T00:32:17Z): not
  tracked in a separate issue, just documented as a deliberate known gap in ADR 0013's Consequences
  section; author offered to file a followup issue if a tracked pointer is wanted.

## Autopilot log
- 2026-07-21T00:28:54Z — posted review as `COMMENT` at head `a04fd1f01dfb1ad48a2164bc8638929b3d11175e`, 3 inline
  nit comments (`entity_aliases_repository.rs`, `entity_alias.rs`, `test_entity_rename_command.rs`), body
  carried the "Checked" and "Open questions" sections. No blocking findings, so `REQUEST_CHANGES` was not
  used. Review URL: https://github.com/petr-muller/wetware/pull/232#pullrequestreview-4740066946
- 2026-07-21T00:32:05Z–00:32:17Z — author pushed `59bf7d8e` (fixes the trimming nit) and replied inline on
  all 3 threads plus the review body's open questions.
- 2026-07-21T00:40:58Z — re-review at head `59bf7d8e67283ad86bdab022d510d6a4be0fb57f`: verified the trim fix
  by checkout + build + targeted test run (16/16 passed), replied confirming resolution on the trimming
  thread. Attempted `resolveReviewThread` via GraphQL — failed with `FORBIDDEN` (`petr-muller-reviewer`
  lacks write/collaborator permission on the base repo to resolve threads on public PRs); thread left
  open on GitHub despite being logically resolved. Other 2 nits and both open questions addressed via
  author explanation, not code changes — left open, no further action, author's rationale is sound in both
  cases.
- 2026-07-21T00:41:26Z — posted `APPROVE` review at head `59bf7d8e67283ad86bdab022d510d6a4be0fb57f`: no
  blocking findings remain, no unresolved `CHANGES_REQUESTED`, no new merge risk from the fix commit.
  Review URL: https://github.com/petr-muller/wetware/pull/232#pullrequestreview-4740140644
