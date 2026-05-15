# 53 — Frequency Cap ★ NEW
**Part:** [[../00 — Master Index|PART V — Operational Variables]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** Meta default = no cap (unlimited exposures). For small pools at Decision stage, this accelerates saturation within days.

---

## What This Variable Does

Sets the maximum frequency (exposures per user per time window) for each campaign stage. Frequency cap is the primary tool for **controlling saturation velocity**.

---

## SYSTEM GEN — Frequency Limits by CS Stage

| CS Stage | Max Frequency | Reason |
|---|---|---|
| **Exploration** | 3-6 per 7-day window | Low commitment content; curiosity tolerates repetition |
| **Identification** | 2-4 per 7-day window | Personal content; repetition starts to feel intrusive |
| **Validation** | 2-3 per 7-day window | Trust content; over-exposure feels pressuring |
| **Decision** | 1-2 per 7-day window | High-commitment ask; urgency loses credibility with repetition |

Configured directly in **Ads Manager at the ad set level**.

---

## Why Frequency Tolerance Varies by Stage

Frequency tolerance differs because the **psychological stakes differ** at each stage:
- A high-commitment "Buy Now" ad loses credibility when seen 5 times
- An insight-framing Exploration ad can sustain more exposures before fatigue

---

## ⚠️ CRITICAL NOTES

> **Frequency cap is often left at the Meta default (no cap)** which allows unlimited exposures. For small pools at Decision stage, this accelerates saturation within days.

> **Monitor frequency alongside the Negative Signal Profile (var 51).** Rising hide rates correlated with rising frequency = saturation in progress.

---

## Relationships

### Derived From (Upstream Variables)
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — Stage determines max frequency tier
- [[../PART-V — Operational Variables/26 — Audience Pool Sizes|26 — Audience Pool Sizes]] — Small pools need tighter caps

### Interacts With
- [[../PART-IV — Creative & Delivery Variables/51 — Negative Signal Profile|51 — Negative Signal Profile]] — Rising hide rate + rising frequency = saturation in progress
- [[../PART-V — Operational Variables/52 — Creative Lifecycle Triggers|52 — Creative Lifecycle Triggers]] — Frequency affects how quickly creatives accumulate exposure
- [[../PART-IV — Creative & Delivery Variables/24 — Fatigue Threshold|24 — Fatigue Threshold]] — Frequency is the primary lever for fatigue velocity control
