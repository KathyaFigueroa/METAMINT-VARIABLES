# 30 — Ad Set Audience Size
**Part:** [[../00 — Master Index|PART VII — Architecture Variables]]
**Sources:** `RESEARCH` · `SYSTEM GEN`

---

## What This Variable Does

For each ad set, verifies the audience pool supports the declared optimization event at the declared budget. Adjusts budget or stage assignment if pool size does not support the declared optimization event.

---

## RESEARCH — What to Find

- Estimate reachable audience size for each stage using Meta Audience Size estimator
- Verify Exploration pool is large enough for broad delivery (minimum **1M+ for most markets**)
- Estimate pool build rate for retargeting stages

---

## SYSTEM GEN — Verification Checks

| Check | Requirement |
|---|---|
| **Minimum volume** | Pool large enough to reach 50 optimization events/week at declared budget |
| **Maximum spread** | Pool not so large that budget is spread too thin for meaningful signal |
| **Freshness** | Retargeting pools for Decision stage use short enough lookback windows |

---

## Relationships

### Requires Input From
- [[../PART-V — Operational Variables/26 — Audience Pool Sizes|26 — Audience Pool Sizes]] — Pool size analysis feeds ad set configuration
- [[../PART-VII — Architecture Variables/25 — Ad Set Context Logic|25 — Ad Set Context Logic]] — Targeting parameters determine reachable pool

### Interacts With
- [[../PART-V — Operational Variables/19 — Budget Allocation|19 — Budget Allocation]] — Budget determines whether pool can reach 50 events/week
- [[../PART-VIII — Environmental Variables/31 — Geography|31 — Geography]] — Geographic targeting affects pool size
