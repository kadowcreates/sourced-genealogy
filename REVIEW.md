# Adopt / adapt / leave

Read-only review of [mattprusak/autoresearch-genealogy](https://github.com/mattprusak/autoresearch-genealogy) (cloned locally, not forked or modified upstream) against the sourced-genealogy method in this repository.

The other project is a large Claude Code / Obsidian kit: numbered autoresearch prompts, a markdown vault, DNA worksheets, country archive guides, and CI/privacy scripts. This skill is narrower: one people sheet, a dated log, transcriptions, and a small set of optional trackers, with stricter evidence and privacy rules.

Nothing below is a criticism of that project for its own goals. It is a record of what fits this method.

## Adopt

Taken in substance, rewritten to match this skill's storage and labels.

| Idea | Why adopt it |
|---|---|
| Witness and godparent network | Wedding witnesses, baptism sponsors, informants, and recurring neighbors are often relatives in small places and are a practical way to break identity problems. |
| Hypothesis records with a decisive record | Keeps rival theories testable, with evidence for and against, instead of burying them in notes. |
| Timeline-gap analysis | Lists records that should exist (each census, marriage, death, immigration) and which are still missing, so the next search is systematic. |
| Unresolved-persons list | Captures names in *your* documents that are not yet placed, ranked by how likely they are to be family. |
| GEDCOM export guidance | The usual interchange format for a later login-protected family site. |
| Share-safely redaction | A concrete pre-share checklist: living people, identifiers, screenshots, and a manual re-open of the file. |
| Source hierarchy and information freshness | Primary vs secondary vs leads; informant and time-since-event matter as much as the form of the document. |
| Review cards | A short second pass after additions, audits, sweeps, or exports, with explicit red flags. |
| Archive-by-country idea | A regional starting map is more useful than a generic "search the web" instruction. |
| Logging negative results | Prevents repeating the same fruitless search. Already part of this method; their template shape is useful. |
| Same-name fallacy and independent-sources warning | Two trees copying one claim are one source; a shared name and year is not a merge. |

## Adapt

Kept the purpose, changed the rule, the storage, or the scope.

| Idea | What changed and why |
|---|---|
| Confidence tiers (Strong / Moderate / Speculative) | Replaced with four labels: `confirmed`, `likely`, `guess`, `family-reported`. `confirmed` requires primary information from an original source (or its image) matching name, date, and place — stricter than "one primary source" or "two sources agree." |
| "Avoid exact birth dates for living people even in a private tree" | A private tree may hold living-person dates if the owner wants that (common practice). The *default sheet* still shows living people as name and relationship only; a separate private store holds details. Identifier numbers and current addresses are never stored. |
| Markdown vault of person files | Default workspace is one spreadsheet row per person, plus a log and a transcriptions document. Easier to audit and to back up as a dated copy. |
| "At least two independent sources before a claim is established" | Not the test for `confirmed`. Two independent sources, at least one derivative or secondary, can support `likely`. A single original source with matching primary information can be `confirmed`. User trees never count toward either. |
| Find a Grave sweep as a workstream | Allowed only as a lead-gathering pass. Memorials do not prove facts or justify merges, and plot numbers stay out of the sheet. |
| Interview-a-relative workflow | The researcher never contacts relatives. Questions are drafted for the user to send. |
| Country archive guides | Rewritten short, with free sources first and paid sources marked as needing an explicit yes. Added Luxembourg, Czech lands / Porta fontium, Wisconsin, China treaty ports, and New Zealand; kept only brief pointers for Germany, England and Wales, Poland, the US in general, and Australia. |
| Privacy / share mode | Combined with a harder never-record list (SSN, alien and passport numbers, current addresses, plot numbers; certificate and registration numbers only in citations for people with a death record) and a ban on posting the tree unless the user asks. |
| Review cards and "before you add an ancestor" | Rewritten against this skill's labels, the never-merge rule, and withdrawn-candidate rows that are marked, not deleted. |
| GEDCOM privacy | Export only on request; living people omitted or reduced to name and relationship; labels and sources carried into notes. |
| Autoresearch loop (goal / metric / iterations) | Replaced with: keep digging autonomously through the next planned searches, log as you go, and run a pre-pause audit rather than a numeric "minimize open gaps" target. |
| Image-archive deep dive and OCR notes | Folded into the transcription template and photo-dating guide, without a separate OCR pipeline. |

## Leave

Not included in this skill, on purpose.

| Idea | Why leave it out |
|---|---|
| DNA chromosome analysis, genetic profile, and chromosome-painting worksheets | DNA is out of scope unless the user explicitly approves a kit or a paid test. Ethnicity estimates are not used, and this method does not infer ethnicity. |
| Obsidian dependence, vault frontmatter, and shard-file conventions | The method should work in a spreadsheet and ordinary documents. A folder of notes is optional, not required. |
| Claude Code `/autoresearch` prompt format and iteration metrics | Tool-specific and aimed at a different loop. The skill is written for any careful assistant (or a human). |
| GitHub triage lane, issue templates, vault validators, and CI scripts | Useful for maintaining a large public kit; out of scope for a concise method skill. |
| Beginner pack / prompt-picker / first-week UX for a multi-prompt kit | This repo is one skill plus short reference files, not a guided product with twelve numbered prompts. |
| Oral-history protocol that has the researcher conduct interviews | Conflicts with "draft only; the user sends." |
| Treating user trees, Geni, or memorial agreement as evidence tiers | Conflicts with "leads only." |
| Built-in ethnicity or nationality assignment from DNA or surnames | Conflicts with "do not infer ethnicity." |
| Norwegian bygdebok and colonial-America prompts as first-class workflows | Valuable in those domains; not part of the core method. A future regional note can be added if needed. |
| Fixtures, golden runs, and a synthetic walkthrough vault | Helpful for their prompt-runner; omitted to keep this repository small. Can be added later with fictional names only. |
| Copying their archive-guide text verbatim | Their guides are MIT-licensed and good, but this skill keeps short original summaries and a different access policy (paid = explicit yes, read-only). |

## Publishing notes

The owner chose the name `sourced-genealogy`, a public repository, and the MIT License (copyright 2026, named in the LICENSE file). Fictional worked examples and contributing notes can still be added in a later revision.
