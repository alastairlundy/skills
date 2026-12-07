# Glossary

## Skill Evaluator
A specialized tool that operates on an existing skill directory to verify its correctness and performance. It is decoupled from the initial skill creation process.

## Ticket
A handoff artifact scoping a unit of work. Stands alone or hangs off a spec as one of its children. Contains goal, recommended workflow, acceptance criteria, context pointers, and dependency relationships. Sized by coherence - each ticket covers one logical concern, one reviewable unit, one mergeable change. Relative size is signaled by file count and line count, not by time or effort. Can be implemented by a human or agent.

## Recommended Workflow
A section within a ticket that breaks implementation into ordered steps. Always present (minimum 1 step). Each step has four elements: a verb-phrase title, Where (file paths), bulleted actions, and Verify (a micro-verification). Distinct from Acceptance criteria, which are macro-verifications for the ticket as a whole. Steps can be reordered by the implementer but must respect inter-step dependencies.

## Session
A focused work period. Session duration is context-dependent and not prescribed by ticket boundaries. Suitability is judged by whether a session produces a coherent outcome, not by clock time.

## Spec
The input document (PRD, design doc, issue tracker reference, file path, or conversation context) that gets decomposed into tickets.

## Dependency Graph
The structure of blocked-by relationships between tickets. Determines execution order and enables parallelism. Independent tickets (leaves) can run concurrently.

## Decomposition Pattern
A strategy for organizing tickets from a spec. Three patterns are supported: Vertical Slices (each ticket delivers end-to-end functionality), Domain (tickets grouped by module or concept), and Features (tickets grouped by user-facing capability). The pattern choice depends on the spec's structure and influences ticket boundaries and dependencies.

## Vertical Slice (Tracer Bullet)
A decomposition strategy where each ticket cuts end-to-end through all layers (schema, API, UI, tests). A completed slice is demoable or verifiable on its own.

## Leaf Ticket
A ticket with no blockers in the dependency graph. Can be implemented immediately and enables parallelism when multiple team members or agents work concurrently.

## Context Pointers
References included in a ticket to relevant files the implementer needs. Provide context without requiring the implementer to re-derive what previous sessions knew.

## Interactive mode
Workflow mode where the skill interacts with the user for confirmation, decisions, and validation. Default mode when no explicit signal is given.

## Autonomous mode
Workflow mode where the skill operates without user interaction. Requires explicit authorization from the user.

## Independent (ticket classification)
A ticket that has sufficient context, acceptance criteria, and clear boundaries to be picked up and completed without further discussion. Can be implemented by a human or agent.

## Collaborative (ticket classification)
A ticket that requires discussion, decision-making, or review that cannot be resolved from the spec alone. Needs human involvement before or during implementation.

## Output Target
Where tickets are published - GitHub Issues, GitLab Issues, Gitea Issues, Codeberg Issues, a hosted Forgejo Instance's Issues, or local markdown files. Configurable via natural language argument.

## Slop
AI-generated text that exhibits vague modifiers, non-committal framing, or vocabulary patterns that signal automated origin rather than substantive content. Distinguished from "bad writing" by its surface-level polish and structural emptiness - text that follows a professional template while lacking measurable claims, goal alignment, or decisive positioning. Vocabulary-clean slop (e.g., text that avoids all banned words but is still substantively empty) is the hardest variant to detect.

## Goal Constraint
A concrete, measurable objective that grounds a response. Used to evaluate whether content advances a stated goal rather than drifting into tangential or hedged territory. Distinguished from a "goal" (which may be vague, e.g., "improve the code") by requiring specificity (e.g., "reduce cyclomatic complexity to < 10"). Vague goals must be decomposed into specific constraints before the constraint can ground the response.

## Pass/Fail Gate
A verification step that produces a binary pass/fail signal based on mechanical criteria. Used to remove the need for self-assessment - the gate's result is the source of truth, not the agent's claim of compliance. Distinguished from a self-administered checklist by the absence of judgment: the agent cannot tick the box without the gate having fired.
## Code implementation plan

The output artifact of `technical-grilling`: a resolved set of *technical* decisions (language, framework, dependencies, project structure, sub-projects, project type, optional interfaces) derived from an existing spec or PRD. Distinct from a **general plan** (any non-code strategy, ops plan, business plan), a **domain model** (see Domain model), and a **spec/PRD** (the input document).

## Domain model

The output of a grilling session's *concept* track, produced by the `domain-modeling` discipline: a resolved set of *conceptual* decisions - bounded contexts, ubiquitous language, glossary terms, and shared vocabulary - derived from a vague idea or an existing spec. Lives in `GLOSSARY.md` (terms), `docs/adr/` (ADRs for cross-cutting decisions), and the Decision Ledger (`Dxxx` records). Distinct from a **general plan** (any non-code strategy, ops plan, business plan), a **code implementation plan** (see Code implementation plan), and a **spec/PRD** (the input document, when one exists).

