# 13 — Purchase Intent Indicators
**Part:** [[../00 — Master Index|PART III — User State Variables]]
**Sources:** `RESEARCH` · `SYSTEM GEN`

---

## What This Variable Does

Defines the specific behavioral signals that identify high-intent users in the ad account. This determines the Decision-stage audience pool composition and attribution window length.

---

## RESEARCH — What to Find

Research what behavioral signals indicate high purchase intent in this specific category:
- Time-on-page benchmarks
- Scroll depth patterns
- Number of return visits before purchase
- Typical consideration window length (days from first touch to conversion)
- Analyze available industry conversion benchmarks

---

## SYSTEM GEN — Output

Define the specific behavioral signals that identify high-intent users in the ad account:
- Which pixel events constitute a valid intent signal
- Which engagement windows define intent
- Which interaction types constitute a valid intent signal for retargeting
- Attribution window length consistent with consideration window

---

## How Sources Integrate

Research establishes category norms. System Generation translates those norms into specific **Meta audience definitions** and **event window configurations**.

---

## Relationships

### Feeds Into (Downstream Variables)

| Variable | How Purchase Intent Influences It |
|---|---|
| [[../PART-V — Operational Variables/18 — Attribution Window|18 — Attribution Window]] | Consideration window length → attribution window |
| [[../PART-VII — Architecture Variables/25 — Ad Set Context Logic|25 — Ad Set Context Logic]] | Intent signals define Decision stage retargeting pool |
| [[../PART-V — Operational Variables/26 — Audience Pool Sizes|26 — Audience Pool Sizes]] | Intent signal definition determines retargeting pool size |
| [[../PART-III — User State Variables/50 — S0·S1 Behavioral State Definition|50 — S0/S1]] | Intent indicators become part of S1 definition at Decision stage |
