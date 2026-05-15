# 31 — Geography
**Part:** [[../00 — Master Index|PART VIII — Environmental Variables]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** Never mix high-CPM markets (US, UK, AU) with low-CPM markets in the same ad set.

---

## What This Variable Does

Configures geographic targeting and prevents CPM distortion from mixing markets with different cost profiles.

---

## CLIENT INPUT — Questions to Answer

- What geographic markets is this campaign targeting?
- Are there legal restrictions on advertising certain claims in specific regions?
- Does the product/service availability differ by location?

---

## SYSTEM GEN — Configuration Rules

Geography is a structural signal in the C embedding (U-A-C).

**For international campaigns:**
> **Do NOT mix high-CPM markets (US, UK, AU) with low-CPM markets in the same ad set** — budget will concentrate in low-CPM markets and distort performance data.

Separate high-CPM and low-CPM geos into **distinct ad sets**.

---

## ⚠️ CRITICAL NOTES

> **Mixing markets with vastly different CPM levels in one ad set makes it impossible to evaluate true performance.** Separate high-CPM and low-CPM geos into distinct ad sets.

---

## Relationships

### Feeds Into (Downstream Variables)

| Variable | How Geography Influences It |
|---|---|
| [[../PART-VII — Architecture Variables/30 — Ad Set Audience Size|30 — Ad Set Audience Size]] | Geographic targeting determines available pool size per market |
| [[../PART-V — Operational Variables/19 — Budget Allocation|19 — Budget Allocation]] | CPM variation by geo affects budget sufficiency calculations |
