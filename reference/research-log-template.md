# Research log template

A running document next to the people sheet. Negative results belong here. They prevent repeated dead ends.

Use the user's timezone for every date and time, and label the timezone.

## Opening section (keep at the top)

Refresh this at the end of every pass and before every pause.

```text
# Family tree — Research log

## Where we left off (DATE, TIMEZONE)

Status: active | paused until the user says go
Tree size: N people (last sheet row …)
Rules in force: every fact sourced and labeled; online trees read-only; living people name-and-relationship only on the sheet.

Open brick walls and the next 1–3 searches for each (do not start these if work is paused):

1. [Person, id] — [what is unknown].
   (i) [next search]
   (ii) [search after that]
   (iii) [search after that]

2. …
```

## Search entries (newest first, under the opening section)

```text
## YYYY-MM-DD — [Archive or collection]

### [Person or question]

- Query: [exact terms, filters, and date range]
- Source: [site, collection name, and URL or citation]
- Results: [what was found, or "no results"]
- Implication: [what this supports, rules out, or leaves open]
- Sheet / transcriptions: [ids updated, or "no change"]
- Next step: [the following search, or done]
```

Log blocked or throttled requests (`429`, a captcha, a refused fetch) so the next pass does not immediately retry.

## Conventions

- One entry per distinct search, not one entry per day.
- Quote names and spellings as searched, including variants tried.
- If a promising hit was not the right person, say why and leave that candidate withdrawable in the sheet.
- Do not put living-person dates, current addresses, or forbidden identifiers in the log. Point to the private store instead.
