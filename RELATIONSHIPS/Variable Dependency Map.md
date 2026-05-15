# Variable Dependency Map
## Complete Derivation & Influence Graph — 55 Variables

This map shows **which variables control which**, organized by influence direction.

---

## TIER 0 — Immutable Preconditions
*Set first. Cannot change without restarting the system.*

```
48 — Offer Structure ──────────────→ SCR (09), CV-13 (44), CV-17 (54)
49 — Quality Benchmarks ───────────→ Negative Signal Profile (51), CTR-CVR Threshold (55)
```

---

## TIER 1 — Foundation (Immutable System Identity)
*If any of these change, it is a new system.*

```
01 — Problem Space (PS)
  ├──→ 02 — Outcome Function (OF)     [defines the "after" state]
  ├──→ 06 — Emotional Axis (EA)       [PS symptoms → negative state]
  ├──→ 04 — Cognitive Stage (CS)      [informs realistic entry stage]
  ├──→ 09 — SCR                       [PS = immutable theme]
  ├──→ 14 — Hook Type                 [problem determines hook territory]
  └──→ 34 — CV-03 Hook Content        [PS language = raw hook material]

02 — Outcome Function (OF)
  ├──→ 06 — Emotional Axis (EA)       [OF → positive state]
  └──→ 45 — CV-14 Narrative Arc       [arc ends at OF state]

03 — Brand Role (BR)
  ├──→ 08 — CTA-R                     ["Beside" caps CTA intensity]
  ├──→ 15 — Proof Mechanism           ["Above"=authority; "Beside"=peer proof]
  ├──→ 51 — Negative Signal Profile   ["Above" tolerates less rejection]
  ├──→ 41 — CV-10 Production Style    ["Above"=polished; "Beside"=UGC]
  └──→ 42 — CV-11 Audio Design        [voice authority level]
```

---

## TIER 2 — Campaign Configuration (Derived from Foundation)

```
04 — Cognitive Stage (CS)   [MASTER CONTROL — most variables derive from CS]
  ├──→ 05 — VE               [1:1 derivation — closed set of 4]
  ├──→ 07 — AL               [Exploration=High-Med; Decision=Low]
  ├──→ 08 — CTA-R            [Passive→Informational→Commitment→Action]
  ├──→ 14 — Hook Type        [stage determines hook category]
  ├──→ 17 — Bid Strategy     [Exploration=Highest Volume; Decision=Cost/Bid Cap]
  ├──→ 20 — Exclusion Logic  [stage determines what to exclude]
  ├──→ 25 — Ad Set Context Logic  [broad→soft retargeting→pure retargeting]
  ├──→ 45 — CV-14 Narrative Arc  [arc structure by stage]
  └──→ 53 — Frequency Cap    [Decision=1-2/week; Exploration=3-6/week]

05 — Value Expression Type (VE)
  ├──→ 35 — CV-04 Body Content   [INSIGHT/VALIDATION/FRAMEWORK/SYSTEM structure]
  └──→ 45 — CV-14 Narrative Arc  [narrative approach by VE type]

06 — Emotional Axis (EA)
  ├──→ 16 — Emotional Framing    [HOW the EA transition is shown]
  ├──→ 42 — CV-11 Audio Design   [tone follows EA direction]
  ├──→ 46 — CV-15 Visual Pacing  [arc from negative to positive]
  ├──→ 37 — CV-06 CTA Text       [CTA emotional framing matches positive state]
  └──→ 38 — CV-07 Primary Text   [language register matches EA]

07 — Abstraction Level (AL)
  ├──→ 35 — CV-04 Body Content   [body within AL constraints]
  └──→ 38 — CV-07 Primary Text   [copy abstraction constrained by AL]

08 — CTA-R
  ├──→ 37 — CV-06 CTA Text       [text derived directly from CTA-R]
  ├──→ 39 — CV-08 Headline       [Decision stage can carry offer specifics]
  └──→ 54 — CV-17 Landing Page   [landing CTA must match CTA-R]

09 — SCR
  ├──→ 38 — CV-07 Primary Text   [copy follows SCR exactly]
  ├──→ 34 — CV-03 Hook Content   [hook cannot violate SCR language rules]
  ├──→ 36 — CV-05 Proof Type     [proof cannot exceed SCR claim limits]
  └──→ 54 — CV-17 Landing Page   [landing headline = SCR core promise]
```

---

## TIER 3 — User State (Research-Validated)

```
10 — Buyer Stage Awareness
  └──→ 04 — CS                   [validates CS assignment]

11 — Problem Awareness Level
  ├──→ 04 — CS                   [key input to CS assignment]
  ├──→ 05 — VE                   [Unaware→Insight; Aware→Validation/Framework]
  └──→ 14 — Hook Type            [Unaware=revelation; Aware=normalization]

12 — Sophistication Level
  ├──→ 07 — AL                   [high sophistication may require lower AL]
  ├──→ 14 — Hook Type            [high = mechanism differentiation hook]
  ├──→ 15 — Proof Mechanism      [high = more specific proof required]
  └──→ 34 — CV-03 Hook Content   [hook complexity scales with sophistication]

13 — Purchase Intent Indicators
  ├──→ 18 — Attribution Window   [consideration window → attribution window]
  ├──→ 25 — Ad Set Context Logic [intent signals define Decision retargeting]
  └──→ 50 — S0/S1 Definition    [intent indicators become S1 at Decision]

50 — S0/S1 Behavioral State Definition
  ├──→ 52 — Creative Lifecycle   [true S1 required for lifecycle decisions]
  ├──→ 51 — Negative Signal Profile  [false progress patterns calibrate ceilings]
  └──→ 55 — CTR-CVR Threshold    [CTR-CVR gap = false progress signal]
```

