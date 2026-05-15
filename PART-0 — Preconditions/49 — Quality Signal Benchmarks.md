# 49 — Quality Signal Benchmarks ★ NEW
**Part:** [[../00 — Master Index|PART 0 — Preconditions]]
**Sources:** `RESEARCH` · `SYSTEM GEN`
**Status:** Must be defined BEFORE launch. Without benchmarks, every performance reading is relative to nothing.

---

## What This Variable Does

Establishes the external reference points and campaign-specific threshold targets that define what "good performance" means for this specific campaign. The evaluation criteria for the observation window.

---

## RESEARCH — What to Find

Research industry benchmarks for this vertical, objective, and audience type:

| Metric | What to Research |
|---|---|
| CTR | Average for this placement and objective (Meta industry reports, agency benchmarks) |
| CPM | Average for this market and competitive density level |
| CVR | Average click-to-conversion for this offer type |
| CPA | Average range for this vertical and product price point |
| Video Completion Rate | Average for this content type and audience |
| Hold Rate | Average first 3 seconds for ads in this niche |

---

## SYSTEM GEN — Output: Pre-Launch Benchmark Targets

Set specific threshold targets for this campaign:

| Target | Purpose |
|---|---|
| Target CTR range | What is acceptable, what signals a problem |
| Target CVR range | What CTR-CVR ratio is healthy — large gap signals landing mismatch |
| Target CPA ceiling | Above which the campaign is not viable |
| Target hold rate floor | Below which the hook is failing |
| Target negative feedback ceiling | Above which quality penalty risk increases |

---

## How Sources Integrate

Research provides the external reference points for this vertical. System Generation translates those into **specific threshold targets calibrated to this campaign's objective, stage, and budget** — not generic benchmarks applied blindly.

---

## ⚠️ CRITICAL NOTES

> **Without pre-defined benchmarks, performance evaluation is arbitrary.** "Is a 2% CTR good?" depends entirely on vertical, placement, and objective. Define what good looks like before launch.

> **Benchmarks must be set per stage.** A 0.5% CTR at Decision stage (high-intent retargeting) may be excellent. The same rate at Exploration (broad) may indicate a hook failure.

---

## Relationships

### Requires Input From
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — Benchmarks calibrated per stage

### Feeds Into (Downstream Variables)
- [[../PART-IV — Creative & Delivery Variables/51 — Negative Signal Profile|51 — Negative Signal Profile]] — Uses benchmarks to set negative signal ceilings
- [[../PART-IX — Creative Construction Variables/55 — CV-18 CTR-CVR Threshold|55 — CV-18 CTR-CVR Threshold]] — Uses benchmarks to define the acceptable CTR-CVR gap
- [[../PART-IV — Creative & Delivery Variables/24 — Fatigue Threshold|24 — Fatigue Threshold]] — Calibrated against benchmark baseline
