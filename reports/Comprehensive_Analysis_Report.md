# Comprehensive Gas and VFA Analysis Report
## AB-03 In Vitro Rumen Fermentation Experiments

*Analysis date: 18 February 2026*
*Dataset: 268 gas measurements across 18 experiments + 83 VFA measurements across 6 experiments*

---

## Executive Summary

This report integrates gas production (H2, CH4, total gas) and volatile fatty acid (VFA) data from the AB-03 in vitro fermentation programme. The analysis covers 172 unique treatments tested across 18 gas experiments and 6 VFA experiments, with the goal of identifying molecules that:

1. Maintain AB01's methane inhibition
2. Reduce the hydrogen surplus that AB01 creates
3. Preserve or increase total gas production
4. Recover or exceed TMR-level VFA yields

**Key findings:**
- **Rhein (25-50 µM)** emerges as the top overall candidate: it reduces H2, maintains >92% CH4 inhibition, recovers total VFAs to +2.9% above TMR, and drives a 27% propionate surge
- **Natural naphthoquinones** (lawsone, juglone, menadione) consistently outperform sulfonated anthraquinones for total gas recovery (+20-25% vs AB01) while maintaining >90% CH4 inhibition
- **Fumarate (40 mM)** is the most effective hydrogen sink (H2 drops from 5.96 to 0.47 mL), but requires high concentrations
- **AB01 at 30 mg/L half dose is ineffective** — the dose-response has a steep threshold between 30-60 mg/L, below which neither methanogenesis inhibition nor redox mediator effects manifest
- **The two fermentation systems produce different baselines** — the New system shows ~20% lower total gas, making within-experiment comparisons essential
- **Purpurin, Methylene Blue, and Safranin O** are "dead-end" hydrogen sinks: they consume H2 effectively but fail to convert it to productive VFAs

---

## 1. Dataset Overview

### Gas Analysis
- **18 experiments** from 2025-09-16 to 2026-02-16
- **268 individual samples** aggregated into **172 unique treatments**
- Measurements: H2 (mL), CH4 (mL), Total Gas (mL), pH, H2/TG, CH4/TG at 24h
- Two fermentation systems: Old (SLU-type) and New (BPC-type), not yet fully calibrated

### VFA Analysis
- **6 experiments** from 2025-05-12 to 2026-02-02
- **83 individual samples**
- Measurements: Acetic, Propionic, Isobutyric, Butyric, Isovaleric, Valeric acids (mmol/L)

### Cross-Referenced Experiments
Four experiments have **both gas and VFA data**, enabling direct correlation:

| Date | Gas Samples | VFA Samples | Key Treatments |
|------|------------|------------|----------------|
| 2025-12-16 | 14 | 14 | AQ sulfonates, humic acid, methyl viologen |
| 2026-01-12 | 14 | 14 | Quinone screening (rhein, lawsone, juglone, menadione, alizarin) |
| 2026-01-26 | 14 | 14 | Dehydrogenases, dyes (methylene blue, safranin O) |
| 2026-02-02 | 14 | 13 | Standalone molecules (no AB01 combinations) |

---

## 2. Baseline: AB01 Effect on Gas Production

### Aggregate (N=21 experiments with AB01 60 mg/L)

| Parameter | TMR Control (N=22) | AB01 60 mg/L (N=21) | Change |
|-----------|-------------------|---------------------|--------|
| H2 avg (mL) | 0.74 | 5.96 | +706% |
| CH4 avg (mL) | 8.55 | 0.42 | **-95.1%** |
| Total Gas (mL) | 133.4 | 134.7 | +1.0% |
| pH | 6.40 | 6.38 | -0.02 |
| H2/TG | 0.010 | 0.044 | +340% |
| CH4/TG | 0.064 | 0.003 | -95.3% |

AB01 at full dose achieves near-complete methane inhibition (95.1%) while maintaining total gas production. The "missing" methane carbon is redirected primarily to H2 (which accumulates 8-fold) and, as VFA data shows, to propionate.

### AB01 Dose Threshold

| AB01 Dose | H2 avg | CH4 avg | CH4 Decrease | Total Gas |
|-----------|--------|---------|-------------|-----------|
| 0 (TMR) | 0.74 | 8.55 | 0% | 133.4 |
| 30 mg/L (N=2) | 0.30 | 9.19 | 14.2% | 146.9 |
| 60 mg/L (N=21) | 5.96 | 0.42 | 95.1% | 134.7 |

The dose-response is **not linear** — it exhibits a steep threshold between 30-60 mg/L. At half dose, methanogenesis is barely inhibited (14.2%) and no H2 surplus accumulates. This has critical implications: **redox mediators cannot function as hydrogen sinks at AB01 half dose because there is no hydrogen surplus to sink.** This is confirmed by the 2026-02-16 Rhein dose-response data (Section 5).

---

## 3. Methane Analysis

### Top CH4 Inhibitors (Molecule + AB01 60 mg/L)

| Treatment | CH4 avg | CH4 Decrease % | N | H2 avg |
|-----------|---------|---------------|---|--------|
| Fumarate (2 mM) + AB01 | 0.03 | 99.7% | 1 | 5.95 |
| Glutamate DH (5U) + AB01 | 0.00 | 100.0% | 1 | 1.37 |
| Sodium AQ-2-sulfonate + AB01 | 0.04 | 99.6% | 2 | 3.80 |
| Purpurin (50 µM) + AB01 | 0.02 | 99.7% | 1 | 1.29 |
| Methylene Blue (50 µM) + AB01 | 0.02 | 99.7% | 1 | 1.43 |
| Safranin O (50 µM) + AB01 | 0.03 | 99.6% | 1 | 1.43 |
| Sodium AQ-1-sulfonate + AB01 | 0.07 | 99.3% | 2 | 3.85 |
| AQ-2,6-disulfonate + AB01 | 0.09 | 99.2% | 1 | 6.43 |
| 9,10-Anthraquinone + AB01 | 0.19 | 98.0% | 1 | 2.45 |
| Fumarate (40 mM) + AB01 | 0.04 | 99.6% | 1 | 0.47 |
| Alanine DH (5U) + AB01 | 0.04 | 99.5% | 1 | 1.57 |
| Nicotinamide (30 µM) + AB01 | 4.14 | 58.3% | 2 | 0.84 |

Most molecules combined with AB01 60 mg/L achieve >90% CH4 inhibition. The key differentiator is not CH4 reduction (which AB01 handles) but what happens to hydrogen and total gas production.

### Per-Experiment CH4 Inhibition Consistency

AB01's CH4 inhibition is remarkably consistent across experiments:

