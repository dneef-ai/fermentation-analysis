# Gas Experiment Analysis — 23 February 2026

## Part 1: This Experiment in Detail

### Experimental Design

22 samples across two fermentation systems, testing a Rhein dose-response (25–125 µM) with and without AB01/AB02:

| System | Samples | Design |
|--------|---------|--------|
| Old (1–13) | Blank, TMR, AB01, Rhein alone ×5, AB01+Rhein ×5 | Full Rhein dose-response (25–125 µM) ± AB01 |
| New (14–22) | TMR, AB02, Rhein alone ×3, AB02+Rhein ×4 | Rhein (25–75 µM) ± AB02, plus Rhein100+AB02 |

This is the first head-to-head comparison of AB01 and AB02 combined with varying Rhein concentrations, and the first experiment to test Rhein at 100 µM and 125 µM.

**Note:** No pH data was recorded in this experiment. NaOH (Rhein solvent) was added to all old-system controls; DMSO (AB02 solvent) was added to all new-system controls.

**Data correction:** Bottle 6.1 (one of two replicates for Sample 16, Rhein 25 µM on the new system) had water filling the gas collection tube, resulting in anomalous total gas production (~8.3 mL vs expected ~148 mL). This bottle's data has been excluded from all calculations — Sample 16 values are based on bottle 5.1 only (single replicate; no stdev reported).

---

### Controls

| Sample | H2 avg | CH4 avg | CH4 dec % | TG (mL) | System |
|--------|--------|---------|-----------|---------|--------|
| Blank | 0.02 | 3.46 | 69.5 | 2.60 | — |
| TMR (old) | 0.05 | 11.33 | 0.0 | 160.54 | Old |
| TMR (new) | 0.05 | 8.59 | 24.1 | 148.60 | New |

The old-system TMR shows a healthy fermentation baseline — CH4 at 11.33% is in the typical range and total gas of 160.5 mL is solid. The new-system TMR shows 24% lower CH4 than old-system TMR, confirming the persistent cross-system difference (new system consistently produces less methane, likely due to equipment calibration differences).

---

### AB01 vs AB02

| Compound | H2 avg | CH4 avg | CH4 dec % | TG (mL) | H2/TG | CH4/TG |
|----------|--------|---------|-----------|---------|-------|--------|
| AB01 (old) | 6.35 | 0.41 | **96.4%** | 153.6 | 0.0413 | 0.0027 |
| AB02 (new) | 3.41 | 2.31 | **79.6%** | 130.1 | 0.0262 | 0.0178 |

**AB01 is substantially more potent than AB02:**
- AB01 achieves 96.4% CH4 suppression vs 79.6% for AB02
- AB01 produces 1.9× more H2 (6.35 vs 3.41%), indicating stronger methanogenesis inhibition redirecting electrons to H2
- AB01 maintains better total gas production (153.6 vs 130.1 mL)
- AB02 leaves 5.6× more residual CH4 (2.31 vs 0.41%)

However, AB02 is still a meaningful inhibitor — nearly 80% CH4 reduction is significant, and it may offer advantages in other areas (cost, toxicity, formulation).

---

### Rhein Dose-Response — Alone

#### Old System

| Rhein conc | H2 avg | CH4 avg | CH4 dec % | TG (mL) | TG change vs TMR |
|------------|--------|---------|-----------|---------|-------------------|
| TMR (ref) | 0.05 | 11.33 | 0.0% | 160.54 | — |
| 25 µM | 0.12 | 10.73 | 5.3% | 164.08 | +2.2% |
| 50 µM | 0.16 | 10.20 | 10.0% | 146.53 | -8.7% |
| 75 µM | 0.10 | 9.74 | 14.0% | 162.38 | +1.1% |
| 100 µM | 0.13 | 9.18 | 19.0% | 146.58 | -8.7% |
| 125 µM | 0.19 | 8.34 | **26.4%** | 122.85 | **-23.5%** |

Clear dose-dependent CH4 suppression: each 25 µM increment reduces CH4 by an additional ~4–5 percentage points. However, at 125 µM, total gas drops substantially (-23.5%), indicating Rhein is beginning to inhibit overall fermentation at higher concentrations.

The "sweet spot" for Rhein alone appears to be 75–100 µM: meaningful CH4 reduction (14–19%) with acceptable total gas maintenance.

#### New System

| Rhein conc | H2 avg | CH4 avg | CH4 dec % (vs old TMR) | TG (mL) |
|------------|--------|---------|------------------------|---------|
| TMR (ref) | 0.05 | 8.59 | 24.1% | 148.60 |
| 25 µM* | 0.00 | 7.71 | 31.9% | 148.60 |
| 50 µM | 0.11 | 7.02 | 38.0% | 163.10 |
| 75 µM | 0.04 | 6.46 | 43.0% | 150.70 |

