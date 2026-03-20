# AB01 Companion Molecule Ranking: Combined Gas, VFA, Safety & Cost Analysis

**Date:** 2026-02-26
**Scope:** Systematic ranking of all safe/conditional molecules tested in AB-03 as companions to AB01 for methane reduction + productivity enhancement
**Key question:** Given AB01 handles methane suppression, which molecule best redirects freed H2 and boosts VFA productivity?

---

## Executive Summary

AB01 alone is already an excellent methane inhibitor (CH4/TG = 4.8% of TMR, fermentation fully preserved). The companion molecule's job is NOT methane suppression — it's handling the consequences: high H2 waste, 8% VFA loss, and modest propionate shift. When evaluated through this lens, **Rhein is the clear #1 candidate**, driven by its unique propionate-boosting mechanism. Riboflavin is a promising but undercharacterized #2.

---

## Critical Methodological Lessons

### 1. Compare to AB01 alone, not TMR
The product will always include AB01. Comparing molecules to TMR conflates AB01's effect with the companion molecule's added value. The correct baseline is AB01 alone (N=22 gas, N=7 VFA).

### 2. CH4/TG, not raw CH4
Raw CH4 values are misleading when total gas production varies. CH4/TG (methane fraction of total gas) controls for fermentation level. Example: AB01Half + Rhein 25µM (BPC settings) — raw CH4 56% of TMR looks decent, but TG was 27% of TMR, making CH4/TG = 180.6% of TMR (WORSE than control). Fermentation crashed; CH4 didn't selectively decrease.

### 3. Propionate, not total VFAs
Total VFA preservation matters, but VFA COMPOSITION determines productivity. Propionate drives gluconeogenesis (glucose → milk lactose / body weight gain). Acetate goes to lipogenesis (less energy-efficient). A molecule that recovers total VFAs via acetate is less valuable than one that boosts propionate.

### 4. The approved form matters
Pure menadione (N=1) showed excellent results (126.5 mM VFAs, 109% of TMR). But the EU-authorized form is Menadione Sodium Bisulfite (MSB), which performed much worse with AB01: VFAs of 76.5-95% of TMR, and H2/TG actually INCREASED vs AB01 alone. Never extrapolate from a pure compound to its salt/formulation without testing both.

### 5. N=1 is not evidence
Riboflavin + AB01 was described as having "107% VFA recovery" — based on a single datapoint. In the one experiment where both were tested (VFAs 12-01-26), Rhein outperformed Riboflavin on every VFA metric.

---

## AB01 Alone: The Baseline

**Gas (N=22):** CH4/TG = 0.0031 (4.8% of TMR), TG = 135.5 mL (100.3% of TMR), H2/TG = 0.044 (4.8x higher than TMR)
**VFA (N=7):** Total VFAs = 107.1 mM (92.2% of TMR), Propionic = 34.2 mM (114% of TMR), A:P ratio = 1.53 (vs TMR 2.18)

**Problems to solve:**
- H2/TG 4.8x above TMR → wasted energy, potential rumen distension
- 8% total VFA loss → minor but adds up
- A:P ratio shift is modest (1.53 vs TMR 2.18) → more propionate redirection possible

---

## Added Value of Each Molecule ON TOP OF AB01

All values are for molecule + AB01 (60 mg/L) combinations, expressed as change vs AB01 alone.

| Molecule + AB01 60 | H2 Reduction vs AB01 | Total VFA Recovery | Propionate Boost | A:P Ratio | VFA N |
|---|---|---|---|---|---|
| **Rhein 75µM** | -27% | +12.3% | **+24.6%** | **1.32** | 1 |
| **Rhein 25µM** | -50% | +8.6% | +7.6% | 1.54 | **3** |
| Riboflavin 25µM | -52% | +16.1% | +4.9% | 1.72 | 1 |
| Humic acid 500mg/L | -7% | +7.0% | +5.6% | 1.55 | 1 |
| MSB 100µM | +22% (worse!) | +3.4% | +7.7% | 1.43 | 1 |
| AQDS 100µM | -9% | +1.8% | -1.8% | 1.56 | 1 |
| **MSB 50µM** | **+6% (worse!)** | **-17.1%** | **-14.3%** | 1.45 | 2 |

### Key findings:

**Rhein is unique in its propionate mechanism.** Rhein 75µM + AB01 pushes propionic acid to 42.6 mM — 142% of TMR and 24.6% above AB01 alone. No other molecule comes close. The A:P ratio of 1.32 is the lowest in the entire dataset.

**Riboflavin and Menadione recover total VFAs but via acetate, not propionate.** Their A:P ratios (1.72, 1.76) are actually WORSE than AB01 alone (1.53) — they're pulling the VFA composition back toward the TMR acetate-heavy profile, not enhancing the propionate shift.

