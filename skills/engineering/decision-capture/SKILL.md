---
name: decision-capture
description: >-
  Use when a session that resolves decisions branch by branch - `grill-with-ledger`, `technical-grilling`, or
  `skill-architect` - has a resolved decision to record, or when an existing
  `Dxxx`/`Txxx` record needs an in-place correction or a superseding record. Do no use to interview the user or create a new skill.
license: MIT
---

# Decision capture

## When to Use

- A grilling session resolves a branch and a Decision Ledger record must be appended.
- A resolved record needs an in-place correction, a superseding record, or a DEFERRED or DECLINED closure.
- When user input would clarify the request, invoke ask-questions.

## When Not to Use

- To conduct an interview or open branches. The calling session owns the interview; this skill records its outcomes.
- For ADRs. `domain-modeling` owns ADRs and offers them under its three conditions; the ledger records every resolved decision.
- For the Implementation Blueprint, the convergence test, or the coverage sweep. `technical-grilling` owns those.

## Workflow

### Step 1: Load the record format

Load `references/decision-ledger.md` before the first append, correction, or supersede of the session. Apply its rules verbatim: path derivation,
`Dxxx`/`Txxx` ID streams and sentinels, the approval turn, record correction, conflict mechanics, DEFERRED and DECLINED closures, and the
anti-fabrication rules. 
If the file is missing or unreadable, abort and report the missing path.

### Step 2: Locate or lazily create the ledger

Follow the reference's path derivation. `docs/decisions/` is created only when the first record of the session is about to be written. When the
file is created, it carries both ID-stream sentinels, seeded at `D001` and `T001`.

### Step 3: Draft the record

Draft the four template fields (`Driver`, `Resolved Answer`, `Normalized Requirement`, `Constraints`) from the user's resolution:

- `Resolved Answer` is the user's exact wording, never a summary.
- `Normalized Requirement` is one concise, testable statement.
- The first `Dxxx` record of a new ledger is the goal record.

### Step 4: Approval turn

Emit the drafted `Normalized Requirement` and `Constraints` and wait for the user to confirm or revise. On revision, update the record in place
and re-confirm. The next branch does not open until the approval lands.
A pick without an approval turn is an unresolved branch, not a resolved decision.

### Step 5: Append atomically

Append the record immediately after the user approves - never batched at session end. The same `edit` call appends the record and bumps the
trailing sentinel. Read the file tail back and confirm the new record is last before reporting.

### Step 6: Report

Report the record ID (`Dxxx`/`Txxx`) to the calling session so later branches and the close-out can cite it.

## Validation

- [ ] `references/decision-ledger.md` was loaded before the first write; an unreadable file aborted the session with the path reported.
- [ ] Every `Resolved Answer` came from a user response; no record was fabricated or reconstructed from partial context.
- [ ] Every record passed the approval turn before the next branch opened; revisions were corrected in place and re-confirmed.
- [ ] Records were appended at resolution time, one `edit` per append, sentinel bumped atomically; read-back confirmed each append.
- [ ] Corrections were made in place; reversals added a new record with a `Supersedes:` line; no record was moved or rewritten wholesale.
- [ ] DEFERRED records carry the user's explicit deferral and a fallback default; DECLINED branches were recorded, not skipped.
- [ ] No `Ixxx` record was appended; legacy `Ixxx` records were left as historical artifacts.