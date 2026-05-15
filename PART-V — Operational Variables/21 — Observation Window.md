# 21 — Observation Window
**Part:** [[../00 — Master Index|PART V — Operational Variables]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** Premature optimization is the second most common system-breaking behavior. The observation window is a HARD CONSTRAINT, not a guideline.

---

## What This Variable Does

Defines the minimum observation period before any structural change can be made. Creates the **decision gate** the team must pass through before evaluating or modifying the campaign.

---

## SYSTEM GEN — Rules by Objective

| Campaign Type | Minimum Observation Window |
|---|---|
| **Conversion-optimized** | 7 days minimum, ideally 14 days before evaluating |
| **Awareness/View campaigns** | 3-5 days minimum |

### Hard Constraint
> **Never modify a campaign during the learning phase** (before 50 optimization events have fired).

Document the observation window in campaign setup so the team has a **clear decision gate**.

---

## ⚠️ CRITICAL NOTES

> **Premature optimization is the second most common system-breaking behavior.** The observation window is a hard constraint, not a guideline.

---

## Relationships

### Requires Input From
- [[../PART-V — Operational Variables/19 — Budget Allocation|19 — Budget Allocation]] — Budget level determines how quickly learning phase completes
- [[../PART-II — Campaign Configuration/27 — Pixel & Conversion Tracking|27 — Pixel/Tracking]] — 50-event threshold defines learning phase exit

### Interacts With
- [[../PART-II — Campaign Configuration/17 — Bid Strategy|17 — Bid Strategy]] — Cannot switch to Cost Cap until observation window complete
- [[../PART-V — Operational Variables/52 — Creative Lifecycle Triggers|52 — Creative Lifecycle Triggers]] — Lifecycle trigger evaluations require observation window to be complete
- [[../PART-IV — Creative & Delivery Variables/24 — Fatigue Threshold|24 — Fatigue Threshold]] — Fatigue evaluation must occur after observation window
