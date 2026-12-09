---
name: technical-grilling
description: >-
  Resolves technical and code decisions: each decision gets an approval
  turn and the six foundation choices get resolved.
compatibility: >-
  Requires grilling and domain-modeling from mattpocock/skills
  (install: npx skills@latest add mattpocock/skills).
disable-model-invocation: true
license: MIT
---

# Technical grilling

A structured decision-elicitation skill for technical and code
decisions. It produces the Decision Ledger and the Implementation
Blueprint; the interview itself is `grilling`'s (from mattpocock/skills), and record
keeping is `decision-capture`'s. This skill owns the two hard gates
(Gate A: spec/ledger intake, Gate B: concept-readiness), the
foundation checklist, TDP extraction, the 6-check convergence test,
and the blueprint.

## When to Use

- The user explicitly invokes `technical-grilling` and wants the full
  Decision Ledger plus an Implementation Blueprint for a technical or
  code decision.
- A spec/PRD exists and the user wants its technical decisions
  extracted, resolved, and bound into a blueprint.
- When user input would clarify the request, invoke ask-questions.

## When Not to Use

- For everyday grilling that ends in docs only: use `grill-with-ledger`.
- For non-technical ideas, or glossary/ADR capture without an
  interview: `grilling` and `domain-modeling` (from mattpocock/skills) cover those.
- For trivial technical questions with a clear answer.
- For executing a decision that has already been made.
- For implementation, debugging, or code review.

## Convention: "you" in this skill

In this skill, "you" and "your" inside a backticked template, a fenced
code block, or a user-facing prompt **always refer to the user**, not
the LLM. Agent instructions use imperative verbs.

## Convention: gate discipline

A gate fires once. Emit the gate statement - Gate A's locked-item
summary or Gate B's readiness statement - exactly once, wait for the
user's reply, and take that reply as the gate's answer. Never re-emit,
re-derive, or expand a gate statement already given, and never ask for
the same gate's confirmation twice; refer back to it by name instead
("Gate A above"). A reply that tells you to proceed to, or continue
past, a gate you have already opened passes that gate rather than
reopening it. Only a redirect - the user saying an item is still open -
reopens a gate, and it may be re-emitted only after that item resolves.

## Convention: routing simple choices through `ask-questions`

During the interview, route a question through the `ask-questions`
tool only when all of the following hold:

- The answer space is discrete and small: Yes/No, a choice among 2-4
  named options (A/B/C…), or a single short typed value (e.g. a
  filename, a number, one identifier).
- The user can answer without elaboration; no multi-sentence
  explanation is required.
- The question is not one of the open-ended design questions that
  `grilling` asks as a numbered `❓/➡️` frontier round.

When all three hold, invoke `ask-questions` with 2-4 options (mark the
recommended one `(Recommended)`) and wait for the answer before
continuing. When any fails, ask in `grilling`'s `❓/➡️` prose format
instead. Never route questions that require a detailed free-text
answer through `ask-questions`; use prose for those. Gate
confirmations (Gate A locked-item determinations, Gate B readiness,
blueprint filename confirmation, close-out confirmation) and discrete
foundation choices are the natural candidates; design-tree questions
that probe rationale are not. Outside the interview, `ask-questions`
applies unchanged.

## Workflow

### Step 1: Read the skills and load the references

Read `grilling`, `domain-modeling`, and `decision-capture`. If any is
missing or cannot be loaded, stop before the first question, and name
the missing skill. Do not run a partial session.

Then run the pre-flight to confirm the local references exist and are
readable, and load:

- `recording-decisions.md` - *eager*. The `Txxx` record template.
- `coverage-sweep.md` - *lazy*. Load before TDP extraction and
  before running the convergence test.
- `convergence-test.md` - *lazy*. Load before running the convergence
  test.
- `interface-and-model-branch.md` - *lazy*. Load before interface
  decisions.
- `output-selection.md` - *lazy*. Load before the blueprint filename
  confirmation.
- `validation.md` - *lazy*. Load before convergence.

If any reference is missing or unreadable, abort and report the missing
path.

### Step 2: Gate A - spec / ledger intake (anti-redundancy)

Detect any existing decision artifact before opening any branch:

1. **Scan for artifacts.** Check whether `docs/decisions/` exists and
   scan for every `DECISIONS-*.md`. Also check whether the user
   supplied a spec/PRD in this turn (file path, attachment, or
   substantively present in conversation).
2. **Summarize settled decisions.** If an artifact exists, read it
   end-to-end and report: the highest `Dxxx`/`Txxx`, every resolved
   answer and constraint, and which decisions are already settled.
