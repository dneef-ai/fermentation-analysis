# Top VFA Candidates

## Standalone VFA Booster (Independent of AB01)

### Pyruvic Acid (10 mM)

The only molecule tested that clearly raises Total VFAs above TMR baseline.

| Experiment | Pyruvic Acid Total VFAs | TMR | % vs TMR |
|-----------|------------------------|-----|----------|
| 12-11-25 (replicate 1) | 127.30 | 107.70 | +18.2% |
| 12-11-25 (replicate 2) | 107.59 | 108.12 | -0.5% |
| 12-11-25 (replicate 3) | 115.16 | 100.69 | +14.4% |
| **Mean** | **116.68** | **105.50** | **+10.7%** |

Pyruvic acid feeds directly into central fermentation pathways as a key metabolic intermediate, boosting acetate and butyrate production. Two of three replicates showed strong effects; the inconsistent second replicate may reflect uneven distribution.

**Limitation:** Only tested in one experiment (VFAs 12-11-25). When combined with AB01 High, it provided only marginal benefit (+4 points above AB01 High alone), suggesting it cannot overcome the hydrogen disposal bottleneck at high AB01 doses. Untested with standard or half-dose AB01 — a priority for future experiments.

No other standalone molecule tested to date raises Total VFAs above TMR. Most redox mediators and quinones are TMR-neutral when tested alone, confirming they act specifically as hydrogen-redirecting agents rather than direct fermentation stimulants.

---

## Top Candidates: VFA Recovery in Combination with AB01

These molecules restore Total VFA production toward TMR levels when co-administered with AB01, counteracting AB01's fermentation-suppressing side effect while preserving its methane-inhibiting function.

### 1. Malic Dehydrogenase (5 U) + Oxalacetic Acid (5 mM) + AB01

Best single correction in the entire dataset.

| Experiment | Total VFAs | TMR | AB01 alone | % vs TMR | Recovery |
|-----------|-----------|-----|-----------|----------|----------|
| 19-01-26 | 116.85 | 117.22 | 76.44 | **-0.3%** | 99.0% of deficit recovered |

This enzyme + substrate system channels reducing equivalents through the malate dehydrogenase pathway, providing an alternative hydrogen sink that bypasses the blocked methanogenesis. Notably, this near-complete rescue occurred in the experiment with the most severe AB01 suppression (-34.8%), suggesting the correction mechanism scales with the severity of the problem.

**Confidence:** Low (N=1). Untested at half dose. High priority for replication.

### 2. Sulfonated Quinones (AQDS / NQS)

Most replicated and consistent class of AB01 co-additives.

| Molecule | Experiment | AB01 Dose | Total VFAs | TMR | % vs TMR |
|----------|-----------|-----------|-----------|-----|----------|
| NQS + AB01Half | 09-02-26 | Half | 120.48 | 122.73 | -1.8% |
| AQDS + AB01Half | 09-02-26 | Half | 120.28 | 122.73 | -2.0% |
| AQDS + AB01 | 19-01-26 | Full | 113.82 | 117.22 | -2.9% |
| NQS + AB01 | 16-12-25 | Full | 116.02 | 119.92 | -3.3% |
| AQDS + AB01 | 16-12-25 | Full | 108.56 | 119.92 | -9.5% |

These sulfonated anthraquinones/naphthoquinones act as extracellular electron shuttles, redirecting hydrogen toward the succinate-propionate pathway. The sulfonate groups improve aqueous solubility and reduce microbial toxicity compared to their unsubstituted counterparts.

**Confidence:** Moderate (N=3 experiments for AQDS, N=2 for NQS). Performance ranges from -1.8% to -9.5% vs TMR, likely reflecting inoculum variability rather than inconsistency in the mechanism. Best results at half AB01 dose.

### 3. Rhein (25–75 µM)

Most-tested individual molecule. Highest single result in the dataset, but most variable.

| Dose | Experiment | AB01 Dose | Total VFAs | TMR | % vs TMR |
|------|-----------|-----------|-----------|-----|----------|
| 25 µM | 12-01-26 | Full | 130.13 | 126.49 | **+2.9%** |
| 50 µM | 16-02-26 | Half | 125.00 | 126.31 | -1.0% |
| 25 µM | 16-02-26 | Half | 124.69 | 126.31 | -1.3% |
| 75 µM | 16-02-26 | Half | 121.34 | 126.31 | -3.9% |
| 75 µM | 16-02-26 | Full | 120.31 | 126.31 | -4.8% |
| 25 µM | 09-02-26 | Half | 114.95 | 122.73 | -6.3% |
| 25 µM | 16-02-26 | Full | 115.05 | 126.31 | -8.9% |
| 25 µM | 26-01-26 | Full | 103.85 | 114.47 | -9.3% |
| 50 µM | 16-02-26 | Full | 112.46 | 126.31 | -11.0% |

