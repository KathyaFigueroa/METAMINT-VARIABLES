# META ADS SYSTEM — Mermaid Diagrams
*55-Variable Architecture · Full Dependency Map*

---

## DIAGRAM 1 — System Architecture (Tier Flow)

```mermaid
graph TD
    subgraph P0["PART-0 · Preconditions  ⬛"]
        V48["48 · Offer Structure"]
        V49["49 · Quality Signal Benchmarks"]
    end

    subgraph P1["PART-I · Foundation Variables  🔷"]
        V01["01 · Problem Space (PS)"]
        V02["02 · Outcome Function (OF)"]
        V03["03 · Brand Role (BR)"]
    end

    subgraph P2["PART-II · Campaign Configuration  🟦"]
        V04["04 · Cognitive Stage ★ MASTER"]
        V05["05 · Value Expression Type (VE)"]
        V06["06 · Emotional Axis (EA)"]
        V07["07 · Abstraction Level (AL)"]
        V08["08 · CTA Intensity Range (CTA-R)"]
        V09["09 · Semantic Consistency Rules (SCR)"]
        V17["17 · Bid Strategy"]
        V27["27 · Pixel & Conversion Tracking"]
    end

    subgraph P3["PART-III · User State Variables  🟩"]
        V10["10 · Buyer Stage Awareness"]
        V11["11 · Problem Awareness Level"]
        V12["12 · Sophistication Level"]
        V13["13 · Purchase Intent Indicators"]
        V50["50 · S0/S1 Behavioral State"]
    end

    subgraph P4["PART-IV · Creative & Delivery Variables  🟧"]
        V14["14 · Hook Type"]
        V15["15 · Proof Mechanism"]
        V16["16 · Emotional Framing"]
        V22["22 · Portfolio Plan"]
        V24["24 · Fatigue Threshold"]
        V51["51 · Negative Signal Profile"]
    end

    subgraph P5["PART-V · Operational Variables  🟨"]
        V18["18 · Attribution Window"]
        V19["19 · Budget Allocation"]
        V20["20 · Exclusion Logic"]
        V21["21 · Observation Window"]
        V26["26 · Audience Pool Sizes"]
        V52["52 · Creative Lifecycle Triggers"]
        V53["53 · Frequency Cap"]
    end

    subgraph P6["PART-VI · Technical Preconditions  🟥"]
        V28["28 · Account History"]
        V29["29 · Competitive Context"]
    end

    subgraph P7["PART-VII · Architecture Variables  🟪"]
        V23["23 · Placement Selection"]
        V25["25 · Ad Set Context Logic"]
        V30["30 · Ad Set Audience Size"]
    end

    subgraph P8["PART-VIII · Environmental Variables  🌐"]
        V31["31 · Geography"]
    end

    subgraph P9["PART-IX · Creative Construction  ⬜ OUTPUTS"]
        V32["CV-01 · Format & Aspect Ratio"]
        V33["CV-02 · Ad Type"]
        V34["CV-03 · Hook Content"]
        V35["CV-04 · Body Content"]
        V36["CV-05 · Proof Type & Unit"]
        V37["CV-06 · CTA Text & Action"]
        V38["CV-07 · Primary Text"]
        V39["CV-08 · Headline"]
        V40["CV-09 · Visual Composition"]
        V41["CV-10 · Production Style"]
        V42["CV-11 · Audio Design"]
        V43["CV-12 · Text Overlays"]
        V44["CV-13 · Landing Page Alignment"]
        V45["CV-14 · Narrative Arc"]
        V46["CV-15 · Visual Pacing"]
        V47["CV-16 · Variation Axis"]
        V54["CV-17 · Landing Page Definition"]
        V55["CV-18 · CTR-CVR Threshold"]
    end

    P0 --> P1
    P1 --> P2
    P3 -.->|validates| P2
    P2 --> P4
    P4 --> P5
    P6 -.->|constrains| P2
    P6 -.->|constrains| P5
    P8 --> P7
    P7 --> P9
    P5 --> P9
    P4 --> P9
    P3 --> P9
    P2 --> P9
    P1 --> P9
    P0 --> P9
```

---

## DIAGRAM 2 — Variable Dependency Map (Full Detail)

