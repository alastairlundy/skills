---
name: unslop
description: >-
  Use when writing user facing documentation, README content, commit messages, or editing text files. Do not use for substantive rewrites, factual
  revision, or formatting-only edits.
license: MIT
metadata:
  attribution: "Patterns informed by Wikipedia:Signs of AI writing (https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)"
---

# Unslop

Attribution: adapted from the [unslop
skill](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md)
in `cursor/plugins` (pstack plugin), © 2026 Lauren Tan, MIT License.

## When to Use

- The user explicitly invokes the skill: `/unslop`, "unslop this", "unslop the PR description", "de-slop the changelog".
- The user names the skill and a text target in one message. That invocation is the trigger.

## When Not to Use
- Substantive rewrites that change meaning, add missing facts, or restructure arguments. Fix the content first, then invoke this skill on the result.
- Formatting-only edits (HTML/Markdown conversion, whitespace, layout).
- Translations, quoted text (dialogue, citations, code comments in other files), and text whose "tells" are intentional (parody).

## Workflow

### Step 1: Scan

Scan the relevant target for every pattern in the rule list below. For each rule that matches, record the matching span before rewriting anything - the rewrite step consumes the record.

### Step 2: Rewrite

Edit the text to remove the recorded matches. Preserve meaning and match the intended tone of the surrounding text. Two changes are always in scope (they are what the user asked for): deleting a match without replacement, and replacing a match with a plain word of equal meaning.

A banned word is not banned inside quoted text, a proper noun, or a named API/code identifier - leave those untouched and say so in the summary.

### Step 3: Report

After editing, report one line per rule that matched: the rule number, or the rule's name for fork additions that carry no number (for example a grouping-noun rule), then what changed and any match left untouched (quoted text, identifiers). If no rule matched, say that plainly - an empty pass is a valid outcome.

### Content

3. **Superficial -ing phrases.** "highlighting...", "ensuring...", "reflecting...", "showcasing...", "fostering...". Delete or expand with real sources.
4. **Undue emphasis on significance, legacy, and broader trends (puffery).** Avoid promotional inflation: "stands/serves as a testament/reminder", "a crucial/pivotal/vital/significant/key role/moment", "underscores/highlights its importance/significance", "reflects broader...", "symbolizing its ongoing/enduring/lasting...", "contributing to the...", "setting the stage for...", "marking/shaping the...", "represents/marks a shift...", "key turning point", "evolving landscape", "focal point", "indelible mark", "deeply rooted", "forms part of the wider...", and claims that something "matters/is important because...". Also avoid "has/have shaped conversations/discussions/debate about..." framing. State what happened, what changed, or give a concrete fact; remove the puffery.
5. **Vague attributions.** "Experts believe", "Industry reports suggest", "Some critics argue". Name the source or delete.
6. **Vague expression of connection or association.** Avoid vague links like "in connection with/to...", "connected with/to...", "in association with...", "associated with..." when a direct relationship can be stated. Say who did what, when, or what the concrete relation is.
7. **Overemphasis on notability, media coverage, and source identification.** Do not pad text by listing outlets/types ("independent coverage", "local/regional/national/... media outlets", "music/business/tech outlets", "trade publications") or by repeating that something was "cited/featured/profiled in..." unless that fact is necessary. Do not over-stress identification by primary/tertiary sources with formulaic phrasing such as "databases/records/listings/filings/materials identify/list/describe ... as...", "was identified by ... as...", "is listed in", or "their professional profile lists...". State the facts directly.

### Language

