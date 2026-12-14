---
name: sourced-genealogy
description: Use when doing genealogy or family-history research; building, updating, or auditing a sourced family tree; transcribing records, letters, or photos; dating photographs; or preparing a private tree for a safe share or GEDCOM export.
---

# Sourced genealogy research

A reusable method for building a family tree that can be trusted. Every fact has a source and a confidence label. Same-name people stay separate until identity is proven. Living people are protected. This skill is storage-agnostic in principle; the default workspace is one spreadsheet (one row per person), a dated research log, a transcriptions document, a private store for living-person details, and dated backups.

Read the short files in `reference/` before you change the tree. Do not invent names, dates, places, or sources.

## Workspace

Confirm, or help the user set up, these artifacts and keep their links in every update:

| Artifact | Role |
|---|---|
| People sheet | One row per person. See [sheet-schema.md](reference/sheet-schema.md). |
| Research log | Dated searches, including negatives, plus a "Where we left off" section. See [research-log-template.md](reference/research-log-template.md). |
| Transcriptions | Line-by-line reads of record images, letters, and photos. See [transcription-template.md](reference/transcription-template.md). |
| Private store | Details for possibly living people, separate from the sheet. See [privacy-rules.md](reference/privacy-rules.md). |
| Backups | A dated copy of the sheet before each research pass. |
| Optional tabs or docs | Witness network, hypotheses, timeline gaps, unresolved persons. See the matching files in `reference/`. |

Edit the sheet and log in place. Before adding anyone, search existing rows for the same person or a withdrawn candidate. Never delete a withdrawn candidate; mark the row with the reason it was ruled out.

## Research loop

1. **Seed from the user.** Start with family-supplied names, dates, places, and relationships. Label those facts `family-reported` until a record supports them. Family memory is a lead. Records take precedence.
2. **Work backward one generation at a time.** Prove a person's parents before chasing grandparents. Do not leap up a line on a surname match.
3. **Then bring each branch forward to the present.** Siblings, spouses, and descendants of proven people are in scope, with living-person privacy applied.
4. **Search the next 1–3 highest-value records**, not a scatter of weak name hits. Prefer free, official, or image-bearing sources. See [sources-by-region.md](reference/sources-by-region.md).
5. **Read the record image** when one exists. Indexes, abstracts, and user trees are not a substitute. Transcribe before you cite.
6. **Record the result**, positive or negative, in the log, then update the sheet. Keep digging autonomously between finds: run the next planned search, then the next, until a pause, a blocker, or a question only the user can answer.
7. **Stop cleanly.** Before a break, run the [audit checklist](reference/audit-checklist.md) and refresh "Where we left off."

## Evidence rules

Every fact in the sheet needs both a source (a link or a file citation) and a label: `confirmed`, `likely`, `guess`, or `family-reported`. Definitions and upgrade rules are in [confidence-labels.md](reference/confidence-labels.md).

- Never write a fact without both a source and a label.
- Never upgrade a label without a record. A second copy of the same claim is not a second source.
- Records beat family memory, user trees, and compiled websites.
- Analyze with the field's standard terms: each source is original, derivative, or authored; each piece of information is primary, secondary, or undetermined; each piece of evidence is direct, indirect, or negative. A conclusion is proved when it meets the Genealogical Proof Standard. See [source-hierarchy.md](reference/source-hierarchy.md).
- User and member trees, compiled genealogies, and Find a Grave (or similar memorial sites) are leads only. They can point you to a record. They cannot prove a fact or justify a merge.
- When sources disagree, keep both versions in notes with the source for each. Use the [source hierarchy](reference/source-hierarchy.md). Do not silently pick one.
- Do not infer ethnicity, nationality, or religion from a surname, a place, or a DNA label. Record only what a source states.

## Identity and merges

Never merge two people on a name match alone, even with a matching year.

To treat records as the same person you need agreeing identifiers beyond the name: dates, places, a spouse, parents, children, or a unique occupation or migration path. When unsure, add or keep a separate candidate row and say why it is unmerged.