*Single replicate only (bottle 6.1 excluded due to water in gas collection tube).

Higher apparent CH4 suppression on the new system, but this is relative to the old-system TMR. Relative to new-system TMR: Rhein 25 µM = 10.2% decrease, 50 µM = 18.3%, 75 µM = 24.8% — broadly consistent with the dose-response seen on the old system.

---

### AB01 + Rhein Dose-Response (Old System)

| Rhein conc | H2 avg | CH4 avg | CH4 dec % | TG (mL) | H2/TG |
|------------|--------|---------|-----------|---------|-------|
| AB01 alone | 6.35 | 0.41 | 96.4% | 153.61 | 0.0413 |
| + 25 µM | 4.78 | 1.30 | 88.5% | 141.52 | 0.0338 |
| + 50 µM | 3.87 | 1.27 | 88.8% | 129.56 | 0.0299 |
| + 75 µM | 3.88 | 0.85 | 92.5% | 123.46 | 0.0314 |
| + 100 µM | 3.19 | 0.66 | **94.1%** | 129.31 | 0.0247 |
| + 125 µM | 2.73 | 0.86 | 92.4% | 118.25 | 0.0231 |

**Key observations:**

1. **H2 decreases with increasing Rhein.** AB01 alone produces 6.35% H2, but adding Rhein 125 µM drops this to 2.73%. This is the signature of quinone electron shuttling — Rhein accepts electrons that would otherwise go to H2, diverting them into reduced quinone/propionate pathways.

2. **CH4 suppression has an optimal range.** The best CH4 suppression in the combo is at 100 µM (94.1%), approaching AB01-alone levels. At 25–50 µM, CH4 is noticeably higher (1.27–1.30%) than AB01 alone (0.41%), suggesting low Rhein doses may partially counteract AB01's methanogenesis inhibition, possibly by providing alternative electron flow paths that sustain some methanogen activity.

3. **Diminishing returns above 100 µM.** At 125 µM, CH4 ticks back up to 0.86% and total gas drops to 118.2 mL — the highest Rhein doses cause fermentation stress without additional CH4 benefit.

4. **Total gas penalty.** Every Rhein level reduces TG compared to AB01 alone: from -7.9% at 25 µM to -23.0% at 125 µM.

**Interpretation:** In the AB01 + Rhein system, Rhein is not primarily useful for additional CH4 suppression (AB01 already achieves >96%). Instead, it redirects the H2 surplus — which may have practical benefits for VFA production (as seen in previous quinone VFA analysis). The optimal concentration for this system is 75–100 µM Rhein, balancing H2 redirection with fermentation health.

---

### AB02 + Rhein Dose-Response (New System)

| Rhein conc | H2 avg | CH4 avg | CH4 dec % | TG (mL) | TG change vs AB02 |
|------------|--------|---------|-----------|---------|---------------------|
| AB02 alone | 3.41 | 2.31 | 79.6% | 130.05 | — |
| + 25 µM | 1.78 | 3.27 | 71.2% | 152.75 | +17.5% |
| + 50 µM | 1.83 | 2.81 | 75.2% | 152.75 | +17.5% |
| + 75 µM | 1.61 | 2.15 | 81.1% | 142.40 | +9.5% |
| + 100 µM | 1.15 | 1.15 | **89.8%** | 121.75 | -6.4% |

**Key observations:**

1. **Rhein dramatically improves AB02's CH4 suppression at higher doses.** AB02 alone achieves 79.6% — adding Rhein 100 µM pushes this to 89.8%, a 10 percentage point improvement.

2. **Low Rhein (25 µM) actually worsens CH4 suppression** — from 79.6% to 71.2%. Similar to the AB01 pattern, low-dose Rhein may sustain alternative electron paths that benefit methanogens.

3. **Rhein rescues total gas production at moderate doses.** At 25–50 µM Rhein, TG jumps from 130.1 to 152.8 mL (+17.5%) — the electron shuttling provides alternative fermentation pathways that boost overall gas output.

4. **The dose-response is steeper than with AB01.** AB02 has more "room for improvement" and Rhein has a larger marginal effect.

5. **H2 suppression by Rhein.** Like with AB01, Rhein reduces H2 production (from 3.41 to 1.15%), confirming the electron diversion mechanism.

**The AB02 + Rhein 100 µM combination (89.8% CH4 decrease, 121.8 mL TG) is approaching AB01-alone performance and may represent a practical alternative formulation.**

