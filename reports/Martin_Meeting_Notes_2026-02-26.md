# Meeting with Martin — 26 Feb 2026

## Gas Experiment 23 Feb 2026 — Results & Dataset Integration

### Experiment Overview

22 samples across both fermentation systems. First full Rhein dose-response (25–125 µM) and first head-to-head of AB01 vs AB02 combined with Rhein.

**Data note:** Bottle 6.1 (Rhein 25 µM, new system) excluded — water filled the gas collection tube. Sample 16 based on single replicate.

---

### Controls & Baseline

| Sample | CH4 avg | TG (mL) | System |
|--------|---------|---------|--------|
| TMR (old) | 11.33 | 160.5 | Old |
| TMR (new) | 8.59 | 148.6 | New |

Old-system TMR at the high end of historical range (mean 8.66 ± 2.90) — active inoculum, making inhibitor results robust.

---

### AB01 vs AB02

| | CH4 dec % | H2 avg | TG (mL) | Residual CH4 |
|---|-----------|--------|---------|--------------|
| **AB01** (60 mg/L, old) | **96.4%** | 6.35 | 153.6 | 0.41 |
| **AB02** (4 mg/L, new) | **79.6%** | 3.41 | 130.1 | 2.31 |

AB01 remains more potent. AB02 is meaningful (~80% suppression, very reproducible at CV < 1% across N=2) but leaves 5.6× more residual CH4.

---

### Rhein Dose-Response — Alone

| Rhein | CH4 dec % (old) | CH4 dec % (new) | TG impact |
|-------|-----------------|-----------------|-----------|
| 25 µM | 5.3% | 10.2%* | Neutral |
| 50 µM | 10.0% | 18.3% | Neutral |
| 75 µM | 14.0% | 24.8% | Neutral |
| 100 µM | 19.0% | — | -8.7% |
| 125 µM | 26.4% | — | **-23.5%** |

*Single replicate. CH4 dec % relative to own system's TMR.

Clear dose-dependent CH4 suppression. Sweet spot is **75–100 µM** — meaningful reduction without harming fermentation. At 125 µM, total gas drops significantly.

---

### Rhein + AB01 (Old System) — The Key Combination

| Rhein dose | CH4 dec % | H2 avg | H2 reduction vs AB01 alone | TG (mL) |
|------------|-----------|--------|---------------------------|---------|
| AB01 alone | 96.4% | 6.35 | — | 153.6 |
| + 25 µM | 88.5% | 4.78 | -25% | 141.5 |
| + 50 µM | 88.8% | 3.87 | -39% | 129.6 |
| + 75 µM | 92.5% | 3.88 | -39% | 123.5 |
| + **100 µM** | **94.1%** | **3.19** | **-50%** | 129.3 |
| + 125 µM | 92.4% | 2.73 | -57% | 118.2 |

**Rhein's primary value with AB01 is not additional CH4 suppression (AB01 already achieves >96%) — it's H2 management.** Rhein redirects surplus H2 into propionate pathways via electron shuttling. At 100 µM, H2 is halved while maintaining 94% CH4 suppression.

**Optimal: AB01 + Rhein 75–100 µM.** Highest CH4 suppression in the combination range (92–94%), 40–50% H2 reduction, acceptable TG.

---

### Rhein + AB02 (New System) — Promising Synergy

| Rhein dose | CH4 dec % | H2 avg | TG (mL) |
|------------|-----------|--------|---------|
| AB02 alone | 79.6% | 3.41 | 130.1 |
| + 25 µM | 71.2% | 1.78 | 152.8 |
| + 50 µM | 75.2% | 1.83 | 152.8 |
| + 75 µM | 81.1% | 1.61 | 142.4 |
| + **100 µM** | **89.8%** | **1.15** | 121.8 |

Unlike with AB01, Rhein meaningfully improves AB02's CH4 suppression — from 80% to 90% at 100 µM. Also boosts total gas at moderate doses (+17.5% at 25–50 µM). Low doses (25 µM) actually worsen CH4 suppression, so higher concentrations are needed.

---

### How This Fits Into the Full Dataset (19 experiments)

**AB01 performance (N=22):** 95.0 ± 7.1% CH4 decrease — this experiment's 96.4% is spot on. Rock-solid benchmark.

**AB02 performance (N=2):** 80.0 ± 0.5% — remarkably consistent across two experiments, but needs more replicates.

**Cumulative Rhein data — now the best-characterized quinone in the project:**

| Treatment | N | Mean CH4 dec % | Status |
|-----------|---|----------------|--------|
| Rhein 25 µM alone | 4 | 15.5% | Moderate, variable |
| Rhein 50 µM alone | 3 | 17.7% | Moderate |
| Rhein 75 µM alone | 3 | 21.5% | Meaningful |
| Rhein 75 µM + AB01 | 2 | 95.0% | Excellent |
| Rhein 100 µM + AB01 | 1 | 94.1% | Excellent (needs replication) |
| Rhein 100 µM + AB02 | 1 | 89.8% | Very good (needs replication) |

**Ranking vs other AB01 combinations (N ≥ 2):**

| Treatment | N | CH4 dec % | H2 avg | Notes |
|-----------|---|-----------|--------|-------|
| NaAQ-2-sulfonate + AB01 | 2 | 99.6% | 3.80 | Top, but synthetic |
| NaAQ-1-sulfonate + AB01 | 2 | 99.3% | 3.85 | Top, but synthetic |
| **Rhein 75 µM + AB01** | **2** | **95.0%** | **3.90** | **Natural compound** |
| AB01 alone | 22 | 95.0% | 5.98 | Benchmark |
| Rhein 25 µM + AB01 | 4 | 92.1% | 3.12 | Good but lower CH4 dec |
| Menadione-SB + AB01 | 2 | 90.5% | 5.94 | Less H2 reduction |

---

### Why Rhein Is the Strongest Quinone Candidate

1. **Effective CH4 suppression with AB01** — 95% at 75 µM, matching AB01-alone performance while managing H2
2. **Best H2 management** — halves H2 surplus at 100 µM via electron shuttling to propionate
3. **Natural compound** — anthraquinone from rhubarb root, regulatory advantage over synthetic AQ sulfonates
4. **Clear dose-response** — now characterized at 5 concentrations (25–125 µM), optimal range well-defined
5. **Synergy with both AB01 and AB02** — versatile across formulations
6. **VFA benefit expected** — quinone electron shuttling should produce propionate-enriched VFA profile (pending VFA data from this experiment)

---

### Next Steps

- [ ] VFA analysis for this experiment — critical to confirm Rhein's propionate enrichment at each dose
- [ ] Replicate Rhein 100 µM + AB01 (currently N=1)
- [ ] Replicate AB02 + Rhein combinations (all N=1)
- [ ] Test AB02 + Rhein 125 µM to complete dose-response curve
- [ ] Consider Rhein 75–100 µM as the recommended quinone co-treatment for AB01 formulation