**MSB (the authorized menadione salt) fails with full AB01.** At 50µM + AB01 60, it's worse than AB01 alone on every metric: more H2 waste, fewer VFAs, less propionate. The pure menadione data (N=1) does not reflect MSB performance.

**AQDS and Humic acid add minimal value on top of AB01.** Both are strong standalone molecules but redundant when AB01 is already inhibiting methanogenesis. AQDS actually decreases propionate vs AB01 alone.

---

## Rhein Dose-Response (+ AB01 60 mg/L)

| Rhein dose | CH4/TG vs TMR | TG vs TMR | Total VFAs vs TMR | Propionic vs TMR | A:P | H2/TG | Gas N | VFA N |
|---|---|---|---|---|---|---|---|---|
| 25 µM | 9.0% | 107% | 100% | 123% | 1.54 | 0.022 | 4 | 3 |
| 50 µM | 10.2% | 97% | 97% | 130% | 1.41 | 0.032 | 2 | 1 |
| 75 µM | 7.1% | 90% | 104% | 142% | 1.32 | 0.032 | 2 | 1 |
| 100 µM | 7.9% | 96% | — | — | — | 0.025 | 1 | 0 |
| 125 µM | 11.3% | 88% | — | — | — | 0.023 | 1 | 0 |

**Observations:**
- CH4/TG is consistently low across all doses (7-11% of TMR) — not dose-sensitive
- TG DECREASES with dose (107% → 88%) — higher Rhein suppresses fermentation
- Propionate INCREASES with dose (123% → 142%) — dose-dependent mechanism
- **25 µM is optimal for balanced performance** (best TG, good propionate, most data, cheapest)
- **75 µM is interesting for propionate** but needs replication (N=1) and TG drops to 90%

---

## Individual VFA Replicates

### AB01 Alone (7 replicates, 7 experiments)

| Experiment | Acetic | Propionic | Total VFAs | A:P |
|---|---|---|---|---|
| VFAs 16-12-25 | 52.0 | 33.3 | 106.2 | 1.56 |
| VFAs 19-01-26* | 37.8 | 23.8 | 76.4 | 1.59 |
| VFAs 26-01-26 | 55.3 | 32.5 | 108.3 | 1.70 |
| VFAs 12-01-26 | 63.0 | 30.5 | 120.3 | 2.06 |
| VFAs 02-02-26 | 55.2 | 36.3 | 114.2 | 1.52 |
| VFAs 09-02-26 | 57.8 | 38.5 | 118.5 | 1.50 |
| VFAs 16-02-26 (old) | 53.9 | 36.7 | 112.2 | 1.47 |
| VFAs 16-02-26 (new) | 54.1 | 38.4 | 114.2 | 1.41 |

*VFAs 19-01-26 is a systematic outlier — all values ~30% below normal. FMN-Na + AB01 from the same experiment (64.4 mM total) is likely unreliable for the same reason.

### Rhein (25 µM) + AB01 (3 replicates, 3 experiments)

| Experiment | Acetic | Propionic | Total VFAs | A:P |
|---|---|---|---|---|
| VFAs 12-01-26 | 64.0 | 38.7 | 130.1 | 1.65 |
| VFAs 26-01-26 | 50.8 | 32.8 | 103.9 | 1.55 |
| VFAs 16-02-26 | 54.6 | 38.8 | 115.1 | 1.41 |

### Riboflavin (25 µM) + AB01 (1 replicate)

| Experiment | Acetic | Propionic | Total VFAs | A:P |
|---|---|---|---|---|
| VFAs 12-01-26 | 61.7 | 35.9 | 124.3 | 1.72 |

### Head-to-head: VFAs 12-01-26

The only experiment where both Rhein and Riboflavin + AB01 were tested simultaneously:

| Treatment | Acetic | Propionic | Total VFAs | A:P |
|---|---|---|---|---|
| AB01 + DMSO (control) | 63.0 | 30.5 | 120.3 | 2.06 |
| **Rhein 25µM + AB01** | **64.0** | **38.7** | **130.1** | **1.65** |
| Riboflavin 25µM + AB01 | 61.7 | 35.9 | 124.3 | 1.72 |

**Rhein beat Riboflavin on every metric in the one direct comparison:** higher acetate, higher propionate, higher total VFAs, better A:P ratio.

---

## Cost of Goods Comparison