---

## TIER 4 — Creative & Delivery Variables

```
14 — Hook Type
  ├──→ 34 — CV-03 Hook Content   [type defines structure; CV-03 engineers content]
  └──→ 22 — Portfolio Plan       [Variation A = hook variations]

15 — Proof Mechanism
  ├──→ 36 — CV-05 Proof Type     [CV-05 executes the proof type locked here]
  └──→ 22 — Portfolio Plan       [Variation B can include proof variations]

16 — Emotional Framing
  ├──→ 40 — CV-09 Visual Composition  [first frame reflects EA direction]
  ├──→ 46 — CV-15 Visual Pacing   [pacing arc follows EA direction]
  ├──→ 42 — CV-11 Audio Design    [audio mirrors emotional direction]
  └──→ 38 — CV-07 Primary Text    [language register throughout]

22 — Portfolio Plan
  ├──→ 52 — Creative Lifecycle    [lifecycle triggers govern transitions]
  ├──→ 24 — Fatigue Threshold     [applies per creative in portfolio]
  └──→ 47 — CV-16 Variation Axis  [axis must match portfolio cluster]

24 — Fatigue Threshold
  └──→ 52 — Creative Lifecycle    [fatigue signals trigger Control→Fatiguing]

51 — Negative Signal Profile
  ├──→ 52 — Creative Lifecycle    [hide rate ceiling triggers Disqualification]
  └──→ 53 — Frequency Cap         [rising hide rate + rising frequency = saturation]
```

---

## TIER 5 — Operational Variables

```
18 — Attribution Window
  └──→ 21 — Observation Window   [obs window ≥ attribution window]

19 — Budget Allocation
  ├──→ 21 — Observation Window   [budget determines learning speed]
  └──→ 17 — Bid Strategy         [budget sufficiency determines viable strategies]

26 — Audience Pool Sizes
  ├──→ 24 — Fatigue Threshold    [small pools fatigue faster]
  └──→ 53 — Frequency Cap        [small pools need tighter caps]

52 — Creative Lifecycle Triggers
  [requires: 24 Fatigue, 51 Neg. Signals, 21 Obs. Window, 50 S0/S1, 22 Portfolio]

53 — Frequency Cap
  [requires: 04 CS, 26 Pool Sizes]
  [interacts: 51 Neg. Signal Profile, 24 Fatigue]
```

---

## TIER 6 — Technical Preconditions

```
28 — Account History
  ├──→ 04 — CS                   [new accounts must start at Exploration]
  └──→ 17 — Bid Strategy         [history determines viable strategies]

29 — Competitive Context
  ├──→ 14 — Hook Type            [high competition → stronger differentiation]
  ├──→ 15 — Proof Mechanism      [high density → more specific proof]
  ├──→ 19 — Budget Allocation    [CPM expectations affect budget needs]
  ├──→ 40 — CV-09 Visual Composition  [differentiate from dominant patterns]
  └──→ 41 — CV-10 Production Style    [informed by what competitors do]
```

---

## TIER 7 — Architecture Variables

```
23 — Placement Selection
  ├──→ 32 — CV-01 Format         [placement determines aspect ratio]
  └──→ 33 — CV-02 Ad Type        [placement informs ad type]

25 — Ad Set Context Logic
  [derived from: 04 CS, 13 Purchase Intent]
  [interacts with: 20 Exclusion Logic, 30 Ad Set Audience Size]

30 — Ad Set Audience Size
  [derived from: 26 Pool Sizes, 25 Context Logic]
  [interacts with: 19 Budget, 31 Geography]
```

---

## TIER 8 — Environmental

```
31 — Geography
  ├──→ 30 — Ad Set Audience Size  [geo determines available pool]
  └──→ 19 — Budget Allocation     [CPM variation affects budget needs]
```

---

## TIER 9 — Creative Construction (CV-01 through CV-18)

All CV variables are execution-level variables — they are the **outputs** of the system, not inputs. They execute decisions already made by Tiers 1-8.

| CV Variable | Primary Derivation |
|---|---|
| CV-01 Format | ← Placement Selection (23) |
| CV-02 Ad Type | ← CS (04) + Placement (23) |
| CV-03 Hook Content | ← Hook Type (14) + PS (01) + SCR (09) |
| CV-04 Body Content | ← VE (05) + AL (07) + EA (06) + SCR (09) |
| CV-05 Proof Type | ← Proof Mechanism (15) + SCR (09) |
| CV-06 CTA Text | ← CTA-R (08) + EA (06) |
| CV-07 Primary Text | ← SCR (09) + EA (06) + AL (07) + CTA-R (08) |
| CV-08 Headline | ← CS (04) + SCR (09) |
| CV-09 Visual Composition | ← Emotional Framing (16) + Competitive (29) |
| CV-10 Production Style | ← BR (03) + Competitive (29) |
| CV-11 Audio Design | ← EA (06) + BR (03) |
| CV-12 Text Overlays | ← CV-11 Audio (paired) |
| CV-13 Landing Alignment | ← Offer (48) + SCR (09) + CTA-R (08) |
| CV-14 Narrative Arc | ← CS (04) + VE (05) + OF (02) + EA (06) |
| CV-15 Visual Pacing | ← CS (04) + EA (06) + Emotional Framing (16) |
| CV-16 Variation Axis | ← Portfolio Plan (22) |
| CV-17 Landing Page Def. | ← Offer (48) + SCR (09) + CTA-R (08) |
| CV-18 CTR-CVR Threshold | ← Quality Benchmarks (49) |