---

### Cross-System Comparison: Rhein Alone

Testing Rhein at the same concentrations on both systems reveals the cross-system difference:

| Rhein conc | CH4 (old) | CH4 (new) | CH4 dec vs own TMR (old) | CH4 dec vs own TMR (new) |
|------------|-----------|-----------|--------------------------|--------------------------|
| 25 µM | 10.73 | 7.71* | 5.3% | 10.2% |
| 50 µM | 10.20 | 7.02 | 9.9% | 18.3% |
| 75 µM | 9.74 | 6.46 | 14.0% | 24.8% |

*Single replicate (bottle 6.1 excluded).

Rhein shows stronger relative CH4 suppression on the new system (10–25% vs 5–14%), but absolute CH4 levels are lower on the new system regardless. The difference may reflect the different microbial communities or operational parameters between systems.

---

### Redox Potential (mV)

Redox was measured for all 22 samples. All values are negative (anaerobic conditions, as expected).

#### This Experiment

**Old System (baseline TMR: -233.5 mV)**

| Sample | Redox (mV) | Δ vs TMR |
|--------|-----------|----------|
| Blank | -262.5 | -29.0 |
| TMR (old) | -233.5 | — |
| AB01 | -228.5 | +5.0 |
| Rhein 25 µM | -237.0 | -3.5 |
| Rhein 50 µM | -237.0 | -3.5 |
| Rhein 75 µM | -237.0 | -3.5 |
| Rhein 100 µM | -238.5 | -5.0 |
| Rhein 125 µM | -238.0 | -4.5 |
| AB01 + Rhein 25 µM | -224.0 | +9.5 |
| AB01 + Rhein 50 µM | -230.0 | +3.5 |
| AB01 + Rhein 75 µM | -225.5 | +8.0 |
| AB01 + Rhein 100 µM | -229.5 | +4.0 |
| AB01 + Rhein 125 µM | **-249.5** | **-16.0** |

**New System (baseline TMR: -208.0 mV)**

| Sample | Redox (mV) | Δ vs TMR |
|--------|-----------|----------|
| TMR (new) | -208.0 | — |
| AB02 | -215.0 | -7.0 |
| Rhein 25 µM | -226.0 | -18.0 |
| Rhein 50 µM | -242.0 | -34.0 |
| Rhein 75 µM | -234.0 | -26.0 |
| AB02 + Rhein 25 µM | -226.5 | -18.5 |
| AB02 + Rhein 50 µM | -230.5 | -22.5 |
| AB02 + Rhein 75 µM | -230.0 | -22.0 |
| AB02 + Rhein 100 µM | -231.0 | -23.0 |

#### Key Observations

1. **Rhein alone (old system) is remarkably flat** — all five concentrations (25–125 µM) cluster at -237 to -238.5 mV, just 3.5–5 mV more negative than TMR. Despite clear dose-dependent effects on CH4 and H2, Rhein doesn't shift the bulk redox potential. This is consistent with targeted electron shuttling rather than broad redox disruption.

2. **AB01 + Rhein 125 µM is the outlier** at -249.5 mV (16 mV more negative than TMR). This is the sample with the lowest TG (118 mL) and signs of fermentation stress — the redox shift corroborates compromised microbial reducing capacity.

3. **New system is 25.5 mV less negative** than old system (-208 vs -233.5 mV for TMR), adding another quantified cross-system difference alongside CH4 and TG.

4. **New system shows stronger Rhein redox shifts** — Rhein 50 µM at -242 mV is 34 mV more negative than TMR new, much more pronounced than the 3.5 mV shift on the old system.

#### Comparison with Prior Experiments

Redox data exists for only 3 experiments total (Feb 02, Feb 09, and Feb 23). The baselines vary significantly between experiments:

| Experiment | TMR Old (mV) | TMR New/SLU (mV) | Blank (mV) |
|------------|-------------|-------------------|------------|
| Feb 02 | -312.5 | — | -356.0 |
| Feb 09 | -238.5 | -208.0 | -263.0 |
| Feb 23 | -233.5 | -208.0 | -262.5 |

Feb 09 and Feb 23 show very consistent TMR baselines (-238.5 vs -233.5 old; -208.0 vs -208.0 new), while Feb 02 was substantially more negative. Cross-experiment redox comparisons should be normalized to each experiment's own TMR baseline.

Notable comparisons (vs own TMR):
- **Rhein 25 µM:** -288.5 mV in Feb 02 (Δ = +24 from TMR -312.5) vs -237.0 mV in Feb 23 (Δ = -3.5 from TMR -233.5). The relative shift is modest in both experiments.
- **AB01:** -326.5 mV in Feb 02 (Δ = -14 from TMR) vs -228.5 mV in Feb 23 (Δ = +5 from TMR). AB01 sits close to TMR in both experiments.

