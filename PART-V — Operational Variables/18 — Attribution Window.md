# 18 — Attribution Window
**Part:** [[../00 — Master Index|PART V — Operational Variables]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** Attribution window must be consistent across ALL ad sets in a campaign.

---

## What This Variable Does

Sets the attribution window based on sales cycle length and product type. Must be consistent across all ad sets in a campaign.

---

## CLIENT INPUT — Questions to Answer

- What is the typical sales cycle: how many days from first ad touch to purchase?
- Does the client rely on online conversions or offline/CRM-tracked results?
- Are there subscription or repeat purchase dynamics?

---

## SYSTEM GEN — Selection Rules

| Sales Cycle | Attribution Window |
|---|---|
| **Impulse / low-consideration** | 1-day click |
| **Standard consideration** | 7-day click |
| **Brand-heavy or high-awareness** | 7-day click + 1-day view |

---

## How Sources Integrate

Client provides cycle length and business model context. System Generation selects the window that **captures genuine attribution without overcounting**.

---

## Relationships

### Requires Input From
- [[../PART-III — User State Variables/13 — Purchase Intent Indicators|13 — Purchase Intent Indicators]] — Consideration window length informs attribution window

### Feeds Into (Downstream Variables)

| Variable | Relationship |
|---|---|
| [[../PART-V — Operational Variables/19 — Budget Allocation|19 — Budget Allocation]] | Attribution window affects how conversions are counted and budget efficiency measured |
| [[../PART-V — Operational Variables/21 — Observation Window|21 — Observation Window]] | Observation window must be at least as long as attribution window |
