# GEDCOM export

GEDCOM 5.5.1 (`.ged`) is the usual way to move a tree into other genealogy software or a later login-protected family site. GEDCOM 7.0 (FamilySearch, 2021) is the current standard, but more programs still import 5.5.1 reliably. Use 7.0 only when the receiving program says it reads it. Export only when the user asks. Redact first.

## Before you export

Follow [share-safely.md](share-safely.md) and [privacy-rules.md](privacy-rules.md).

- Living or possibly living people: omit them, or include them as a name (or `Living`) and relationship only, with no dates, places, or notes.
- Strip Social Security, alien, and passport numbers; certificate, registration, entry, and volume/page numbers for possibly living people (keep them in `SOUR` citations for people with a death record); current addresses; phone numbers; emails; and plot numbers from every record, including `NOTE`, `SOUR`, media paths, and the submitter block.
- Re-open the file and search for living names, modern dates, `@`, phone patterns, and street words before handing it over.

## Minimal valid shape

```
0 HEAD
1 SOUR Sourced-genealogy-research
1 GEDC
2 VERS 5.5.1
2 FORM LINEAGE-LINKED
1 CHAR UTF-8

0 @I1@ INDI
1 NAME Given /Surname/
1 SEX M
1 BIRT
2 DATE 10 MAY 1866
2 PLAC Town, County, State, Country
1 DEAT
2 DATE 12 DEC 1950
2 PLAC Town, State, Country
1 FAMS @F1@
1 FAMC @F2@
1 SOUR [citation]
1 NOTE Confidence: confirmed. [brief notes]

0 @F1@ FAM
1 HUSB @I1@
1 WIFE @I2@
1 CHIL @I3@
1 MARR
2 DATE 15 JUN 1911
2 PLAC Town, State, Country

0 TRLR
```

## Conventions

- Dates: `DD MMM YYYY` (English month abbreviations). Use `ABT`, `BEF`, `AFT`, or `BET … AND …` when the sheet uses a range.
- Places: specific to general, comma-separated.
- Surnames in slashes in `NAME`.
- Map sheet ids to GEDCOM ids in a stable way (`id` 17 → `@I17@`) and do not reuse withdrawn ids. You may omit withdrawn candidates, or include them with a `NOTE` that they were ruled out.
- Carry sources and confidence into `SOUR` and `NOTE`. Do not drop labels on export.

## Validation

- Every `INDI` has a `NAME`.
- Every `FAM` has a `HUSB` or `WIFE`.
- Every `CHIL`, `FAMS`, and `FAMC` pointer points at a record that exists.
- No person is their own ancestor.
- The file is UTF-8 and ends with `0 TRLR`.
- A test import into a free program (for example Gramps) shows the expected people and relationships.
