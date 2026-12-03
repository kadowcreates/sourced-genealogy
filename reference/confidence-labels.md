# Confidence labels

Every fact in the tree carries one of these four labels. Assign the label to the fact, not to the person as a whole: a birth date may be `confirmed` while a parent's name on the same row is still `family-reported`.

## The four labels

| Label | Use when |
|---|---|
| `confirmed` | A primary record (or a faithful image of one) matches the person on name, date, and place, and ties the fact to someone already in the tree. No unresolved contradiction on that fact. |
| `likely` | Two independent secondary sources agree, or one primary record is a close but incomplete match (for example a census age and birthplace that fit, without a vital record). No serious contradiction. |
| `guess` | One weak, indirect, or incomplete source; a plausible index hit that has not been read as an image; or a candidate that cannot yet be tied by spouse, parents, or place. |
| `family-reported` | The fact comes from the user, a relative, or family papers, and has not yet been supported by an independent record. |

## Upgrade and downgrade

- Never upgrade a label without a record you have opened yourself.
- A family story that later matches a primary record becomes `confirmed` (or `likely` if the record is secondary). The family source stays in the citation as the original lead.
- A `confirmed` or `likely` fact that is contradicted by a better or equally strong source is downgraded and both versions stay in notes until resolved.
- Copies do not count. Two websites, trees, or memorials that repeat the same claim are one source.
- Indexes, abstracts, and database transcripts are secondary until you read the underlying image. A matching image can raise the fact to `confirmed`.

## What is not enough for `confirmed`

- A name and year in an index, with no image and no matching place or relatives.
- A Find a Grave memorial, unsourced user tree, or compiled genealogy, even when several sites agree.
- A DNA hint, ethnicity estimate, or "same surname in the same county" inference.
- An age on a single census, taken alone as a birth year.

## Conflicts

When sources disagree, keep both values in notes, each with its source and label. Prefer the source closer to the event, created by a better-placed informant, as explained in [source-hierarchy.md](source-hierarchy.md). Do not silently choose.