```mermaid
graph TD

    %% ── TIER 0: PRECONDITIONS ──────────────────────────────
    V48["48 · Offer Structure"]
    V49["49 · Quality Benchmarks"]

    %% ── TIER 1: FOUNDATION ────────────────────────────────
    V01["01 · Problem Space PS"]
    V02["02 · Outcome Function OF"]
    V03["03 · Brand Role BR"]

    %% ── TIER 2: CAMPAIGN CONFIGURATION ───────────────────
    V04["04 · Cognitive Stage ★"]
    V05["05 · Value Expression VE"]
    V06["06 · Emotional Axis EA"]
    V07["07 · Abstraction Level AL"]
    V08["08 · CTA-R"]
    V09["09 · SCR"]
    V17["17 · Bid Strategy"]

    %% ── TIER 3: USER STATE ────────────────────────────────
    V10["10 · Buyer Stage Awareness"]
    V11["11 · Problem Awareness"]
    V12["12 · Sophistication Level"]
    V13["13 · Purchase Intent"]
    V50["50 · S0/S1 Behavioral State"]

    %% ── TIER 4: CREATIVE & DELIVERY ───────────────────────
    V14["14 · Hook Type"]
    V15["15 · Proof Mechanism"]
    V16["16 · Emotional Framing"]
    V22["22 · Portfolio Plan"]
    V24["24 · Fatigue Threshold"]
    V51["51 · Negative Signal Profile"]

    %% ── TIER 5: OPERATIONAL ───────────────────────────────
    V18["18 · Attribution Window"]
    V19["19 · Budget Allocation"]
    V20["20 · Exclusion Logic"]
    V21["21 · Observation Window"]
    V26["26 · Audience Pool Sizes"]
    V52["52 · Creative Lifecycle"]
    V53["53 · Frequency Cap"]

    %% ── TIER 6: TECHNICAL PRECONDITIONS ──────────────────
    V28["28 · Account History"]
    V29["29 · Competitive Context"]

    %% ── TIER 7: ARCHITECTURE ──────────────────────────────
    V23["23 · Placement Selection"]
    V25["25 · Ad Set Context Logic"]
    V30["30 · Ad Set Audience Size"]

    %% ── TIER 8: ENVIRONMENTAL ─────────────────────────────
    V31["31 · Geography"]

    %% ── TIER 9: CREATIVE CONSTRUCTION (OUTPUTS) ──────────
    V32["CV-01 · Format & Aspect Ratio"]
    V33["CV-02 · Ad Type"]
    V34["CV-03 · Hook Content"]
    V35["CV-04 · Body Content"]
    V36["CV-05 · Proof Type & Unit"]
    V37["CV-06 · CTA Text & Action"]
    V38["CV-07 · Primary Text"]
    V39["CV-08 · Headline"]
    V40["CV-09 · Visual Composition"]
    V41["CV-10 · Production Style"]
    V42["CV-11 · Audio Design"]
    V43["CV-12 · Text Overlays"]
    V44["CV-13 · Landing Alignment"]
    V45["CV-14 · Narrative Arc"]
    V46["CV-15 · Visual Pacing"]
    V47["CV-16 · Variation Axis"]
    V54["CV-17 · Landing Page Def"]
    V55["CV-18 · CTR-CVR Threshold"]

    %% ═══════════════════════════════════════════════════════
    %% DEPENDENCY ARROWS
    %% ═══════════════════════════════════════════════════════

    %% TIER 0 → downstream
    V48 --> V09
    V48 --> V44
    V48 --> V54
    V49 --> V51
    V49 --> V55

    %% TIER 1: PS (01) →
    V01 --> V02
    V01 --> V04
    V01 --> V06
    V01 --> V09
    V01 --> V14
    V01 --> V34

    %% TIER 1: OF (02) →
    V02 --> V06
    V02 --> V45

    %% TIER 1: BR (03) →
    V03 --> V08
    V03 --> V15
    V03 --> V41
    V03 --> V42
    V03 --> V51

    %% TIER 2: CS (04) → MASTER CONTROL
    V04 --> V05
    V04 --> V07
    V04 --> V08
    V04 --> V14
    V04 --> V17
    V04 --> V20
    V04 --> V25
    V04 --> V33
    V04 --> V39
    V04 --> V45
    V04 --> V46
    V04 --> V53

    %% TIER 2: VE (05) →
    V05 --> V35
    V05 --> V45

    %% TIER 2: EA (06) →
    V06 --> V16
    V06 --> V37
    V06 --> V38
    V06 --> V42
    V06 --> V46

    %% TIER 2: AL (07) →
    V07 --> V35
    V07 --> V38

    %% TIER 2: CTA-R (08) →
    V08 --> V37
    V08 --> V39
    V08 --> V54

    %% TIER 2: SCR (09) →
    V09 --> V34
    V09 --> V36
    V09 --> V38
    V09 --> V39
    V09 --> V54

    %% TIER 2: Bid Strategy (17) ← budget & history feed it
    V19 --> V17
    V28 --> V17

    %% TIER 3: User State → validates upstream
    V10 --> V04
    V11 --> V04
    V11 --> V05
    V11 --> V14
    V12 --> V07
    V12 --> V14
    V12 --> V15
    V12 --> V34
    V13 --> V18
    V13 --> V25
    V13 --> V50
    V50 --> V51
    V50 --> V52
    V50 --> V55

    %% TIER 4: Creative & Delivery →
    V14 --> V22
    V14 --> V34
    V15 --> V22
    V15 --> V36
    V16 --> V38
    V16 --> V40
    V16 --> V42
    V16 --> V46
    V22 --> V24
    V22 --> V47
    V22 --> V52
    V24 --> V52
    V51 --> V52
    V51 --> V53

    %% TIER 5: Operational →
    V18 --> V21
    V19 --> V21
    V26 --> V24
    V26 --> V53

    %% TIER 6: Technical Preconditions →
    V28 --> V04
    V29 --> V14
    V29 --> V15
    V29 --> V19
    V29 --> V40
    V29 --> V41

    %% TIER 7: Architecture →
    V23 --> V32
    V23 --> V33
    V25 --> V20
    V25 --> V30
    V31 --> V19
    V31 --> V30
```