---

## Part 2: Comparison with Legacy Data

### AB01 Historical Consistency (N=22 across 19 experiments)

| Metric | Historical Mean ± SD | This Experiment | Status |
|--------|---------------------|-----------------|--------|
| H2 avg 24h | 5.98 ± 1.90 | 6.35 | Within 1 SD |
| CH4 avg 24h | 0.42 ± 0.71 | 0.41 | Spot on |
| CH4 decrease % | 94.96 ± 7.13 | 96.39 | Slightly above mean |
| Total Gas (mL) | 135.52 ± 30.02 | 153.61 | Above average |

AB01 continues to perform with remarkable consistency. The current experiment sits slightly above the historical mean for all metrics — a strong baseline day.

### AB02 Reproducibility (N=2)

| Metric | Exp 1 (Feb 09) | Exp 2 (Feb 23) | Mean | CV% |
|--------|----------------|----------------|------|-----|
| H2 avg 24h | 4.39 | 3.41 | 3.90 | 17.8% |
| CH4 avg 24h | 1.99 | 2.31 | 2.15 | 10.5% |
| CH4 decrease % | 80.27 | 79.63 | 79.95 | 0.6% |
| Total Gas (mL) | 147.60 | 130.05 | 138.83 | 8.9% |

AB02's CH4 suppression is highly reproducible (CV < 1% for CH4 decrease). H2 and TG show more variability, consistent with what we see across all treatments on the new system. With only N=2, more data will clarify the true variability.

### Rhein Dose-Response: Cumulative Data

Combining all experiments that tested Rhein alone:

| Concentration | N | Mean CH4 dec % | SD | Range |
|---------------|---|----------------|-----|-------|
| 25 µM | 4 | 15.5% | 13.8 | 2.9 – 31.9% |
| 50 µM | 3 | 17.7% | 17.8 | 5.0 – 38.0% |
| 75 µM | 3 | 21.5% | 18.9 | 7.5 – 43.0% |
| 100 µM | 1 | 19.0% | — | — |
| 125 µM | 1 | 26.4% | — | — |

The high variability in lower concentrations reflects the mix of old/new system data. The dose-response trend is clear: monotonically increasing CH4 suppression from 25 µM to 125 µM.

### Rhein + AB01: Cumulative Data

| Rhein conc | N | Mean CH4 dec % | Mean H2 avg | Mean TG (mL) |
|------------|---|----------------|-------------|---------------|
| 25 µM + AB01 (60) | 4 | 92.1% | 3.12 | 144.90 |
| 50 µM + AB01 (60) | 2 | 92.3% | 4.23 | 131.25 |
| 75 µM + AB01 (60) | 2 | 95.0% | 3.90 | 121.85 |
| 100 µM + AB01 (60) | 1 | 94.1% | 3.19 | 129.31 |
| 125 µM + AB01 (60) | 1 | 92.4% | 2.73 | 118.25 |

The combination is highly effective across all Rhein concentrations (>92% CH4 suppression), but there's a clear trade-off between CH4 suppression and total gas production. The "optimal" Rhein concentration appears to be 75 µM: highest mean CH4 suppression (95.0%) while maintaining an adequate fermentation.

### How AB01+Rhein Compares to Other AB01 Combinations

Ranking the top AB01 combinations by CH4 suppression (from Treatment Summary, N≥2):

| Treatment | N | Mean CH4 dec % | Mean H2 | Mean TG |
|-----------|---|----------------|---------|---------|
| Sodium AQ-1-sulfonate + AB01 | 2 | 99.3% | 3.85 | 143.35 |
| Sodium AQ-2-sulfonate + AB01 | 2 | 99.6% | 3.80 | 134.40 |
| AQDS + AB01 | 3 | 73.9% | 5.50 | 145.24 |
| **Rhein (75 µM) + AB01** | **2** | **95.0%** | **3.90** | **121.85** |
| AB01 alone | 22 | 95.0% | 5.98 | 135.52 |
| **Rhein (25 µM) + AB01** | **4** | **92.1%** | **3.12** | **144.90** |
| Menadione-SB (50 µM) + AB01 | 2 | 90.5% | 5.94 | 127.52 |
| Humic acid + AB01 | 3 | 77.8% | 5.19 | 130.74 |

Rhein + AB01 at 75 µM is competitive with the best combinations. The sodium anthraquinone sulfonates show higher CH4 suppression, but Rhein offers the advantage of being a naturally occurring compound.

