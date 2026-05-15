# 08 — CTA Intensity Range (CTA-R)
**Part:** [[../00 — Master Index|PART II — Campaign Configuration]]
**Sources:** `SYSTEM GEN only`
**Critical Rule:** Define the min and max intensity allowed BEFORE writing any creative. CTA misalignment is one of the top sources of negative signals.

---

## What This Variable Does

Defines the minimum and maximum CTA intensity allowed for this campaign. CTA-R is derived from [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|CS]] and [[../PART-I — Foundation Variables/03 — Brand Role (BR)|BR]].

---

## SYSTEM GEN — Derivation Rule

### By Cognitive Stage

| CS Stage | CTA Intensity | Examples |
|---|---|---|
| **Exploration** | Passive / Curiosity | "See how it works", "Discover" |
| **Identification** | Informational | "Learn more" |
| **Validation** | Commitment Signal | "Register", "Get access" |
| **Decision** | Action / Purchase | "Buy", "Join", "Start" |

### BR Override Rule

> **"Beside" BR brands CANNOT use high-pressure action CTAs even at Decision stage.**

This is a hard constraint: BR position caps CTA intensity regardless of CS.

---

## ⚠️ CRITICAL NOTES

> **CTA misalignment is one of the top sources of negative signals.** A purchase CTA shown to Exploration-stage users spikes rejection rates and corrupts learning.

> **Define min and max intensity BEFORE writing any creative.**

---

## Relationships

### Derived From (Upstream Variables)
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — Primary derivation
- [[../PART-I — Foundation Variables/03 — Brand Role (BR)|03 — BR]] — BR position may reduce maximum intensity

### Feeds Into (Downstream Variables)

| Variable | How CTA-R Influences It |
|---|---|
| [[../PART-IX — Creative Construction Variables/37 — CV-06 CTA Text & Action|37 — CV-06 CTA Text & Action]] | CTA text and button label derived directly from CTA-R |
| [[../PART-IX — Creative Construction Variables/39 — CV-08 Headline|39 — CV-08 Headline]] | Decision stage headline can carry offer specifics |
| [[../PART-IX — Creative Construction Variables/54 — CV-17 Landing Page Definition|54 — CV-17 Landing Page Definition]] | Landing CTA must match ad CTA commitment level |
