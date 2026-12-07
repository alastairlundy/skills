# ADR 0005: Grilling skills become addons to upstream mattpocock/skills

- Status: Accepted
- Date: 2026-12-04

## Context

ADR 0004 consolidated the repo's grilling skills into one self-contained skill, `technical-grilling`, and removed the generic `grilling` skill. Self-containment made sense when upstream had no maintained grilling skill to build on.

Upstream (`mattpocock/skills`) has since reworked its grilling family into a small, actively maintained set: a ~30-line model-invoked interview skill (`grilling`), a `domain-modeling` skill that captures glossary terms and ADRs during the interview, and one-line user-invoked wrappers (`grill-me`, `grill-with-docs`). `technical-grilling` duplicates the interview machinery (a 388-line SKILL.md and 14 reference files) and must be synchronized by hand as upstream changes.

An evaluation session in December 2026 compared the two and concluded that they are no longer the same product. Upstream is an interview skill. `technical-grilling` is a decision-record and Implementation Blueprint generator with an interview front end. The valid purpose of `technical-grilling` is no longer grilling; it is being the producer of the Decision Ledger that other skills consume. The repo's grilling skills should therefore be addons to upstream rather than replacements for it.

## Decision

The grilling skills in this repo become addons: they depend on upstream by invoking it through the Skill tool, and they never re-implement the interview.

- **Dependency on upstream.** The grilling addons require the upstream `grilling` and `domain-modeling` skills to be installed via `npx skills@latest add mattpocock/skills`. This reverses ADR 0004's self-containment decision for the grilling family.
- **`decision-capture` (new, model-invoked).** Owns the canonical Decision Ledger record format (`Dxxx` records under `docs/decisions/`), appended one record at a time as decisions resolve. The wrapper, `technical-grilling`, and `skill-architect` all call it.
- **`grill-with-ledger` (new, user-invoked).** Calls `grilling`, `domain-modeling`, and `decision-capture`. It carries one inline rule: concept and terminology branches come before implementation branches, and the six foundation decisions are resolved only when the goal implies building. This is the everyday path.
- **`technical-grilling` (reworked, user-invoked).** Delegates the interview to upstream `grilling` and keeps only what is uniquely its own: ledger assembly, the Implementation Blueprint, the six-check convergence sweep, and the full foundation checklist. Its interview-format, term-resolution, and tone references are deleted. The slop word lists move to `unslop`; the "you" convention stays.
- **`skill-architect` (reworked).** Wraps upstream `grilling` for its interview phase and consumes the Decision Ledger. Its copy of the ledger format is deleted.
- **`spec-to-tickets` (reworked, user-invoked).** Drops reliance on the Decision Ledger and on ADR/glossary reading; runs only when the user explicitly invokes it, and states its boundary against upstream `to-tickets` in its When Not to Use section.
- **`repo-docs` (removed).** Upstream `domain-modeling` owns the glossary and ADR formats. The repo-docs audit workflow is dropped with it.
- **Standing boundary.** Ledger assembly, the Implementation Blueprint, and the convergence checks are never ported into the wrapper. If someone wants them, they use `technical-grilling`.

## Consequences

**Positive**

- There is no duplicated interview engine to keep in sync with upstream.
- The Decision Ledger has one canonical format definition instead of three copies.
- Upstream `grilling` covers non-technical vague decisions, which ADR 0004 traded away.
- `spec-to-tickets` is user-invoked, so it does not compete with upstream `to-tickets` for model routing.

**Negative**

- The grilling addons do not work without the upstream skills installed.
- The docs-audit workflow that only `repo-docs` provided has no replacement.
- `technical-grilling` becomes user-invoked, so its trigger and routing eval tasks are retired and that coverage disappears; user-invoked skills do not compete for model routing. The reworked suite retains four performance tasks: Gate B redirect, blueprint filename confirmation, convergence inventory, and decision-capture approval.

**Mitigations**

- The README and the skill YAML frontmatter `compatibility` field name the upstream dependency and point to the `npx skills@latest add mattpocock/skills` install route.
- `spec-to-tickets` states its boundary against upstream `to-tickets` in its When Not to Use section.
- Skills derived from upstream content name the source, per the repo's attribution convention.

## Alternatives considered

- **Mirror the ~100 upstream lines locally with attribution** - rejected. A mirror is still a replacement, and it reintroduces the drift that this decision removes.
- **Keep `technical-grilling` fully self-contained** - rejected. It duplicates an actively maintained upstream interview skill and falls out of date on every upstream change.
- **Collapse the wrapper and `technical-grilling` into one skill** - rejected. `skill-architect` consumes the Decision Ledger, so a ledger producer must exist. Collapsing would either port the ledger machinery into the wrapper (which the standing boundary forbids) or drop it.
- **Slim `repo-docs` to its audit workflow** - rejected. One workflow with no consumer did not justify a skill.

## Relationship to ADR 0004

This ADR reverses ADR 0004's self-containment decision for the grilling family. ADR 0004 remains the record of why the parent/child pair was merged. The merge itself is not undone; there is still one `technical-grilling` skill. What changes is its isolation: it now calls upstream `grilling` instead of embedding an interview. ADR 0002's YAML-craft lessons on trigger discipline remain valid and apply to the new `spec-to-tickets` vs `to-tickets` boundary.
