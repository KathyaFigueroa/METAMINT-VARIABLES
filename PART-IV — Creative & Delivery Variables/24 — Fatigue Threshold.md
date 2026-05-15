# 24 — Fatigue Threshold
**Part:** [[../00 — Master Index|PART IV — Creative & Delivery Variables]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** Define thresholds BEFORE launch — not reactively after performance declines. Fatigue ≠ Saturation.

---

## What This Variable Does

Sets the fatigue detection tripwire for each creative. Must be defined before launch so the team has clear decision criteria.

---

## SYSTEM GEN — Detection Signals

### Primary Signal (Fatigue)
- 15-20% decline in CTR or CVR over a 7-day trailing window vs. previous 7-day baseline

### Secondary Confirmation (Fatigue)
- Decline in watch time or hold rate (not just clicks)

### Saturation Signal (separate — requires immediate action)
- Rising hide/report rate → requires **immediate removal**, not just refresh

---

## Fatigue vs. Saturation

| Condition | Definition | Response |
|---|---|---|
| **Fatigue** | Declining performance metrics | Refresh creative |
| **Saturation** | Negative signals rising (hide/report rate) | **Immediate removal** |

---

## ⚠️ CRITICAL NOTES

> **Fatigue and saturation are different conditions.** Fatigue = declining performance. Saturation = negative signals rising. Saturation requires removal; fatigue allows refresh.

> **The fatigue threshold must be calibrated to audience pool size** — small pools fatigue faster than large ones.

---

## Relationships

### Requires Input From
- [[../PART-V — Operational Variables/26 — Audience Pool Sizes|26 — Audience Pool Sizes]] — Pool size determines fatigue velocity
- [[../PART-0 — Preconditions/49 — Quality Signal Benchmarks|49 — Quality Signal Benchmarks]] — Baseline benchmarks for comparison

### Feeds Into (Downstream Variables)

| Variable | How Fatigue Threshold Influences It |
|---|---|
| [[../PART-V — Operational Variables/52 — Creative Lifecycle Triggers|52 — Creative Lifecycle Triggers]] | Fatigue signals trigger Control→Fatiguing transition |
| [[../PART-IV — Creative & Delivery Variables/51 — Negative Signal Profile|51 — Negative Signal Profile]] | Saturation signals → Negative Signal Profile ceiling |