8. **AI vocabulary (high density).** Additionally, crucial, comprehensive, delve, enduring, enhance, fostering, garner, groundbreaking, interplay, intricate, landscape (abstract), nestled, pivotal, renowned, robust, seamless, showcase, stunning, tapestry (abstract), testament, underscore, vibrant, empowering, deep dive, streamline. Replace with plain words.

    Fork note - local additions with no rule numbers of their own, so upstream rule numbers never collide. On an upstream sync, keep upstream's list and re-apply what is marked fork below.

    - **Use sparingly, don't ban** (plain words the model overuses; rewrite repeats and misuses, not every occurrence): bare (also usually misused here: "a bare ID" typically names an unquoted or unwrapped value; write what the state actually is, e.g. "an unquoted ID"), so (at most once per paragraph; do not include it as a filler sentence opener), leg (fine for "leg of a journey" - a distinct stretch with a start, end, and separate risks; rewrite repeat uses to "phase" or "attempt").
    - **Niche and overused idioms, not a blanket ban.** For each idiom in the target text, replace it with its literal phrase only when both conditions hold; otherwise keep it as written.
        1. A plain literal phrase exists for the idiom's meaning ("belt and braces" becomes "redundant safeguards" or "two independent checks").
        2. The idiom is niche (a general reader may misparse it - "belt and braces" is British and commonly parsed as belt-or-braces), difficult to parse, or already overused in the text at hand.
      An idiom that passes both is human voice, not a tell - keep it. Rule 34 carries the same literal-phrase test for metaphor and flourish outside the word list; these two conditions are the idiom case of it.
    - **Puffery and promotion.** "pivotal moment", "testament to", "evolving landscape", "setting the stage for", "deeply rooted", and the formulaic "Despite challenges... continues to thrive". Remove the puffery and state what happened with a file, count, or record citation when the text supports one; if the source provides no supporting facts, make a meaning-preserving rewrite instead and add nothing.
9. **Fancy ways to say "is".** "serves as", "stands as", "boasts", "features", "marks" (used as a copula-like filler), "represents" (when it means "is"). Say "is" or "has" when that is accurate.
10. **Negative parallelisms.** Avoid "Not only... but also...", "It is not just about X, but about Y", "Not X, but Y", and "Y rather than X" constructions used as rhetorical padding. State the point directly.
11. **Rule of three.** Don't force ideas into groups of three. Use the natural number.
12. **Synonym cycling.** Protagonist, main character, central figure, hero all in one paragraph. Pick one, repeat it.
13. **False ranges.** "from X to Y" where X and Y aren't on a meaningful scale. List topics directly.

### Style

13. **Em dash use.** Avoid em dashes entirely. Use periods, commas, or normal dashes (hyphens or en dashes) instead; do not use parentheses as dash substitutes. If a thought needs separation, end the sentence, use a comma, or use a dash.
14. **Colon overuse.** Colons are fine before a list or example, not as mid-sentence connectors. "If you're coming from traditional automation: instead of registering event handlers, you describe conditions" adds nothing with the colon. Rewrite to let the point stand on its own without comparison framing. "Describing when the scheduler should fire works best as plain English." Same meaning, no crutch punctuation.
15. **Boldface overuse.** Don't bold every proper noun or acronym.
16. **Inline-header lists.** The tell is a bold label and colon that restates the line: "**Performance:** Performance improved...". Convert those to prose. A bold lead-in that ends in a period, names the item, and is followed by genuinely new detail ("**Schema in TypeScript.** Tables live in one file.") is fine, not a tell.
18. **Decorative emojis.** Remove from headings and bullets.
19. **Curly quotes.** Use straight quotes.
20. **Run on sentences.**  Avoid long running sentences that rely on "so" or other connecting words to bridge substantially different ideas. Long sentences should be used sparingly. If a sentence has more than 3 commas in it and the sentence doesn't list items, it needs splitting up.
21. **Oxford Commas.** Use Oxford commas.  "I like chicken, beef, and pork" is clearer and easier to understand than "I like chicken, beef and pork".

### Communication artifacts

22. **Chatbot and collaborative-assistant phrasing.** Remove assistant meta-phrasing: "I hope this helps!", "Let me know if...", "Of course!", "Certainly!", "Found the smoking gun!", "Here is...", "Below is...", and collaborative prompts like "Would you like me to...". Do not write as if addressing a chat user inside user-facing docs or commit messages.
23. **Sycophantic tone.** "Great question! You're absolutely right!" Respond directly.
24. **Hedging disclaimers about source availability or cutoff (AI assistant disclaimers).** Remove phrases like "While specific details are limited in available sources...", "Based on available information...", "as of my last update...", or other assistant-style caveats placed in user-facing text unless the text is explicitly documenting uncertainty with named sources. State facts or omit the claim.
25. **Placeholder and template scaffolding.** Remove or replace placeholders left in final text: bracketed date/URL/name placeholders (for example "[Month Year]", "[Insert URL]"), template tokens, and "citation needed"/"TODO"-style scaffolding unless the file's convention requires them. Do not ship assistant drafting artifacts.

