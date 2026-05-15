# 06 — Emotional Axis (EA)
**Part:** [[../00 — Master Index|PART II — Campaign Configuration]]
**Sources:** `CLIENT INPUT` · `SYSTEM GEN`
**Critical Rule:** One EA per campaign. Never two emotional axes in the same campaign.

---

## What This Variable Does

Defines the emotional direction the campaign carries the audience through: from a negative state to a positive state. EA governs audio tone, visual pacing, language register, and CTA emotional framing.

---

## CLIENT INPUT — Questions to Answer

- What is the dominant **negative emotional state** their audience is in before encountering the product?
- What is the **positive state** they are moving toward?
- Examples: stressed → calm | confused → clear | stuck → moving | insecure → confident

---

## SYSTEM GEN — Output Format

Formalize EA as a directional pair:

> **[negative state] → [positive state]**

**Validation rules:**
- The **negative state** must align with the behavioral symptoms of [[../PART-I — Foundation Variables/01 — Problem Space (PS)|PS]]
- The **positive state** must align with [[../PART-I — Foundation Variables/02 — Outcome Function (OF)|OF]]
- If client gives multiple emotional states → collapse to the single dominant transition that most directly maps PS→OF

---

## How Sources Integrate

Client names the emotional territory from their experience with customers. System Generation formalizes the exact pair, validates it against PS and OF, and locks the axis.

---

## ⚠️ CRITICAL NOTES

> **"Overwhelm → control" and "fear → hope" cannot coexist in one campaign.** Pick the dominant axis and hold it without exception across all creatives.

---

## Relationships

### Derived From (Upstream Variables)
- [[../PART-I — Foundation Variables/01 — Problem Space (PS)|01 — PS]] — PS symptoms → negative emotional state
- [[../PART-I — Foundation Variables/02 — Outcome Function (OF)|02 — OF]] — OF end state → positive emotional state

### Feeds Into (Downstream Variables)

```
EA ──→ Emotional Framing (16)     — HOW the transition is shown
EA ──→ CV-11 Audio Design         — tone and voice direction
EA ──→ CV-15 Visual Pacing        — arc from negative to positive pacing
EA ──→ CV-09 Visual Composition   — first frame reflects negative state; resolution reflects positive
```

| Variable | How EA Influences It |
|---|---|
| [[../PART-IV — Creative & Delivery Variables/16 — Emotional Framing|16 — Emotional Framing]] | Framing defines HOW the EA transition is communicated (EA defines WHAT) |
| [[../PART-IX — Creative Construction Variables/42 — CV-11 Audio Design|42 — CV-11]] | EA determines audio tone and pacing arc |
| [[../PART-IX — Creative Construction Variables/46 — CV-15 Visual Pacing|46 — CV-15]] | EA drives editing rhythm — chaotic → controlled mirrors EA transition |
| [[../PART-IX — Creative Construction Variables/37 — CV-06 CTA Text & Action|37 — CV-06]] | CTA emotional framing matches the positive state |
| [[../PART-IX — Creative Construction Variables/38 — CV-07 Primary Text|38 — CV-07]] | Language register must match EA direction |
