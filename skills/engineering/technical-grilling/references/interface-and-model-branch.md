### Interface & Model Branch (Optional)

Ask the user: *"Would you like to be grilled on the specific
Interface, Contract, DTO, and Model definitions now?"*

- **If No**: apply the DECLINE handling below and return to the main
  workflow (blueprint filename confirmation).
- **If Yes**: walk the three sequenced phases below.

## Question formats in this file

Two question types appear here, and the agent must apply the correct
one:

- **Phase-transition meta-questions (lightweight).** These pace the
  work and stay one-liners. Examples: *"How many architectural
  decisions do you want to resolve? (0-3)"*, *"Ready to move to Source
  of Truth?"*, *"Ready to move to the type loop?"*, *"Would you like to
  expand any of these variants? If so, which ones?"*, *"Any more, or
  ready to move on?"*.
- **Per-decision questions.** These are asked in `grilling`'s round
  format: number each question, word it so "yes" accepts the
  recommendation, and give the recommended answer on a `➡️` line.
  Ask the whole frontier of unblocked per-decision questions in one
  round and wait for the answers.

A turn carries exactly one round: its questions are asked together in
one message and answered together before the next turn.

Worked example (a type-loop decision):

```
❓ **Q1** - **Contact type**: decide whether `Contact` is a record or a
class with identity; this blocks message-passing implementation.

➡️ Record type: immutable and serializable for messages; carry identity
in an ID property.
```

A phase-transition meta-question stays a one-liner and takes no round
format.

## DECLINE handling

Skipping detailed interface resolution means these details must be
determined during implementation. Give the warning: *"Skipping
detailed interface resolution means these details must be determined
during implementation. This will likely result in more 'Collaborative'
tickets that require human-in-the-loop intervention."* Then append a
`Txxx` record for the declined branch through `decision-capture` with
Resolved Answer = "DECLINED" and a `Constraints` line recording the
warning and the recommended path forward (e.g., `Interfaces deferred
to implementation; expect more Collaborative tickets`). The decline is
a record, not a skip: it appears in the close-out residual inventory
as Deferred and in the blueprint's Deferrals section
(`references/output-selection.md`).

## The three phases (sequential, not nested)

Once a phase transitions, do not interleave its decisions back into a
later phase. Within a phase, ask the whole frontier of unblocked
decisions in one round, asked in `grilling`'s round format.

### Phase 1: Architectural Separation

First ask the count meta-question (*"How many architectural decisions
do you want to resolve? (0-3)"*); walk the first N items from the
typical list, in order; if N=0, go to the phase transition. Typical
decisions:

- **Layer boundaries**: Where does one layer end and the next begin?
- **Dependency direction**: Which layer depends on which?
- **Separation mechanism**: How are layers physically separated (a
  separate project, a class library, a microservice)?

When all architectural decisions are resolved, ask *"Ready to move to
Source of Truth?"* The user confirms or revises before the phase
transitions. Do not advance without confirmation.

### Phase 2: Source of Truth

Identify conflicts where two plausible sources claim authority for the
same functionality or data. With 0 conflicts, go to the transition
prompt; if there are conflicts, resolve the whole frontier of them in
one round. When all conflicts are resolved (or none were found), ask
*"Ready to move to the type loop?"* The user confirms or revises before
the phase transitions. Do not advance without confirmation.

### Phase 3: Detailed Definition (Type Loop)

Introduce the whole frontier of type decisions in one round. For each type, present
the type's full signature, fields or properties, and a 1-2 sentence
rationale in the recommendation.

1. **Family carve-out**: if the type system supports closed sum types
   or sealed class hierarchies, apply the carve-out; otherwise
   introduce types individually. Both branches are per-decision
   questions in `grilling`'s round format.
   - **Carve-out branch**: introduce the abstract type plus its
     variants as a family in that round. Present the
     variant names as a bulleted list in alphabetical order, then ask
     the meta-question: *"Would you like to expand any of these
     variants? If so, which ones?"*. Do not pre-emptively enumerate
     every variant's fields and properties.
   - **Individual branch**: introduce the whole frontier of types in
     one round with no carve-out.
   - The carve-out does not apply to languages whose type systems lack
     closed sum types or sealed class hierarchies (for example, Go,
     Haskell, OCaml).
2. **Visible running checklist**: after introducing a type, show a
   single-line running checklist of types already introduced and types
   still to come (for example: *"Introduced: A, B, C - remaining: D, E,
   F"*). The checklist is mandatory, not optional.
3. **Termination**: ask *"Any more, or ready to move on?"* The user
   decides whether to introduce the next type, expand a previously
   introduced family, or close the loop. The agent does not decide
   when the type list is complete.

A "decision" in this loop is either the introduction of a new named
type or the expansion of one previously named variant in a
discriminated-union family. Ask the whole frontier of type decisions in
one round; each type (or expansion) is its own numbered question, and
no unrelated decisions appear in the same round. Do not fold multiple
types into a single question.