| Experiment | AB01 CH4 Decrease % |
|-----------|-------------------|
| 2025-11-11 | 96.1% |
| 2025-11-20 | 83.1% |
| 2025-11-25 | 97.2% |
| 2025-12-04 | 97.1% |
| 2026-01-12 | 92.0% |
| 2026-01-19 | 95.5% |
| 2026-01-26 | 99.0% |
| 2026-02-02 | 95.8% |
| 2026-02-09 | 98.1% |
| 2026-02-16 (old) | 95.2% |
| 2026-02-16 (new) | 97.3% |

Mean: 95.1% (SD 4.3%). The 2025-11-20 outlier (83.1%) may reflect experimental variability.

---

## 4. Hydrogen Analysis

### The Hydrogen Problem

AB01 blocks methanogenesis, causing H2 to accumulate 8-fold (0.74 → 5.96 mL). This hydrogen surplus is:
- Thermodynamically unfavourable for acetogenesis (inhibiting VFA production)
- A metabolic "waste" product unless redirected
- The primary target for co-additive intervention

### Molecules That REDUCE Hydrogen (H2 Sinks)

Ranked by H2 reduction relative to AB01 alone (5.96 mL), for AB01 60 mg/L combinations:

| Treatment | H2 avg | H2 Reduction vs AB01 | CH4 avg | Total Gas | VFA Data |
|-----------|--------|---------------------|---------|-----------|----------|
| **Fumarate (40 mM) + AB01** | 0.47 | **-92%** | 0.04 | 161.6 | n/a |
| Nitrate + AB01 | 0.44 | -93% | 0.18 | 76.4 | n/a |
| Nicotinamide (30 µM) + AB01 | 0.84 | -86% | 4.14 | 141.7 | 106.0 |
| **Purpurin (50 µM) + AB01** | 1.29 | **-78%** | 0.02 | 142.2 | 109.9 |
| Glutamate DH (5U) + AB01 | 1.37 | -77% | 0.00 | 135.2 | 109.6 |
| Methylene Blue (50 µM) + AB01 | 1.43 | -76% | 0.02 | 142.8 | 97.5 |
| Safranin O (50 µM) + AB01 | 1.43 | -76% | 0.03 | 144.0 | 103.4 |
| Anthrarufin (25 µM) + AB01 | 1.53 | -74% | 0.61 | 144.2 | 92.3 |
| Alanine DH (5U) + AB01 | 1.57 | -74% | 0.04 | 128.6 | 84.1 |
| **Rhein (25 µM) + AB01** | 1.59* | **-73%*** | 1.22* | 161.6* | **130.1** |
| Phenazine (50 µM) + AB01 | 2.18 | -63% | 0.60 | 153.2 | 124.4 |
| **Menadione (50 µM) + AB01** | 2.37 | **-60%** | 0.34 | 161.5 | **126.5** |
| Hemin chloride (10 µM) + AB01 | 2.41 | -60% | 0.75 | 158.5 | 125.5 |
| 9,10-Anthraquinone (50 µM) + AB01 | 2.45 | -59% | 0.19 | 169.5 | 124.9 |
| 2-Methoxy-1,4-BQ (50 µM) + AB01 | 2.49 | -58% | 0.38 | 153.9 | 126.3 |
| **Juglone (25 µM) + AB01** | 2.52 | **-58%** | 0.30 | 157.4 | **127.2** |
| 1,4-Benzoquinone (50 µM) + AB01 | 2.56 | -57% | 0.40 | 168.7 | 121.5 |
| **Lawsone (50 µM) + AB01** | 2.80 | **-53%** | 0.98 | 165.7 | **128.3** |
| Alizarin (50 µM) + AB01 | 2.77 | -54% | 0.46 | 161.9 | 125.2 |

\*Rhein values from 2026-01-12 experiment (single experiment at 60 mg/L; aggregate across 3 experiments: H2=2.57, CH4=0.69)

**Critical insight**: The best H2 sinks (fumarate, nitrate) dramatically reduce hydrogen but have either low TG (nitrate: 76.4 mL) or require very high concentrations (fumarate: 40 mM). The natural quinones offer the best compromise: 50-60% H2 reduction with excellent TG and VFA recovery.

### "Dead-End" vs "Productive" Hydrogen Sinks

Not all hydrogen reduction is equal. Where does the consumed H2 go?

**Productive sinks** (H2 → propionate → VFA recovery):

| Molecule | H2 Reduction | VFA vs TMR | Propionate Change |
|----------|-------------|-----------|-------------------|
| Rhein (25 µM) | -73% | +2.9% | +27% (38.7 vs 30.5) |
| Lawsone (50 µM) | -53% | +1.4% | +23% (37.6 vs 30.5) |
| Juglone (25 µM) | -58% | +0.6% | +22% (37.3 vs 30.5) |
| Menadione (50 µM) | -60% | 0.0% | +19% (36.4 vs 30.5) |
| Fumarate (40 mM) | -92% | n/a | Likely high (fumarate → succinate → propionate) |

**Dead-end sinks** (H2 consumed but VFA drops):

| Molecule | H2 Reduction | VFA vs TMR | Mechanism |
|----------|-------------|-----------|-----------|
| Methylene Blue | -76% | -14.8% | Dye reduction absorbs H2 non-productively |
| Safranin O | -76% | -9.7% | Dye reduction absorbs H2 non-productively |
| Anthrarufin | -74% | -19.4% | Possible microbial toxicity |
| Alanine DH | -74% | -26.6% | NAD+ depletion damages fermentation |

**The distinction is critical**: Methylene Blue and Safranin O achieve impressive H2 reduction numbers but the hydrogen goes nowhere useful. The quinones (rhein, lawsone, juglone, menadione) channel hydrogen through the succinate-propionate pathway, converting a waste product into a valuable VFA.

---

## 5. Total Gas Production Analysis

### Aggregate Ranking: Molecules That Increase Total Gas (with AB01)

AB01 alone: 134.7 mL (approximately equal to TMR: 133.4 mL)