---

## DIAGRAM 3 — Creative Construction Inputs (CV Variables Only)

```mermaid
graph LR

    subgraph INPUTS["Strategy Inputs"]
        V01["01 PS"]
        V02["02 OF"]
        V03["03 BR"]
        V04["04 CS"]
        V05["05 VE"]
        V06["06 EA"]
        V07["07 AL"]
        V08["08 CTA-R"]
        V09["09 SCR"]
        V14["14 Hook"]
        V15["15 Proof"]
        V16["16 Framing"]
        V22["22 Portfolio"]
        V23["23 Placement"]
        V29["29 Competitive"]
        V48["48 Offer"]
        V49["49 Benchmarks"]
    end

    subgraph CV["Creative Construction Outputs"]
        V32["CV-01 · Format & Aspect Ratio"]
        V33["CV-02 · Ad Type"]
        V34["CV-03 · Hook Content"]
        V35["CV-04 · Body Content"]
        V36["CV-05 · Proof Type & Unit"]
        V37["CV-06 · CTA Text & Action"]
        V38["CV-07 · Primary Text"]
        V39["CV-08 · Headline"]
        V40["CV-09 · Visual Composition"]
        V41["CV-10 · Production Style"]
        V42["CV-11 · Audio Design"]
        V43["CV-12 · Text Overlays"]
        V44["CV-13 · Landing Alignment"]
        V45["CV-14 · Narrative Arc"]
        V46["CV-15 · Visual Pacing"]
        V47["CV-16 · Variation Axis"]
        V54["CV-17 · Landing Page Def"]
        V55["CV-18 · CTR-CVR Threshold"]
    end

    V23 --> V32
    V04 --> V33
    V23 --> V33
    V14 --> V34
    V01 --> V34
    V09 --> V34
    V05 --> V35
    V07 --> V35
    V06 --> V35
    V09 --> V35
    V15 --> V36
    V09 --> V36
    V08 --> V37
    V06 --> V37
    V09 --> V38
    V06 --> V38
    V07 --> V38
    V08 --> V38
    V04 --> V39
    V09 --> V39
    V16 --> V40
    V29 --> V40
    V03 --> V41
    V29 --> V41
    V06 --> V42
    V03 --> V42
    V42 --> V43
    V48 --> V44
    V09 --> V44
    V08 --> V44
    V04 --> V45
    V05 --> V45
    V02 --> V45
    V06 --> V45
    V04 --> V46
    V06 --> V46
    V16 --> V46
    V22 --> V47
    V48 --> V54
    V09 --> V54
    V08 --> V54
    V49 --> V55
```

---

*Generated from META-ADS-VAULT · 55 Variables · 10 Tiers*
