---
name: grill-with-ledger
description: >-
  A relentless interview to sharpen a plan, decision, or idea, which
  records each resolved decision into a Decision Ledger as we go,
  alongside glossary terms and ADRs.
disable-model-invocation: true
license: MIT
---

# Grill with ledger

Read these skills: `grilling`, `domain-modeling`, and `decision-capture`.

If any of the three is missing or cannot be loaded, stop before the first question, name the missing skill, and give its install route (`decision-capture` ships in this repo; `grilling` and `domain-modeling` come from `mattpocock/skills`). Do not run a partial interview: the decision record is the point of this wrapper.

## When to Use

- You want to stress-test a plan, decision, or idea and leave a durable decision record on disk when the interview ends.
- When user input would clarify the request, invoke ask-questions.

## When Not to Use

- When you want the Implementation Blueprint, the convergence test, and the full foundation checklist. Use `technical-grilling` for that.
- For glossary or ADR capture without an interview. `domain-modeling` alone covers that.

## Convention: "you" in this skill

In this skill, "you" and "your" inside a backticked template, a fenced code block, or a user-facing prompt always refer to the user, not the LLM.
Agent instructions use imperative verbs.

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
- [ ] Every resolved decision produced a ledger record that passed its approval turn.
- [ ] No Implementation Blueprint, convergence test, or coverage sweep ran; those belong to `technical-grilling`.