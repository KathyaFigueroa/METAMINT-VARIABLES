# 26 — Audience Pool Sizes
**Part:** [[../00 — Master Index|PART V — Operational Variables]]
**Sources:** `CLIENT INPUT` · `RESEARCH` · `SYSTEM GEN`
**Critical Rule:** Pool size determines fatigue velocity — small pools must have tighter fatigue thresholds.

---

## What This Variable Does

For each campaign stage, calculates whether the audience pool is large enough to exit learning and support the declared optimization event.

---

## CLIENT INPUT — Questions to Answer

- How large is the existing customer base?
- What is the estimated total addressable market?
- Does the client have CRM data that can be uploaded as custom audiences?

---

## RESEARCH — What to Find

- Use Meta Audience Insights or Ads Manager estimator to verify pool size for each stage
- Minimum Decision-stage pool: **1,000+ unique users** for statistically stable retargeting

---

## SYSTEM GEN — Calculation per Stage

For each campaign stage, verify:

| Check | Requirement |
|---|---|
| **Volume** | Pool large enough to reach 50 optimization events/week at declared budget |
| **Concentration** | Pool not so large that budget is spread too thin to generate meaningful signal |
| **Freshness** | Retargeting pools for Decision stage use short enough lookback windows |

**If pools are too small:** consolidate stages OR lower the optimization event

---

## How Sources Integrate

Client provides CRM data and business scale context. Research estimates platform-side pool sizes. System Generation calculates whether each stage's pool supports the declared optimization event.

---

## Relationships

### Feeds Into (Downstream Variables)

| Variable | How Pool Sizes Influence It |
|---|---|
| [[../PART-IV — Creative & Delivery Variables/24 — Fatigue Threshold|24 — Fatigue Threshold]] | Small pools fatigue faster → set tighter thresholds |
| [[../PART-V — Operational Variables/53 — Frequency Cap|53 — Frequency Cap]] | Small pools need tighter frequency caps to prevent accelerated saturation |
| [[../PART-V — Operational Variables/19 — Budget Allocation|19 — Budget Allocation]] | Pool size determines number of viable ad sets |
| [[../PART-VII — Architecture Variables/30 — Ad Set Audience Size|30 — Ad Set Audience Size]] | Pool size informs ad set audience configuration |
