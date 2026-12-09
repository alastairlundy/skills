---
name: grill-with-ledger
description: >-
  A relentless interview to sharpen a plan, decision, or idea, which
  records each resolved decision into a Decision Ledger as we go,
  alongside glossary terms and ADRs.
compatibility: >-
  Requires grilling and domain-modeling from mattpocock/skills
  (install: npx skills@latest add mattpocock/skills).
disable-model-invocation: true
license: MIT
---

# Grill with ledger

Read these skills: `grilling`, `domain-modeling`, and `decision-capture`.

If any of the three is missing or cannot be loaded, stop before the first question, name the missing skill, and give its install route (`decision-capture` ships in this repo; `grilling` and `domain-modeling` come from `mattpocock/skills`). Do not run a partial interview: the decision record is the point of this wrapper.

## When to Use

- You want to stress-test a plan, decision, or idea and leave a durable decision record on disk when the interview ends.
- When user input would clarify the request, invoke ask-questions; see `Interview precedence over ask-questions` below for how the interview overrides its rules.

## When Not to Use

- When you want the Implementation Blueprint, the convergence test, and the full foundation checklist. Use `technical-grilling` for that.
- For glossary or ADR capture without an interview. `domain-modeling` alone covers that.

## Convention: "you" in this skill

In this skill, "you" and "your" inside a backticked template, a fenced code block, or a user-facing prompt always refer to the user, not the LLM.
Agent instructions use imperative verbs.

## Interview precedence over `ask-questions`

`grilling` runs the interview, not `ask-questions`. Where their rules conflict inside an interview round, this skill's interview rules take precedence. Outside the interview, `ask-questions` applies unchanged. This includes a discrete clarification before the first round or after the session ends. If `ask-questions` cannot be loaded, ask the clarification in plain prose, one question at a time, and continue the interview; the missing-skill stop rule applies only to `grilling`, `domain-modeling`, and `decision-capture`.

- **Gate 1 (Real Decision precondition).** `ask-questions` Gate 1 fails when the user has not narrowed the space to 2-4 options, and its default is to proceed without asking. During the interview, keep open-ended frontier questions even without such a narrowed set. The interview stress-tests a plan, decision, or idea. Its questions are not discrete choices. Outside the interview, apply Gate 1 and its default behavior.
- **One question at a time.** `ask-questions` requires one question per tool call and, on the prose path, one question at a time. During the interview, the frontier rule in Workflow step 2 takes precedence. Ask the whole frontier in one round (including when the frontier contains only one question), then wait for the answers. Outside the interview, keep the one-question-at-a-time rule.

## Routing simple choices through `ask-questions`

During the interview, route a question through the `ask-questions` tool only when all of the following hold:
- The answer space is discrete and small: Yes/No, a choice among 2-4 named options (A/B/C…), or a single short typed value (e.g. a filename, a number, one identifier).
- The user can answer without elaboration; no multi-sentence explanation is required.
- The question is not one of the open-ended design questions that `grilling` asks as a numbered `❓/➡️` frontier round.

When all three hold, invoke `ask-questions` with 2-4 options (mark the recommended one `(Recommended)`) and wait for the answer before continuing. When any fails, ask in `grilling`'s `❓/➡️` prose format instead. Never route questions that require a detailed free-text answer through `ask-questions`; use prose for those. Gate confirmations and discrete foundation choices (Language, Framework, Project Type, etc.) are the natural candidates; design-tree questions that probe rationale are not. Outside the interview, `ask-questions` applies unchanged.
## Foundation rule

Order the design tree concept-first:

- Vocabulary and terminology branches come before implementation branches.
- Only when the goal implies building something, open the six foundation decisions (Language, Framework, Key Dependencies, Project Structure, Sub-projects, Project Type) as branches of their own.
- When the goal does not imply building, mark the six as deliberately deferred to implementation; the frontier, not the foundation list, decides when the session ends.

## Workflow

1. Read `grilling`, `domain-modeling`, and `decision-capture`. If any is missing, stop per the missing-skill rule above.
2. Run the interview per `grilling`: recompute the frontier each round, ask the whole frontier in one round, and wait for the answers.
3. Apply the foundation rule above while ordering the branches.
4. After each resolution, let `decision-capture` run its approval turn and append the record; let `domain-modeling` capture glossary terms and ADRs inline, as they happen.
5. End the session when the frontier is empty and the user confirms the shared understanding.

## Validation

- [ ] All three skills were read before the first round; a missing skill stopped the session with its install route named.
- [ ] Concept and terminology branches preceded implementation branches.
- [ ] The six foundation decisions opened only when the goal implies building; otherwise they were recorded as deliberately deferred.
- [ ] Interview rounds kept open-ended frontier questions despite Gate 1's narrowed-set requirement, and asked the whole frontier in one round (including when the frontier contained only one question).
- [ ] Outside the interview, `ask-questions` kept its default behavior and one-question-at-a-time rule.
- [ ] Simple discrete choices (Yes/No, 2-4 options, single short typed value) were routed through `ask-questions`; questions needing detailed free-text answers stayed in `grilling`'s prose format.
- [ ] Every resolved decision produced a ledger record that passed its approval turn.
- [ ] No Implementation Blueprint, convergence test, or coverage sweep ran; those belong to `technical-grilling`.