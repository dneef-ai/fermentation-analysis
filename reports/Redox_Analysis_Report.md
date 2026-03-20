# Redox Potential (ORP) Analysis
## AB-03 In Vitro Rumen Fermentation Experiments

*Analysis date: 19 February 2026*
*Dataset: 36 measurements across 2 experiments (2026-02-02, 2026-02-09)*

---

## 1. Data Availability

Redox (ORP) measurement was introduced to the experiment template starting with the 2026-02-02 run. Of the 18 experiments in the AB-03 programme, only three include the Redox column:

| Experiment | Samples | Redox Status |
|---|---|---|
| 2026-02-02 | 13 | Valid data |
| 2026-02-09 | 23 | Valid data |
| 2026-02-16 | 22 | Broken formulas (`#DIV/0!`) — pending fix |

**All values are endpoint (24h) measurements in millivolts (mV).** N = 1 per treatment for most samples, so no within-experiment replication of redox is available. Observations here are preliminary and directional.

---

## 2. Experiment 1: Standalone Molecules (2 February 2026)

This experiment tested molecules individually (no AB01 combinations, except one). Provides a clean baseline for molecule-specific redox effects.

| # | Treatment | Redox (mV) | H2 (mL) | CH4 (mL) | CH4 Decrease % | TG (mL) |
|---|---|---|---|---|---|---|
| 1 | Blank | **-356.0** | 0.13 | 2.70 | 75.3 | 3.1 |
| 3 | AB01 (60 mg/L) | **-326.5** | 6.45 | 0.46 | 95.8 | 156.5 |
| 7 | AQ-2,6-DS (100 µM) | -323.5 | 0.04 | 11.46 | -5.0 | 172.4 |
| 8 | FMN-Na (25 µM) | -321.5 | 0.03 | 10.63 | 2.6 | 151.0 |
| 2 | **TMR (control)** | **-312.5** | 0.53 | 10.92 | 0.0 | 159.5 |
| 4 | Humic Acid (500 mg/L) | -303.5 | 0.12 | 10.65 | 2.4 | 172.3 |
| 5 | MSB (50 µM) | -298.5 | 0.07 | 11.48 | -5.2 | 163.3 |
| 6 | NQS (100 µM) | -294.0 | 0.13 | 11.25 | -3.0 | 114.6 |
| 9 | DMSO (control) | -292.0 | 0.02 | 10.07 | 7.8 | 180.6 |
| 10 | Chrysophanol (25 µM) | -289.0 | 0.03 | 8.91 | 18.4 | 172.2 |
| 11 | Rhein (25 µM) | -288.5 | 0.03 | 8.53 | 21.9 | 169.9 |
| 13 | AB01 + Cinnamaldehyde | -283.5 | 2.03 | 0.25 | 97.7 | 148.8 |
| 12 | Cinnamaldehyde (100 mg/L) | -272.5 | 0.02 | 8.58 | 21.4 | 175.5 |

**Table sorted from most reduced (most negative) to most oxidised.**

### Key Observations

**AB01 shifts redox more negative.** AB01 (-326.5 mV) is 14 mV more reduced than TMR (-312.5 mV). This is consistent with AB01 inhibiting methanogenesis: when the primary electron sink (CH4 production) is blocked, reducing equivalents accumulate, driving the redox potential down.

**Sulfonated quinones maintain a reduced environment.** AQ-2,6-DS (-323.5 mV) and FMN-Na (-321.5 mV) are both more negative than TMR. These molecules are known electron shuttles but at standalone doses without AB01 they did not visibly alter gas profiles — their presence may simply buffer the redox potential in the reduced range.

**Natural anthraquinones and cinnamaldehyde shift redox more positive.** Chrysophanol (-289 mV), rhein (-288.5 mV), and cinnamaldehyde (-272.5 mV) are 23-40 mV more oxidised than TMR. This is notable because rhein and chrysophanol also showed moderate standalone CH4 inhibition (18-22% decrease). Their more oxidised redox profile, combined with methane suppression, may indicate redox-mediated electron rerouting rather than simple methanogen inhibition.

---

## 3. Experiment 2: AB01 Half-Dose Combinations (9 February 2026)

This experiment tested redox mediators combined with AB01 at half dose (30 mg/L), run across three fermentation system settings (Old/SLU, BPC). Results are grouped by system.

### 3.1 Old System

