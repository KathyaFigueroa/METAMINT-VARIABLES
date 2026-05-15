# 19 — Budget Allocation
**Part:** [[../00 — Master Index|PART V — Operational Variables]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** The learning phase budget requirement is non-negotiable. Underfunding ad sets below the 50-event threshold produces unstable, unusable learning data.

---

## What This Variable Does

Allocates budget by campaign stage requirements. Determines the minimum per-ad-set requirement and maximum number of viable ad sets.

---

## CLIENT INPUT — Questions to Answer

- What is the total monthly ad spend budget?
- Is the priority volume (maximizing results) or efficiency (minimizing CPA)?
- Are there seasonal or campaign-timing constraints?

---

## SYSTEM GEN — Calculation Rules

### Minimum Budget Per Ad Set Formula

> **Daily minimum = (target CPA × 50) ÷ 7**

### Structural Rules

| Rule | Requirement |
|---|---|
| **Learning threshold** | Each ad set needs 50 optimization events/week |
| **Ad set limit** | Never split budget across so many ad sets that none can reach learning threshold |
| **Learning phase** | 1-2 ad sets per campaign; consolidate before scaling |

---

## How Sources Integrate

Client provides total budget ceiling. System Generation determines minimum per-ad-set requirement and **maximum number of viable ad sets** — forcing consolidation when budget cannot support the desired structure.

---

## ⚠️ CRITICAL NOTES

> **The learning phase budget requirement is non-negotiable.** Underfunding ad sets below the 50-event threshold produces unstable, unusable learning data.

---

## Relationships

### Requires Input From
- [[../PART-II — Campaign Configuration/27 — Pixel & Conversion Tracking|27 — Pixel/Tracking]] — CPA targets inform the minimum budget formula
- [[../PART-V — Operational Variables/26 — Audience Pool Sizes|26 — Audience Pool Sizes]] — Pool size determines how many viable ad sets exist

### Feeds Into (Downstream Variables)

| Variable | Relationship |
|---|---|
| [[../PART-V — Operational Variables/21 — Observation Window|21 — Observation Window]] | Budget level determines how quickly 50 events accumulate |
| [[../PART-II — Campaign Configuration/17 — Bid Strategy|17 — Bid Strategy]] | Budget sufficiency determines viable bid strategies |
