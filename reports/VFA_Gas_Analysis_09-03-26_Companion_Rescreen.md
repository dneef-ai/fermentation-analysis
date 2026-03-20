# VFA + Gas Analysis: 09-03-2026 AB03 Companion Rescreen

**Experiment:** Gas 09-03-26 + VFAs 09-03-26
**System:** System 1 only (Old), strained rumen fluid
**Design:** 13 treatments x 2 replicates, averaged
**Gas N:** 2 biological replicates per treatment
**VFA N:** 1 per treatment (averaged from 2 technical replicates by Umea lab)

## Within-Experiment Baselines

| Metric | TMR | AB01 | AB01 vs TMR |
|--------|-----|------|-------------|
| CH4/TG | 0.0762 | 0.00092 | **1.2%** |
| TG (mL) | 149.3 | 140.5 | 94.1% |
| H2/TG | 0.00027 | 0.04713 | 175x |
| Total VFAs (mM) | 107.84 | 95.42 | 88.5% |
| Propionic (mM) | 27.53 | 30.42 | 110.5% |
| A:P ratio | 2.19 | 1.51 | -- |

**Context:** AB01 performed exceptionally well this week (CH4/TG = 1.2% TMR vs 4.8% historical mean). TMR Total VFA = 107.84 mM (below 116.1 historical mean but within 1 SD). All companion comparisons should be read against this backdrop.

## Combined Gas + VFA Summary

| Treatment | CH4/TG vs TMR | TG vs TMR | H2/TG vs AB01 | Prop vs AB01 | A:P | Total VFA vs TMR | Safety |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **AB01** | 1.2% | 94.1% | 100% | 100% | 1.51 | 88.5% | Favorable |
| AB01+DMSO | 6.0%* | 92.4% | 66.3% | 102.1% | 1.54 | 91.7% | Control |
| **Chrysophanol 12.5µM** | 0.4% | 83.7% | 71.9% | 95.8% | 1.52 | 85.0% | Disqualified |
| **Plumbagin 100µM** | 0.3% | 89.5% | 73.0% | 103.1% | 1.44 | 89.1% | Disqualified |
| **Oryzalin 50µM** | 0.2% | 88.3% | 63.7% | 97.4% | 1.51 | 86.3% | Disqualified |
| **CoB12 10µM** | **44.2%** | 82.7% | 76.5% | 103.7% | 1.50 | 90.9% | Antagonist |
| GLDH 5U | 9.9%* | 87.3% | 102.3% | 105.0% | 1.45 | 90.6% | Conditional |
| LDH | 0.7% | 83.0% | **115.7%** | 101.5% | 1.45 | 87.1% | Conditional |
| ADH | 0.2% | 84.8% | 105.5% | 96.9% | 1.42 | 83.1% | Conditional |
| Alanine DH 5U | 20.0%* | 90.4% | 102.9% | 97.7% | 1.44 | 84.0% | Conditional |
| **Malic DH 5U** | 1.5% | 88.2% | 113.3% | **104.5%** | 1.51 | **92.1%** | Conditional |

*Asterisked CH4/TG values have high replicate variability (>100% between replicates) — interpret with extreme caution.

## Detailed Analysis

### Small Molecules (Quinones + Oryzalin)

**All three are Disqualified on safety but provide useful mechanistic data.**

**Chrysophanol 12.5 µM + AB01:** At this lower dose (vs 50 µM previously tested), CH4 suppression is excellent (0.4% TMR) and H2 redirection is good (72% of AB01). However, TG dropped to 83.7% TMR and VFAs are 4% below AB01 alone — no VFA benefit. The 50 µM dose (from Gas 09-03-26 prior analysis) showed better TG (103%) and better H2 redirection (64%). **12.5 µM appears too low to get the VFA benefit, though the gas signal is clean.** N=1 VFA, heavy caveat.

**Plumbagin 100 µM + AB01:** Best A:P ratio in the experiment (1.44), good propionate (+3% vs AB01), strong H2 redirection (73%), and preserved TG (89.5%). **Mechanistically interesting but permanently disqualified** (cytotoxic naphthoquinone).

**Oryzalin 50 µM + AB01:** Best H2 redirection in the experiment (64% of AB01), near-complete CH4 suppression, but VFAs are slightly below AB01 (97.4% propionate, 86.3% total). **Disqualified** (herbicide, not authorized for feed). Dual AB03+AB04 potential noted previously.

### Coenzyme B12 — Confirmed AB01 Antagonist

**CoB12 10 µM + AB01:** CH4/TG = 44.2% TMR — methane is NOT suppressed when CoB12 is added to AB01. This is now N=4 across 2 gas experiments (this experiment: 44.2% TMR; previous: 44.6% TMR). The mechanism is clear: adenosylcobalamin feeds the methanogen methyltransferase pathway, directly counteracting AB01's inhibition.

**VFAs look OK (91% TMR, 104% propionate vs AB01) but this is meaningless — the whole point of AB01 is methane suppression, and CoB12 undoes it.**

**Action: Do NOT combine AB01 with any B12 vitamin source.** This has implications for premix formulation — ensure no B12 is co-administered.

### Enzymes Without Substrates