| # | Treatment | Redox (mV) | H2 (mL) | CH4 (mL) | CH4 Decr. % | TG (mL) |
|---|---|---|---|---|---|---|
| 7 | AB01Half + FMN-Na | **-301.0** | 3.16 | 3.99 | 60.4 | 145.6 |
| 1 | Blank | -263.0 | 0.65 | 1.95 | 80.6 | 0.0 |
| 9 | AB01Half + AQ-2,6-DS | -258.0 | 3.54 | 3.42 | 66.1 | 145.7 |
| 3 | AB01 (60 mg/L) | -247.5 | 7.10 | 0.19 | 98.1 | 159.8 |
| 2 | **TMR (old, control)** | **-238.5** | 0.09 | 10.08 | 0.0 | 153.9 |
| 4 | AB01 half (30 mg/L) | -238.5 | 3.73 | 3.23 | 68.0 | 146.6 |
| 12 | DMSO (old) | -229.0 | 0.99 | 9.80 | 2.8 | 183.3 |
| 5 | AB01Half + Humic Acid | -226.0 | 3.96 | 2.70 | 73.3 | 128.5 |
| 6 | AB01Half + MSB | -225.5 | 4.35 | 2.42 | 76.0 | 146.7 |
| 13 | AB02 (4 mg/L) | -222.5 | 4.39 | 1.99 | 80.3 | 147.6 |
| 10 | AB01Half + Folic Acid | -222.0 | 1.22 | 5.41 | 46.3 | 139.7 |
| 11 | AB01Half + myo-Inositol | -216.5 | 4.57 | 2.75 | 72.7 | 139.6 |
| 8 | AB01Half + NQS | -215.0 | 3.90 | 2.03 | 79.9 | 128.2 |

### 3.2 BPC System

| # | Treatment | Redox (mV) | H2 (mL) | CH4 (mL) | CH4 Decr. % | TG (mL) |
|---|---|---|---|---|---|---|
| 15 | DMSO (BPC) | -220.0 | 0.08 | 8.57 | 15.0 | 66.8 |
| 16 | AB01Half + Rhein | -214.5 | 0.20 | 5.33 | 47.1 | 30.5 |
| 14 | **TMR (BPC, control)** | **-213.0** | 0.05 | 9.13 | 9.5 | 61.3 |
| 18 | AB01Half + DMSO (BPC) | -210.0 | 3.38 | 1.42 | 85.9 | 59.4 |
| 17 | AB01Half + Cinnamaldehyde | -201.5 | 4.20 | 0.64 | 93.6 | 63.2 |

### 3.3 SLU System

| # | Treatment | Redox (mV) | H2 (mL) | CH4 (mL) | CH4 Decr. % | TG (mL) |
|---|---|---|---|---|---|---|
| 21 | AB01Half + 1,4-NQ | **-247.0** | 3.65 | 1.01 | 90.0 | 118.1 |
| 22 | AB01Half + Plumbagin | **-244.5** | 4.15 | 0.45 | 95.5 | 109.6 |
| 20 | DMSO (SLU) | -217.5 | 0.00 | 8.22 | 18.4 | 128.2 |
| 23 | AB01Half + DMSO (SLU) | -216.0 | 4.58 | 0.19 | 98.1 | 114.7 |
| 19 | **TMR (SLU, control)** | **-208.0** | 0.06 | 9.33 | 7.4 | 123.1 |

### Key Observations

**FMN-Na is a redox outlier.** AB01Half + FMN-Na (-301 mV) is 62.5 mV more reduced than TMR, by far the largest shift of any combination. FMN-Na also had the weakest CH4 inhibition in this group (60.4%) and the lowest H2 among AB01 combinations (3.16 mL). The strongly reduced potential with poor gas performance could indicate that FMN-Na traps electrons in a reduced flavin pool rather than routing them to productive pathways.

**1,4-Naphthoquinone and plumbagin shift redox notably more negative.** In the SLU system, both shift ~37-39 mV below TMR (-247 and -244.5 vs -208). These two naphthoquinones are also the best-performing CH4 inhibitors in this system (90% and 95.5% decrease). The more reduced environment aligns with strong methanogenesis inhibition — as with AB01, blocking the methane pathway builds up reducing equivalents.

**AB01Half + DMSO shows system-dependent redox.** Comparing the AB01 half-dose + DMSO vehicle control across systems:
- Old system: no separate AB01Half + DMSO measured
- BPC: -210 mV (vs TMR -213 → +3 mV shift)
- SLU: -216 mV (vs TMR -208 → -8 mV shift)

The small and inconsistent shifts suggest AB01 at half dose does not reliably alter redox, consistent with the known steep dose-response threshold.

**Cinnamaldehyde produces the most oxidised environment.** AB01Half + cinnamaldehyde (-201.5 mV) is the least negative reading in the entire dataset, despite achieving 93.6% CH4 inhibition. This mirrors the standalone cinnamaldehyde result from 2026-02-02 (-272.5 mV, most oxidised in that experiment). Cinnamaldehyde may inhibit methanogens through a mechanism distinct from redox disruption — likely direct antimicrobial activity rather than electron rerouting.

---

## 4. Cross-Experiment Comparison

### 4.1 Baseline Drift

TMR control redox varies substantially between experiments and systems:

