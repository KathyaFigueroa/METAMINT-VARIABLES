# 48 — Offer Structure ★ NEW
**Part:** [[../00 — Master Index|PART 0 — Preconditions]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Status:** Must be defined BEFORE any campaign configuration begins.

---

## What This Variable Does

Defines the exact product or service being advertised in its complete structural form. The Offer Statement becomes the **non-negotiable reference standard** for the entire campaign system.

---

## CLIENT INPUT — Questions to Answer

- What is the exact product or service being advertised in this campaign?
- What is the price point, payment model (one-time, subscription, installment)?
- Is there a guarantee, trial period, or risk-reversal element?
- What is the delivery mechanism (digital, in-person, hybrid)?
- What makes this offer structurally different from the closest competitor?
- What specific result does the buyer get, by when, under what conditions?

---

## SYSTEM GEN — Output Format

Formalize the offer as a single **Offer Statement**:

> **"[WHO] gets [WHAT SPECIFIC RESULT] in [TIMEFRAME] via [MECHANISM] with [GUARANTEE/RISK-REVERSAL], for [PRICE]."**

---

## How Sources Integrate

Client provides all raw components. System Generation structures them into the Offer Statement format — a vague or incomplete client description must be pushed back on before proceeding.

> The Offer Statement is the **reference document** that all creative assets are audited against.

---

## What the Offer Statement Controls

| Downstream Element | Rule |
|---|---|
| Landing Page | Must say exactly what the Offer Statement says |
| Proof | Must validate the claims in the Offer Statement |
| Copy Claims | Cannot exceed what the Offer Statement allows |
| CTA | Must ask the user to commit to what the Offer Statement describes |

---

## ⚠️ CRITICAL NOTES

> **This variable is the most commonly missing input.** Agencies receive a vague brief and build ads before the offer is formally defined. The result is creative that cannot be evaluated because there is no reference standard.

> **If the offer changes mid-campaign, it is NOT an iteration. It is a new campaign.** The offer is as immutable as PS and OF once the system is live.

> **If the offer cannot be stated in the Offer Statement structure, it is not yet defined enough to run ads against.**

---

## Relationships

### Feeds Into (Downstream Variables)
- [[../PART-II — Campaign Configuration/09 — Semantic Consistency Rules (SCR)|09 — SCR]] — Offer Statement sets the core promise and claim limits
- [[../PART-IX — Creative Construction Variables/44 — CV-13 Landing Page Alignment|44 — CV-13 Landing Page Alignment]] — Landing must fulfill the Offer Statement exactly
- [[../PART-IX — Creative Construction Variables/54 — CV-17 Landing Page Definition|54 — CV-17 Landing Page Definition]] — Audited against the Offer Statement

### Immutability Rule
Once locked, Offer Structure is as immutable as [[../PART-I — Foundation Variables/01 — Problem Space (PS)|PS]] and [[../PART-I — Foundation Variables/02 — Outcome Function (OF)|OF]]. Changing it = new campaign.
