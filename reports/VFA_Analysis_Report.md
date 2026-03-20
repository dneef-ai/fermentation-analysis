# VFA Analysis: AB01 and Corrective Additives

## Overview

This analysis examines volatile fatty acid (VFA) production across 6 in vitro rumen fermentation experiments, focusing on two questions:

1. AB01 (tribromoethanol) is a methane inhibitor that reduces total VFAs. Can any co-additive correct this reduction back to TMR control levels?
2. Independent of AB01, do any molecules boost VFAs above TMR on their own?

The dataset includes 84 individual VFA measurements across treatments spanning redox mediators, quinones, enzymes, organic acids, and dyes.

---

## AB01 Reduces Acetate but Reshapes the Entire Fermentation Profile

AB01 does not simply suppress VFA production. It fundamentally shifts the fermentation profile away from acetate and toward propionate, butyrate, and valerate.

### Total VFA Reduction by Experiment

| Experiment | TMR Total | AB01 Total | Change |
|-----------|----------|-----------|--------|
| VFAs 16-12-25 | 119.9 | 106.2 | -11.4% |
| VFAs 02-02-26 | 121.0 | 114.2 | -5.6% |
| VFAs 26-01-26 | 114.5 | 108.3 | -5.4% |
| VFAs 12-01-26 | 126.5\* | 120.3\* | -4.9% |

\*TMR+DMSO and AB01+DMSO used as comparators (DMSO solvent control).

AB01 High (2 ug/ml, N=3) produced a mean of 92.5 mmol/L — a 17.3% reduction vs aggregate TMR, confirming a dose-dependent effect.

### The Shift Beneath the Totals

The total VFA reduction masks a more complex metabolic restructuring:

| VFA | TMR to AB01 Change |
|-----|-------------------|
| Acetic acid | **-12% to -25%** |
| Propionic acid | **+8% to +21%** |
| Butyric acid | **+4% to +15%** |
| Valeric acid | **+3% to +16%** |

Acetate production drops sharply while all other major VFAs increase. The acetate:propionate (A:P) ratio shifts from ~2.3 (TMR) to ~1.5-1.7 (AB01). This is mechanistically consistent with methane inhibition: acetogenesis produces H2 (which methanogens consume), while propionogenesis consumes H2. When methanogenesis is blocked by AB01, hydrogen accumulates and the microbial community compensates by redirecting carbon flux toward propionate.

At the higher AB01 dose, valeric acid increases by 69% (6.1 vs 3.6 mmol/L), suggesting chain elongation pathways activate as additional hydrogen sinks under stronger methanogenic inhibition.

---

## Corrective Additives: What Works With AB01

### Treatments That Exceed TMR

| Treatment | Experiment | Total VFAs | vs TMR |
|-----------|-----------|-----------|--------|
| Rhein (25 uM) + AB01 | 12-01-26 | 130.1 | +2.9% |
| Lawsone (50 uM) + AB01 | 12-01-26 | 128.3 | +1.4% |
| Juglone (25 uM) + AB01 | 12-01-26 | 127.2 | +0.6% |

### Treatments That Match TMR (within ~2%)

| Treatment | Experiment | Total VFAs | vs TMR |
|-----------|-----------|-----------|--------|
| Menadione (50 uM) + AB01 | 12-01-26 | 126.5 | 0.0% |
| 2-Methoxy-1,4-benzoquinone (50 uM) + AB01 | 12-01-26 | 126.3 | -0.2% |
| Hemin chloride (10 uM) + AB01 | 12-01-26 | 125.5 | -0.8% |
| Alizarin (50 uM) + AB01 | 12-01-26 | 125.2 | -1.0% |
| 9,10-Anthraquinone (50 uM) + AB01 | 12-01-26 | 124.9 | -1.2% |
| Phenazine (50 uM) + AB01 | 12-01-26 | 124.4 | -1.6% |
| Riboflavin (25 uM) + AB01 | 12-01-26 | 124.3 | -1.7% |
| 1,4-Benzoquinone (50 uM) + AB01 | 12-01-26 | 121.5 | -3.9% |

### Partial Recovery (better than AB01 alone, still below TMR)

| Treatment | Experiment | Total VFAs | vs TMR |
|-----------|-----------|-----------|--------|
| NQS (100 uM) + AB01 | 16-12-25 | 116.0 | -3.3% |
| ADH (300 U) + AB01 | 16-12-25 | 114.9 | -4.2% |
| Humic acid (500 mg/L) + AB01 | 16-12-25 | 114.6 | -4.4% |
| Leucine DH (5U) + AB01 | 26-01-26 | 110.5 | -3.5% |
| Purpurin (50 uM) + AB01 | 26-01-26 | 109.9 | -4.0% |
| Glutamate DH (5U) + AB01 | 26-01-26 | 109.6 | -4.3% |

