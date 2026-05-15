# 27 — Pixel / Conversion Tracking Setup
**Part:** [[../00 — Master Index|PART II — Campaign Configuration]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** Never build a campaign targeting a conversion event that the pixel cannot generate at 50+ events per week at the ad set level.

---

## What This Variable Does

Audits the technical tracking foundation and determines whether it supports the intended campaign structure. If pixel event volume is insufficient, the system cannot run the desired CS.

---

## CLIENT INPUT — Questions to Answer

- Is the Meta Pixel installed and verified on the website?
- Are conversion events firing correctly (verified via Events Manager)?
- Is the Conversions API (CAPI) implemented server-side?
- What events are currently being tracked and at what volume?

---

## SYSTEM GEN — Audit Criteria

| Check | Requirement |
|---|---|
| **Optimization event volume** | >50 events/week per ad set to exit learning |
| **CAPI implementation** | Required for accurate attribution in iOS14+ environments |
| **Match quality score** | Verify in Events Manager before campaign launch |
| **Pixel verification** | Events Manager confirmation |

**If pixel event volume is insufficient** → System cannot run the desired CS → Force stage adjustment.

---

## How Sources Integrate

Client provides access and current setup status. System Generation performs the audit and determines whether the technical foundation supports the intended campaign structure — **or forces a stage adjustment**.

---

## ⚠️ CRITICAL NOTES

> **Never build a campaign targeting a conversion event that the pixel cannot generate at 50+ events per week at the ad set level.** This is a system requirement, not a preference.

> **CAPI is not optional for B2C campaigns with purchase optimization.** Without it, attribution degrades significantly post-iOS14.

---

## Relationships

### Feeds Into (Downstream Variables)

| Variable | How Pixel/Tracking Affects It |
|---|---|
| [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] | Pixel event volume determines viable CS |
| [[../PART-II — Campaign Configuration/17 — Bid Strategy|17 — Bid Strategy]] | Conversion history determines available bid strategies |
| [[../PART-V — Operational Variables/19 — Budget Allocation|19 — Budget Allocation]] | Minimum budget calculated from: (CPA × 50) ÷ 7 |
| [[../PART-V — Operational Variables/26 — Audience Pool Sizes|26 — Audience Pool Sizes]] | Pool must support 50 events/week at declared budget |
