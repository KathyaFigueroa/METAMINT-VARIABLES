# 54 — CV-17: Landing Page Definition ★ NEW
**Part:** [[../00 — Master Index|PART IX — Creative Construction Variables]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** The landing page is NOT a "later" problem. It is a campaign PRECONDITION. More campaigns fail because of landing page misalignment than because of bad creative.

---

## What This Variable Does

Defines the landing page as a **system precondition**, not just an audit item. If any required element is absent, the landing page is not ready and the campaign should not launch.

---

## CLIENT INPUT — Questions to Answer

- Does the landing page for this campaign currently exist?
- What is its current structure: headline, body, CTA, social proof elements?
- What is the primary action the landing page is asking the user to take?
- Is there a guarantee, urgency element, or risk-reversal visible above the fold?
- What is the page load speed?
- Is it mobile-optimized?

---

## SYSTEM GEN — Required Elements Above the Fold

| Required Element | Requirement |
|---|---|
| **Headline** | Matches ad promise language (SCR alignment) |
| **Subheadline** | Expands the mechanism |
| **Primary proof element** | At least one |
| **CTA button** | Same verb as ad CTA (CTA-R alignment) |

**Audit standard:** The landing page must fulfill the [[../PART-0 — Preconditions/48 — Offer Structure|Offer Statement]] completely:
- Price
- Mechanism
- Guarantee
- Result

---

## How Sources Integrate

Client provides access to the existing landing page and its current state. System Generation audits it against the Offer Statement, SCR, and CTA-R — and defines exactly what must be present before campaign launch. This is a **hard precondition, not a recommendation**.

---

## ⚠️ CRITICAL NOTES

> **The landing page is NOT a "later" problem.** It is a campaign precondition. More campaigns fail because of landing page misalignment than because of bad creative.

> **Post-click bounce rate is a quality signal that affects future delivery confidence.** A campaign with strong creative and a weak landing page teaches the system to penalize the creative — unfairly attributing the landing's failure to the ad.

> **Mobile optimization is not optional.** Most Meta traffic is mobile. A landing page that is slow or hard to navigate on mobile produces the same effect as a bad ad.

---

## Relationships

### Must Fulfill
- [[../PART-0 — Preconditions/48 — Offer Structure|48 — Offer Structure]] — Offer Statement = audit standard
- [[../PART-II — Campaign Configuration/09 — Semantic Consistency Rules (SCR)|09 — SCR]] — Core promise language must appear on landing
- [[../PART-II — Campaign Configuration/08 — CTA Intensity Range (CTA-R)|08 — CTA-R]] — Landing CTA verb must match ad CTA exactly

### Monitored By
- [[../PART-IX — Creative Construction Variables/55 — CV-18 CTR-CVR Threshold|55 — CV-18 CTR-CVR Threshold]] — High CTR + low CVR signals landing mismatch
- [[../PART-IV — Creative & Delivery Variables/51 — Negative Signal Profile|51 — Negative Signal Profile]] — Post-click bounce rate ceiling