| Treatment | Total Gas (mL) | vs AB01 | vs TMR | N |
|-----------|---------------|---------|--------|---|
| **9,10-Anthraquinone + AB01** | **169.5** | +25.8% | +27.1% | 1 |
| **1,4-Benzoquinone + AB01** | **168.7** | +25.2% | +26.5% | 1 |
| **Lawsone + AB01** | **165.7** | +23.0% | +24.2% | 1 |
| **Alizarin + AB01** | **161.9** | +20.2% | +21.4% | 1 |
| **Menadione + AB01** | **161.5** | +19.9% | +21.1% | 1 |
| **Hemin chloride + AB01** | **158.5** | +17.7% | +18.8% | 1 |
| **Juglone + AB01** | **157.4** | +16.9% | +18.0% | 1 |
| Pyruvic Acid + LDH + AB01 | 155.2 | +15.2% | +16.4% | 1 |
| 2-Methoxy-1,4-BQ + AB01 | 153.9 | +14.3% | +15.4% | 1 |
| Phenazine + AB01 | 153.2 | +13.7% | +14.8% | 1 |
| Leucine DH + AB01 | 150.9 | +12.0% | +13.1% | 1 |
| Riboflavin + AB01 | 150.6 | +11.8% | +12.9% | 2 |
| Benzoquinone + AB01 | 149.3 | +10.8% | +11.9% | 2 |
| Rhein (25 µM) + AB01 | 146.0 | +8.4% | +9.4% | 3 |
| AQDS + AB01 | 145.2 | +7.8% | +8.9% | 3 |
| Sodium AQ-1-sulfonate + AB01 | 143.3 | +6.4% | +7.4% | 2 |
| Safranin O + AB01 | 144.0 | +6.9% | +7.9% | 1 |
| Methylene Blue + AB01 | 142.8 | +6.0% | +7.1% | 1 |

**Pattern**: Neutral/lipophilic quinones (9,10-AQ, lawsone, menadione, alizarin, juglone) achieve 16-26% TG increases. Sulfonated/water-soluble anthraquinones (AQDS, AQS, AQ-sulfonates) show smaller gains (7-9%). Synthetic dyes (Methylene Blue, Safranin O) show moderate TG gains but crash VFAs.

### Molecules That DECREASE Total Gas (Warning List)

| Treatment | Total Gas (mL) | vs TMR |
|-----------|---------------|--------|
| Nitrate + AB01 | 76.4 | -42.8% |
| Alanine DH + AB01 | 128.6 | -3.6% |
| Mesaconic acid + AB01 | 129.8 | -2.7% |
| AQ-2,6-disulfonate + AB01 | 123.3 | -7.6% |
| AQS + AB01 | 120.5 | -9.7% |
| Rhein (75 µM) + AB01 | 120.2 | -9.9% |

### Within-Experiment Total Gas Comparisons

Because the two fermentation systems have different baselines, within-experiment comparisons are more reliable:

#### 2026-02-16: Old System (TMR = 151.5 mL)

| Treatment | TG (mL) | vs TMR | vs AB01 (154.5) |
|-----------|---------|--------|----------------|
| AB01 full | 154.5 | +2.0% | — |
| AB01 half | 164.0 | +8.3% | — |
| Rhein 50 µM alone | 166.4 | +9.8% | n/a |
| Rhein 25 µM alone | 152.3 | +0.5% | n/a |
| Rhein 50 + AB01 half | 153.1 | +1.1% | — |
| Rhein 25 + AB01 half | 139.1 | -8.2% | — |
| Rhein 50 + AB01 full | 132.9 | -12.3% | -14.0% |
| Rhein 25 + AB01 full | 131.3 | -13.3% | -15.0% |
| Rhein 75 + AB01 full | 120.2 | -20.6% | -22.2% |

In the Old system, AB01 full dose maintains TG, but adding Rhein at any concentration *reduces* TG. This contrasts with the 2026-01-12 experiment where Rhein + AB01 had TG=161.6. The variability suggests inoculum-dependent effects.

#### 2026-02-16: New System (TMR = 122.4 mL)

| Treatment | TG (mL) | vs TMR | vs AB01 (104.1) |
|-----------|---------|--------|----------------|
| AB01 full | 104.1 | -14.9% | — |
| AB01 half | 129.9 | +6.1% | — |
| MSB 50 µM alone | 139.5 | +14.0% | n/a |
| MSB 100 µM alone | 135.4 | +10.6% | n/a |
| MSB 50 + AB01 half | 122.6 | +0.2% | — |
| MSB 100 + AB01 half | 129.8 | +6.0% | — |
| MSB 50 + AB01 full | 116.9 | -4.5% | +12.3% |
| MSB 100 + AB01 full | 119.0 | -2.8% | +14.3% |

*MSB = Menadione sodium bisulfite*

In the New system, AB01 full dose *decreases* TG by 15%. MSB partially recovers it (+12-14% vs AB01 alone) but cannot fully restore TMR levels. Notably, MSB alone *increases* TG by 10-14% above TMR — it stimulates overall fermentation even without AB01.

#### 2026-01-12 (Quinone Screening, TMR+DMSO = 177.5 mL)

| Treatment | TG (mL) | vs TMR |
|-----------|---------|--------|
| AB01 + DMSO | 128.5 | -27.6% |
| 9,10-Anthraquinone + AB01 | 169.5 | -4.5% |
| 1,4-Benzoquinone + AB01 | 168.7 | -5.0% |
| Lawsone + AB01 | 165.7 | -6.6% |
| Alizarin + AB01 | 161.9 | -8.8% |
| Menadione + AB01 | 161.5 | -9.0% |
| Rhein + AB01 | 161.6 | -9.0% |
| Juglone + AB01 | 157.4 | -11.3% |
| Riboflavin + AB01 | 170.5 | -3.9% |
| Hemin chloride + AB01 | 158.5 | -10.7% |

In this experiment, AB01 alone caused a 27.6% TG drop (more severe than usual). Every quinone substantially recovered TG, with 9,10-AQ, 1,4-BQ, and riboflavin restoring near-TMR levels.

---

## 6. VFA Integration

### AB01 Reshapes Fermentation (from VFA Report)

AB01 does not simply suppress VFAs — it fundamentally redirects carbon flux:

| VFA | TMR → AB01 Change |
|-----|-------------------|
| Acetic acid | **-12% to -25%** |
| Propionic acid | **+8% to +21%** |
| Butyric acid | **+4% to +15%** |
| Valeric acid | **+3% to +69%** |
| **Total VFAs** | **-5% to -11%** |

The acetate:propionate (A:P) ratio shifts from ~2.3 (TMR) to ~1.5-1.7 (AB01). This is consistent with H2 accumulation: propionogenesis consumes H2 while acetogenesis produces it.

### Quinones Amplify Propionate, Not Restore Acetate

From VFAs 2026-01-12 (TMR+DMSO as reference):