| Experiment / System | TMR Redox (mV) |
|---|---|
| 2026-02-02 (Old) | -312.5 |
| 2026-02-09 (Old) | -238.5 |
| 2026-02-09 (BPC) | -213.0 |
| 2026-02-09 (SLU) | -208.0 |

The 74 mV difference between the two Old-system TMR controls across experiments (and the ~30 mV difference between BPC and SLU within the same experiment) means **absolute redox values cannot be compared across experiments or systems.** Only within-experiment, within-system deltas (Redox_treatment - Redox_TMR) are meaningful.

### 4.2 Redox Shift from TMR Baseline (Delta mV)

Calculating the shift relative to each experiment/system's own TMR:

| Treatment | Delta (Feb 2) | Delta (Feb 9) | System |
|---|---|---|---|
| AB01 (60 mg/L) | -14.0 | -9.0 | Old |
| AB01 half (30 mg/L) | — | 0.0 | Old |
| AB01Half + FMN-Na | — | -62.5 | Old |
| AB01Half + AQ-2,6-DS | — | -19.5 | Old |
| AB01Half + 1,4-NQ | — | -39.0 | SLU |
| AB01Half + Plumbagin | — | -36.5 | SLU |
| AQ-2,6-DS (standalone) | -11.0 | — | Old |
| FMN-Na (standalone) | -9.0 | — | Old |
| AB01Half + NQS | — | +23.5 | Old |
| AB01Half + myo-Inositol | — | +22.0 | Old |
| AB01Half + Humic Acid | — | +12.5 | Old |
| AB01Half + MSB | — | +13.0 | Old |
| Chrysophanol (standalone) | +23.5 | — | Old |
| Rhein (standalone) | +24.0 | — | Old |
| Cinnamaldehyde (standalone) | +40.0 | — | Old |
| AB01Half + Cinnamaldehyde | — | +11.5 | BPC |
| AB01Half + Rhein | — | -1.5 | BPC |

### 4.3 Emerging Patterns

**1. Strong naphthoquinones drive redox more negative.**
1,4-Naphthoquinone (-39 mV) and plumbagin (-36.5 mV) produce the largest negative shifts after FMN-Na. Both are potent CH4 inhibitors (90-96%) with high H2 output. This fits the model: these molecules act as electron shuttles that redirect electron flow away from methanogenesis, accumulating reducing equivalents and depressing ORP.

**2. FMN-Na traps electrons unproductively.**
Despite the largest negative shift (-62.5 mV), FMN-Na had the worst CH4 inhibition (60.4%) among AB01 combinations. The strong reduction without corresponding gas performance suggests FMN-Na may absorb electrons into its flavin redox cycle without effectively channelling them toward H2 production or alternative sinks.

**3. Natural anthraquinones (rhein, chrysophanol) shift redox positive at standalone doses.**
Both shift +24 mV above TMR when tested alone, suggesting they accept electrons and become oxidised — consistent with their known redox-mediating capacity. This positive shift, combined with moderate CH4 suppression, may reflect a mode of action where these molecules redirect electron flow through alternative microbial pathways.

**4. Cinnamaldehyde is mechanistically distinct.**
The most oxidised treatment in both experiments, yet a potent CH4 inhibitor. This argues for a direct antimicrobial mechanism rather than redox-mediated electron rerouting. The positive redox shift may indicate that cinnamaldehyde suppresses overall anaerobic metabolism, reducing the pool of reducing equivalents in the system.

**5. AB01's redox effect scales with dose.**
Full dose AB01 shifts -9 to -14 mV below TMR; half dose shows no shift (0 mV). This is consistent with the known steep dose-response threshold — below 60 mg/L, AB01's disruption of methanogenesis (and consequently its redox impact) diminishes sharply.

---

## 5. Limitations and Next Steps

### Limitations
- **N = 1** for every treatment — no within-experiment replication of redox measurements
- **Only 2 experiments** with valid data; too early for statistical conclusions
- **Baseline drift** between experiments prevents absolute comparisons
- **2026-02-16 redox data** is broken (`#DIV/0!` errors in the source spreadsheet) and needs to be fixed before it can be added

### Recommended Next Steps
1. **Fix the 2026-02-16 spreadsheet** to recover the 22 missing redox values (Rhein and MSB dose-response with AB01 — highly relevant data)
2. **Continue capturing redox** in all future experiments to build replicate counts
3. **Prioritise redox-gas correlation analysis** once N >= 3 per treatment, enabling statistical tests (e.g., correlation between delta-redox and CH4 decrease %)
4. **Consider time-course redox** — a single 24h endpoint may miss dynamic shifts; if the equipment supports it, logging ORP at intermediate timepoints (e.g., 4h, 8h, 12h) would provide richer mechanistic insight

---

*Data source: Airtable Gas Results table (field: Redox (mV)), experiments Gas 02-02-26 and Gas 09-02-26.*