3. **Mark locked via user confirmation.** For each apparently-settled
   item, ask in `grilling`'s round format: "Does [this spec/ledger
   record] lock this item, or is it still open?" Do not treat any prior
   record or supplied spec as binding until the user confirms. Settled
   items are recorded as `Dxxx`/`Txxx` with Resolved Answer =
   "Resolved (by provided spec)" and are never re-grilled; append them
   through `decision-capture`.
4. **Re-classify ambiguous items.** For each spec-locked item, verify
   the spec text resolves the item unambiguously. If the wording is
   vague, silent, or contradictory, the item is open, not locked:
   re-classify it, tell the user which items moved from locked to open
   and why, and open branches for them. A "locked" confirmation on a
   vague item confirms the item matters, not that the spec resolves it.
5. **Open only open items.** Branches are opened only for items the
   user confirms are still open (including items re-classified in
   step 4).

Stop and wait for the user to confirm or change the locked-item
determinations before the first append. If no artifact exists and the
request is vague, go to Step 3. If an artifact covers the concept, the
concept-readiness condition in Step 5 is already met.

### Step 3: Goal discovery

The first turn after Gate A is an open question to surface the goal,
asked in `grilling`'s format. Record the response as the goal record
through `decision-capture`. Stop and wait for the user's response.

**Capture session intent.** Before any branch opens, record the
intended track in the goal record's Constraints line as one of:
`track: concept-only`, `track: implementation-only`, or
`track: concept-then-implementation`. Infer it from the request when
clear; if ambiguous, ask one clarifying question. The default is
`concept-then-implementation` whenever the request implies building.

### Step 4: Hand off the interview

Run the interview per `grilling`: build the design tree, compute the
frontier, ask the whole frontier in one round in the `❓/➡️` format,
and wait for the answers. Keep a single question counter for the
entire session: increment it for every question asked and never reset
it at a new frontier or round. Order concept and terminology branches
first.
`domain-modeling` captures glossary terms and ADRs as they resolve;
`decision-capture` runs the approval turn and appends each record.

### Step 5: Gate B - concept-readiness (anti-skip, anti-repeat)

Before opening any foundation branch, confirm concept readiness. The
concept is ready when either: the concept and terminology branches
completed in this session (a goal record exists and the user has not
said the concept is still open), or a supplied spec covers the concept
(confirmed in Gate A). If the user asks an implementation-shaped
question ("which framework?", "what language?") with no spec and no
concept record, redirect to the concept track and do not open
implementation branches.

Gate B is a blocking turn, and it fires once:

1. **Emit the readiness statement exactly once.** It is a one-line
   statement that the concept is ready, naming the evidence (the goal
   record, the completed concept and terminology branches, or the
   spec confirmed in Gate A). Never re-emit, re-derive, or expand it:
   a later message must not repeat it or add record IDs it did not
   carry, and refers to it as "Gate B above".
2. **Take the user's next reply as the confirmation.** After the
   readiness statement, any reply passes the gate unless it says a
   concept branch is still open. Confirmation vocabulary includes
   "confirm", "proceed", "continue", "go ahead", and even "proceed to
   Gate B" - that reply names the gate already opened, so it passes
   the gate instead of reopening it. Do not require the reply to match
   a particular word.
3. **Answer the confirmation in the same turn.** Emit the first
   foundation round (Step 6) directly beneath it. Do not restate
   readiness and do not ask again whether to continue.

A redirect keeps the gate open: return to Step 4, resolve the branch
the user named, and re-emit the readiness statement only after it
resolves. Once readiness is confirmed and the session intent is not
`concept-only`, proceed directly into Step 6 (Foundation).

### Step 6: Foundation Establishment (when the goal implies building)

Resolve the six foundation decisions - Language, Framework, Key
Dependencies, Project Structure, Sub-projects, Project Type - in rounds
of at most 3 branches, asked in `grilling`'s round format. A
foundational preferences step is optional. When the session intent is
`concept-only`, skip to Step 10 (Convergence) instead.

### Step 7: Spec-driven technical extraction (TDPs)

Load `references/coverage-sweep.md` and run the minimum sweep: walk
every spec section and functional requirement (or named goal-record
area when no spec exists) and every implementation-ambiguity taxonomy
category, mapping each to a planned branch or an explicit out-of-scope
entry. The unblocked planned branches are the TDPs. Surface them in the
whole frontier in one round and resolve them in `grilling`'s round
format. Never use "TDP" with the user; branch titles use the `Txxx`
ID, and each record is appended through `decision-capture` using the
template in `references/recording-decisions.md`.