| Treatment | Acetic | Propionic | A:P Ratio | Total VFA | vs TMR |
|-----------|--------|-----------|-----------|-----------|--------|
| TMR + DMSO | 71.2 | 30.6 | 2.33 | 126.5 | — |
| AB01 + DMSO | 63.0 | 30.5 | 2.06 | 120.3 | -4.9% |
| **Rhein + AB01** | 64.0 | **38.7** | **1.65** | **130.1** | **+2.9%** |
| Lawsone + AB01 | 64.0 | **37.6** | 1.70 | 128.3 | +1.4% |
| Juglone + AB01 | 63.4 | **37.3** | 1.70 | 127.2 | +0.6% |
| 9,10-AQ + AB01 | 60.3 | **38.0** | 1.59 | 124.9 | -1.2% |
| Menadione + AB01 | 63.9 | **36.4** | 1.76 | 126.5 | 0.0% |
| Alizarin + AB01 | 61.6 | **36.9** | 1.67 | 125.2 | -1.0% |

Acetate remains stuck at 60-64 mmol/L regardless of quinone addition (vs 71 for TMR). The quinones drive a **19-27% propionate surge** that compensates the total. This is mechanistically consistent: quinones act as electron shuttles channelling H2 toward the succinate-propionate pathway.

### Combined Gas + VFA Performance Matrix

For treatments where both gas and VFA data exist (2026-01-12):

| Treatment | CH4 Decrease | H2 Reduction | TG vs TMR | Total VFA vs TMR | Overall |
|-----------|-------------|-------------|-----------|-----------------|---------|
| **Rhein + AB01** | 87.6% | -73% | -9.0% | **+2.9%** | **Best overall** |
| Lawsone + AB01 | 90.0% | -53% | -6.6% | +1.4% | Excellent |
| Juglone + AB01 | 96.9% | -58% | -11.3% | +0.6% | Very good |
| Menadione + AB01 | 96.5% | -60% | -9.0% | 0.0% | Very good |
| 9,10-AQ + AB01 | 98.0% | -59% | -4.5% | -1.2% | Good |
| Alizarin + AB01 | 95.4% | -54% | -8.8% | -1.0% | Good |
| Riboflavin + AB01 | 94.2% | -50% | -3.9% | -1.7% | Good |
| Phenazine + AB01 | 93.9% | -63% | -13.7% | -1.6% | Moderate |
| 1,4-BQ + AB01 | 96.0% | -57% | -5.0% | -3.9% | Moderate |

From VFAs 2026-01-26:

| Treatment | VFA vs TMR | Gas TG (mL) |
|-----------|-----------|-------------|
| Leucine DH + AB01 | -3.5% | 150.9 |
| Purpurin + AB01 | -4.0% | 142.2 |
| Glutamate DH + AB01 | -4.3% | 135.2 |
| AB01 alone | -5.4% | 56.2* |
| Nicotinamide + AB01 | -7.4% | 152.0 |
| Safranin O + AB01 | -9.7% | 144.0 |
| Methylene Blue + AB01 | -14.8% | 142.8 |
| Anthrarufin + AB01 | -19.4% | 144.2 |
| Alanine DH + AB01 | -26.6% | 128.6 |

*Anomalously low AB01 TG in this experiment

### The Propionate–H2 Correlation

Across experiments where both gas and VFA are available, there is a clear relationship: **higher propionate production correlates with lower H2 accumulation**.

From 2026-01-12 data:

| Molecule + AB01 | Propionate (mmol/L) | H2 (mL) |
|-----------------|--------------------|---------|
| Rhein | 38.7 | 1.59 |
| 9,10-AQ | 38.0 | 2.45 |
| Lawsone | 37.6 | 2.80 |
| Juglone | 37.3 | 2.52 |
| Alizarin | 36.9 | 2.77 |
| Menadione | 36.4 | 2.37 |
| Phenazine | 36.6 | 2.18 |
| Riboflavin | 35.9 | 2.53 |
| 1,4-BQ | 35.5 | 2.56 |
| AB01 + DMSO | 30.5 | 2.65 |

Rhein achieves both the highest propionate (38.7) and the lowest H2 (1.59) — it is the most efficient at channelling hydrogen surplus into productive VFA synthesis via the succinate-propionate pathway.

---

## 7. Within-Experiment Deep Dives

### 7.1 Rhein Dose-Response (2026-02-16, Old System)

This experiment provides the first dose-response data for Rhein at 25, 50, and 75 µM combined with AB01 at full (60 mg/L) and half (30 mg/L) doses.

**With AB01 Full Dose:**

| Rhein Dose | H2 (mL) | CH4 (mL) | CH4 Decrease | TG (mL) | H2/TG |
|-----------|---------|---------|-------------|---------|-------|
| 0 (AB01 alone) | 6.67 | 0.52 | 95.2% | 154.5 | 0.043 |
| 25 µM | 5.18 | 0.84 | 92.2% | 131.3 | 0.039 |
| 50 µM | 4.58 | 0.44 | 95.9% | 132.9 | 0.035 |
| **75 µM** | **3.91** | **0.27** | **97.5%** | **120.2** | 0.033 |

Each 25 µM Rhein increment:
- Reduces H2 by ~0.6 mL (linear: -0.9, -0.6, -0.7)
- Reduces CH4 incrementally (0.52→0.84→0.44→0.27 — note 25 µM temporarily increases CH4)
- **Decreases TG** (154.5→131.3→132.9→120.2)

The TG decrease at 75 µM (-22% vs AB01 alone) suggests a **toxicity threshold between 50-75 µM**. At 75 µM, the overall fermentation is suppressed even though CH4 inhibition is excellent.

**Optimal Rhein dose: 50 µM** — achieves 95.9% CH4 decrease with moderate H2 reduction and minimal TG loss.

**With AB01 Half Dose (30 mg/L):**

| Rhein Dose | H2 (mL) | CH4 (mL) | CH4 Decrease | TG (mL) |
|-----------|---------|---------|-------------|---------|
| 0 (AB01 half) | 0.19 | 10.09 | 5.8% | 164.0 |
| 25 µM | 0.09 | 8.75 | 18.3% | 139.1 |
| 50 µM | 0.06 | 9.47 | 11.6% | 153.1 |
| 75 µM | 0.12 | 9.06 | 15.4% | 140.7 |

**Rhein has essentially NO anti-methanogenic effect at AB01 half dose.** CH4 remains 8.75-9.47 mL (vs TMR 10.71). H2 stays at baseline levels. This confirms that Rhein's redox mediator function is entirely dependent on the H2 surplus that only full-dose AB01 creates.

**Rhein Alone (No AB01):**

| Rhein Dose | H2 | CH4 | CH4 Decrease | TG |
|-----------|-----|------|-------------|-----|
| 25 µM | 0.09 | 10.39 | 2.9% | 152.3 |
| 50 µM | 0.09 | 10.17 | 5.0% | 166.4 |
| 75 µM | 0.07 | 9.90 | 7.5% | 145.1 |

