# 52 — Creative Lifecycle Triggers ★ NEW
**Part:** [[../00 — Master Index|PART V — Operational Variables]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** Without pre-defined lifecycle triggers, creative transitions happen based on gut feel or panic — producing premature retirements and overdue retirements.

---

## What This Variable Does

Pre-defines the exact metric thresholds that trigger each phase transition in the creative lifecycle. All triggers must be documented in campaign setup and reviewed on the weekly governance cadence.

---

## SYSTEM GEN — Phase Transition Rules

### Exploratory → Control Candidate
- Performance must meet or exceed the current Control creative on the primary KPI
- Over a **minimum of 7 days** with at least 500 impressions
- Observation window must be complete

### Control Candidate → Control
- Performance consistently meets or exceeds Control for **14+ days**
- Previous Control creative transitions to "Fatiguing watch" status

### Control → Fatiguing
- Primary KPI declines **15-20%** vs. 7-day baseline
- **AND** confirmed over **5+ day trend** (not a one-day dip)

### Fatiguing → Retired
- Negative signals (hide/report) rising, **OR**
- Primary KPI declined beyond recovery threshold, **OR**
- **30+ days** since first fatigue signal

### Disqualified (never becomes Control Candidate)
- Any exploratory creative that generates a hide rate **above the Negative Signal ceiling (var 51)** in the first 7 days → pause and diagnose, do not promote

---

## ⚠️ CRITICAL NOTES

> **Without pre-defined lifecycle triggers, creative transitions happen based on gut feel or panic.** This produces premature retirements of creatives that needed more time, and overdue retirements of creatives that were accumulating saturation.

> **The Control creative is the reference point for all comparisons.** Never modify it — only retire it. If it needs to be "updated," the update is a new Variation A.

> **New exploratory creatives need a minimum budget and time window before evaluation.** Define this floor upfront — not every exploratory creative needs to "work" in the first 3 days.

---

## Relationships

### Requires Input From
- [[../PART-IV — Creative & Delivery Variables/24 — Fatigue Threshold|24 — Fatigue Threshold]] — Fatigue signals trigger Control→Fatiguing
- [[../PART-IV — Creative & Delivery Variables/51 — Negative Signal Profile|51 — Negative Signal Profile]] — Negative signal ceilings trigger Disqualification
- [[../PART-V — Operational Variables/21 — Observation Window|21 — Observation Window]] — Observation window must complete before lifecycle evaluations
- [[../PART-III — User State Variables/50 — S0·S1 Behavioral State Definition|50 — S0/S1]] — True S1 definition required to distinguish genuine progress from false learning
- [[../PART-IV — Creative & Delivery Variables/22 — Portfolio Plan|22 — Portfolio Plan]] — Portfolio structure defines what transitions are possible

### Interacts With
- [[../PART-V — Operational Variables/53 — Frequency Cap|53 — Frequency Cap]] — Frequency cap affects how quickly creatives accumulate exposure and fatigue