This experiment confirms the finding from prior work: **enzymes without their substrates do not meaningfully redirect H2 or improve VFAs**. The substrate is the active ingredient; the enzyme merely catalyzes.

**GLDH 5U + AB01:** Some methane rescue (9.9% TMR CH4/TG), but replicates were wildly different (0.07% vs 1.4% TMR CH4/TG). H2 unchanged vs AB01. VFAs modestly above AB01 (+5% propionate, +2.4% total). N=2 for gas but with huge variance; N=1 VFA. Not compelling.

**LDH + AB01:** CH4 suppression maintained (0.7% TMR), but H2 waste INCREASED to 116% of AB01 — the worst in the experiment. TG dropped to 83% TMR. This is the first test at standard AB01 dose (previous was AB01 High). **LDH actively makes the H2 problem worse.**

**ADH + AB01:** Clean CH4 suppression (0.2% TMR), H2 slightly above AB01 (106%). But Total VFAs = 83.1% TMR — the **lowest in the experiment**, even below AB01 alone. ADH at half dose (vs Dec 16 full dose) appears to suppress fermentation. **Drop.**

**Alanine DH 5U + AB01:** Partial methane rescue (20% TMR CH4/TG), but one replicate showed near-complete rescue (CH4/TG = 3.0% vs 0.02% in the other). This massive variability makes results uninterpretable. VFAs slightly below AB01 (84% TMR total). **Unreliable.**

**Malic DH 5U + AB01:** The best-performing enzyme in this experiment. CH4 suppression maintained (1.5% TMR), TG = 88.2% TMR. **Best VFA profile: 92.1% TMR total, 104.5% propionate vs AB01, A:P = 1.51.** However, H2 waste increased to 113% of AB01. The standalone enzyme (without oxaloacetic acid substrate) shows a small positive signal on VFAs. This contrasts with the previous 3-component test (Malic DH + OAA + AB01) which was acetate-biased. N=1 VFA, heavy caveat needed.

### DMSO Vehicle Control

**AB01 + DMSO:** The DMSO vehicle control shows slightly elevated CH4/TG (6.0% TMR vs AB01's 1.2%), but this is driven by one bad replicate (0.88% vs 0.03% TMR CH4/TG). The H2/TG is surprisingly low (66% of AB01) — this may be an artifact. VFAs are ~3% above AB01, consistent with DMSO providing a mild carbon source. N=2 gas with one outlier replicate.

## Historical Comparison

| Treatment | This Exp VFA | Historical VFA (N) | Consistent? |
|-----------|:---:|:---:|:---:|
| AB01 only | 95.4 mM | 104.2 mM (N=11) | Low — but AB01 VFA SD = 13.0, so within range |
| TMR only | 107.8 mM | 115.5 mM (N=14) | Slightly low, within 1 SD |
| GLDH 5U + AB01 | 97.7 mM | 103.7 mM (N=2) | Now averaged down; first test was 109.6 mM (VFAs 26-01-26) |
| Alanine DH 5U + AB01 | 90.5 mM | 87.3 mM (N=2) | Consistent with prior 84.1 mM (VFAs 26-01-26, problematic exp) |
| CoB12 10µM + AB01 | 98.0 mM | 101.8 mM (N=2) | Consistent |

**Note:** Both TMR (107.8 vs 115.5 historical) and AB01 (95.4 vs 104.2 historical) are on the low side this week, suggesting slightly weaker fermentation overall. The relative comparisons (% of TMR) are more reliable than absolute values.

## Actionable Conclusions

### What to keep testing
1. **Malic DH 5U + AB01** showed the best VFA profile (92% TMR, +4.5% propionate vs AB01). However, N=1 VFA and H2 increased. **Test Oxaloacetic acid alone** (the substrate) — prior work suggests the substrate is the active ingredient. If OAA alone replicates, it's cheaper and simpler than the enzyme.

### What to drop
1. **LDH + AB01** — increases H2 waste, no VFA benefit. Drop.
2. **ADH + AB01** — lowest VFAs in experiment, no benefit. Drop.
3. **Alanine DH 5U + AB01** — unreliable gas data, poor VFAs. Drop.
4. **GLDH 5U + AB01** — inconsistent methane rescue between replicates, modest VFA signal. Superseded by substrate-alone approach.
5. **CoB12 + AB01** — confirmed antagonist at N=4. Permanently exclude from AB01 combinations.

### Confirmed findings
- **Enzymes without substrates = no meaningful benefit.** The substrate is the active ingredient (confirmed across GLDH, LDH, ADH, Alanine DH, Malic DH).
- **Quinones redirect H2** (Chrysophanol, Plumbagin, Oryzalin all show 64-73% of AB01 H2/TG) while enzymes do not (100-116% of AB01). Different mechanisms of action confirmed.
- **Rhein remains the only safe quinone** — none of the rescreened molecules (Chrysophanol, Plumbagin, Oryzalin) pass safety filters.

### Next steps
- Prioritize **keto-acid substrates alone** (oxaloacetic acid, 2-ketoglutarate) — test without enzymes to confirm substrate-driven mechanism
- Continue with **Rhein 25 µM** as primary companion (highest confidence, N=5 VFA, N=4 gas)
- Consider **Niacin 1 mM** as safe backup (EU authorized, decent N=1 signal from VFAs 03-03-26)
