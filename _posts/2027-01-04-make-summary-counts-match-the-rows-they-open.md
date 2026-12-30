---
title: "Make Summary Counts Match the Rows They Open"
description: "Check that each summary bucket opens the same equipment rows it counted at a fixed snapshot."
date: 2027-01-04 12:00:00 +0700
categories: [System, Data-Integrity]
tags: [reports, data-quality, verification]
mermaid: true
---

> **TL;DR** A count and the list it opens can agree in size while sending someone to the wrong equipment. Use the same snapshot, filter, and grouping field for both views, then compare the sorted row IDs in each bucket, including the bucket for missing values.

```mermaid
flowchart TB
    S["One checkout snapshot"]
    S --> A["Active rows by current storage area"]
    A --> B["Bench: 2 counted from E1 and E2"]
    S --> C["Active rows by planned destination"]
    C --> D["Wrong list: E2 and E3"]
    A --> E["Matching list: E1 and E2"]
```

*The Bench summary uses current storage. Opening it through planned destination swaps one row while keeping the count at two.*

## The Bench list that names the wrong equipment

In this fictional checkout desk, a technician clicks **Bench (2)** to collect equipment from the bench before closing. The list shows two IDs. One belongs to equipment still in the cabinet, and one item already on the bench is missing from the list.

The summary grouped equipment by its current storage area. The list used the planned destination. Both fields can contain "Bench," but the summary label means where the equipment is now. Each row represents one piece of equipment. Active equipment is ready to collect today. Reserved equipment is held for later checkout and excluded from the summary.

## Why the usual checks miss this

A count check compares the summary number with the number of rows returned by the list. It would pass for Bench even when E1 goes missing and E3 takes its place. In this fixture, Cabinet has the same problem in reverse. Even comparing the complete set of active IDs across all buckets would pass for the wrong-field case because both paths still include the same active equipment. The check has to keep the bucket key attached to each ID.

The rule for this view is one bucket per active row. Both paths interpret a missing current area as "Unassigned." A different status filter on the detail view can add or drop an ID even when both paths use the right grouping field. If the list omits missing areas, the Unassigned bucket can disappear from the detail results while the summary still counts it.

| Detail rule at the same snapshot | Bench target | Bench list | What the comparison catches |
| --- | --- | --- | --- |
| Match current area and active status | E1, E2 | E1, E2 | Bench count and membership agree |
| Match planned destination | E1, E2 | E2, E3 | Sizes agree. E1 is missing and E3 is extra |
| Include reserved equipment as well | E1, E2 | E1, E2, E5 | The detail filter adds E5 |
| Omit rows without a current area | E1, E2 | E1, E2 | Bench still passes. Unassigned loses E4 |

## Verify each bucket against the opened list

1. Freeze one snapshot for both reads so that a move between them cannot account for a difference. Save the snapshot reference and the filter values.
2. Write down the grouping field, the row key, and the missing-value rule. Save these with the fixture so a reviewer can check what "Bench" and "Unassigned" mean.
3. Capture the displayed count and the contributing IDs for each summary bucket. Save one count and sorted ID list per bucket.
4. Open each bucket under the same filter. Save the detail IDs across all pages and the effective filter of each request. A page length only describes the rows on that page.
5. Compare the displayed count, the complete detail row count, and the sorted ID lists for each bucket. Keep duplicate IDs in the comparison so a repeated row cannot silently disappear. Save missing and extra IDs. If the detail view can enumerate its bucket keys, compare the keys from both sides and record any bucket that exists on only one side.

## How we know it works

The example uses a frozen, invented checkout list. A literal `null` represents a missing area. The script checks the summary against hand-written buckets, runs five cases in both input orders, and compares the per-bucket results. Both paths sort their IDs and retain duplicates. Save the block as `check-checkout.js` and run `node check-checkout.js`.

