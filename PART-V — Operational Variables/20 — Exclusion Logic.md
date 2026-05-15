# 20 — Exclusion Logic
**Part:** [[../00 — Master Index|PART V — Operational Variables]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** Missing exclusion logic causes audience overlap between stage campaigns — competitive bidding against yourself and signal contamination.

---

## What This Variable Does

Defines exclusion audiences for each campaign based on CS, preventing audience overlap between stage campaigns and protecting signal quality.

---

## SYSTEM GEN — Rules by CS Stage

| CS Stage | Exclude | Include |
|---|---|---|
| **Exploration** | Existing customers, recent purchasers | Broad audiences |
| **Identification** | Cold audiences, recent purchasers | Problem-aware engagers |
| **Validation** | Cold audiences | Warm pool (LPV, engagers) |
| **Decision** | Cold audiences | Warm pools only (leads, add-to-cart) |

### Lookback Windows
- Typically **30-180 days** depending on sales cycle
- Must be reviewed and updated with each campaign refresh

---

## ⚠️ CRITICAL NOTES

> **Missing exclusion logic causes audience overlap between stage campaigns** — competitive bidding against yourself and signal contamination.

---

## Relationships

### Derived From (Upstream Variables)
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — Stage determines what to exclude and include
- [[../PART-V — Operational Variables/18 — Attribution Window|18 — Attribution Window]] — Attribution window informs lookback window length

### Interacts With
- [[../PART-VII — Architecture Variables/25 — Ad Set Context Logic|25 — Ad Set Context Logic]] — Exclusion logic works alongside ad set targeting parameters
- [[../PART-V — Operational Variables/26 — Audience Pool Sizes|26 — Audience Pool Sizes]] — Exclusions reduce available pool size
