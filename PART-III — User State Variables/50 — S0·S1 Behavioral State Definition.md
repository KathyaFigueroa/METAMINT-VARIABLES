# 50 — S0/S1 Behavioral State Definition ★ NEW
**Part:** [[../00 — Master Index|PART III — User State Variables]]
**Sources:** `CLIENT INPUT` · `RESEARCH` · `SYSTEM GEN`
**Critical Rule:** This is the most commonly skipped definition in campaign setup. Without S0/S1, operators cannot distinguish real learning from false learning.

---

## What This Variable Does

For each Cognitive Stage, defines explicitly:
- **S0** = observable behavioral state BEFORE the ad
- **S1** = behavioral state that confirms the user progressed at this stage
- **False Progress Signals** = patterns that look like S1 but are not

This is the **diagnostic framework** that distinguishes real learning from false learning injected into the system.

---

## CLIENT INPUT — Questions to Answer

- What is the customer's observable behavior BEFORE encountering the product — what content do they consume, what actions do they take, what do they avoid?
- What does a customer look like AFTER successfully engaging with the product at each stage — what specific behavior has changed that sales reps or the client can confirm?

---

## RESEARCH — What to Find

Research behavioral patterns of audiences at each funnel stage in this vertical:
- What content do problem-aware users in this niche consume and for how long?
- What micro-actions (saves, shares, comments, repeated visits) signal genuine interest vs. passive browsing?
- What behavioral signals in this vertical distinguish false positives (high CTR, no conversion) from genuine intent?

---

## SYSTEM GEN — Output: Per-Stage Definitions

For each Cognitive Stage, define:

### S0 (Before State) — What signals to use to identify these users
- Content categories consumed
- Watch time norms
- CTA avoidance patterns
- Scroll velocity

### S1 (Progress Confirmation) — What confirms progression
| Stage | S1 Signal |
|---|---|
| Exploration | Watch time / Hold rate |
| Identification | LPV / Lead |
| Validation | Lead / Qualified action |
| Decision | Purchase / High-intent event |

### False Progress Signals — What looks like S1 but isn't

| Pattern | What It Actually Signals |
|---|---|
| High CTR + low watch time | Clickbait — wrong audience attracted |
| LPV + 3s bounce | Landing mismatch |
| Fast low-quality leads | No real progression — system degradation |

---

## How Sources Integrate

Client provides behavioral observations from sales and customer interactions. Research provides platform-level behavioral benchmarks for this audience type. System Generation formalizes both into the S0/S1 structure per stage.

---

## ⚠️ CRITICAL NOTES

> **This is the most commonly skipped definition in campaign setup.** Without S0/S1, operators cannot distinguish real learning from false learning — campaigns look like they're working when they are not.

> **S0 is NOT a persona.** It is a behavioral signal profile.
> - ✗ "They are stressed professionals aged 30-45" is NOT S0.
> - ✓ "They watch educational content to completion and save but avoid purchase CTAs" IS S0.

> **False progress patterns must be defined per campaign BEFORE launch** — so the team knows what to look for, not just what they hope to see.

---

## Relationships

### Requires Input From
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — S0/S1 defined per CS stage
- [[../PART-III — User State Variables/13 — Purchase Intent Indicators|13 — Purchase Intent Indicators]] — Intent signals become S1 at Decision stage
- [[../PART-I — Foundation Variables/01 — Problem Space (PS)|01 — PS]] — PS behavioral symptoms inform S0

### Feeds Into (Downstream Variables)

| Variable | How S0/S1 Influences It |
|---|---|
| [[../PART-V — Operational Variables/52 — Creative Lifecycle Triggers|52 — Creative Lifecycle Triggers]] | Lifecycle decisions require knowing what true S1 looks like |
| [[../PART-IV — Creative & Delivery Variables/51 — Negative Signal Profile|51 — Negative Signal Profile]] | False progress patterns calibrate negative signal ceilings |
| [[../PART-IX — Creative Construction Variables/55 — CV-18 CTR-CVR Threshold|55 — CTR-CVR Threshold]] | CTR-CVR gap = false progress signal from S0/S1 definition |
