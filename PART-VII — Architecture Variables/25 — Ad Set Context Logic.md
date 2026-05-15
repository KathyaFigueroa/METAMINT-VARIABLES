# 25 — Ad Set Context Logic
**Part:** [[../00 — Master Index|PART VII — Architecture Variables]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** Interest-based targeting at Exploration stage is counterproductive — it narrows the audience before the system can discover who actually responds.

---

## What This Variable Does

Defines targeting parameters for each ad set. Context logic is derived entirely from CS — it is not a creative decision.

---

## SYSTEM GEN — Targeting by CS Stage

| CS Stage | Targeting Approach |
|---|---|
| **Exploration** | Advantage+ or broad — let the system find the audience |
| **Identification** | Soft retargeting (video viewers 25-50%, page engagers) + optional broad lookalikes |
| **Validation** | Strong retargeting (LPV, lead form openers) |
| **Decision** | Pure retargeting (leads, add-to-cart) with strict exclusions |

---

## ⚠️ CRITICAL NOTES

> **Interest-based targeting at Exploration stage is counterproductive** — it narrows the audience before the system can discover who actually responds.

---

## Relationships

### Derived From (Upstream Variables)
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — Stage determines targeting parameters entirely
- [[../PART-III — User State Variables/13 — Purchase Intent Indicators|13 — Purchase Intent Indicators]] — Intent signals define Decision retargeting pool

### Interacts With
- [[../PART-V — Operational Variables/20 — Exclusion Logic|20 — Exclusion Logic]] — Exclusions layer on top of ad set targeting
- [[../PART-VII — Architecture Variables/30 — Ad Set Audience Size|30 — Ad Set Audience Size]] — Targeting parameters determine reachable pool