### Treatments That Made Things Worse Than AB01 Alone

| Treatment | Experiment | Total VFAs | vs AB01 |
|-----------|-----------|-----------|---------|
| Alanine DH (5U) + AB01 | 26-01-26 | 84.1 | -22.3% |
| Anthrarufin (25 uM) + AB01 | 26-01-26 | 92.3 | -14.8% |
| Methylene Blue (50 uM) + AB01 | 26-01-26 | 97.5 | -10.0% |
| Mesaconic acid (10 mM) + AB01 | 16-12-25 | 99.4 | -6.4% |
| Methyl viologen (50 uM) + AB01 | 16-12-25 | 101.7 | -4.2% |

---

## How the Quinones Actually Work

The total VFA recovery by quinones appears to "correct" the AB01 deficit, but the individual acid profiles reveal a different mechanism. Quinones do not restore acetate. They amplify propionate.

### VFAs 12-01-26 Acid Profile Breakdown

| Treatment | Acetic | Propionic | A:P Ratio |
|-----------|--------|-----------|-----------|
| TMR + DMSO | 71.2 | 30.6 | 2.33 |
| AB01 + DMSO | 63.0 | 30.5 | 2.06 |
| Rhein + AB01 | 64.0 | **38.7** | 1.65 |
| Lawsone + AB01 | 64.0 | **37.6** | 1.70 |
| Juglone + AB01 | 63.4 | **37.3** | 1.70 |
| Menadione + AB01 | 63.9 | **36.4** | 1.76 |
| 9,10-Anthraquinone + AB01 | 60.3 | **38.0** | 1.59 |

Acetate remains stuck at 60-64 mmol/L regardless of quinone addition (vs TMR at 71). The quinones drive a 20-27% propionate surge that compensates the total. They act as electron shuttles that channel hydrogen toward the succinate-propionate pathway, pushing the A:P ratio even lower than AB01 alone.

This is arguably a better outcome than simply restoring acetate: propionate production actively competes with methanogenesis for hydrogen, potentially amplifying AB01's anti-methanogenic effect while recovering total VFA yield.

The same pattern holds in VFAs 16-12-25, where the best-performing additives (NQS, ADH, humic acid) all show elevated propionate relative to AB01 alone.

---

## Natural Quinones vs Synthetic Dyes

A consistent pattern emerges across experiments: biologically-derived redox mediators help, while synthetic electron carriers harm.

| Natural quinones + AB01 | vs TMR | | Synthetic dyes + AB01 | vs TMR |
|------------------------|--------|---|----------------------|--------|
| Lawsone (henna) | +1.4% | | Methyl viologen | -15.2% |
| Juglone (walnut) | +0.6% | | Methylene Blue | -14.8% |
| Menadione (vitamin K3) | 0.0% | | Safranin O | -9.7% |
| Rhein (rhubarb) | +2.9% | | Anthrarufin | -19.4% |
| Alizarin (madder root) | -1.0% | | | |
| Riboflavin (vitamin B2) | -1.7% | | | |
| Phenazine | -1.6% | | | |

The synthetic dyes may be toxic to key fermentative bacteria at the concentrations tested, or their extreme redox potentials (methyl viologen sits at -446 mV) may disrupt normal electron transfer chains.

---

## Notable Individual Compounds

### Crotonic Acid: Precision Butyrate Steering

| Treatment (16-12-25) | Acetic | Propionic | Butyric | Total |
|----------------------|--------|-----------|---------|-------|
| AB01 only | 52.0 | 33.3 | 14.2 | 106.2 |
| Crotonic acid + AB01 | 52.0 | 32.7 | **18.6** | 109.8 |

Crotonic acid delivers a 31% butyrate increase with no effect on acetate or propionate. As a direct precursor to butyrate via crotonyl-CoA reduction, this is biochemically expected. If butyrate specifically is a target (it is important for rumen epithelial health), crotonic acid offers precise metabolic control.

### Mesaconic Acid: Suppresses Propionate Compensation

| Treatment (16-12-25) | Propionic | Total |
|----------------------|-----------|-------|
| AB01 only | 33.3 | 106.2 |
| Mesaconic acid + AB01 | 28.1 | 99.4 |