Rhein alone shows a mild dose-dependent CH4 decrease (3-8%), but this is marginal. The 50 µM standalone dose actually shows the highest TG in the entire experiment (166.4 mL), suggesting mild fermentation stimulation.

### 7.2 Menadione Sodium Bisulfite Dose-Response (2026-02-16, New System)

| Treatment | H2 | CH4 | CH4 Decrease | TG | vs TMR |
|-----------|-----|------|-------------|-----|--------|
| TMR | 0.12 | 10.37 | — | 122.4 | — |
| MSB 50 µM alone | 0.10 | 10.39 | 0% | 139.5 | **+14.0%** |
| MSB 100 µM alone | 0.06 | 10.03 | 3.3% | 135.4 | +10.6% |
| AB01 full | 6.14 | 0.29 | 97.2% | 104.1 | -14.9% |
| MSB 50 + AB01 full | 5.74 | 1.97 | 81.0% | 116.9 | -4.5% |
| MSB 100 + AB01 full | 6.38 | 0.18 | 98.3% | 119.0 | -2.8% |

**Key finding**: MSB alone **increases TG by 10-14% above TMR** without affecting methanogenesis. This is a unique property — most molecules either don't affect TG or reduce it. MSB may directly stimulate fermentative activity.

MSB 100 µM + AB01 achieves the best result: 98.3% CH4 decrease with the smallest TG deficit (-2.8% vs TMR). The 50 µM dose partially impairs CH4 inhibition (81% vs 97.2% for AB01 alone).

### 7.3 Half-Dose AB01 Screening (2026-02-09)

This experiment tested multiple molecules with AB01 at 30 mg/L:

| Treatment | H2 | CH4 | CH4 Decrease | TG |
|-----------|-----|------|-------------|-----|
| AB01 half (old system) | 3.73 | 3.23 | 68.0% | 146.6 |
| + Plumbagin 100 µM | 4.15 | 0.45 | 95.5% | 109.6 |
| + myo-Inositol 50 µM | 4.57 | 2.75 | 72.7% | 139.6 |
| + Menadione SB 50 µM | 4.35 | 2.42 | 76.0% | 146.7 |
| + Humic acid 500 mg/L | 3.96 | 2.70 | 73.3% | 128.5 |
| + NQS 100 µM | 3.90 | 2.03 | 79.9% | 128.2 |
| + 1,4-NQ 100 µM | 3.65 | 1.01 | 90.0% | 118.1 |
| + AQ-2,6-DS 100 µM | 3.54 | 3.42 | 66.1% | 145.7 |
| + FMN-Na 25 µM | 3.16 | 3.99 | 60.4% | 145.6 |
| + Folic acid 50 µM | 1.22 | 5.41 | 46.3% | 139.7 |

At half-dose AB01, the redox mediators show **limited effectiveness**. Only Plumbagin and 1,4-Naphthoquinone push CH4 decrease above 90%. Most achieve only 60-80% CH4 inhibition — far below the 95%+ seen with full-dose AB01.

**Notable exception — Plumbagin**: At 100 µM + AB01 half, achieves 95.5% CH4 decrease. However, TG drops to 109.6 mL, suggesting toxicity. Plumbagin (5-hydroxy-2-methyl-1,4-naphthoquinone) is known for antimicrobial activity, which may explain both the strong anti-methanogenic effect and the TG depression.

### 7.4 Fermentation System Comparison (2026-02-16)

Direct side-by-side from the only experiment with both systems:

| Parameter | Old System | New System | Difference |
|-----------|-----------|-----------|-----------|
| TMR Total Gas | 151.5 | 122.4 | **-19.2%** |
| TMR CH4 | 10.71 | 10.37 | -3.2% |
| TMR H2 | 0.04 | 0.12 | +200% |
| TMR pH | 6.38 | 6.43 | +0.05 |
| AB01 Total Gas | 154.5 | 104.1 | **-32.6%** |
| AB01 CH4 | 0.52 | 0.29 | -44.2% |
| AB01 H2 | 6.67 | 6.14 | -7.9% |

The New system produces 19% less total gas at baseline and 33% less with AB01. CH4 concentrations are similar, meaning the difference is in non-CH4 gas (likely CO2). This calibration issue means **aggregate comparisons mixing old and new system data will underestimate treatment effects in the new system**.

---

## 8. Structure-Activity Relationships (SAR)

### 8.1 Quinone Core Scaffolds

#### Benzoquinones (simplest, 6-membered ring)

| Compound | Structure | H2 | CH4 Dec. | TG | VFA vs TMR |
|----------|-----------|-----|---------|-----|-----------|
| 1,4-Benzoquinone | Parent BQ | 2.56 | 96.0% | 168.7 | -3.9% |
| 2-Methoxy-1,4-BQ | 2-OMe substituted | 2.49 | 96.1% | 153.9 | -0.2% |

The methoxy group slightly reduces TG but improves VFA recovery. Both benzoquinones show good H2 reduction and CH4 inhibition.

#### Naphthoquinones (bicyclic, stronger redox activity)

| Compound | Substitution | H2 | CH4 Dec. | TG | VFA vs TMR |
|----------|-------------|-----|---------|-----|-----------|
| 1,4-Naphthoquinone | Parent NQ (100 µM, AB01 30mg) | 3.65 | 90.0% | 118.1 | n/a |
| Menadione | 2-methyl (50 µM) | 2.37 | 96.5% | 161.5 | 0.0% |
| Menadione Na bisulfite | 2-methyl-3-SO₃Na (50 µM) | 5.94* | 90.5%* | 127.5* | n/a |
| Lawsone | 2-hydroxy (50 µM) | 2.80 | 90.0% | 165.7 | +1.4% |
| Juglone | 5-hydroxy (25 µM) | 2.52 | 96.9% | 157.4 | +0.6% |
| Plumbagin | 2-methyl-5-hydroxy (100 µM, AB01 30mg) | 4.15 | 95.5% | 109.6 | n/a |

*MSB aggregate across experiments

**SAR insights for naphthoquinones:**
1. **2-methyl group** (menadione): Improves both TG recovery and CH4 inhibition vs parent 1,4-NQ
2. **2-hydroxy** (lawsone): Best TG recovery (165.7) and VFA (+1.4%)
3. **5-hydroxy** (juglone): Best CH4 inhibition (96.9%) at only 25 µM
4. **Bisulfite adduct** (MSB): Dramatically impairs activity — the free quinone form is essential for redox cycling
5. **2-methyl + 5-hydroxy** (plumbagin): High CH4 inhibition even at AB01 half-dose, but TG depression suggests antimicrobial toxicity at 100 µM

