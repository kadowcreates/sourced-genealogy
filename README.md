# Sourced genealogy research

A reusable skill for building a family tree that can be trusted. It encodes a simple working method: every fact has a source and a confidence label; people are never merged on a name alone; living people are protected; and research is logged, including the searches that found nothing.

The skill is written for an AI research assistant, but a human researcher can follow the same rules with the templates in `reference/`.

It is **generic**. It contains no family names, personal data, or private file links. Fill in your own sheet, log, and archive list when you use it.

## Who this is for

Anyone who wants to trace a family backward from known relatives, then bring each branch forward to the present, without turning hints and family memory into unsourced facts.

## What's in this repository

| Path | What it is |
|---|---|
| [SKILL.md](SKILL.md) | The method: workspace, research loop, evidence and identity rules, privacy, photos, supporting tools, and how to pause cleanly. |
| [reference/confidence-labels.md](reference/confidence-labels.md) | `confirmed`, `likely`, `guess`, and `family-reported`. |
| [reference/privacy-rules.md](reference/privacy-rules.md) | The 100-year rule, what never to record, and how living people appear on the sheet. |
| [reference/sheet-schema.md](reference/sheet-schema.md) | One row per person: columns and conventions. |
| [reference/research-log-template.md](reference/research-log-template.md) | Dated log entries and the "Where we left off" section. |
| [reference/transcription-template.md](reference/transcription-template.md) | Line-by-line transcription, including `[illegible]`. |
| [reference/audit-checklist.md](reference/audit-checklist.md) | Pre-pause backup, sync, privacy, log, and transcription check. |
| [reference/sources-by-region.md](reference/sources-by-region.md) | Free starting points, including Luxembourg, Czech / Porta fontium, Wisconsin, China treaty ports, and New Zealand. |
| [reference/source-hierarchy.md](reference/source-hierarchy.md) | Standard terms (original, derivative, and authored sources; primary and secondary information; direct, indirect, and negative evidence), the Genealogical Proof Standard, freshness, and independence. |
| [reference/witness-network.md](reference/witness-network.md) | Witnesses, godparents, informants, and recurring neighbors. |
| [reference/hypotheses.md](reference/hypotheses.md) | Testable theories with a decisive record. |
| [reference/timeline-gaps.md](reference/timeline-gaps.md) | Expected records that have not been found. |
| [reference/unresolved-persons.md](reference/unresolved-persons.md) | Names in documents not yet placed in the tree. |
| [reference/gedcom-export.md](reference/gedcom-export.md) | GEDCOM 5.5.1 export after redaction. |
| [reference/share-safely.md](reference/share-safely.md) | Redaction before any share or export. |
| [reference/review-cards.md](reference/review-cards.md) | A second-pass check after a research burst. |
| [reference/photo-dating.md](reference/photo-dating.md) | Dating photographs by format, clothing, and studio stamp. |
| [REVIEW.md](REVIEW.md) | What was adopted, adapted, or left out from [autoresearch-genealogy](https://github.com/mattprusak/autoresearch-genealogy). |

## How to use it

1. Copy `SKILL.md` and the `reference/` folder into your assistant's skill or project folder (or work from this repository).
2. Create a people sheet from [reference/sheet-schema.md](reference/sheet-schema.md), plus a research log, a transcriptions document, a private store for living-person details, and a place for dated backups.
3. Enter seed facts from the family, labeled `family-reported`.
4. Follow the research loop in `SKILL.md`: one generation backward at a time, then branches forward; every fact sourced and labeled; negatives logged.
5. Before a break, run [reference/audit-checklist.md](reference/audit-checklist.md).

Do not publish a tree, contact relatives, or use paid sites or DNA unless you have decided to do so. The skill assumes the conservative defaults in [reference/privacy-rules.md](reference/privacy-rules.md).

## Defaults that differ from some other kits

- Four confidence labels, including `family-reported`. `confirmed` needs primary information from an original source (or its image) that matches name, date, and place, or a conclusion that meets the Genealogical Proof Standard — not merely "two sources agree."
- A spreadsheet row per person, not a folder of per-person notes. Optional network, hypothesis, gap, and unresolved lists sit beside the sheet.
- User trees and memorial sites are leads only.
- Paid research sites, once permitted, are read-only. Online trees are never edited.
- The default sheet shows living people as name and relationship only. A private tree may keep living-person dates if you want that; identifier numbers and current addresses stay out either way.
- Relatives are not contacted by the researcher. Questions are drafted for you to send.
- DNA analysis is out of scope unless you explicitly add it later.

## License and attribution

This repository is released under the [MIT License](LICENSE). Copyright (c) 2026 Jason Kadow.

Ideas adapted from [mattprusak/autoresearch-genealogy](https://github.com/mattprusak/autoresearch-genealogy) (MIT License, Copyright (c) 2026 Matt Prusak) are rewritten here in a different structure and wording. That project is not affiliated with this one. If you copy substantial text from it, include its copyright notice as the MIT License requires.