Mesaconic acid reverses the propionate increase that normally compensates for AB01's acetate reduction. As a C5 dicarboxylic acid, it may compete with or inhibit the succinate-propionate pathway. This makes the AB01 deficit worse rather than better.

### Alanine Dehydrogenase: Actively Toxic

At 84.1 mmol/L total VFAs (-26.6% vs TMR), alanine dehydrogenase + AB01 produced the worst result in the entire dataset. This enzyme catalyzes oxidative deamination of alanine, consuming NAD+. It may deplete the NAD+ pool that fermentative bacteria require, creating a metabolic crisis on top of AB01's hydrogen disposal problem.

### Pyruvic Acid: Strong Standalone Booster, Weak With AB01

| Treatment | Total VFAs | vs TMR |
|-----------|-----------|--------|
| Pyruvic acid alone (10 mM) | 117.5 (mean, N=2) | +11% |
| AB01 High alone | 92.5 | -12% |
| AB01 High + Pyruvic Acid | 96.3 | -9% |

Pyruvic acid is the strongest standalone VFA booster (+11% above TMR), feeding directly into fermentation pathways. However, it barely helps with AB01 High (+4 points), suggesting that at higher AB01 doses, the hydrogen disposal bottleneck dominates and extra substrate cannot bypass it.

---

## Standalone Molecules vs TMR

### VFAs 02-02-26 (TMR = 121.0)

| Molecule | Total VFAs | vs TMR |
|----------|-----------|--------|
| FMN-Na (25 uM) | 121.3 | +0.2% |
| Menadione sodium bisulfite (50 uM) | 120.8 | -0.2% |
| AQDS (100 uM) | 120.6 | -0.3% |
| (E)-Cinnamaldehyde (100 mg/L) | 119.5 | -1.2% |
| Humic Acid (500 mg/L) | 119.4 | -1.3% |
| NQS (100 uM) | 119.0 | -1.7% |
| Chrysophanol (25 uM) | 118.7 | -1.9% |
| Rhein (25 uM) | 116.4 | -3.8% |

No molecule clearly exceeded TMR in this experiment. Most redox mediators tested alone produce VFA levels equivalent to TMR.

### VFAs 12-11-25 (TMR avg = 105.5)

| Molecule | Total VFAs | vs TMR |
|----------|-----------|--------|
| Pyruvic acid (10 mM) | 117.5 (mean) | **+11.4%** |
| Pyruvic acid (10 mM) [separate sample] | 115.2 | **+9.2%** |
| Pyruvic Acid + LDH | 108.8 | +3.1% |
| Sodium formate (5 mM) | 107.7 (mean) | +2.1% |
| 3-(Dimethylamino)propanoic acid (1.4 mM) | 101.8 | -3.5% |
| LDH (30U) alone | 100.1 | -5.1% |

Pyruvic acid is the only clear standalone VFA booster.

---

## Inter-Experiment Variability

VFAs 12-01-26 produced dramatically better results for every quinone + AB01 combination compared to other experiments. The baseline was also higher (TMR+DMSO = 126.5 vs other TMR values of 108-121), suggesting a particularly active rumen inoculum in that batch.

Rhein illustrates the variability problem:
- VFAs 12-01-26: +2.9% vs TMR
- VFAs 26-01-26: -9.3% vs TMR

Until treatments are replicated across more experiments, the strong results from VFAs 12-01-26 should be treated as promising leads rather than confirmed findings. The natural naphthoquinone family (lawsone, juglone, menadione) and the hydroxylated anthraquinones (rhein, alizarin) are the highest-priority candidates for replication.

---

## Key Takeaways

1. **AB01 does not just reduce VFAs** — it redirects fermentation from acetogenesis toward propionogenesis. The total VFA reduction (5-11%) understates the metabolic shift.

2. **Quinones correct total VFA yield by amplifying propionate, not by restoring acetate.** The resulting fermentation profile (low A:P ratio) may actually enhance methane inhibition while maintaining VFA output.

3. **Natural quinones consistently outperform synthetic dyes** as AB01 co-additives. Lawsone, juglone, menadione, rhein, and alizarin are the top candidates.

4. **Pyruvic acid (10 mM) is the strongest standalone VFA booster** at +11% above TMR, but it cannot overcome AB01's effect at higher doses.

5. **Crotonic acid enables targeted butyrate steering** (+31%) without affecting other VFAs.

6. **Inter-experiment variability is substantial.** The most promising results (VFAs 12-01-26) need replication before firm conclusions can be drawn.

---

*Analysis date: 17 February 2026. Based on 84 VFA measurements across 6 experiments.*