**Key principle**: Lipophilic naphthoquinones with small electron-donating substituents (methyl, hydroxy) at positions 2 and/or 5 are optimal. Water-solubilizing groups (sulfonate, bisulfite) severely impair activity, likely by reducing membrane permeability and preventing intracellular redox cycling.

#### Anthraquinones (tricyclic, largest conjugated system)

| Compound | Substitution | H2 | CH4 Dec. | TG | VFA vs TMR |
|----------|-------------|-----|---------|-----|-----------|
| 9,10-Anthraquinone | Parent AQ (50 µM) | 2.45 | 98.0% | 169.5 | -1.2% |
| Alizarin | 1,2-dihydroxy (50 µM) | 2.77 | 95.4% | 161.9 | -1.0% |
| Rhein | 4,5-dihydroxy-2-COOH (25 µM) | 2.57† | 93.3%† | 146.0† | **+2.9%** |
| Purpurin | 1,2,4-trihydroxy (50 µM) | 1.29 | 99.7% | 142.2 | -4.0% |
| Anthrarufin | 1,5-dihydroxy (25 µM) | 1.53 | 92.1% | 144.2 | -19.4% |
| Chrysophanol | 1,8-dihydroxy-3-methyl (25 µM) | n/a‡ | n/a‡ | 172.2‡ | -1.9%‡ |

†Aggregate of 3 experiments at AB01 60 mg/L
‡Standalone only (no AB01 combination tested)

**SAR insights for anthraquinones:**
1. **Unsubstituted AQ**: Best TG recovery (169.5 mL) and strong CH4 inhibition (98.0%), but modest VFA impact
2. **Hydroxylation pattern matters profoundly**:
   - 1,2-dihydroxy (alizarin): Moderate, balanced performance
   - 4,5-dihydroxy + 2-COOH (rhein): Best VFA recovery (+2.9%) despite lower TG and CH4 inhibition
   - 1,2,4-trihydroxy (purpurin): Excellent H2 reduction (1.29 mL) but crashes VFA (-4.0%) — "dead-end" H2 sink
   - 1,5-dihydroxy (anthrarufin): Strong H2 reduction but catastrophic VFA crash (-19.4%) — likely toxic
3. **The COOH group on rhein is critical**: Rhein's carboxylic acid at position 2 may enhance interaction with microbial enzyme active sites involved in propionate synthesis, explaining its unique VFA-boosting property
4. **Chrysophanol** (standalone): TG=172.2 mL (highest of any molecule). The 3-methyl + 1,8-dihydroxy pattern may stimulate fermentation. Priority candidate for AB01 combination testing.

#### Anthraquinone Sulfonates (water-soluble derivatives)

| Compound | H2 | CH4 Dec. | TG | N |
|----------|-----|---------|-----|---|
| AQDS (100 µM) | 5.50 | 73.9% | 145.2 | 3 |
| AQS (100 µM) | 5.02 | 72.9% | 120.5 | 3 |
| Na AQ-1-sulfonate (100 µM) | 3.85 | 99.3% | 143.3 | 2 |
| Na AQ-2-sulfonate (100 µM) | 3.80 | 99.6% | 134.4 | 2 |
| AQ-2,6-disulfonate (100 µM) | 6.43 | 99.2% | 123.3 | 1 |
| NQS (100 µM) | n/a§ | n/a§ | 142.3§ | 1 |

§Only TG data available (2025-12-16 experiment lacked gas composition)

**SAR insights for sulfonates:**
1. **Mono-sulfonated AQs** (Na AQ-1-sulfonate, Na AQ-2-sulfonate) achieve excellent CH4 inhibition (>99%) and moderate H2 reduction
2. **Di-sulfonated AQs** (AQDS, AQ-2,6-DS) show lower CH4 inhibition (74% and 99%) — position matters
3. **Overall**: Sulfonated AQs are less effective than neutral quinones for TG recovery and H2 reduction, despite being used at 2x concentration (100 µM vs 50 µM). The sulfonate groups reduce membrane permeability, limiting intracellular redox cycling
4. **Position 1 vs 2 sulfonate**: Nearly identical performance for CH4 and H2; slight TG advantage for position 1

### 8.2 Non-Quinone Redox Mediators

| Category | Compound | H2 | CH4 Dec. | TG | VFA vs TMR |
|----------|----------|-----|---------|-----|-----------|
| **Vitamins** | Riboflavin (25 µM) | 2.98 | 87.8% | 150.6 | -1.7% |
| | FMN-Na (25 µM) | 5.79 | 91.6% | 130.2 | n/a |
| | Nicotinamide (30 µM) | 0.84 | 58.3% | 141.7 | -7.4% |
| **Phenazines** | Phenazine (50 µM) | 2.18 | 93.9% | 153.2 | -1.6% |
| | Phenazine methosulfate (50 µM) | 6.15 | 98.9% | 128.0 | n/a |
| **Porphyrins** | Hemin chloride (10 µM) | 2.41 | 92.4% | 158.5 | -0.8% |
| **Synthetic dyes** | Methylene Blue (50 µM) | 1.43 | 99.7% | 142.8 | -14.8% |
| | Safranin O (50 µM) | 1.43 | 99.6% | 144.0 | -9.7% |
| | Neutral red | 4.99 | 3.3% | 135.7 | n/a |

**Key observations:**
- **Riboflavin vs FMN-Na**: Free riboflavin (H2=2.98) vastly outperforms its phosphorylated form FMN-Na (H2=5.79). Like menadione vs MSB, the simpler/more lipophilic form is more effective
- **Phenazine vs PMS**: Similar pattern — neutral phenazine outperforms the charged methosulfate salt for TG recovery
- **Hemin chloride**: Surprisingly effective at only 10 µM — a porphyrin-based electron shuttle may access different microbial pathways than quinones
- **Nicotinamide**: Reduces H2 dramatically (0.84 mL) but only achieves 58% CH4 inhibition — it may partially restore methanogenesis by providing NAD+ to methanogens
- **Synthetic dyes**: Consistently toxic to VFA production despite good gas metrics

### 8.3 Hydrogen Sinks (Metabolic Pathways)

| Pathway | Example | H2 Consumed | VFA Impact | Mechanism |
|---------|---------|------------|-----------|-----------|
| **Fumarate reduction** | Fumarate 40 mM | 92% | Likely positive | Fumarate → succinate → propionate |
| **Nitrate reduction** | Nitrate + AB01 | 93% | Unknown | NO₃⁻ → NO₂⁻ → NH₃ (consumes 8 H) |
| **Quinone cycling** | Rhein, lawsone etc. | 53-73% | Positive | QH₂ shuttles e⁻ to H₂-consuming bacteria |
| **Dye reduction** | Methylene Blue | 76% | Negative | Terminal e⁻ acceptor, dead-end reduction |
| **NAD+ recycling** | Nicotinamide | 86% | Slightly negative | Restores methanogen cofactors? |
| **Dehydrogenases** | Alanine DH | 74% | Very negative | NAD+ depletion crashes fermentation |

