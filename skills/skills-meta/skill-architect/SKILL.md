---
name: skill-architect
description: >-
  Guides users through the design, refinement, and deterministic translation of a new agent skill. The design follows established agent-skill conventions. Use when creating or designing a new skill. Do not use when making minor tweaks to existing skills.
compatibility: >-
  Requires grilling and domain-modeling from mattpocock/skills
  (install: npx skills@latest add mattpocock/skills).
license: MIT
---

# Skill Architect

The Skill Architect is the design phase for creating agent skills. It
turns "vague" user intents into deterministic execution patterns an LLM
can run precisely. The interview is `grilling`'s (from mattpocock/skills); record
keeping is `decision-capture`'s; this skill owns the
deterministic-translation loop and the compliance schema.

## When to Use
- When you have a high-level goal for a new skill but no concrete workflow.
- When you need to refine ambiguous agent behaviors into deterministic steps.

## When Not to Use
- For trivial changes to existing skills.
- When the task is a simple code fix or refactor.

## Output Mode

You must draft the skill's design and present it as markdown text - do not save to disk unless explicitly instructed by the user. The user can opt in to saving by indicating any clear intent to save (e.g., "save it now", "yes write it", or equivalent). If the user opts in, complete the architectural design first, then load `references/saving-the-skill.md` and follow the save procedure there.

## Workflow

### Step 0: Read the skills

Read `grilling`, `domain-modeling`, and `decision-capture`. If any is
missing or cannot be loaded, stop before the first question, and name
the missing skill. Do not run a partial session.

The canonical Decision Ledger record format is owned by
`decision-capture`; this skill ships no copy of it. Apply its rules
verbatim throughout the session: path derivation, `Dxxx` ID streams
and sentinels, the approval turn, record correction, conflict
mechanics, DEFERRED and DECLINED closures, and the anti-fabrication
rules. This design session records only the `Dxxx` stream; no `Ixxx`
records are appended (legacy stream), and no `Txxx` records exist
here.

### Step 1: Intent Intake

Before beginning, announce the output mode as a two-part opener:

(a) **Opener (recommended, can be rephrased or omitted)**: a sentence announcing the SKILL is being drafted, e.g. *"Drafting the SKILL content for [purpose XYZ]."*

(b) **Scope declaration (mandatory, verbatim)**: the exact sentence *"File creation is in scope."* or *"File creation is out of scope."*

If file creation is out of scope, ask the one-line follow-up, "Do you want the skill to be saved to a SKILL file after the design is resolved?" Fold the user's answer into the goal record's `Constraints` when it is appended: `file creation in scope` or `skipped file creation; design remains in conversation`.

#### Step 1a: Initialization

If the target skill directory is known at this point (e.g., the user has already named a target path), note the design ledger path `<target-skill-dir>/.design-ledger.md`; if unknown, ask the user for the file path where they would like to store the design ledger. Create the file lazily on the first real append, with the Dxxx record template header, a storage note stating that the file is deleted after materialization only with the user's confirmation (and preserved if the user declines or defers), and both trailing sentinels `<!-- next-d: D001 -->` and `<!-- next-t: T001 -->` - the `next-t` sentinel is seeded even though this session appends no `Txxx` records. The directory may not yet exist - create the directory if required. If directory creation fails, abort the skill and inform the user why you cannot proceed along with any error message you encounter.

The agent must collect four explicit elements:
- (a) the **goal**,
- (b) the **target audience**,
- (c) the **trigger context** (when this skill should and should not fire),
- (d) **one concrete example of the desired behaviour OR a description of the desired output's shape**.

Ask the four elements as one frontier round in `grilling`'s round format: number each question, word it so "yes" accepts the recommended answer, and give the recommendation on a `➡️` line. Stop and wait for the answers. If a round needs facts from the environment (existing skills, conventions, eval tooling), dispatch a fresh-context sub-agent to find them; do not ask the user for anything you could look up yourself.

The agent infers a fifth element, the **value proposition**, from the goal and audience. The value prop is a design input that shapes the description, the When to Use scenarios, and the When Not to Use scenarios of the designed skill. Ask about it only if the inference is unclear or ambiguous, in the same round format.

Once all four elements (plus the inferred value proposition) are captured, append the foundational `Dxxx` record (`D001`) to the design ledger using the goal record template (Driver / Resolved Answer / Normalized Requirement / Constraints). Populate the fields from the collected elements, run `decision-capture`'s approval turn on the drafted fields, and bump the `<!-- next-d: Dxxx -->` sentinel atomically with the append. This is the foundational goal record for the design session; subsequent structural decisions in Steps 2-4 reference it.

The completion criterion is that all four explicit elements are captured. The workflow advances only when the user has provided an example or a description of the desired output's shape. An anti-example (what the skill should NOT do) is not a substitute for either.

### Step 2: Domain Analysis
Break down the goal into logical "branches" or decision trees. Use a Mermaid diagram to visualize the branches and intended sequence when the skill has three or more branches, or any non-linear sequence. For simpler skills, prose decomposition is sufficient. Map the prerequisites and the intended end state. Define the skill's success condition.

