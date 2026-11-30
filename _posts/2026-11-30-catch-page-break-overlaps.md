---
title: "Catch Page-Break Overlaps Before a Report Change Ships"
date: 2026-11-30 09:00:00 +0700
description: "Render the same report fixtures before and after a change to catch page layout defects and regressions in related reports."
categories: [System, Engineering]
tags: [qa, regression-testing, pdf, reports]
mermaid: true
---

> **TL;DR** — A short report can print the right total while a longer table runs into the totals block. Text extraction can still find the amount because it reads text from the PDF even where the page is hard to read. Render the same short and multipage fixtures before and after the change on a representative copy, and check the rendered pages where the table breaks.

```mermaid
flowchart TB
  A["Report change"] --> B["Render only a short fixture"]
  B --> C["Amounts match"]
  C --> D["Long-case overlap escapes review"]
  A --> E["Render short and multipage fixtures before and after"]
  E --> F["Compare values and inspect page breaks"]
  F --> G["Flag overlap and check related reports"]
```

_A short fixture checks the values. The before-and-after path adds the pages where the table and totals can collide._

## The totals that landed on the table

During QA on a representative copy of the database, a short billing fixture printed the expected amounts and the amount in words. The multipage fixture exposed a layout defect. The table overlapped the totals. The short output had room for both blocks.

## Why the usual checks miss this

A short fixture exercises the calculation and the first page with space to spare. It never tests what happens when the table consumes the area that the totals block needs. A PDF can contain all the expected strings even when two text blocks draw over the same area. Checking the page count will catch a missing continuation page, but it will miss an overlap on a page that still exists.

An automated suite adds a different kind of evidence. A setup error can prevent it from creating the records it needs. Check whether the report assertions actually ran before relying on the suite result to describe the PDF.

| Case | Evidence to inspect | Common miss |
|---|---|---|
| Short report | Expected amounts, required fields and the rendered first page | Treating the short case as evidence about pagination |
| Multipage report | Last rows before the break, headings on the next page and the space around the totals | Reading extracted values while the printed values overlap |
| Related report with shared layout | Same-input page count, text and rendered images before and after | Reviewing only the report named in the change |
| Test stops during setup | Setup error and the list of assertions that ran | Crediting a report check that never started |

## Run the comparison

1. **Record the rendering baseline.** Use an isolated representative copy and record the report revision, renderer, fonts, page size and locale. Differences in font metrics or paper size can move a row to another page. Keep the baseline settings and any known differences from the target.
2. **Freeze the fixture set.** Pick a short case, one that crosses a page break, and a related report that shares the layout if there is one. Keep the fixture records and the expected values and page behavior for each case. Include wrapped descriptions if they can push a row across the break.
3. **Render the baseline.** Save the PDFs and the execution log before applying the change. Mark existing defects by page and record setup failures separately so the next run starts from a known result.
4. **Render the candidate with the same inputs.** Save the candidate revision and its PDFs and execution log. Keep the settings fixed so a change in pagination can be investigated against the same rendering conditions.
5. **Inspect the page boundaries.** Compare the values and the page count, then open the rendered pages around the break. Look for a missing row or heading, a clipped field, or a totals block that touches the last row. Keep page references and before-and-after crops for any finding.
6. **Record a result for each case.** Note the expected differences, any unexplained changes and any checks that stopped before reaching their assertions. Tie each result to the tested revision and fixture so reviewers can see what the run covered.

## How we know it works

The following example is fictional. It uses 24 invented invoice lines at 10 units each, with 12 lines on each page. A small PDF generator prints the headings on both pages and draws the total of 240 on page 2. For each render, the check extracts the words and tests whether the bounding box around the total and its amount intersects a table word on that page.

In the **before** render, the total sat at the same height as the last row. The position check failed. In the **corrected** render, moving only the total lower on the page cleared the overlap and the position check passed. Restoring its original position made the same check fail again. All three PDFs had two pages and identical extracted words and values. The original and reverted PDFs were identical byte for byte.

## Limits

The fictional check detects intersecting text boxes in one layout. It does not evaluate image overlap, reading order or whether the report uses the intended business rules. A person still needs to inspect those parts of the output. If the renderer or fonts differ from the target, repeat the relevant cases under target conditions before using the results for a release decision. Business acceptance and deployment each need their own evidence.

## Portable checklist

- [ ] Record the report revision and rendering settings.
- [ ] Freeze short and multipage fixtures with expected results.
- [ ] Save baseline PDFs and note any setup failures.
- [ ] Render the same cases with the candidate revision.
- [ ] Inspect page breaks and totals, and compare any related report.
- [ ] Remove and restore the correction in a controlled test to verify detection.
- [ ] Keep the output, page references and result for every case.

## Related Posts

- [Requirements to Verification]({% post_url 2026-09-29-requirements-to-verification-traceability %}) for mapping a requirement to the evidence that answers it.
- [The Empty Sync That Wiped the Dashboard]({% post_url 2026-06-29-empty-sync-wipes-data %}) for distinguishing a failed execution from an apparently valid result.