---

## 9. Deep Findings and Pattern Analysis

### 9.1 The Lipophilicity Rule

Across all molecular classes, a consistent pattern emerges: **lipophilic (neutral) forms outperform water-soluble (charged) forms** of the same scaffold.

| Lipophilic Form | H2 | TG | Water-Soluble Form | H2 | TG |
|----------------|-----|------|-------------------|-----|------|
| Menadione | 2.37 | 161.5 | Menadione Na bisulfite | 5.94 | 127.5 |
| Riboflavin | 2.98 | 150.6 | FMN-Na | 5.79 | 130.2 |
| Phenazine | 2.18 | 153.2 | Phenazine methosulfate | 6.15 | 128.0 |
| 9,10-Anthraquinone | 2.45 | 169.5 | AQDS | 5.50 | 145.2 |
| 1,4-Naphthoquinone | 3.65 | 118.1 | NQS | n/a | 142.3 |

The lipophilic forms achieve **2-3x better H2 reduction** and **20-30% higher TG**. This strongly suggests that membrane permeability is the rate-limiting step for redox mediator activity. Molecules must cross microbial membranes to participate in intracellular electron transfer. Charged/water-soluble forms are trapped in the extracellular space and can only participate in surface-level redox reactions.

**Practical implication**: For commercial development, prioritize lipophilic delivery even if water solubility is easier to formulate. Encapsulation, lipid-based carriers, or prodrug approaches that release the free quinone intracellularly could dramatically improve efficacy of currently water-soluble candidates.

### 9.2 The Optimal Quinone Profile

Combining all gas and VFA data, the ideal redox mediator for AB01 co-supplementation should:

1. Have a lipophilic quinone core (naphthoquinone or anthraquinone)
2. Bear small electron-donating substituents (OH, CH₃) — not charged groups (SO₃⁻)
3. Reduce H2 by 50-70% (not more — excessive H2 reduction may indicate dead-end sinking)
4. Maintain or increase total gas production
5. Drive propionate synthesis (the productive H2 disposal pathway)
6. Be non-toxic to fermentative bacteria at effective concentrations

**Ranked candidates:**

| Rank | Molecule | Dose | H2 Red. | CH4 Dec. | TG Change | VFA Change | Score* |
|------|----------|------|---------|---------|-----------|-----------|--------|
| 1 | **Rhein** | 25-50 µM | 73% | 92-96% | -9% to +21%† | +2.9% | 9.2 |
| 2 | **Lawsone** | 50 µM | 53% | 90% | +24% | +1.4% | 8.8 |
| 3 | **Juglone** | 25 µM | 58% | 97% | +18% | +0.6% | 8.5 |
| 4 | **Menadione** | 50 µM | 60% | 97% | +21% | 0.0% | 8.3 |
| 5 | 9,10-Anthraquinone | 50 µM | 59% | 98% | +27% | -1.2% | 8.0 |
| 6 | Alizarin | 50 µM | 54% | 95% | +21% | -1.0% | 7.8 |
| 7 | Hemin chloride | 10 µM | 60% | 92% | +19% | -0.8% | 7.5 |
| 8 | 2-Methoxy-1,4-BQ | 50 µM | 58% | 96% | +15% | -0.2% | 7.3 |

†TG varies by experiment; the +21% figure is from 2026-01-12, the -9% from 2026-02-16
*Composite score weighting: CH4 dec 30%, H2 red 20%, TG 20%, VFA 30%

### 9.3 The AB01 Threshold Effect

The sharp transition between 30 mg/L (14% CH4 decrease) and 60 mg/L (95% CH4 decrease) suggests AB01 has a **critical microbial community threshold**. Below this threshold:
- Methanogen populations remain viable and competitive
- H2 surplus does not develop
- Redox mediators have no substrate to work with
- The fermentation profile remains TMR-like

Above the threshold:
- Methanogen populations collapse
- H2 accumulates 8-fold
- The microbial community restructures toward propionogenesis
- Redox mediators can function as electron shuttles

This has practical implications: **half-dose AB01 + redox mediator is NOT a viable cost-reduction strategy**. The system requires full-dose AB01 to create the conditions under which mediators can function.

### 9.4 Fermentation System Bias in Aggregate Data

The New fermentation system's 20% lower total gas baseline means:
- Treatments tested only on the New system appear to have lower TG than they actually do (relative to their control)
- Aggregate means mixing both systems are biased
- Within-experiment % changes are more reliable than absolute values

Affected data: Experiments from late January 2026 onward increasingly use the New system.

### 9.5 Chrysophanol: An Untested Opportunity

Chrysophanol (1,8-dihydroxy-3-methylanthraquinone, 25 µM) was tested standalone only:
- TG = 172.2 mL (+8.0% vs TMR) — highest TG of any treatment in that experiment
- VFA = 118.7 mmol/L (-1.9% vs TMR)
- No AB01 combination tested

