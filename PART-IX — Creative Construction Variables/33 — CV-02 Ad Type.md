# 33 — CV-02: Ad Type (Video / Static / Carousel)
**Part:** [[../00 — Master Index|PART IX — Creative Construction Variables]]
**Sources:** `RESEARCH` · `SYSTEM GEN`

---

## What This Variable Does

Selects ad type based on CS, production capacity, and research findings.

---

## RESEARCH — Performance Patterns

| Ad Type | Best For |
|---|---|
| **Video** | Exploration/Identification — attention capture |
| **Static** | Decision stage — faster cognitive load, strong proof |
| **Carousel** | Only when multiple distinct proof points need individual frames |

---

## SYSTEM GEN — Selection Rules

| CS Stage | Preferred Ad Type |
|---|---|
| **Exploration / Identification** | Video (generally outperforms static for attention capture) |
| **Decision** | Static with strong proof (can outperform video — faster cognitive load) |
| **Any** | Carousel only for multiple distinct proof points — NOT as default |

---

## Relationships

### Derived From
- [[../PART-II — Campaign Configuration/04 — Cognitive Stage (CS)|04 — CS]] — Stage informs ad type preference
- [[../PART-VII — Architecture Variables/23 — Placement Selection|23 — Placement Selection]] — Placement informs ad type viability

### Feeds Into
- [[../PART-IX — Creative Construction Variables/46 — CV-15 Visual Pacing|46 — CV-15]] — Only applies to video
- [[../PART-IX — Creative Construction Variables/42 — CV-11 Audio Design|42 — CV-11]] — Only fully applies to video