Each structural branch decision in Step 2 is recorded as a `Dxxx` record in the design ledger; bump the `<!-- next-d: Dxxx -->` sentinel atomically with each append. If the agent asks the user a clarifying question to disambiguate a branch shape (e.g., "is this skill one-shot or looped?"), the answer's outcome folds into the affected `Dxxx` record's `Normalized Requirement` or `Constraints` (the Clarifying interaction rule in the canonical format); no separate interaction record is created.

### Step 3: Collaborative Deterministic Translation Loop
For each branch identified in Step 2, translate the intent into a deterministic execution pattern.

1. **Map Intent**: Propose a specific, actionable translation. Replace ambiguous phrases (e.g., "be smart about errors") with concrete logic (e.g., "implement a try-catch-verify loop with a 3-retry limit").
2. **Collaborative Review**: Ask the user for confirmation in `grilling`'s round format - number the question, word it so "yes" accepts the proposal, and give the recommendation on a `➡️` line. Resolve one intent/branch per turn to maintain precision and avoid batching errors. Interpret the user's natural-language reply as one of three outcomes:
   - On **acceptance** (any clear affirmative, e.g. "yes", "looks good", "accept as is"): append a fresh `Dxxx` record to the design ledger (`Driver` = the underlying principle that motivated the translation, `Resolved Answer` = the user's affirmative reply, `Normalized Requirement` = the deterministic translation that was accepted, `Constraints` = any scope boundaries the user named). Bump the `<!-- next-d: Dxxx -->` sentinel atomically. Proceed to the next branch.
   - On **modification request**: apply the modifications, correct the affected draft in place, and re-ask in the same format. The accepted final response produces the `Dxxx` record on acceptance, not before.
   - On **rejection**: if the reply carries reasoning or a path forward, record the user's rejection reasoning and the next-step choice the agent will surface. If the reply is a bare "no" with no reasoning, state that no reasoning was provided and surface the affected branch again as the next step (re-present its options with the `➡️` recommendation restated); the reply establishes no path forward, so the branch stays open and no `Dxxx` record is appended. Append a `Dxxx` record only if the rejection resolved to a concrete decision (e.g., "exit the workflow with no further action"), with the user's reply verbatim as `Resolved Answer`.
3. **Iterative Resolution**: one branch per turn, as above.

### Step 4: Compliance Mapping
Before performing compliance checks, load `references/skill-standards.md` for the standards to check against.

For each compliance-mapping decision (which always-present sections to include, which conditional sections to include, what character limits to enforce, what value-proposition wording to include), present the decision to the user for approval in `grilling`'s round format - numbered question, "yes" accepts the recommendation, recommendation on a `➡️` line - and append its `Dxxx` record only after the approval lands, with the user's reply verbatim as `Resolved Answer`. Bump the `<!-- next-d: Dxxx -->` sentinel atomically with each append. If the answer is "no" to an optional-section proposal, do not append its `Dxxx` record. Reopen that decision deterministically: ask the user what change they want, then present a revised proposal in `grilling`'s round format (numbered question, "yes" accepts the revised recommendation, `➡️` recommendation line) and wait for approval before appending. If the agent asks the user a clarifying question during compliance mapping (e.g., "do you want an Output Mode section?"), the answer folds into the affected `Dxxx` record.

Organize the resolved deterministic logic into the mandatory skill schema. Five sections are always present; two sections are conditional - include them only when the design needs them:

**Always-present sections:**
- **Frontmatter**: Generate a `name` (≤ 50 characters, hard limit) and a `description` (≤ 500 characters hard limit; < 350 characters is a soft target; using `>-` block-fold syntax). These limits are project-local (tighter than the Waza eval convention of description ≤ 1024 characters). The `license` field is included only if the user has confirmed a license; otherwise the field is omitted.
  - The `description` MUST follow the trigger-sentence format: one sentence stating what the skill does, followed by a `Use when [ABC].` sentence and a `Don't use when [DEF].` sentence. Draw the `[ABC]` and `[DEF]` clauses from the When to Use and When Not to Use branches of the designed skill, not from invented prose.
  - Fail criteria for the `description`: it fills the character budget with explanatory prose ("This skill provides...", "It is useful because...", "The design follows...") instead of the trigger sentences; it contains no `Use when` clause; or it contains no `Don't use when` clause. Prose about how the skill works belongs in the body, not the description.
- **When to Use**: Define the precise triggers for the skill as a bulleted list of trigger branches.
- **When Not to Use**: Define clear boundaries to prevent misuse as a bulleted list of out-of-scope branches.
- **Workflow**: Document the sequence of deterministic steps, each with a completion criterion.
- **Validation**: Create a comprehensive validation section with checkable items, each a yes/no pass/fail condition.

**Value Proposition Distribution**: Take the value prop collected in Step 1 and include it in the three output fields - (a) the `description` frontmatter field (the trigger-sentence format defined in the Frontmatter bullet above: what the skill does, then `Use when [ABC].`, then `Don't use when [DEF].`), (b) the When to Use section (scenarios where the skill applies), and (c) the When Not to Use section (scenarios where it does not apply). The `[ABC]` and `[DEF]` clauses in the description and the bullets in (b) and (c) must cover the same trigger and anti-trigger scenarios. The description may approach the 500-character hard limit (per the Frontmatter character limits above) when the value prop is included - this is expected, not a regression.

**Conditional sections (include only when the trigger condition applies):**
- **Output Mode**: Include when the design has a non-default output behaviour (i.e., the design intentionally deviates from the default of "draft in conversation, optionally save").
- **Transitions**: Include when the design depends on a downstream tool or skill (e.g., `saving-the-skill.md`, or any other named dependency).

### Step 5: Final Review & Convergence
Present the final markdown content for the `SKILL.md` file as a single Markdown code block. Verify that the design is:
- **Deterministic**: No vague language; every step is a concrete action.
- **Compliant**: All mandatory sections are present and formatted correctly.
- **Aligned**: The final design accurately reflects the validated user intent.

Once the checks pass, ask the user: *"Have we reached a deterministic design?"* If the user answers "no" or equivalent, re-open the appropriate earlier step - Step 2 for a domain-analysis issue, Step 3 for a translation issue, or Step 4 for a schema or compliance issue - correct the affected `Dxxx` records in place (or, for a load-bearing reversal, append a new record with a `Supersedes:` line), and continue from there. Convergence is declared only when the user answers "yes" or equivalent.

## Transitions

After convergence, the downstream chain is:
1. **`references/saving-the-skill.md`** - the procedure for writing the designed skill to disk (directory confirmation, name validation, license confirmation, write, optional eval stub, post-write validation, design-ledger deletion).
2. **Evaluation** - after saving, if the environment provides evaluation tooling for skills (for example a Waza Eval Suite generator), use it to generate `eval.yaml`, `tasks/`, and `fixtures/` and run a baseline evaluation. If no such tool is available, the eval stub from the save procedure stands and this step is skipped.

This is the default chain. The user may override per environment.

## Validation
To ensure the quality and determinism of the resulting skill, the agent must verify the following before presenting the final design:

- [ ] **Structural Integrity**: Does the skill contain the 5 always-present sections (Frontmatter, When to Use, When Not to Use, Workflow, Validation)? The 2 conditional sections (Output Mode, Transitions) are required only when their trigger condition applies - Output Mode is required if the design has a non-default output behaviour; Transitions is required if the design depends on a downstream tool or skill.
- [ ] **Skills read**: Were `grilling`, `domain-modeling`, and `decision-capture` read before the first question; did a missing skill stop the session with its name?
- [ ] **Determinism Audit**: Every workflow step must (a) start with a verb, (b) name a concrete action, and (c) end with a specific completion signal - for example, a returned value, a check result, a state change, a file produced, or an equivalent named artefact. If a step fails any of (a)-(c), rewrite it.
- [ ] **Collaborative Alignment**: Was every translation of vague intent explicitly presented to the user, confirmed via the review question (in `grilling`'s round format, paraphrased, not a fixed script) with an interpreted acceptance / modification / rejection outcome, and resolved through the appropriate follow-up steps?
- [ ] **Constraint Adherence**: Did the agent refrain from saving the design to file by default? If the user indicated intent to save, did the agent follow the save procedure? Did the agent announce the output mode at the start of Step 1?
- [ ] **Validation Utility**: Does every item in the generated Validation section name a specific pass/fail condition (yes/no) that an agent can determine from the design alone? This check covers per-validation-item verifiability only; per-step verifiability is the scope of the Determinism Audit above.
- [ ] **Description Trigger Format**: Does the `description` frontmatter field contain a `Use when [ABC].` sentence and a `Don't use when [DEF].` sentence? Do the clauses come from the When to Use and When Not to Use sections? If the description is explanatory prose without both trigger sentences, rewrite it in the trigger-sentence format.
- [ ] **Design ledger initialized**: Was the canonical record format loaded through `decision-capture` before the first append (per `decision-capture`'s Step 1), and was the design ledger created lazily on that first real append at `<target-skill-dir>/.design-ledger.md` by default, or at the user-selected path when one was supplied, with the Dxxx header and both trailing sentinels `<!-- next-d: D001 -->` and `<!-- next-t: T001 -->`?
- [ ] **Dxxx records appended at structural decisions**: Was every structural design decision (Step 1 goal record, Step 2 branch shapes, Step 3 accepted translations, Step 4 schema-presence choices, any re-opens with `Supersedes: Dxxx` lines) recorded as a fresh `Dxxx` record in the design ledger, with a verbatim `Resolved Answer`, a `Driver` field capturing the user's underlying principle, a testable `Normalized Requirement`, and any `Constraints` the user named? Each append bumped the `<!-- next-d: Dxxx -->` sentinel atomically.
- [ ] **Clarifying interactions folded**: Was every clarifying interaction's outcome (the scope declaration, the four explicit elements in Step 1, the value-proposition clarification when asked, the review question in Step 3, any clarifying question in Steps 2 and 4, the Step 5 convergence outcome) folded into the affected `Dxxx` record's `Normalized Requirement` or `Constraints`, or corrected in place? No separate interaction record was created, and no `Ixxx` record was appended.
