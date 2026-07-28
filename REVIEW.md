---
pr: petr-muller/wetware#238
title: "feat(cli): add entity merge command"
head_sha: 2ac4a35c976a98c708b61379f0b24c26e1ce16f2
base: main
reviewed_at: 2026-07-28T00:26:59Z
verdict: request-changes
---

# Review: petr-muller/wetware#238

Adds `wet entity merge <name> --into <target>`: single-transaction fold of one entity into another —
redirects literal references in thought content and all entity descriptions (wording-preserving:
`[Alice]` -> `[Alice](Bob)`), re-points `thought_entities` via `INSERT OR IGNORE`, appends source
description to target, transfers aliases and parent/child relations, deletes source row (cascade).
New `redirect_entity_references` in `entity_parser`, new `repoint_thought_links`/`delete` on
`EntitiesRepository`, new `SelfMerge` error, ADR 0014, flow doc, system doc updates.

Verified on this branch at head SHA: `cargo fmt --check` clean; `cargo nextest run` 496 passed /
1 skipped; `cargo clippy --all-targets` emits 3 warnings, all pre-existing in untouched files
(`src/input/editor.rs:33`, `src/tui/input.rs:190`, `src/config.rs:158`).

## Findings

### [blocking] Merging into an entity whose name contains `(` or `)` writes unparseable markup
- where: `src/services/entity_parser.rs:173` (guard belongs in `src/cli/entity_merge.rs:78`)
- concern: `format!("[{}]({})", alias, new_target)` assumes `new_target` is safe inside `(...)`, but
  `ENTITY_PATTERN` group 2 is `\(([^()]+)\)`. Entity names may contain parens because group 1 is
  `[^\[\]]+`, so `wet add "[Alice (HR)]"` creates such an entity. Merging into it produces text that
  re-parses as a bare reference to the display text, silently desynchronizing stored content from
  the link table. Two consequences, both reproduced end-to-end on this branch: display corruption
  (`wet thoughts` prints `Standup with Bob(Alice (HR))`), and silent reversion of the merge — because
  `wet edit` re-extracts entities by name, any later edit of that thought recreates a fresh `Bob`
  entity and moves the link off the survivor. No error, no warning, and merge is irreversible.
  `entity_rename.rs:33` already rejects `[ ] ( )` in a new name (contract test
  `test_entity_rename_rejects_bracket_characters_in_new_name`), but that guard does not cover an
  existing target created implicitly by `wet add`. Direction matters: the source side is fine —
  `[Alice (HR)]` -> `[Alice (HR)](Bob)` parses correctly (also verified). Brackets in a target name
  are also fine; only parens break. Suggested fix: reject in `merge()` after resolution when
  `target.canonical_name.contains(['(', ')'])`, with `InvalidInput` pointing at `wet entity rename`
  as the workaround.
- excerpt: |
    // src/services/entity_parser.rs:169-175
    // `[NewTarget](NewTarget)` carries no more information than `[NewTarget]`.
    if alias.to_lowercase() == target_lower {
        format!("[{}]", alias)
    } else {
        format!("[{}]({})", alias, new_target)
    }

    // reproduction at head SHA:
    // $ wet add "Coffee with [Alice (HR)]"
    // $ wet add "Standup with [Bob]"
    // $ wet entity merge "Bob" --into "Alice (HR)"
    // Merged entity 'Bob' into 'Alice (HR)'. Updated 1 thought(s) and 0 description(s).
    // $ wet thoughts
    // [2] 2026-07-28 - Standup with Bob(Alice (HR))
    // $ wet edit 2 --editor   # any content change
    // $ wet entities
    // Alice (HR)
    // Bob                     <- resurrected, merge undone for this thought

### [should-fix] Relations dropped by a merge are invisible and unrecoverable
- where: `src/cli/entity_merge.rs:188-202`
- concern: Edges that would become self-relations or close a cycle are `continue`d. Dropping rather
  than erroring is the right call (ADR 0014 argues it), but the drop is silent, irreversible, and
  `MergeSummary` has no field for it, so a user merging entities inside a relation graph gets no
  signal that part of the graph was discarded. Count the skips and report them in the summary line.
- excerpt: |
    for parent in EntityRelationsRepository::list_parents(tx, source_id)? {
        let parent_id = parent.id.unwrap();
        if parent_id == target_id || EntityRelationsRepository::would_create_cycle(tx, target_id, parent_id)? {
            continue;
        }
        EntityRelationsRepository::add_relation(tx, target_id, parent_id)?;
    }

