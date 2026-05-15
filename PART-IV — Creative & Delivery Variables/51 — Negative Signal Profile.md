# 51 — Negative Signal Profile ★ NEW
**Part:** [[../00 — Master Index|PART IV — Creative & Delivery Variables]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** The auction scoring formula penalizes negative signals with a QualityMultiplier reduction that CANNOT be compensated by raising the bid.

---

## What This Variable Does

Before launch, defines the acceptable ceiling for each negative signal. This is the **penalty-side complement** to the positive KPI targets — together they define the full health picture of the campaign's auction scoring position.

---

## SYSTEM GEN — Ceiling Definitions (Pre-Launch)

| Signal | Ceiling | What Crossing It Means |
|---|---|---|
| **Hide rate** | Maximum acceptable | Quality penalty territory — earliest saturation warning |
| **Report rate** | Maximum acceptable | Risk penalty activating |
| **CTR-CVR gap** | Maximum acceptable | Landing mismatch signal |
| **Post-click bounce rate** | Maximum acceptable | Delivery confidence degrades |

---

## How Sources Integrate

Quality Signal Benchmarks (var 49) provide the external reference. System Generation sets campaign-specific ceilings based on:
- The **commitment level of the offer** (high-commitment offers naturally generate more friction)
- The **CS stage** (Decision stage retargeting should have near-zero hide rate; Exploration stage allows more)
- The **BR position** (BR "Above" tolerates less rejection than BR "Beside")

---

## ⚠️ CRITICAL NOTES

> **The auction scoring formula penalizes negative signals with a QualityMultiplier reduction that CANNOT be compensated by raising the bid.** Most operators are blind to this because they only track positive KPIs.

> **Define pHide, pReport, and CTR-CVR gap ceilings before launch.** Crossing these thresholds mid-campaign should trigger a diagnostic protocol, not a reactive creative change.

> **A rising hide rate is the earliest warning of saturation** — it appears before CVR drops. Monitor it weekly from day 1.

---

## Relationships

### Requires Input From
- [[../PART-0 — Preconditions/49 — Quality Signal Benchmarks|49 — Quality Signal Benchmarks]] — External reference for ceiling calibration
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — Stage determines acceptable ceiling levels
- [[../PART-I — Foundation Variables/03 — Brand Role (BR)|03 — BR]] — BR position affects rejection tolerance
- [[../PART-III — User State Variables/50 — S0·S1 Behavioral State Definition|50 — S0/S1]] — False progress signals inform negative signal definitions

### Feeds Into (Downstream Variables)

| Variable | How Negative Signal Profile Influences It |
|---|---|
| [[../PART-V — Operational Variables/52 — Creative Lifecycle Triggers|52 — Creative Lifecycle Triggers]] | Creative disqualification rule: hide rate above ceiling in first 7 days = pause and diagnose |
| [[../PART-V — Operational Variables/53 — Frequency Cap|53 — Frequency Cap]] | Monitor frequency alongside negative signals — rising hide rate + rising frequency = saturation |