A natural hydroxylated anthraquinone (from rhubarb root) that acts as an electron shuttle. Its +2.9% result in 12-01-26 is the only time any AB01 combination has exceeded TMR, but that experiment had an unusually favorable inoculum. Mean performance is -3.1% at half dose, -6.2% at full dose.

**Confidence:** High (N=9 data points across 4 experiments). Reliably helps but magnitude is unpredictable. Performs better at half AB01 dose and at 25-50 µM concentrations.

### 4. Folic Acid (50 µM)

Promising new candidate from the most recent experiment.

| Experiment | AB01 Dose | Total VFAs | TMR | % vs TMR |
|-----------|-----------|-----------|-----|----------|
| 09-02-26 | Half | 121.06 | 122.73 | **-1.4%** |

A B-vitamin that may support one-carbon metabolism in rumen microbes. At -1.4% vs TMR, this was the best-performing molecule in the 09-02-26 experiment. It is biologically safe, inexpensive, and readily available at scale.

**Confidence:** Low (N=1). Top priority for replication given its practical advantages.

### 5. Glutamate Dehydrogenase (5 U) + 2-Ketoglutaric Acid (5 mM) + AB01

Second enzyme + substrate system with strong results.

| Experiment | Total VFAs | TMR | AB01 alone | % vs TMR |
|-----------|-----------|-----|-----------|----------|
| 19-01-26 | 113.42 | 117.22 | 76.44 | **-3.2%** |

Same mechanistic principle as Malic DH + OA: provides an alternative hydrogen sink via glutamate dehydrogenase's reductive amination pathway. Less effective than Malic DH + OA in the same experiment (-3.2% vs -0.3%), but still recovered >90% of the AB01 deficit.

**Confidence:** Low (N=1). Same limitations as #1 — untested at half dose, needs replication.

---

## Honourable Mentions

These molecules showed strong single-experiment results but have limited data:

| Molecule | Best Result (% vs TMR) | Experiment | Notes |
|----------|----------------------|-----------|-------|
| Lawsone (50 µM) + AB01 | +1.4% | 12-01-26 | Natural naphthoquinone (henna). N=1. |
| Juglone (25 µM) + AB01 | +0.6% | 12-01-26 | Natural naphthoquinone (walnut). N=1. |
| Menadione (50 µM) + AB01 | 0.0% | 12-01-26 | Vitamin K3. N=1. |
| myo-Inositol (50 µM) + AB01Half | -2.5% | 09-02-26 | Safe, cheap. N=1. Worth replicating. |
| Fumarate (2 mM) + AB01 | -7.4% | 19-01-26 | Partial recovery under severe AB01 suppression. N=1. |

Note: Lawsone, Juglone, and Menadione all come from the same 12-01-26 experiment that had an unusually favorable inoculum. Their results may not generalize.

---

## Molecules to Avoid

| Molecule | Worst Result | Notes |
|----------|-------------|-------|
| 1,4-Naphthoquinone (100 µM) + AB01Half | -30.8% vs TMR | Severely toxic. Unsulfonated form lacks NQS's solubility/safety. |
| FMN-Na (25 µM) + AB01 (full dose) | -45.1% vs TMR | Compounds AB01 suppression. Milder at half dose (-7.2%). |
| Menadione sodium bisulfite (50 µM) + AB01 (full dose) | -42.1% vs TMR | Same issue as FMN-Na. Dose-dependent harm. |
| Alanine Dehydrogenase (5 U) + AB01 | -26.6% vs TMR | Likely depletes NAD+ pool. Worst enzyme result. |
| Anthrarufin (25 µM) + AB01 | -19.4% vs TMR | Synthetic dye. Toxic to fermentative bacteria. |

---

## Recommended Next Experiments

1. **Replicate Folic Acid + AB01** at both half and full dose
2. **Replicate Malic DH + OA + AB01** at half dose — does the rescue hold?
3. **Dose-optimize AQDS/NQS + AB01** — test 50, 100, 200 µM to find optimum
4. **Test Pyruvic acid (10 mM) + AB01** at half dose — the only standalone booster, untested at standard AB01 doses
5. **Replicate myo-Inositol + AB01** — cheap and safe, promising first result

---

*Analysis date: 20 February 2026. Based on 143 VFA measurements across 9 experiments.*
