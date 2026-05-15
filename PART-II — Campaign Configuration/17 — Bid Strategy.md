# 17 — Bid Strategy
**Part:** [[../00 — Master Index|PART II — Campaign Configuration]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** Never use Cost Cap on campaigns that have not yet exited learning phase.

---

## What This Variable Does

Selects the bid strategy based on campaign stage and account maturity. System Generation overrides client preference when they request Cost Cap too early in the learning cycle.

---

## CLIENT INPUT — Questions to Answer

- What is the maximum acceptable cost per result (CPA target)?
- Is the priority volume of results or efficiency per result?
- Does the client have historical CPA benchmarks to reference?

---

## SYSTEM GEN — Derivation Rule

| Scenario | Bid Strategy |
|---|---|
| **Exploration stage** | Highest Volume (maximize signal accumulation) |
| **Decision stage with clear CPA target** | Cost Cap or Bid Cap |
| **New accounts (no history)** | Highest Volume always until 50+ conversions logged |
| **During learning phase** | NEVER use Cost Cap |

---

## How Sources Integrate

Client provides CPA sensitivity and volume/efficiency priority. System Generation applies the stage-appropriate strategy — **overriding client preference** when they request Cost Cap too early in the learning cycle.

---

## ⚠️ CRITICAL NOTES

> **Cost Cap during learning phase is one of the most common budget-wasting configurations.** It must be locked until sufficient conversion history exists.

---

## Relationships

### Derived From (Upstream Variables)
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — Stage determines bid approach
- [[../PART-VI — Technical Preconditions/28 — Account History|28 — Account History]] — Account maturity affects viable strategies
- [[../PART-V — Operational Variables/21 — Observation Window|21 — Observation Window]] — Must exit learning before Cost Cap
- [[../PART-II — Campaign Configuration/27 — Pixel & Conversion Tracking|27 — Pixel/Tracking]] — Conversion volume determines when to change strategy
