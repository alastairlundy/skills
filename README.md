# SKILLs

My AI Agent Skills developed to solve problems when creating and maintaining software with AI.

This repository contains no executable code - only structured skill definitions that AI agents can load and follow. Each skill provides deterministic workflows for specific tasks.

## Quickstart
Run the skills.sh installer:

```bash
npx skills@latest add alastairlundy/skills
```

Pick the skills you want, and which coding agents you want to install them on. 

### Dependence on Matt Pocock's skills 
`grill-with-ledger`, `technical-grilling`, and `skill-architect` each read three skills: `grilling` and `domain-modeling` from [Matt Pocock's Skills](https://github.com/mattpocock/skills/) and this repo's `decision-capture`. Each stops before the first question, naming the missing skill, if any of the three cannot be loaded - none runs a partial session. `architecture-survey` hands its picked candidate to `technical-grilling`, so it inherits the same requirement. `grill-with-ledger` also invokes this repo's `ask-questions` when input would clarify the request. If `ask-questions` cannot be loaded, it asks the clarification in plain prose, one question at a time, and continues the interview; the stop rule above applies only to the three read skills.

Install each dependency where it lives:

- `grilling` and `domain-modeling` (from `mattpocock/skills`): run `npx skills@latest add mattpocock/skills` (the skills.sh installer).
- `decision-capture` and `ask-questions` (both ship in this repo): run `npx skills@latest add alastairlundy/skills` from [Quickstart](#quickstart) and pick them.

## Skills

Skills are organized into two categories:

### Engineering skills

Domain-specific tasks for software development workflows.

| Skill | Description | Notes | 
|-------|-------------|-------|
| [architecture-survey](skills/engineering/architecture-survey/) | Survey a codebase for deepening opportunities, present candidates as a visual HTML report, then grill the chosen one via `technical-grilling`. Reads ADRs and Decision Ledgers as survey memory. | Fork of Matt Pocock's ``improve-codebase-architecture`` skill, rewired for this repo's GLOSSARY.md, technical-grilling, and decision-ledger conventions. |
| [grill-with-ledger](skills/engineering/grill-with-ledger/) | Run a relentless grilling interview that records every resolved decision into a Decision Ledger, with glossary terms and ADRs captured as they happen. | Wrapper that reads Matt Pocock's `grilling` and `domain-modeling` plus this repo's `decision-capture`. Use `technical-grilling` when you also want an Implementation Blueprint. |
| [decision-capture](skills/engineering/decision-capture/) | Append, correct, and supersede Decision Ledger records while a grilling session resolves decisions, one approval turn at a time. | Owns the canonical record format; called by `grill-with-ledger`, `technical-grilling`, and `skill-architect`. |
| [spec-to-tickets](skills/engineering/spec-to-tickets/) | Break specs, PRDs, or conversation context into focused tickets sized by coherence, with dependency ordering. Outputs to issue trackers or local markdown. | Inspired by Matt Pocock's `to-tickets` skill (formerly `to-issues`). Run it manually. |
| [technical-grilling](skills/engineering/technical-grilling/) | User-invoked producer of the Decision Ledger and Implementation Blueprint for technical and code decisions. Delegates the interview to Matt Pocock's `grilling` skill. | Use `grill-with-ledger` for the everyday wrapper. |
| [write-changelog](skills/engineering/write-changelog/) | Generate user-facing changelogs from git history in the style of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). | |
| [write-commit-message](skills/engineering/write-commit-message/) | Draft high-quality git commit messages from a diff, selecting Conventional Commits or plain format from an explicit request or the repo's history. | Migrated from CommitGen; folds in its `conventional-commit-message-writer`. |
| [review-commit-message](skills/engineering/review-commit-message/) | Judge an existing commit message against its diff with objective quantitative and qualitative criteria and constructive feedback. | Migrated from CommitGen (`commit-message-evaluation`). |
| [dependency-review](skills/engineering/dependency-review/) | Audit dependencies for staleness, bloat, coupling, and deprecation. Produces a structured report. Default scope is code only. | Pass `scope: code,non-code` to opt in to OS, runtimes, hosted services, databases, and CI tooling. |

### Alignment skills

Skills that keep LLMs aligned on expectations and behaviour whilst performing tasks.

| Skill | Description | Notes | 
|-------|-------------|-------|
| [ask-questions](skills/alignment/ask-questions/) | Guide agents on when and how to ask questions via discrete-choice tools or prose. Teaches a four-gate procedure to balance over-asking and under-asking. | |
| [responsible-security-disclosure](skills/alignment/responsible-security-disclosure/) | Work securely on vulnerabilities: disclosure-state gate, EMBARGOED/PUBLIC classification, wording and channel guardrails, private-fork routing, and advisory/CVE drafting. | Gates every publication action on a patched release being available. |
| [unslop](skills/alignment/unslop/) | Explicitly-invoked rewrite pass (/unslop, "unslop this") that removes AI tells - banned vocabulary, slop patterns, and mannerisms - and reports one line per matched rule. | Fork of Cursor's pstack `unslop` skill (© Lauren Tan, MIT, pinned to upstream commit `bc697d0`) with fork additions: extra rule-7 words, a sparingly-list (bare, so, leg), an idiom clause, and "essentially" in rule 23. |

### "Meta" Skills

Tools for creating and evaluating other skills.

| Skill | Description |
|-------|-------------|
| [skill-architect](skills/skills-meta/skill-architect/) | Guide the design and refinement of new agent skills. Ensures designs follow established conventions without writing files. |
| [setup-alastairlundy-skills](skills/skills-meta/setup-alastairlundy-skills/) | Configure a repository to use the skill family. Writes agent-consumable docs and updates AGENTS.md or CLAUDE.md with skill configuration. | Use when setting up a new repo for AI agents, switching the repo's issue tracker, or re-running after a config change. |

## Repository structure

```
skills/<category>/<skill-name>/
├── SKILL.md          # Skill definition (required)
└── evals.json        # Evaluation specification (optional)

docs/
├── agents/           # Agent-consumable documentation
│   ├── domain.md           # How to consume GLOSSARY.md and ADRs
│   ├── issue-tracker.md    # GitHub CLI conventions
│   └── triage-labels.md    # Standard label vocabulary
├── adr/              # Architecture Decision Records
└── prds/             # Product Requirements Documents

GLOSSARY.md            # Domain glossary (required)
AGENTS.md             # Repository conventions for agents
tickets/              # Implementation tickets (when using local markdown output)
```

## Key concepts

This repository uses specific terminology for skill workflows:

- **Spec** - Input document (PRD, design doc, issue, or conversation) that gets decomposed into tickets
- **Ticket** - Session-scoped work artifact with goal, acceptance criteria, context pointers, and dependencies
- **Session** - Focused work session; a ticket should be completable within at most 3-4 hours
- **Dependency Graph** - Structure of blocked-by relationships between tickets
- **Vertical Slice** - Decomposition strategy where each ticket cuts end-to-end through all layers
- **Interactive mode** - Workflow mode where the skill interacts with the user for confirmation, decisions, and validation
- **Autonomous mode** - Workflow mode where the skill operates without user interaction, requires explicit authorization
- **Independent (ticket classification)** - Ticket has sufficient context to proceed without further discussion, can be implemented by a human or agent
- **Collaborative (ticket classification)** - Ticket requires discussion, decision-making, or review before or during implementation
- **Context Pointers** - References to files, ADRs, and domain terms included in tickets

See [GLOSSARY.md](GLOSSARY.md) for the complete glossary.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Creating new skills
- Improving existing skills
- Evaluating skill performance with Waza CLI
- AI-assisted skill creation with skill-architect

For skill structure and conventions, see [CREATING-SKILLS.md](CREATING-SKILLS.md).

## License

Human written content in this repo is licensed under the MIT license. Some content in this repo is AI generated.
