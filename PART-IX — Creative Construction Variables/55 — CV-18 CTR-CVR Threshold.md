# 55 — CV-18: CTR-CVR Threshold ★ NEW
**Part:** [[../00 — Master Index|PART IX — Creative Construction Variables]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** High CTR alone is NOT a success signal. It must be confirmed by proportional CVR. A large CTR-CVR gap is one of the most dangerous false positives in Meta campaign management.

---

## What This Variable Does

Before launch, defines the acceptable CTR-CVR relationship. This is the **early warning system** for the most common false-learning pattern: the campaign appears to be "working" while actually injecting low-quality signals.

---

## SYSTEM GEN — Pre-Launch Definitions

| Metric | Source |
|---|---|
| **Expected CTR range** | From [[../PART-0 — Preconditions/49 — Quality Signal Benchmarks|Quality Signal Benchmarks (var 49)]] |
| **Expected CVR range** | From Quality Signal Benchmarks (var 49) |
| **Maximum acceptable CTR-CVR gap** | The point at which the ratio signals a structural problem |

### Diagnostic Rule

> **If CTR is 2x or more above benchmark AND CVR is at or below benchmark**, this signals one of two problems:
> 1. Hook is generating curiosity clicks from the **wrong audience** (targeting misalignment)
> 2. Landing page is **not fulfilling the ad promise** (landing mismatch → see CV-13, CV-17)

---

## Why This Matters to the System

The campaign appears to be "working" (high CTR, impressions delivered, budget spending) while actually injecting low-quality signals that **degrade future delivery confidence**. The system detects CTR-CVR dissonance as a quality signal and adjusts delivery accordingly — raising effective CPMs and reducing distribution. **This happens silently while the operator celebrates the CTR.**

---

## ⚠️ CRITICAL NOTES

> **High CTR alone is not a success signal.** It must be confirmed by proportional CVR. A large CTR-CVR gap is one of the most dangerous false positives in Meta campaign management.

> **The system detects CTR-CVR dissonance as a quality signal** — raising effective CPMs and reducing distribution. This happens silently.

> **Define this threshold before launch.** It belongs in the campaign setup document alongside observation window and fatigue threshold.

---

## Monitor Weekly From Day 1

> Monitor the CTR-CVR ratio weekly from day 1 — it is more **diagnostic than either metric in isolation**.

---

## Relationships

### Requires Input From
- [[../PART-0 — Preconditions/49 — Quality Signal Benchmarks|49 — Quality Signal Benchmarks]] — Provides expected CTR and CVR ranges for gap calculation

### Triggers Investigation Of
- [[../PART-IX — Creative Construction Variables/44 — CV-13 Landing Page Alignment|44 — CV-13 Landing Page Alignment]] — Large gap → audit landing page first
- [[../PART-IX — Creative Construction Variables/54 — CV-17 Landing Page Definition|54 — CV-17 Landing Page Definition]] — Landing may not be fulfilling offer promise
- [[../PART-III — User State Variables/50 — S0·S1 Behavioral State Definition|50 — S0/S1]] — Large gap = false progress signal as defined in S0/S1
- [[../PART-IV — Creative & Delivery Variables/51 — Negative Signal Profile|51 — Negative Signal Profile]] — CTR-CVR gap ceiling is part of the Negative Signal Profile
