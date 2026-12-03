# Timeline-gap analysis

For a person with a usable birth and death (or emigration) range, list the records that should usually exist, then mark which ones you already have. Work the gaps; do not invent events to fill them.

Some records were never created, were destroyed, or are not online. A gap is a search plan, not a failure.

## Expected records (adjust by country)

- Birth registration or baptism near the stated birth
- Marriage record(s) in the right jurisdiction and window
- Each census (or local population register, directory, or tax list) taken while the person was in that country
- Military records if age and era make service plausible
- Passenger lists and naturalization if the person migrated
- Death registration, burial, probate, or obituary near the stated death
- Land or tax records if the person likely owned or rented property

## Tracker

One row per expected record, not one row per person.

| Person (id) | Expected record | Date range | Jurisdiction | Status | Source if found | Notes |
|---|---|---|---|---|---|---|
|  |  |  |  | open / found / not applicable / not found |  |  |

Status meanings:

- `open`: a record should be searched or an image is still unread
- `found`: cited on the person row and transcribed
- `not applicable`: the person was not in that place or not in that population (for example, died before that census)
- `not found`: a reasonable search was logged and returned nothing

## Priority

Search first the gaps that are most likely to be findable and that would settle an open hypothesis or a weakly sourced identity: a census already taken in a well-indexed place, a civil registration in a period that exists, a probate after a known death. Log negatives. Do not fill an `open` gap with a `guess` presented as found.