### [nit] Reported thought count understates what the merge did; `repoint_thought_links` return value discarded
- where: `src/cli/entity_merge.rs:126`
- concern: `repoint_thought_links` computes and returns the number of links created; the call site
  drops it. `thoughts_updated` counts only text rewrites, so a thought referencing the source through
  a registered alias moves to the target uncounted. Behavior is correct, reporting is misleading.
  The number needed is already computed and thrown away — using it also resolves the fact that the
  documented return value currently has no non-test consumer (speculative API under the repo's YAGNI
  rule).
- excerpt: |
    EntitiesRepository::repoint_thought_links(&tx, source_id, target_id)?;

    // reproduced at head SHA:
    // $ wet add "Hi [Alice]"; wet add "Hi [Bob]"
    // $ wet entity alias Alice --alias Ali
    // $ wet add "Coffee with [Ali]"
    // $ wet entity merge Alice --into Bob
    // Merged entity 'Alice' into 'Bob'. Updated 1 thought(s) and 0 description(s).
    // two thoughts moved onto Bob; message says one

### [nit] `merge_description` loads every entity to fetch two rows
- where: `src/cli/entity_merge.rs:142-146`
- concern: `list_all` pulls all entities with full description text, then linear-scans for two IDs.
  Immaterial at current scale, and the doc comment is honest about why it re-reads (to pick up
  already-redirected text), but a `find_by_id` would express intent directly. Worth doing only if
  one is being added anyway.
- excerpt: |
    let entities = EntitiesRepository::list_all(tx)?;
    let find = |id: i64| entities.iter().find(|e| e.id == Some(id));

### [nit] Root `README.md` does not document the command
- where: `README.md:112`
- concern: There is a `### Rename an entity` section with no `### Merge entities` counterpart. The PR
  description claims "both READMEs" were updated, but only `docs/architecture/README.md` changed.
  Counterpoint: the root README already omits `entity alias`, `entity relate` and `entity show`, so
  it is stale independently of this PR — flagged mainly because the description claims otherwise.

### [question] Multi-repository orchestration placed in `cli/` rather than `services/`
- where: `src/cli/entity_merge.rs:78`
- concern: `pub fn merge(conn, ...)` puts multi-repository orchestration in the CLI layer, where
  CLAUDE.md says "CLI delegates to services and repositories". The PR and `docs/systems/cli.md` both
  call this out as deliberate and justify it on testability, and moving it to `services/` would break
  that module's current all-pure-functions character — so the call looks right. Raised only because
  it sets a precedent worth being intentional about.

## Checked
- Cycle-check argument order: `would_create_cycle(conn, child_id, parent_id)` matches
  `add_relation(conn, child_id, parent_id)`; both loops pass consistently. Attempted to construct a
  case where a cycle exists only through the not-yet-deleted source (which would drop an edge that
  should survive) and could not — any such path would already be a pre-existing cycle.
- Text-rewrite coverage: `list_by_entity` walks descendants, so it is a superset of thoughts linked
  to the source; every thought literally containing `[Source]` or `[x](Source)` is linked by
  construction. Description loop correctly iterates all entities, not just the two being merged.
- Ordering inside the transaction: text rewrite before row deletion, alias/relation transfer before
  cascade, `merge_description` re-reading post-redirect text. All correct and commented.
- `INSERT OR IGNORE` on `thought_entities` handles a thought linked to both entities; covered by
  `test_repoint_thought_links_tolerates_thought_linked_to_both`.
- Case handling: `source.name` is lowercase, `redirect_entity_references` lowercases both sides,
  `transfer_aliases` compares against lowercase `target.name`. Consistent.
- Transaction atomicity: resolution outside the transaction, all mutation inside;
  `test_merge_missing_entity_leaves_database_untouched` covers the rollback path.
- Source-side parens are safe: `[Alice (HR)]` -> `[Alice (HR)](Bob)` re-parses correctly (verified).
  Brackets in a target name are also safe (group 2 permits them). Only target-side parens break.
- `CHANGELOG.md` is release-please managed; not this PR's responsibility.
- Test coverage: 25 new tests, behavior-oriented. Self-relation, alias-skip, both-sides-aliased and
  single-link cases all present.
- ADR 0014 / `docs/flows/entity-merge.md` / `docs/systems/{cli,storage,services,errors}.md` /
  glossary all updated in-change per CLAUDE.md's documentation workflow. `docs/README.md` links the
  flows directory rather than enumerating flows, so no index gap there.

## Open questions
- Should merge report dropped relations in its summary line, or is silent dropping acceptable given
  it is documented in ADR 0014?
- Should the paren guard reject outright, or fall back to `rewrite_entity_references` (rename-style
  wording replacement) for paren-named targets so the merge still succeeds?
- Is auto-registering the source's name as an alias of the survivor worth an opt-in flag now, or
  genuinely deferred until the follow-up command proves annoying in practice?
