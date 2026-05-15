# 28 — Account History
**Part:** [[../00 — Master Index|PART VI — Technical Preconditions]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** Account history is a non-negotiable precondition audit. Launching an advanced campaign structure on a new or penalized account produces false negative data.

---

## What This Variable Does

Audits account health before campaign configuration. Account-level history affects initial delivery allocation across ALL new campaigns.

---

## CLIENT INPUT — Questions to Answer

- How long has the Meta Ads account been running?
- What is the account's historical performance: any policy violations, disabled ad sets, poor feedback scores?
- What is the current account spend level and conversion history volume?

---

## SYSTEM GEN — Audit Rules

| Account State | Implication |
|---|---|
| **New account** (<6 months, <$10k spend) | No priors — start with Exploration stage regardless of client preference |
| **Penalized account** (poor feedback history) | Delivery resistance on new creatives |
| **Strong purchase history** | Can use Cost Cap and conversion objectives from launch |

---

## ⚠️ CRITICAL NOTES

> **Account history is a non-negotiable precondition audit.** Launching an advanced campaign structure on a new or penalized account produces false negative data — the issue is the account, not the strategy.

---

## Relationships

### Feeds Into (Downstream Variables)

| Variable | How Account History Influences It |
|---|---|
| [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] | New accounts must start at Exploration regardless of client preference |
| [[../PART-II — Campaign Configuration/17 — Bid Strategy|17 — Bid Strategy]] | Conversion history determines viable bid strategies |