## Decision Ledger

The canonical decision-record standard for grilling sessions: two independent ID streams - `Dxxx` design records and `Txxx` implementation-decision records (emitted by `technical-grilling`). Storage differs by session: grilling sessions (`grill-with-ledger`, `technical-grilling`) write to `docs/decisions/DECISIONS-<repo>-<feature>.md`; `skill-architect` design sessions write to `<target-skill-dir>/.design-ledger.md`, deleted after materialization only with the user's confirmation; if the user declines or defers deletion, the file is preserved. Each record is appended at resolution time and carries a Normalized Requirement and its Constraints; corrections are made in place, never batched. The record format is owned by `decision-capture`; `technical-grilling` assembles a session's records and adds the Implementation Blueprint and convergence checks. Distinguished from an **ADR** - an ADR records one hard-to-reverse, surprising, trade-off decision under `docs/adr/`; the ledger records every resolved decision.

## Decision capture

The incremental discipline of recording a decision the moment it is resolved: one record appended at resolution time, the user approving the Normalized Requirement and Constraints before it lands, corrections made in place, records never batched to the end of the session. Owned by the `decision-capture` skill and invoked by every grilling session in this repo. Distinguished from **batch summarisation** - an end-of-session LLM summary that loses decisions; the failure mode decision capture exists to fix.

## Addon skill

A skill in this repo that depends on an upstream skill (the `grilling` family in `mattpocock/skills`) by invoking it through the Skill tool rather than duplicating its content. Addons add capabilities the upstream primitive lacks (decision capture, ledger assembly, foundation-depth elicitation); they never re-implement the interview. Distinct from a **mirror** - a local copy of upstream content with attribution; this repo rejected mirroring in favour of dependency.

## gate
A hard verification step in a workflow procedure whose failure prevents the next step. Distinguished from a checklist item by its enforcement: the LLM cannot proceed to the next gate without satisfying the current one.

## load trigger
A sentence or "When to Use" bullet in a SKILL.md that tells the LLM when to load a `references/` file. Mitigates the self-referential under-trigger risk that arises when a long template is moved out of the inline skill to reduce context cost: the LLM only loads the reference if it recognizes the situation the trigger describes. Mirrors the convention for skills that need user clarification to invoke the `ask-questions` skill.

## evaluative opener

A subjective-judgement word used to begin a sentence (e.g., `Good`, `Great`, `Nice`, `Excellent`, `Perfect`, `Solid`, `Cool`, `Fair enough`, `Lovely`, `Brilliant`). Forbidden by the `technical-grilling` SKILL because an LLM has no emotions or subjective opinions to express. Distinguished from an **acknowledgement opener** - a neutral confirmation that is permitted.

## acknowledgement opener

A neutral-confirmation word used to begin a sentence (e.g., `Right`, `OK`, `Got it`, `Understood`). Permitted by the `technical-grilling` SKILL. Distinguished from an **evaluative opener** - a subjective judgement that is forbidden.

## concrete natural option

A `concrete natural option` shall satisfy all of the following: (1) **actionable** - describes a specific single-step action the user could commit to right now; (2) **phrased in the user's words** - preserves the user's own terminology and phrasing as much as possible, with the LLM paraphrasing rather than inventing; (3) **substantively or semantically different** from the other options in the set such that each could be justified as the answer on its own; (4) **not contrived** - must arise from the user's stated context, not be created for the sake of having options; (5) **contextually sensible** - must make sense given the context the user has provided; (6) **performable** - must have a basis in reality, the user can reasonably perform it; (7) **individually defensible** - each option must stand on its own merits; (8) **aim-advancing** - each option must advance the user's stated aim(s)/objective(s). The LLM shall present at most 4 concrete natural options per branch. If the scope of a branch is too broad to resolve into 2–4 options, the LLM shall ask the user to name the scope or direction to take before presenting options.

## Clarifying interaction

A question that resolves an ambiguity, contradiction, or missing piece of information that a workflow's fixed elicitation prompts do not already elicit, and without which the current step cannot proceed. Its outcome is folded into the affected `Dxxx`/`Txxx` Decision Ledger record itself: as the record's `Normalized Requirement`/`Constraints` content (for the branch being resolved) or as an in-place correction of a previous record that rested on a false assumption (canonical definition: the `decision-capture` skill's record-format reference, Record correction). No separate interaction record is created. Distinguished from a **fixed elicitation prompt** - a question the workflow asks in every session, in a fixed format, whose outcome is already captured by a `Dxxx`/`Txxx` record or the goal record.
