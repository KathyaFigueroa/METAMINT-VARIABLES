# 22 — Portfolio Plan
**Part:** [[../00 — Master Index|PART IV — Creative & Delivery Variables]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** Fewer strong creatives beat more weak ones.

---

## What This Variable Does

Defines the portfolio structure, creative clusters, and rotation cadence. Portfolio size is constrained by production capacity.

---

## CLIENT INPUT — Questions to Answer

- What is the production capacity: how many creatives can be produced per month?
- What formats are available: video, static image, carousel?
- Are there existing high-performing ads that would serve as the Control Creative baseline?

---

## SYSTEM GEN — Portfolio Structure

| Cluster | Count | What Varies |
|---|---|---|
| **Core Control Creative** | 1 | Reference point — never modified, only retired |
| **Variation A** | 2-3 | Hook variations only (same hook type, different executions) |
| **Variation B** | 2-3 | Emotional/visual framing variations |
| **Exploratory** | 1-2 | New hypotheses — single axis variation |

**Rotation Cadence:** Define when a creative moves: Control → Fatiguing → Retired

---

## How Sources Integrate

Client capacity sets the production ceiling. System Generation designs the optimal portfolio within that ceiling, filling clusters in **priority order**: Control first, then Variation A, B, then Exploratory.

---

## Relationships

### Requires Input From
- [[../PART-IV — Creative & Delivery Variables/14 — Hook Type|14 — Hook Type]] — Variation A uses same hook type, different executions
- [[../PART-IV — Creative & Delivery Variables/16 — Emotional Framing|16 — Emotional Framing]] — Variation B = framing variations
- [[../PART-IV — Creative & Delivery Variables/15 — Proof Mechanism|15 — Proof Mechanism]] — One dominant proof type across portfolio

### Feeds Into (Downstream Variables)

| Variable | How Portfolio Plan Influences It |
|---|---|
| [[../PART-V — Operational Variables/52 — Creative Lifecycle Triggers|52 — Creative Lifecycle Triggers]] | Lifecycle triggers govern Control→Fatiguing→Retired transitions |
| [[../PART-IV — Creative & Delivery Variables/24 — Fatigue Threshold|24 — Fatigue Threshold]] | Fatigue threshold applies per creative in portfolio |
| [[../PART-IX — Creative Construction Variables/47 — CV-16 Variation Axis|47 — CV-16 Variation Axis]] | Variation axis must match portfolio cluster (A vs B vs Exploratory) |
