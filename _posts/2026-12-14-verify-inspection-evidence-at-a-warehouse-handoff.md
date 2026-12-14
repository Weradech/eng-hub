---
title: "Verify Inspection Evidence at a Warehouse Handoff"
date: 2026-12-14 12:00:00 +0700
categories: [Manufacturing, Quality]
tags: [warehouse, inspection, traceability, evidence]
description: "Use movement and inspection records to report which warehouse handoff steps the evidence supports."
mermaid: true
---

> **TL;DR** Read a warehouse movement record in the direction it records. Before reporting an inspection, find a completed result for the same lot, site, step and handoff, then check what it covered. Without a matching completed result, report the inspection outcome as unverified in the records reviewed.

```mermaid
flowchart TD
    Move[Warehouse movement record] --> Route[Record the movement direction and status]
    Move -.->|Unsupported shortcut| Claim[Report an inspection from the movement alone]
    Route --> Check{Completed result for this lot, site, step and handoff?}
    Check -->|Matching completed result| Result[Report the recorded result for the covered material]
    Check -->|No matching completed result| Gap[Record inspection evidence as unverified]
```

_The dotted path skips the inspection record. The solid path preserves the movement finding and checks the inspection claim separately._

## The handoff in the report

During an operations review, a report row raised a question about whether material was tested at a warehouse. The reviewed record was for a completed outbound shipment and listed the warehouse as its source location. That put the warehouse on the recorded route for that shipment leg. Receipt and through-movement were outside the scope of that observation. Inspection at the warehouse remained unverified in the records reviewed.

## Why the usual checks miss this

A movement reconciliation can match a lot to a recorded source or destination and confirm a movement status. A shipment destination expresses where the shipment was directed. A receipt confirms arrival as recorded at that site. The same lot can appear in both records, so check the event type before treating a destination as a receipt. Carrying a completed movement status into an inspection column gives it a meaning the transaction never recorded.

Looking up an inspection by lot alone leaves a second gap. The result can belong to another site, a different operation at the same site, or an earlier handoff of the same material. Use the handoff reference where the records provide one. When you have only a time window, check that it identifies one relevant handoff, especially if the lot came through more than once.

| Records reviewed | What you can report | Common miss |
|---|---|---|
| A shipment lists the warehouse as its destination | The shipment was directed to the warehouse | Counting the destination as a receipt |
| A completed warehouse receipt identifies the lot | The lot was recorded as received there | Assuming an onward dispatch from the receipt |
| A completed dispatch lists the warehouse as its source | The lot was recorded as dispatched from the warehouse | Assuming how the lot reached the warehouse |
| A linked receipt and later dispatch account for the same material through the warehouse | Through-movement for the material covered by the linked records | Joining two movements by site alone |
| A completed inspection matches the handoff, lot, site and step and identifies the sample checked | The recorded inspection outcome for that sample | Extending a sample pass to every unit |
| A completed inspection matches the claim and records a failure | The failure recorded for the inspected scope | Losing the result by using the same status as a missing record |
| An inspection belongs to another lot, site, step or handoff | Evidence for the requested inspection remains unverified | Borrowing a nearby result to fill the gap |
| The records consulted contain only an incomplete inspection or no matching result | Inspection outcome unverified in those records | Reporting that the inspection failed or was skipped |

## Verify the claim and keep the evidence

1. Write the exact sentence the report needs to support. Keep the requested material scope, site, operation and handoff reference or time window. Use the inspection instruction to identify which operation and level of coverage the sentence calls for.
2. Check the movement direction. Keep the record reference, material scope, event type, source, destination and status as available. For a through-movement claim, keep both the receipt and dispatch references and the evidence that links the material across them.
3. Match the inspection record to the claimed handoff. Keep the record reference and the fields that establish the match. A result for the same lot, site and step may still belong to an earlier handoff.
4. Read the completed result and its coverage. Check who recorded it or which operation produced it. Keep the result, the method or instruction reference, and the scope the record describes, such as the sample checked. If the claim is about lot disposition under a sampling plan, keep the applicable plan and the separate disposition decision.
5. Record the finding in the report. Keep the wording and the evidence references together. For an unverified inspection, keep the sources and search scope so the next reviewer knows where to look. If sources disagree, keep both references and leave the claim open until the conflict is resolved.

## How we know it works

In a fictional fixture, the report asks whether a sample from a lot completed receiving inspection at a warehouse. The example uses the inbound leg because the report asks about receiving inspection. The shipment lists the warehouse as its destination. The check matches the lot, site, step and handoff and requires a completed result. The inspection rows in the fixture describe sample coverage.

| Change to the fixture | Observed output |
|---|---|
| Supply only the shipment record | Shipment directed to the warehouse. Inspection unverified. |
| Add a matching inspection with a recorded pass | Pass recorded for the inspected sample. |
| Replace the matching row with a pass for another lot, site or step, changing one field at a time | Inspection unverified in all three cases. |
| Supply a pass for the same lot, site and step at an earlier handoff | Inspection unverified. |
| Supply a matching record with a provisional pass and an incomplete status | Inspection unverified. |
| Put the matching row back with a recorded fail | Fail recorded for the inspected sample. |

As a negative control, treating the shipment as inspection evidence produced a false pass. Removing the lot, site, step or handoff comparison one at a time produced a false pass for the corresponding mismatch. Turning off the completion check did the same for the provisional result. Restoring the full check returned those cases to unverified.

## Limits of the evidence

A search covers the records and handoffs actually reviewed. When the search comes up empty, the outcome remains unknown. A matching sample result describes the sample, while a lot-level result has the coverage stated in its record. A claim that every unit was tested needs records that account for each unit in scope. A release record signed by an authorized role supports the release decision. Use the inspection record to substantiate what was checked.

Use this check for a report claim about a particular operation. If lot identity is uncertain or the material was split or relabeled, establish the link between the movement and inspection records before using either to report coverage.

## Checklist

- [ ] Write the claimed operation, site, scope and handoff.
- [ ] Retain the movement reference, direction and status.
- [ ] Match the inspection to the same material, site, step and handoff.
- [ ] Retain the recorded result, method reference and inspection coverage.
- [ ] Record an evidence gap separately from a recorded failure.
- [ ] Cite the separate decision record if the report claims acceptance or release.

## Related posts

- [Set hold scope when a traceability record is missing]({% post_url 2026-11-22-traceability-gap-hold-scope %}) for containment and disposition decisions.
- [Record parent-child bindings and station prerequisites]({% post_url 2026-08-26-shopfloor-dmc-family-traceability %}) for genealogy and checks before station work starts.