Withdrawn candidates stay in the sheet, marked withdrawn, with the reason and the records that ruled them out.

Before adding a person:

- You have opened the source yourself.
- The source ties the person to someone already in the tree.
- Dates are biologically and historically plausible.
- The place fits known residence or migration.
- The relationship is stated or strongly supported, not inferred from a shared surname.
- The person is not already in the sheet (including withdrawn rows).

## Privacy and conduct

Follow [privacy-rules.md](reference/privacy-rules.md) on every write.

- A person is possibly living if they were born in the last 100 years and have no death record, or if they might still be alive. In the shared or default sheet they get **name and relationship only**. Full dates, places, and ages go in the private store. A purely private tree may keep living-person dates if the user asks; still never record the identifiers listed below.
- Never record Social Security numbers, alien (A-) numbers, passport numbers, current addresses, streets, house numbers, ZIP codes, or grave plot numbers.
- Certificate, registration, entry, and volume/page numbers may appear only in the citation of a fact about a person with a death record, because a complete citation needs them. Never record them for a possibly living person. See [privacy-rules.md](reference/privacy-rules.md).
- Never post, publish, or share the tree unless the user explicitly asks, and then only after [share-safely](reference/share-safely.md) redaction.
- Never message, email, or contact relatives or anyone else. If a relative could help, draft the question for the user to send.
- Signing in to any site, free or paid, is the user's step (FamilySearch, for example, needs a free account). Work read-only in a session the user has already signed into, and never type a password or create an account.
- Do not use paid genealogy sites, and do not buy DNA kits or records, without the user's explicit yes. Paid access, once granted, is read-only. Never create, save, attach, or edit records in an online tree (FamilySearch, Ancestry, and the like).
- Use polite rate limits. Wait at least 30 seconds between results pages on sites that throttle. Stop immediately on a 429 or a block page and log it. Do not hammer a site that refused a fetch.

## Photos and letters

Transcribe handwriting line by line. Mark unreadable words `[illegible]`. You may add `[partial: best guess]` only when some letters are visible, and keep that distinct from a clear reading.

Date photographs by format (daguerreotype, ambrotype, tintype, carte de visite, cabinet card, snapshot, border style), clothing and hair, and studio stamps. Give a range and the reasoning, with a confidence label. Identify a place only from visible evidence (a stamp, sign, caption in the user's hand, or a matching identified photo). See [photo-dating.md](reference/photo-dating.md).

## Tools that support the loop

Use these when they will change the next search. They do not replace the sheet.

- **Witness and godparent network.** Index wedding witnesses, baptism sponsors, informants, and recurring neighbors. In small places these are often relatives. [witness-network.md](reference/witness-network.md)
- **Hypothesis records.** Each theory gets evidence for, evidence against, status, and the one record that would settle it. [hypotheses.md](reference/hypotheses.md)
- **Timeline gaps.** For each person, list records that should exist (each census while alive, marriage, death, immigration) and which are still missing. [timeline-gaps.md](reference/timeline-gaps.md)
- **Unresolved persons.** Names from documents that are not yet placed, ranked by how likely they are to be family. [unresolved-persons.md](reference/unresolved-persons.md)
- **Review card.** After a burst of additions or upgrades, walk [review-cards.md](reference/review-cards.md) before treating the pass as done.
- **GEDCOM export.** Only when the user asks. Redact living people first. [gedcom-export.md](reference/gedcom-export.md)

## Updates and pauses

Updates are short and skimmable: new people, confidence upgrades, open brick walls, and the next 1–3 searches. Facts before stories. Link the sheet, log, and any new transcription.

The research log opens with **Where we left off**: date and timezone, whether work is paused, tree size, the open brick walls, and the next searches for each. Refresh it at the end of every pass.

Before a planned break, run the [pre-pause audit](reference/audit-checklist.md): dated backup, sheet and local copy in sync, privacy scrub, every search logged, every image read transcribed, "Where we left off" current.
