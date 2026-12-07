---
title: "Check Numbered Tables After Removing a Row"
description: "Compare the surviving rows and their display numbers against the intended order in every copy readers will use."
date: 2026-12-07 09:00:00 +0700
categories: [ISO, Documentation]
tags: [document-control, tables, verification]
mermaid: true
---

**TL;DR** Removing a row can leave a gap in the number column. Before closing the edit, list the rows that should survive in reading order, then check both their identities and their display numbers in each output.

```mermaid
flowchart TD
  A[Remove a row] --> B[Count the remaining rows]
  B --> C[Count matches even with a gap]
  A --> D[List expected survivors from the earlier copy]
  D --> E[Read row identities in order in each output]
  E --> F[Check the display number beside each row]
```
*A count only checks the total. Reading across each row shows which entry carries the unexpected number.*

## The gap after a deletion

During a document review, a reviewer found that a row had been removed but the rows below it still carried their old numbers. After the correction, the reviewer verified the display order in the DOCX, PDF and HTML copies.

## Why the usual checks miss this

A row count compares totals. The count can be right with a gap in the numbers, with two entries swapped, or with a missing entry replaced by a duplicate. Checking adjacent numbers catches a jump. It still accepts a neatly renumbered list with the wrong entries.

| Check | What to read | Common miss |
|---|---|---|
| Membership | Each expected row and its number of occurrences | A duplicated row takes the place of a missing one. |
| Reading order | The sequence of row identities down the page | Both expected entries appear, but their positions are reversed. |
| Display numbering | The number beside each entry, including the first | Consecutive labels can start at the wrong number. |

## Check each copy

1. Mark the intended deletion on a copy of the earlier table. Save the marked copy so the reviewer can reconstruct which rows should survive.
2. Write down the surviving row identities in their original order. Use a stable key where available. If two rows share a label, add a distinguishing field such as the location. Keep the ordered list with the expected display number beside each entry.
3. Read down the DOCX table with the list beside it. Tick each identity at its expected position and record any missing, repeated or misplaced entry.
4. Compare the number beside each row with the expected display number. Record the row identity and both numbers wherever they differ.
5. Repeat those comparisons on the PDF and HTML separately. Record the copy and page or section for each result. If a correction requires fresh exports, repeat the checks on the copies that will reach the reader.

## How we know it works

In this fictional packing table, the editor removed *Fold sleeve* between *Nest cup* and *Fit lid*. The intended survivors, in order, were *Nest cup*, *Fit lid* and *Seal carton*. Read across to see the same rows before and after the numbering repair.

| Surviving entry | Before repair | After repair |
|---|---:|---:|
| Nest cup | 1 | 1 |
| Fit lid | 3 | 2 |
| Seal carton | 4 | 3 |

The first comparison found the expected identities in order on both sides. Before repair, *Fit lid* carried 3 where 2 was expected. After repair, all three numbers matched. As a second check, exchange *Fit lid* and *Seal carton* while leaving the corrected numbers in place. The count and the numbers still pass. The ordered list catches *Seal carton* in the position reserved for *Fit lid*.

## Where numbering needs a different rule

A display number tells the reader where a row sits. A stable identifier stays with the entry so another record can refer to it. Preserve that identifier when a preceding row disappears. If the numbering scheme reserves a gap, record the reservation and use its expected sequence. For sections that restart, write a separate list for each section.

A merged cell can span several lines belonging to one entry. Establish which cells together identify a logical row before counting it. If the surviving entries cannot be distinguished from the available fields, record the ambiguity and ask the document owner to identify them before marking the comparison complete.

## Portable checklist

- [ ] Mark the deletion on the earlier table.
- [ ] List the expected survivors in order, with a distinguishing key for each.
- [ ] Record the numbering rule, including any restart or reserved gap.
- [ ] Check membership and reading order in each copy.
- [ ] Check the display number beside each entry.
- [ ] Record the result for each format and recheck any replacement copy.

## Related Posts

- [Retemplate controlled forms without changing their content]({% post_url 2026-11-27-retemplate-controlled-forms %})
- [Review a controlled document revision for release]({% post_url 2026-11-22-release-a-controlled-document-revision %})