| Molecule | Bulk $/kg | Dose (mg/cow/day, 100L rumen) | $/cow/day |
|---|---|---|---|
| Riboflavin (Vit B2, feed grade) | $12-15 | 940 mg | ~$0.01 |
| MSB (Vit K3, feed grade) | $9.50-9.90 | 1,650 mg | ~$0.02 |
| Humic acid (feed grade) | $0.30-0.55 | 50,000 mg (50g) | ~$0.02 |
| AQDS (industrial) | $3-10 | 4,120 mg | $0.01-0.04 |
| Rhein (98% pure) | $100-300 | 710 mg | $0.07-0.21 |
| Hemin chloride | $50-500 | 650 mg | $0.03-0.33 |
| Bovaer/3-NOP (benchmark) | — | — | $0.10-0.20 |

Rhein is the most expensive candidate at $0.07-0.21/cow/day, but within the Bovaer benchmark range. Crude rhubarb extract (~$8-10/kg, ~20% rhein content) could reduce cost to $0.03-0.07/cow/day if it performs comparably to pure rhein.

---

## Safety Classification Summary

| Tier | Molecules |
|---|---|
| **Favorable** | Rhein, Riboflavin/FMN-Na, Nicotinamide, Folic acid, Fumaric acid, Menadione MSB, Humic acid, AKG, Pyruvic acid, myo-Inositol, Cinnamaldehyde |
| **Conditional** | AQDS (needs Ames test), Hemin (perception risk), OAA (instability), Enzymes (novel regulatory), Mesaconic/Crotonic acid (data gaps) |
| **Disqualified** | 18 molecules including Juglone, Lawsone, 9,10-AQ, Emodin, Chrysophanol, Methylene Blue, Methyl Viologen (=paraquat), all benzoquinones, Plumbagin |

**Reactivity-toxicity paradox:** The best CH4-suppressing quinones are the most genotoxic because the electron-shuttling mechanism generates ROS. Rhein is the sole exception — its C-2 carboxylic acid blocks the genotoxic mechanism (EFSA 2018 explicit exemption).

---

## Deprioritized Molecules

| Molecule | Reason |
|---|---|
| **Fumaric acid** | Works in vitro but in vivo data shows ineffective; requires large doses (expensive, cumbersome) |
| **Nitrate** | Produces toxic nitrite; strict feeding limits; large doses needed |

---

## Final Ranking as AB01 Companion

| Rank | Molecule | Rationale | Key limitation |
|---|---|---|---|
| **1** | **Rhein (25 µM)** | Best propionate shift (+7.6% vs AB01), good H2 reduction (-50%), 100% VFA preservation, only safe quinone, highest confidence (N=3 VFA, N=4 gas), full dose-response characterized | Novel dossier needed, most expensive ($0.07-0.21/cow/day), not active without AB01 |
| **2** | **Riboflavin (25 µM)** | Best total VFA recovery (+16.1%), good H2 reduction (-52%), already authorized, cheapest (~$0.01/cow/day), active alone (51% CH4/TG) | Only N=1 VFA — insufficient data. Propionate shift modest (+4.9%). Scheduled for replication. |
| **3** | **Humic acid (500 mg/L)** | EU feed material, cheapest bulk, decent all-round | Minimal H2 reduction (-7%), requires 50g/day (high mass dose) |
| **4** | **AQDS (100 µM)** | Most active standalone molecule (33% CH4/TG alone), strong with AB01 | Conditional safety (no Ames test), barely adds value on top of AB01, decreases propionate |
| **5** | **MSB (50-100 µM)** | Already authorized (Vitamin K3) | Approved salt form performs much worse than pure menadione. At 50µM + AB01, WORSE than AB01 alone. |
| **6** | **Hemin (10 µM)** | Good gas + VFA numbers | Conditional safety, expensive, no regulatory path, only N=1 |

---

## Pending Experiments

- [ ] Replicate Riboflavin (25 µM) + AB01 with Rhein (25 µM) + AB01 as head-to-head benchmark (2-3 more replicates needed)
- [ ] Replicate Rhein 75 µM + AB01 VFAs (N=1 currently; 42.6 mM propionate needs confirmation)
- [ ] Test crude rhubarb extract vs pure Rhein (cost reduction potential)
- [ ] Commission AQDS Ames test if standalone activity is strategically relevant (~EUR 5-15K)

---

## Methodology Notes

- TMR Gas references (N=24): CH4/TG = 0.0642, TG = 135.2 mL, H2/TG = 0.0092
- TMR VFA references (N=13): Total VFAs = 116.1 mM, Acetic = 65.4, Propionic = 30.0, A:P = 2.18
- AB01 alone references (N=22 gas, N=7 VFA): CH4/TG = 0.0031, TG = 135.5, H2/TG = 0.044, Total VFAs = 107.1, Propionic = 34.2, A:P = 1.53
- Safety data from 20-agent systematic sweep (see Safety_Regulatory_Assessment_2026-02-26.md)
- Cost estimates from bulk/industrial supplier pricing, not lab-grade

*Generated 2026-02-26*
