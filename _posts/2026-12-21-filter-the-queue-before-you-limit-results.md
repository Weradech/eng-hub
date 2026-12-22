---
title: "Filter the Queue Before You Limit Results"
date: 2026-12-21 12:00:00 +0700
categories: [System, Data-Integrity]
tags: [sql, pagination, data-quality]
description: "Use newer rows from another category to check that a queue returns the latest matching rows in a stable order."
mermaid: true
---

> **TL;DR** A category page can look empty when a shared queue takes its newest rows before applying the category filter. Filter the full candidate set, order the matches with a unique tie-breaker, then take the page. Test the order of those steps by adding enough newer items from another category to fill the page.

```mermaid
flowchart TD
    Queue[Shared queue] --> Global[Take the newest three overall]
    Global --> Late[Keep Drawing items from those three]
    Late --> Empty[Empty page]
    Queue --> Early[Keep all Drawing items]
    Early --> Ranked[Sort by time and item number]
    Ranked --> Page[Take the newest three matches]
```

_The same fictional queue produces an empty page when newer Label items fill all three slots before the Drawing filter runs._

## The morning the Drawing queue looks empty

Imagine an engineering work queue with Drawing and Label items. The Drawing view is meant to show the three most recent Drawing items. Four are waiting, but three Label items arrived after them. A view that reads the latest three items across the queue and then keeps only Drawing items will show a blank list. The older Drawing items never reach the filter.

## Why the usual checks miss this

A test that inserts only Drawing items will see the same page with either query. A check that every displayed row belongs to Drawing will also pass when the result is empty. Compare the complete ordered list of item numbers with an expected list derived from the fixture. That checks which rows made the page as well as their category.

| Queue state | Expected Drawing page | Common miss |
|---|---|---|
| Three newer Label items are ahead of four Drawing items | Three Drawing items | Counting only the rows left after a shared page is filtered |
| Two Drawing items share a time at the page boundary | The higher item number takes the last slot | Comparing a set and overlooking the tie rule |
| One Drawing item exists | One item | Expecting every page to be full |
| Only Label items exist | Empty | Treating every empty page as a query defect |

## Verify the first page

1. Write the page rule. Record the category, page size, sort direction and unique tie-breaker so the expected page can be calculated from the seed rows.
2. Seed more matching rows than the page can hold. Put two matches at the same time around the last slot and record both item numbers so the tie has a visible effect.
3. Seed enough newer rows from another category to fill a page. Keep the seed rows with the test so a reviewer can see which items would occupy the shared page.
4. Run the query used to fill the view. Capture the returned item numbers in order and compare them with the expected list.
5. Run the same comparison against a query that takes the shared page first. Keep the mismatch beside the passing result so a reviewer can see that the fixture detects the ordering error.
6. Reduce the matching rows to one, then to zero. Keep both responses so a short page and a genuine empty page have separate expected results.

## How we know it works

This fixture uses fictional item numbers and same-day times. `item_no` is unique. The newest time sorts first, and the higher item number sorts first when times match. Run the setup and first query in an empty SQL session that supports `LIMIT`, then run the second query against the same rows.

```sql
CREATE TABLE work_queue (
    item_no INTEGER PRIMARY KEY,
    category TEXT NOT NULL,
    created_at TEXT NOT NULL
);

INSERT INTO work_queue (item_no, category, created_at) VALUES
    (1, 'Drawing', '09:00'),
    (2, 'Drawing', '09:00'),
    (3, 'Drawing', '09:05'),
    (4, 'Drawing', '09:10'),
    (5, 'Label',   '09:15'),
    (6, 'Label',   '09:20'),
    (7, 'Label',   '09:25');

SELECT item_no
FROM work_queue
WHERE category = 'Drawing'
ORDER BY created_at DESC, item_no DESC
LIMIT 3;
```

The filter-first query returned `[4, 3, 2]`. Item 2 took the last slot ahead of item 1. The negative control below returned `[]` and failed the same expected-list comparison. Running the filter-first query again on the original fixture returned `[4, 3, 2]` and passed.

```sql
SELECT item_no
FROM (
    SELECT item_no, category, created_at
    FROM work_queue
    ORDER BY created_at DESC, item_no DESC
    LIMIT 3
) AS shared_page
WHERE category = 'Drawing'
ORDER BY created_at DESC, item_no DESC;
```

Keeping only item 4 among the Drawing rows returned `[4]` with the filter-first query. Removing the remaining Drawing item returned `[]`. In both cases the Label rows stayed in the queue.

## Limits of the check

The fixture verifies first-page selection against a fixed set of rows. The fixture stores same-day times as fixed-width HH:MM text, which sorts correctly. In a real table, sort on a timestamp column, because text in mixed formats or time zones can sort out of order. If the view has a next-page cursor, test it across a timestamp tie using the same two sort fields. A unique tie-breaker fixes the order for a given set of rows. Inserts or edits between page requests can still change the set, so test those separately if the view promises consistent navigation while the queue changes.

## Checklist

- [ ] State the category, sort order and page size.
- [ ] Use a unique tie-breaker and seed a tie at the last slot.
- [ ] Fill a shared page with newer rows from another category.
- [ ] Compare the full ordered result with the expected item numbers.
- [ ] Check that taking the shared page first fails that same comparison.
- [ ] Keep separate expected results for short and genuinely empty pages.

## Related posts

- [Define the source and exclusions for a production report]({% post_url 2026-06-29-mes-live-production-report %}).
- [Check which records support a warehouse handoff claim]({% post_url 2026-12-14-verify-inspection-evidence-at-a-warehouse-handoff %}).
