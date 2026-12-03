# People sheet schema

One workbook, one row per person, including withdrawn candidates. Edit in place. Check existing rows before adding anyone.

Default tab title: `People`. Add optional tabs for witnesses, hypotheses, timeline gaps, and unresolved persons rather than widening this table past what you will actually maintain.

## Columns

| Column | Contents |
|---|---|
| `id` | Stable integer, unique in this sheet. Never reuse an id, even after a withdrawal. |
| `name` | Full name as used in the tree, with attested variants in notes. For living people: name only. |
| `birth` | Date or year, plus place if known, each fact labeled in `confidence` or notes. Leave blank for living people in the default sheet. |
| `death` | Date or year, plus place if known. Blank if living or unknown. |
| `places` | Principal places of residence or origin for deceased people. No current addresses, streets, house numbers, or postal codes. |
| `parents` | Names and ids of father and mother, or `unknown`. |
| `spouse` | Name and id, or `unknown`. Note later spouses in this column or in notes, with sources. |
| `sources` | Links or file citations for the facts on the row. One clear citation per source; indexes and images listed separately when both exist. |
| `confidence` | The governing label for the identity of this row (`confirmed`, `likely`, `guess`, `family-reported`), with per-fact exceptions called out in notes. |
| `notes` | Conflicts, withdrawn-candidate reasons, occupations, achievements, and pointers to transcriptions or hypotheses. No forbidden identifiers (see [privacy-rules.md](privacy-rules.md)). |

Optional extra columns, if kept short: `sex`, `marriage`, `occupation`, `status` (`active` / `withdrawn`), `line`.

## Conventions

- Dates: write what the source supports (`12 Mar 1851`, `Mar 1851`, `1851`, `about 1851`, `before 1911`, `between 1851 and 1861`). Do not invent a day.
- Places: specific to general (`Midford, County, England`). Use the historical jurisdiction the record names, and note a modern equivalent only if needed to find archives.
- Living people: `name` and relationship (`parents`, `spouse`, and maybe a `status` of `living`). Other biographical cells stay empty; details go to the private store.
- Withdrawn rows: keep the id and name, set `status` to `withdrawn` (or start `notes` with `Withdrawn:`), and record why, with sources. Do not delete.
- New rows: next unused id. Never overwrite a different person.

## Before each pass

Make a dated backup copy of the workbook. Work on the live sheet, not the backup.