```javascript
const assert = require("node:assert/strict");
const { isDeepStrictEqual } = require("node:util");

const rows = [
  { id: "E1", status: "active", area: "Bench", destination: "Cabinet" },
  { id: "E2", status: "active", area: "Bench", destination: "Bench" },
  { id: "E3", status: "active", area: "Cabinet", destination: "Bench" },
  { id: "E4", status: "active", area: null, destination: null },
  { id: "E5", status: "reserved", area: "Bench", destination: "Bench" }
];
const areaKey = value => value === null ? "Unassigned" : value;
const expectedSummary = {
  Bench: ["E1", "E2"], Cabinet: ["E3"], Unassigned: ["E4"]
};

function summarize(input) {
  const summary = new Map();
  for (const row of input) {
    if (row.status !== "active") continue;
    const key = areaKey(row.area);
    if (!summary.has(key)) summary.set(key, []);
    summary.get(key).push(row.id);
  }
  return Object.fromEntries(
    [...summary.keys()].sort().map(key => [key, summary.get(key).sort()])
  );
}

function openList(input, bucket, field, includeReserved, omitMissing) {
  return input
    .filter(row => includeReserved || row.status === "active")
    .filter(row => !omitMissing || row[field] !== null)
    .filter(row => areaKey(row[field]) === bucket)
    .map(row => row.id)
    .sort();
}

const checks = [
  ["baseline", "area", false, false, [true, true]],
  ["wrong field", "destination", false, false, [true, false]],
  ["filter mismatch", "area", true, false, [false, false]],
  ["missing area omitted", "area", false, true, [false, false]],
  ["restored", "area", false, false, [true, true]]
];

function runChecks(input, order) {
  const summary = summarize(input);
  assert.deepEqual(summary, expectedSummary, order);
  return checks.map(([name, field, includeReserved, omitMissing, expected]) => {
    const comparisons = Object.entries(summary).map(([bucket, counted]) => {
      const opened = openList(input, bucket, field, includeReserved, omitMissing);
      return {
        bucket, counted, opened,
        countMatches: counted.length === opened.length,
        idsMatch: isDeepStrictEqual(counted, opened)
      };
    });
    const actual = [
      comparisons.every(row => row.countMatches),
      comparisons.every(row => row.idsMatch)
    ];
    assert.deepEqual(actual, expected, `${order}: ${name}`);
    const result = { name, expected, actual, comparisons };
    console.log(JSON.stringify({ order, ...result }));
    return result;
  });
}

const original = runChecks(rows, "original");
const reversed = runChecks([...rows].reverse(), "reversed");
assert.deepEqual(reversed, original, "Input order changed the bucket results");
```

| Run | Expected overall result asserted by the script | Observed by summary bucket in both input orders |
| --- | --- | --- |
| Baseline | All counts and IDs agree | All counts and IDs agree |
| Wrong field | All counts agree. At least one ID list differs | All counts agree. IDs differ in Bench and Cabinet |
| Filter mismatch | At least one count and one ID list differ | Count and IDs differ in Bench only |
| Missing area omitted | At least one count and one ID list differ | Count and IDs differ in Unassigned only |
| Restored | All counts and IDs agree | All counts and IDs agree |

In the wrong-field run, Bench opens E2 and E3. Cabinet opens E1. Unassigned still opens E4. Selecting current area again restores all three buckets.

## Limits of the check

The script opens only the buckets emitted by the summary and reads each list in full. It cannot detect a detail-only bucket. The checklist also compares keys on both sides when the detail view can enumerate its buckets independently. The displayed fixture covers literal `null` as the missing-area value and has no duplicate IDs, paging, live updates, or separate caches. Where a live summary and list can read different snapshots, verify the timing rule separately and record the snapshot used by each response. A report that counts loan events also needs an event ID as its row key. An equipment ID alone can collapse repeated checkouts of the same item.

## Portable checklist

- Capture the snapshot reference on both responses.
- Record the row key and the exact field behind each bucket label.
- Apply the same status filter and missing-value rule.
- Capture the IDs that contribute to each displayed count.
- Collect all detail pages and compare counts and sorted IDs within each bucket.
- Compare the bucket keys from both sides when the detail view can enumerate its keys independently.
- Swap in a plausible wrong field and check that the test fails even when counts match.
- Restore the intended field and keep the passing output beside the failed comparison.

## Related posts

- [Build a production report from a controlled data snapshot]({% post_url 2026-06-29-mes-live-production-report %})
- [Recheck a reconciliation alert before acting on the variance]({% post_url 2026-06-13-reconciliation-without-false-alarms %})
- [Filter a queue before limiting results]({% post_url 2026-12-21-filter-the-queue-before-you-limit-results %})