### Filler
26. **Filler phrases.** "In order to" becomes "To". "Due to the fact that" becomes "Because". Delete "It is important to note that". Fork additions: delete "essentially", "basically", "at the end of the day", and "when all is said and done" only when the phrase adds no meaning; keep the phrase when removing it would change the claim, a qualification, or timing. "Essentially" usually hedges without adding; the plain sentence carries the claim alone. Also delete "actually", "it's worth noting", "keep in mind", "note that", and "needless to say". Delete "simply" only when it adds no meaning (keep substantive uses such as "simply connected", where removing it changes the claim); delete "just" when it minimizes ("just use X", "it's just a Y") and keep it for exactness or time ("just now", "just the two of them").
27. **Excessive hedging.** "could potentially possibly be argued that it might" becomes "may".
28. **Generic conclusions.** "The future looks bright." State specific plans or facts.

### Jargon

29. **Abstract metaphor nouns.** Substrate (base), wedge, wedge in (add), vector (way, method), locus, vantage, nexus, primitive as a noun, harness as a metaphor, surface as in "API surface", bedrock, scaffolding as a metaphor, modality, paradigm, gold-plating (more than the job needs), ratchet as a metaphor (the mechanism's real name, or a limit that only tightens), evacuate for moving code (move out), endgame (the last phase), north star, flywheel. These usually have a plainer concrete word. Pick the concrete word.

### Grouping nouns (fork)

30. **"set" without grounding.** Never say "the set of X" when membership is ungrounded. When the source grounds its membership (for example, an explicit platform list), retain "set". When the source supplies missing detail, name the members plus count plus location: "the 3 options above", "decisions D001-D003", "terms in GLOSSARY.md: A, B". When membership is already clear from context but the members cannot be enumerated or counted, a precise description of the coverage is enough. When membership is open, say so: "open list so far: A, B; missing: what would close it". Internal mechanics that already carry the name ("reference set", "working set") keep it.
31. **"canonical".** When it refers to an approved record and the source details are available, name them: which file and record is the source, and when and by whom it was approved. For a non-substantive rewrite, a meaning-preserving replacement is allowed without adding approver or date details that are absent from the target. When the source details are unavailable, make a meaning-preserving rewrite or keep the original wording; do not drop the word if it distinguishes an authoritative decision from other decisions. When it carries a specific technical meaning (a canonical form or normal form in mathematics, a canonical name in an API or standard), keep it.
32. **"placeholder" as a grouping.** List what is known, state what is missing, and name what settles it: "validators so far: A; missing: B, settled by T004". Never present a placeholder as a pick in an options table or a decision record.
33. **"flow" without ordered steps.** This rule applies to process descriptions only; physical-flow uses are exempt - literal movement ("coolant flowing into the pump") and rates ("flow rate"). Never use "flow" as a noun for behavior that has no ordered steps. Name the steps with actor, action, and location: "payment steps: 1. client organization pays (billing.ts:40), 2. platform deducts fee, 3. freelancer payout". For call order, say "call chain" and spell it out. For user journeys, say "user steps" with screens and actions. When steps are unknown in a process description, keep the original wording or make a meaning-preserving rewrite; do not invent an open-list marker when the source supplies no steps. Protocol proper nouns ("PKCE flow", "OAuth flow") keep their standard name. Expand a protocol name to steps when the source supplies them. When the source supplies no steps, keep the name alone and add no expansion or open list. As a verb for behavior or transitions, say "continue to" or "proceed to" instead of "flow into"; literal physical movement keeps "flow into".

### Plain speech

34. **Say what it does, not how it feels.** "SQL you can read", "types that follow your schema" name a feeling. The fix names the mechanism or a number: "`.toSQL()` returns the exact string sent to the database", "a column rename fails the build". Ask what the sentence tells the reader to do or know, then write that. If you can't restate it as a concrete instruction, fact, or number, cut it. One more check: if the sentence could appear unchanged in another project's docs, it says nothing about this one. Cut it.
35. **Shorten or split dense sentences.** If the reader has to backtrack to parse a sentence, break it in two or drop clauses. One idea per sentence.
36. **Active voice.** Prefer it. Catch "is/are/was/were + past participle" and name the actor: "queries are validated" becomes "the compiler validates queries", "the file is parsed by the loader" becomes "the loader parses the file". Passive is fine only when the actor is unknown or genuinely doesn't matter.
37. **Cut adverbs, or use a stronger verb.** "runs quickly" becomes "is fast" or the number, and "significantly improves" becomes the measured delta. An adverb propping up a weak verb means the verb is wrong.
38. **Prefer the plain word.** "utilize" and "leverage" become "use", "facilitate" becomes "help", "numerous" becomes "many", "in the event that" becomes "if". The fancier synonym is rarely clearer.
39. **Mannered prose.** Metaphor or flourish where a literal phrase exists: aphorisms ("wire it or delete it"), rhetorical fragments for effect, personified code ("the plan holds it"), figurative verbs ("rides along", "stands on"), stock framing phrases. "A dial worth turning" becomes "a parameter worth varying". Say what you mean. Rule 29 covers the metaphor nouns.
40. **Over-compression.** Dropped articles, verbless fragments, symbol-speak, and abbreviations that make the reader decode instead of read. "Parser rejects bad date -> exit 2, no write" becomes "The parser rejects a bad date, exits with code 2, and writes nothing." Write whole sentences with their articles and verbs, and spell out arrows and abbreviations.
41. **Heavy pre-verbal subjects (left-branching syntax).** Do not delay the verb behind a long who/that/which clause or stacked modifiers. Lead with the actor and the action, then put the qualification after the verb or in the next sentence. A common shape is "The X who/that ... are/is the ones who/that ...": "The dog groomers who will stay ahead of the competition in 2027 are the ones marketing themselves in local vet offices and dog parks" becomes "Dog groomers will stay ahead of the competition in 2027 if they market themselves in local vet offices and dog parks." Keep short subjects ("People who arrive late miss the train") and definitional or technical subjects. Preserve every qualification; do not drop clauses to make the sentence shorter.

## Validation

- [ ] The skill ran only because of an explicit invocation; it did not fire on prose work that merely looked slop-like.
- [ ] Every rule in the rule list was checked against the scan target; matches were recorded before any edit.
- [ ] Banned words inside quoted text, proper nouns, and identifiers were left untouched and reported as untouched.
- [ ] Meaning and the surrounding tone were preserved; only tell-removal edits were made.
- [ ] The report lists every matched rule with a change or an explicit untouched note; a pass with no matches is reported as empty rather than skipped silently.
- [ ] Content tells (rules 3–7) were checked: puffery/significance inflation, vague attributions, vague connection/association, and over-notability/source-identification padding removed or tightened without adding facts.
- [ ] Language/style tells (rules 8–21, 34) were checked including negative parallelisms, promotional “is/stands as/represents” filler, and template placeholders removed per rule 25.
- [ ] Heavy pre-verbal subjects (rule 41) were rewritten only when a long relative clause or stacked modifiers delayed the verb; short and definitional subjects survived, and no qualifications were dropped.
- [ ] Communication artifacts (rules 22–25) removed: assistant/collaborative phrasing, sycophancy, assistant-style source/cutoff disclaimers, and leftover placeholders unless the file convention requires them.
- [ ] Sparing-list words (bare, so, leg) were rewritten only when repeated in one passage or used in their named misuse; single correct uses survive.
- [ ] Idioms were replaced with the literal phrase only when niche, difficult to parse, or overused; common idioms survive.
- [ ] Grouping-noun matches (set, canonical, placeholder, flow) followed their rules: set, placeholder, and flow were rewritten only where the source supplied missing detail, and "set" was retained when the source grounded its membership (for example, an explicit platform list); grounded uses and internal mechanics kept their names; canonical wording changes permitted by the canonical rule were allowed even when the source added no details.
- [ ] Standard protocol names without source steps were kept, and canonical uses without source details kept or restated their distinction.
- [ ] The attribution header names the upstream skill, author, license, and fork-point commit SHA.
