## Validation

After completing the workflow, verify each item against the session
transcript:

- [ ] **Skills and references loaded**: `grilling`, `domain-modeling`,
      and `decision-capture` were read before the first question, and
      all local reference files were loaded per Step 1's eager and lazy
      rules. A missing skill or unreadable reference stopped the
      session and was reported.
- [ ] **Round discipline**: Were unblocked branches partitioned into
      dependency-ordered rounds of at most 3, asked in `grilling`'s
      round format, with branches beyond the first round preserved for
      later rounds and the agent waiting for the answers before the
      next round?
- [ ] **Decision Ledger located**: Was the existing Decision Ledger
      located, read end-to-end, and its path confirmed with the user
      before the first question?
- [ ] **Foundation complete**: Were Language, Framework, Key
      Dependencies, Project Structure, Sub-projects, and Project Type
      all resolved (or the session intent was `concept-only` and the
      six were marked deliberately deferred)?
- [ ] **TDP extraction**: Were all non-deferred technical gaps in the
      spec identified and resolved?
- [ ] **Minimum sweep**: Was the decision surface walked per
      `references/coverage-sweep.md` before TDP rounds were planned -
      every spec section/functional requirement (or named goal area)
      and every implementation-ambiguity taxonomy category mapped to a
      planned branch or an explicit out-of-scope entry?
- [ ] **Record echo**: Was every appended record's `Normalized
      Requirement` and `Constraints` echoed verbatim to the user in
      the same turn (`references/recording-decisions.md`)?
- [ ] **Composite answers decomposed**: Were unpinned sub-decisions of
      composite picks surfaced as follow-up branches, or their unpinned
      sub-parts enumerated in the record's `Constraints`?
- [ ] **Deferred defaults**: Does every DEFERRED record's `Constraints`
      cite the user's explicit deferral (verbatim) and carry the
      fallback default (the canonical format owned by
      `decision-capture`), and does the blueprint mark where that
      default is applied?
- [ ] **No abbreviations**: Did the agent avoid using the abbreviation
      "TDP" in all user-facing communication?
- [ ] **Ledger recording**: Was a `Txxx` record appended after every
      resolved implementation-track decision (foundation
      establishment, spec-driven technical extraction, and interface &
      model branches), each with a fresh `Txxx` ID and a `Cites:` line
      naming the `Dxxx`/`Txxx` records the answer respects?
- [ ] **Optionality handled**: Was the user asked about Interfaces,
      and given the "Collaborative ticket" warning if they declined?
      Did a decline append the `Txxx` DECLINED record with the
      recommended path forward
      (`references/interface-and-model-branch.md`)?
- [ ] **Interface logic**: If Interfaces were resolved, were separation
      of concerns and the source of truth determined before
      signatures?
- [ ] **Visible checklist**: If Interfaces were resolved, was a
      single-line running checklist emitted after each type
      introduction?
- [ ] **Alignment check**: Was a final pass performed to ensure the
      technical "how" supports the functional "what"?
- [ ] **Round-format compliance**: Did every per-decision round follow
      upstream `grilling`'s round format, with prose that passes the
      `unslop` rules (no AI vocabulary, puffery, or ungrounded
      groupings)? Lightweight phase-transition and confirmation turns
      are exempt, per `references/interface-and-model-branch.md`.
- [ ] **Ledger coverage**: Does every blueprint body statement that
      satisfies a functional requirement sit under a section-level
      `Dxxx`/`Txxx` citation using `filename#<Dxxx|Txxx>` format, and
      does the blueprint list every cited record in a `## Ledger
      Reference` section?
- [ ] **Scope binding**: Does the blueprint explicitly link to the
      Decision Ledger, and warn against cross-spec application?
- [ ] **Residual inventory**: Was the close-out prompt accompanied by
      the residual inventory table from
      `references/coverage-sweep.md`, with every surface item mapped to
      Resolved / Deferred / Out of scope?
- [ ] **Deferrals section**: Did the blueprint carry a `## Deferrals
      and Defaults` section listing every DEFERRED record, its fallback
      default, and every DECLINED branch, sourced from the residual
      inventory (`references/output-selection.md`)?
