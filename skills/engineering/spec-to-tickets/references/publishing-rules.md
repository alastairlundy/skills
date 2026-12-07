# Ticket Publishing Rules

## Host-CLI Detection

1. Detect the project's git host:
   a. Parse `git remote -v` to extract the hostname.
   b. If the hostname is ambiguous (e.g., self-hosted with custom domain), check for host-specific config files (`.github/`, `.gitlab-ci.yml`, `.gitea/`).
   c. If detection fails, ask the user which host the project uses. The options to present are: GitHub Issues, GitLab Issues, Gitea, Codeberg Issues, or a hosted Forgejo Instance. Use the `ask_question` tool to present these options if available.
2. Load `references/host-cli-detection.md` for the CLI support-model tags and the Installation steps. The Installation section is the source of truth for how missing CLIs are handled and overrides any per-mode branch in this file.
3. Look up the expected CLI for the detected host using the loaded reference.
4. Verify the CLI is installed by checking if it is available in `PATH`. If not found, follow the no-auto-install steps defined in the loaded reference. The agent shall not install host CLIs under any circumstance; the user is responsible for installing the CLI on their own machine and the agent shall point the user to the official vendor install page URL.

## Render-time substitution

The `Blocked by` field in each ticket is stored as target-agnostic ticket IDs using the `TKxxx` prefix (e.g., `TK001`, `TK002`). The `TKxxx` prefix keeps ticket IDs in their own namespace, distinct from decision-record IDs (`Dxxx`/`Txxx`) the source material may reference. At publish time, substitute these IDs with the appropriate format:

- **Issue tracker targets**: Replace target-agnostic IDs with issue numbers (e.g., `TK001` becomes `#42`).
- **Local markdown targets**: Replace target-agnostic IDs with file basenames (e.g., `TK001` becomes `001-authentication`).

The substitution runs once at publish, not during ticket generation.

## Issue tracker target

1. Publish tickets in dependency order - blockers first, then dependents. Publish blockers first so their issue numbers exist before dependents reference them in "Blocked by" fields.
2. For each ticket, create an issue using the host CLI. Fill in the "Blocked by" field with real issue numbers of previously published blocking tickets (substituted from target-agnostic IDs).
3. Do NOT close or modify any parent issue.

## Local markdown target

1. **Resolve the tickets directory** - scan the repo for an existing convention in this priority order: `tickets/`, then `docs/tickets/`, then `.tickets/`. Use the first match found. If none match, default to `tickets/` at the repo root. Record the resolved path as `<tickets-dir>` for the remaining sub-steps.
2. Create the `<tickets-dir>` directory at its resolved location if it does not exist.
3. Determine directory structure based on ticket count:
   - **Fewer than 8 tickets** - flat structure. All files in `<tickets-dir>`.
   - **8 or more tickets** - structured subdirectories. Default to domain concept unless the user has signalled a different strategy ("group by feature area", "topological layers", etc.) in the conversation, the spec, or in plain English at this step.
4. Name files with zero-padded sequential numbers - `001-authentication.md`, `002-user-profiles.md`. The file sequence is **global across the ticket set**, not per-directory: ticket 1 in `llm-client` and ticket 1 in `output` would both be `001-...`, but no two tickets in the set share the same number.
5. Directory names use the **category name only** - e.g., `llm-client`, `output`. Do **not** prefix directories with a sequence number (e.g., `04-llm-client`, `06-output` are wrong); the file sequence already provides ordering, and double-numbering (a number on both the directory and the file, like `04-llm-client/001-unified-chat-client.md`) is confusing. If the spec source uses numbered sections (e.g., "04. LLM Client"), strip the number when forming the directory name - keep the category text only.
6. If using structured directories, place files in the group subdirectory - e.g., `<tickets-dir>/llm-client/001-unified-chat-client.md`.
7. Write each ticket as a markdown file with YAML frontmatter matching the ticket template. The summary's `Output location` line shall include the resolved grouping strategy so the user can verify.

## Parent-issue rule

Do NOT close or modify any parent issue when publishing tickets.