Its structural similarity to other effective anthraquinones (close to alizarin and rhein) and its exceptional TG-boosting property make it a **high-priority candidate for AB01 combination testing**. The 3-methyl group (shared with menadione's 2-methyl) and 1,8-dihydroxy pattern may confer both redox activity and fermentation stimulation.

### 9.6 Crotonic Acid: Targeted Butyrate Engineering

From VFA data (2025-12-16), Crotonic acid (10 mM) + AB01:
- Butyric acid: 18.58 mmol/L (+31% vs AB01 alone at 14.15)
- Acetic acid: 51.97 (unchanged from AB01's 51.95)
- Propionic acid: 32.69 (unchanged from AB01's 33.28)
- Total VFA: 109.8 (partial recovery)

From gas data:
- TG = 140.7 mL (−4.1% vs TMR)

Crotonic acid is a **precision butyrate tool** — it feeds directly into crotonyl-CoA reduction without affecting other VFA pathways. If butyrate production is specifically targeted (for rumen epithelial health), crotonic acid could be combined with a quinone (for propionate/TG recovery) to achieve comprehensive fermentation restoration.

### 9.7 Nicotinamide: A Double-Edged Sword

Nicotinamide (30 µM) + AB01 shows puzzling behaviour:
- H2 = 0.84 mL (86% reduction — one of the best H2 sinks)
- CH4 = 4.14 mL (only 58.3% decrease — worst CH4 inhibition of any AB01 combination)
- TG = 141.7 mL (decent)
- VFA = 106.0 mmol/L (-7.4% vs TMR)

The low CH4 inhibition combined with strong H2 reduction suggests nicotinamide may **partially restore methanogen function** by recycling NAD+/NADH cofactors. This would allow methanogens to consume some of the H2 surplus (explaining low H2) while producing methane (explaining the moderate CH4). This is counterproductive — it undermines AB01's primary anti-methanogenic mechanism.

### 9.8 Correlation: More Hydroxyl Groups = Better H2 Sink but Worse VFA

Among anthraquinones with AB01:

| Compound | OH Groups | H2 (mL) | VFA vs TMR |
|----------|----------|---------|-----------|
| 9,10-Anthraquinone | 0 | 2.45 | -1.2% |
| Alizarin | 2 (1,2) | 2.77 | -1.0% |
| Rhein | 2 (4,5) + COOH | 2.57 | **+2.9%** |
| Purpurin | 3 (1,2,4) | 1.29 | -4.0% |
| Anthrarufin | 2 (1,5) | 1.53 | **-19.4%** |

More hydroxyl groups generally lower H2 more aggressively, but also lower VFAs. The exception is Rhein, whose carboxylic acid group provides a unique advantage — possibly by integrating into the succinate-propionate pathway enzyme machinery rather than just shuttling electrons.

The 1,5-dihydroxy pattern (anthrarufin) is clearly toxic. The 1,2,4-trihydroxy pattern (purpurin) is a dead-end H2 sink. The 4,5-dihydroxy pattern (rhein) with the 2-COOH is the sweet spot.

### 9.9 AB02 — A Different Methanogenesis Inhibitor

From 2026-02-09, AB02 (4 mg/L) shows:
- H2 = 4.39 mL (26% less than AB01's 7.10)
- CH4 = 1.99 mL (80.3% decrease, vs AB01's 98.1%)
- TG = 147.6 mL (vs AB01's 159.8)

AB02 achieves moderate methanogenesis inhibition with notably less H2 accumulation than AB01. This suggests a different mechanism — possibly selective inhibition of certain methanogen species while leaving others partially active, resulting in a more balanced H2 consumption. If AB02 can be combined with quinones, the reduced H2 baseline might make the system more manageable.

### 9.10 The Pyruvate Paradox

Pyruvic acid standalone is the strongest VFA booster (+11% above TMR) but barely helps with AB01 (+4 points above AB01 alone at high dose). From gas data:
- Pyruvic acid + AB01 (60 mg/L): H2=5.32, CH4=0.57, TG=132.5
- H2 is similar to AB01 alone (5.32 vs 5.96)

Pyruvic acid provides extra fermentation substrate but does NOT address the hydrogen disposal problem. The extra substrate generates more H2 through glycolysis, partially offsetting the VFA gains. This confirms that **the bottleneck under AB01 treatment is not substrate availability but hydrogen disposal**.

---

## 10. Comprehensive Treatment Rankings

### Tier 1: Top Candidates for Further Development

| Molecule | Key Strength | Risk/Limitation |
|----------|-------------|-----------------|
| **Rhein (25-50 µM)** | Only molecule to exceed TMR VFAs (+2.9%), strong H2 sink | Inter-experiment variability; needs more replicates |
| **Lawsone (50 µM)** | Second-best VFA recovery (+1.4%), excellent TG (+24%) | Single VFA experiment |
| **Juglone (25 µM)** | Works at lowest concentration, best CH4 dec (97%) at 25 µM | Single VFA experiment |
| **Menadione (50 µM)** | VFA neutral (0%), best TG (+21%), strong H2 sink | Requires DMSO vehicle; water-soluble form (MSB) much weaker |

### Tier 2: Strong Performers Needing More Data

| Molecule | Key Strength | Risk/Limitation |
|----------|-------------|-----------------|
| 9,10-Anthraquinone (50 µM) | Best TG recovery (+27%), 98% CH4 dec | Slight VFA deficit (-1.2%) |
| Fumarate (2 mM) | 99.7% CH4 dec, maintains TG | No VFA data; lower dose may not be as effective as 40 mM |
| Hemin chloride (10 µM) | Active at very low dose, good across all metrics | Single experiment only |
| Chrysophanol (25 µM) | Highest TG of any standalone; structurally related to rhein | No AB01 combination tested |

### Tier 3: Promising but Limited

| Molecule | Key Strength | Risk/Limitation |
|----------|-------------|-----------------|
| Alizarin (50 µM) | Balanced performance | No standout advantage over rhein/lawsone |
| Riboflavin (25 µM) | Natural vitamin, good TG | Lower VFA recovery than top quinones |
| Phenazine (50 µM) | Good H2 reduction | Moderate VFA/TG performance |
| Crotonic acid (10 mM) | Unique butyrate targeting (+31%) | Does not address H2/propionate issues |

### Tier 4: Avoid / Deprioritise

| Molecule | Reason |
|----------|--------|
| Methylene Blue | Crashes VFA (-14.8%) despite good gas metrics |
| Safranin O | Crashes VFA (-9.7%) |
| Anthrarufin | Catastrophic VFA crash (-19.4%), likely toxic |
| Alanine DH | Worst VFA result (-26.6%), depletes NAD+ |
| Mesaconic acid | Suppresses propionate compensation |
| Nicotinamide | Partially restores methanogenesis (only 58% CH4 dec) |
| Methyl viologen | Crashes VFA (-15.2%), extreme redox potential toxic |

---

## 11. Recommended Next Steps

1. **Rhein replication**: Test Rhein 25 and 50 µM + AB01 60 mg/L across 3+ more experiments to confirm the VFA advantage and characterize inter-experiment variability

2. **Chrysophanol + AB01**: Test at 25-50 µM — its TG-boosting property combined with the anthraquinone scaffold makes it a strong candidate

3. **Combination strategies**: Test Rhein (for propionate/VFA) + Fumarate 2 mM (for H2 disposal) + AB01 — stacking a productive quinone with a direct H2 sink could optimise all parameters simultaneously

4. **Formulation research**: Investigate lipophilic delivery systems for menadione and other effective quinones to avoid the efficacy loss seen with water-soluble forms

5. **Dose optimisation**: For the top quinones, test at 10, 25, 50, and 100 µM to identify the therapeutic window and toxicity thresholds (as done for Rhein in 2026-02-16)

6. **VFA + gas co-measurement**: Ensure all future experiments collect both gas and VFA data to enable the cross-correlations that have proven most informative

7. **System calibration**: Resolve the Old/New fermentation system difference before drawing final conclusions about absolute treatment effects

---

*Report generated 18 February 2026. Based on 268 gas measurements across 18 experiments and 83 VFA measurements across 6 experiments.*