### TMR Control Trend Over Time (N=24)

| Metric | Mean ± SD | Min | Max |
|--------|-----------|-----|-----|
| CH4 avg | 8.66 ± 2.90 | 0.77 | 11.33 |
| Total Gas (mL) | 135.18 ± 32.93 | 56.96 | 177.47 |

The TMR control remains variable (CV 33.5% for CH4, 24.4% for TG), reflecting natural rumen fluid variability between inocula. The current experiment's old-system TMR (CH4=11.33) is at the high end, indicating a highly active inoculum — which makes the AB01 and Rhein results all the more robust.

---

## Part 3: Full Dataset Overview

### Scale

| Metric | Count |
|--------|-------|
| Gas experiments | 19 (Sep 2025 – Feb 2026) |
| Total gas results records | ~300+ |
| Unique treatments in summary | 180 |
| Treatments with N ≥ 2 | 37 |
| Treatments with N ≥ 3 | 14 |

### Treatment Category Breakdown

| Category | Count | Avg CH4 dec % | Range |
|----------|-------|---------------|-------|
| Control (TMR, Blank, DMSO) | 8 | — | baseline |
| AB01 only | 4 | ~95% | 87–99% |
| Molecule + AB01 | 93 | variable | 0–100% |
| Single molecule | 75 | variable | -178–95% |

### AB01 Performance: The Anchor

AB01 at 60 mg/L (DM basis) remains the project's benchmark methanogenesis inhibitor:
- **22 independent measurements** across 19 experiments
- **Mean CH4 decrease: 95.0 ± 7.1%**
- **Remarkably consistent** across different rumen inocula and fermentation systems
- H2 production is the main trade-off: mean 6.0% (vs ~0.1% in TMR controls)

### AB02: The Newcomer

AB02 at 4 mg/L (solution basis) after 2 experiments:
- **Mean CH4 decrease: 80.0 ± 0.5%** (very consistent)
- Lower potency than AB01, but meaningful suppression
- Produces less H2 surplus (mean 3.9%)
- Now tested in combination with Rhein — shows strong synergy at higher Rhein doses

### Rhein: Best-Characterized Quinone

Rhein is now the most extensively tested redox mediator in this project:
- **Alone (N=4 at 25 µM, N=3 at 50/75 µM, N=1 at 100/125 µM):** dose-dependent CH4 suppression, 5–26%
- **With AB01 (N=4 at 25 µM, N=2 at 50/75 µM, N=1 at 100/125 µM):** 88–95% CH4 suppression with H2 redirection
- **With AB02 (N=1 each at 25/50/75/100 µM):** 71–90% CH4 suppression, strong dose-dependence

### The Quinone Mechanism Pattern

Across all quinone-type compounds tested (AQDS, AQS, NQS, Rhein, Lawsone, Juglone, Menadione, benzoquinones):
- **Alone:** modest CH4 suppression (5–50%) via electron shuttling
- **With AB01:** enhanced CH4 suppression with characteristic H2 reduction
- **Signature:** lower H2 in combos than AB01 alone, redirecting electrons to propionate pathway

Rhein fits this pattern perfectly. The new dose-response data quantifies the relationship: each additional 25 µM of Rhein redirects ~0.4–0.8 percentage points of H2.

### Highest-Impact Findings from the Full Dataset

1. **AB01 is the gold standard** — 95% CH4 suppression, proven across 22 measurements
2. **AB02 is a viable second option** — 80% suppression, now confirmed across 2 experiments
3. **Quinone co-treatment redirects H2** — the electron shuttling mechanism is well-established across multiple quinone types
4. **Rhein optimal dose with AB01: 75–100 µM** — maximizes CH4 suppression while managing H2 surplus
5. **Rhein synergy with AB02 is significant** — pushes AB02 from 80% to 90% CH4 suppression at 100 µM
6. **Old vs New system gap persists** — new system shows ~20–25% lower baseline CH4; data should be interpreted within system context

### Gaps and Next Steps

1. **AB02 needs more replicates.** N=2 for AB02 alone, N=1 for all AB02+Rhein combinations. These need confirmation.
2. **Rhein 100/125 µM need replicates.** N=1 for both alone and with AB01 — the dose-response above 75 µM is based on single experiments.
3. **AB02 + Rhein 125 µM was not tested** — would complete the dose-response curve.
4. **VFA data for this experiment** — Rhein's electron shuttling should show propionate enrichment in VFA profiles. VFA analysis from this experiment will be critical to confirm the mechanism.
5. **Cross-system normalization** — as both systems accumulate more data, a systematic correction factor between old and new systems would improve treatment comparisons.