**Interface & model branch (optional).** Load
`references/interface-and-model-branch.md` before asking it.

**Option credibility rule.** Every option presented in a round must be
a credible, achievable choice. Do not include options that are
"impossible" or "not feasible". If an approach is genuinely blocked,
omit it and note the constraint in the ledger record.

### Step 8: Blueprint filename confirmation

Load `references/output-selection.md`; surface the derived blueprint
filename and ask the user to confirm the name before writing. If the
user wants a different name, adjust the filename before writing. Do not
produce the plan in this step.

### Step 9: Implementation Blueprint

Produce the Implementation Blueprint grouped by file, with
section-level `Dxxx`/`Txxx` citation groups confined to the blueprint
(`references/output-selection.md`, Ledger Binding), and include the
traceability boundary notice in the Scope Binding section.

### Step 10: Convergence

After the last branch in a round, run the 6-check convergence test from
`references/convergence-test.md`. Check 6 (coverage) requires the
decision-surface walkthrough from `references/coverage-sweep.md`: every
surface item maps to Resolved, Deferred, or Out of scope. If any check
fails, continue or re-open the affected branch. When all six pass, emit
the close-out prompt with the residual inventory table; the user's
close-out confirmation is recorded against the inventory, and the user
decides.

### Step 11: Post-session deletion reminder

The Decision Ledger is persisted by default. Remind the user that it
remains on disk and can be deleted once implementation is complete.
When an Implementation Blueprint was produced, the reminder also states
the dependency: every section-level citation in the blueprint resolves
against this ledger file (`references/output-selection.md`, Ledger
Binding), so deleting the ledger orphans the blueprint's binding and
its `## Ledger Reference` section. The user decides when both artifacts
are no longer needed.

## Validation

### Pre-conditions
- [ ] The three skills (`grilling`, `domain-modeling`, `decision-capture`)
      were read before the first question; a missing skill stopped the
      session.
- [ ] Local references were loaded per Step 1's eager and lazy rules; an
      unreadable reference aborted the session with the path reported.

### Gate A and gates
- [ ] Existing ledgers and/or a supplied spec were detected before any
      branch opened; settled decisions were summarized and confirmed
      locked, never assumed binding.
- [ ] Spec-locked items with vague, silent, or contradictory text were
      re-classified open, and the user was told which and why.
- [ ] The goal record was recorded through `decision-capture` with the
      session-intent track in its Constraints.
- [ ] Rounds followed `grilling`'s format; question numbers were
      continuous across the whole session (never reset after a
      frontier or round); concept and terminology branches preceded
      foundation branches.
- [ ] Gate B was a blocking turn; implementation-shaped questions with
      no spec and no concept record redirected.
- [ ] Every gate statement was emitted exactly once: no gate was
      re-stated, re-derived, or confirmed twice, a reply such as
      "proceed to Gate B" passed the gate already open instead of
      reopening it, and the first foundation round followed the
      confirmation in the same turn.

### Recording
- [ ] Every append, correction, and supersede ran through
      `decision-capture` with its approval turn; nothing was batched.
- [ ] `Txxx` records used `references/recording-decisions.md`.
- [ ] No `Ixxx` record was appended; legacy ones were left untouched.
- [ ] No `Dxxx`/`Txxx` ID or `DECISIONS-*.md` filename was written
      outside the ledger and the blueprint.

### Foundation and extraction
- [ ] The six foundation decisions opened only when the goal implies
      building; `concept-only` sessions skipped to convergence.
- [ ] The coverage sweep ran before TDP rounds; rounds held at most 3
      branches; "TDP" was never used with the user.
- [ ] Every presented option was credible; blocked approaches were
      omitted and noted in the ledger record.

### Outputs
- [ ] The blueprint filename was confirmed before writing.
- [ ] Simple discrete choices (Yes/No, 2-4 options, single short typed value) were routed through `ask-questions`; questions needing detailed free-text answers stayed in `grilling`'s prose format.- [ ] The Blueprint is grouped by file, with section-level citations,
      `## Deferrals and Defaults` when deferrals exist, and the
      traceability boundary notice in Scope Binding.
- [ ] Convergence was the 6-check; close-out was offered with the
      residual inventory; DEFERRED rows carried the explicit deferral
      and a fallback default; the user decided.
- [ ] The post-session deletion reminder was emitted, stating the
      blueprint dependency when one was produced.
