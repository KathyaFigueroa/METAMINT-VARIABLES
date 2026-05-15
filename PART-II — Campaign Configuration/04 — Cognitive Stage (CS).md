# 04 — Cognitive Stage (CS)
**Part:** [[../00 — Master Index|PART II — Campaign Configuration]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** One campaign = one CS. CS is not a marketing funnel label — it is a **behavioral prediction contract** with Meta's algorithm.

---

## What This Variable Does

Assigns the behavioral reality of the target audience to one of four stages. CS then **determines** optimization event, targeting logic, CTA intensity, and Abstraction Level.

---

## CLIENT INPUT — Questions to Answer

- Who is the ad targeting — cold audience, problem-aware explorers, active comparers, or ready buyers?
- What is the audience's current awareness of the problem and the solution?
- Is there existing retargeting pool data or are we starting from cold?

---

## SYSTEM GEN — The Four Stages

| Stage | Who They Are | Optimization Event | Audience Type |
|---|---|---|---|
| **Exploration** | Problem-unaware or passively browsing | View / Engagement | Broad / Advantage+ |
| **Identification** | Recognizing the problem, looking at options | Lead / LPV | Soft retargeting + lookalikes |
| **Validation** | Comparing mechanisms, building trust | Lead / Purchase (lower vol) | Strong retargeting |
| **Decision** | Ready to act with the right final push | Purchase / High-intent event | Pure retargeting |

---

## How Sources Integrate

CS is assigned based on **audience behavioral reality, not client aspiration**. Client provides audience description; System Generation maps it to the appropriate stage.

---

## ⚠️ CRITICAL NOTES

> **Clients almost always want to start at Decision stage.** Push back: if the audience cannot consistently perform the declared optimization event, starting at Decision creates bad learning.

> **CS is not a marketing funnel label** — it is a behavioral prediction contract with Meta's algorithm.

---

## Relationships

### Requires Input From
- [[../PART-I — Foundation Variables/01 — Problem Space (PS)|01 — PS]] — Nature of problem informs which stage audience is at
- [[../PART-III — User State Variables/10 — Buyer Stage Awareness|10 — Buyer Stage Awareness]] — Validates realistic entry-point
- [[../PART-III — User State Variables/11 — Problem Awareness Level|11 — Problem Awareness Level]] — Key input to CS assignment
- [[../PART-II — Campaign Configuration/27 — Pixel & Conversion Tracking|27 — Pixel/Tracking]] — Pixel event volume determines viable CS

### Derives / Controls (Downstream Variables)

```
CS ──→ VE (Value Expression Type)     — derived directly, closed set of 4
CS ──→ AL (Abstraction Level)         — Exploration=High-Med; Decision=Low
CS ──→ CTA-R (CTA Intensity Range)    — Exploration=Passive; Decision=Action
CS ──→ Hook Type (14)                 — Stage determines hook category
CS ──→ Bid Strategy (17)              — Stage determines bid approach
CS ──→ Exclusion Logic (20)           — Stage determines what to exclude
CS ──→ Ad Set Context Logic (25)      — Stage determines targeting parameters
CS ──→ Frequency Cap (53)             — Stage determines max frequency
CS ──→ Narrative Arc (CV-14)          — Stage determines arc structure
```

| Variable | CS Rule |
|---|---|
| [[../PART-II — Campaign Configuration/05 — Value Expression Type (VE)|05 — VE]] | Derived 1:1 from CS — not a creative choice |
| [[../PART-II — Campaign Configuration/07 — Abstraction Level (AL)|07 — AL]] | Exploration=High-Med; Decision=Low |
| [[../PART-II — Campaign Configuration/08 — CTA Intensity Range (CTA-R)|08 — CTA-R]] | Passive→Informational→Commitment→Action |
| [[../PART-II — Campaign Configuration/17 — Bid Strategy|17 — Bid Strategy]] | Exploration=Highest Volume; Decision=Cost/Bid Cap |
| [[../PART-V — Operational Variables/20 — Exclusion Logic|20 — Exclusion Logic]] | Derived from CS stage |
| [[../PART-V — Operational Variables/53 — Frequency Cap|53 — Frequency Cap]] | Decision=1-2/week; Exploration=3-6/week |
| [[../PART-IV — Creative & Delivery Variables/14 — Hook Type|14 — Hook Type]] | Stage determines hook category |
| [[../PART-VII — Architecture Variables/25 — Ad Set Context Logic|25 — Ad Set Context Logic]] | Stage determines targeting parameters |
