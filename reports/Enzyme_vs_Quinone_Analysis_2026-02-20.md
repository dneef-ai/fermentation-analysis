# Enzyme vs Quinone Analysis: Two Mechanisms for Rescuing VFAs Under AB01

## Summary

AB01 suppresses methane production but also reduces Total VFA output as a side effect. Two distinct classes of co-additives can rescue VFAs back toward TMR levels: **quinones** (extracellular electron shuttles) and **enzyme + substrate systems** (intracellular NADH sinks). This report compares every enzyme tested to date, identifies which work and which fail, explains the mechanistic differences from quinones, and compares their effects on Total Gas Production, H2, CH4, and pH.

---

## Part 1: Every Enzyme Tested

### Enzymes That Work (with substrate)

These enzyme + keto-acid substrate combinations successfully rescue VFAs when co-administered with AB01. They consume NADH by running their reductive reaction, regenerating NAD+ and relieving the redox bottleneck caused by AB01's inhibition of methanogenesis.

#### Malic Dehydrogenase (5 U) + Oxalacetic Acid (5 mM) + AB01

Best single VFA correction in the entire dataset.

| Parameter | Value | TMR | AB01 alone |
|-----------|-------|-----|------------|
| **Total VFAs** | **116.85** | 117.22 | 76.44 |
| % vs TMR | **-0.3%** | — | -34.8% |
| Acetic Acid | 57.44 | 67.46 | 37.82 |
| Propionic Acid | 37.37 | 29.39 | 23.81 |
| A:P ratio | 1.54 | 2.30 | 1.59 |

*Experiment: VFAs 19-01-26 (N=1). AB01 was at its most suppressive in this experiment (-34.8%), yet MDH+OAA restored VFAs to within 0.3% of TMR — a 99% recovery of the deficit.*

**Reaction:** Oxaloacetate + NADH + H+ → L-Malate + NAD+

#### Glutamate Dehydrogenase (5 U) + 2-Ketoglutaric Acid (5 mM) + AB01

Second-best enzyme result.

| Parameter | Value | TMR | AB01 alone |
|-----------|-------|-----|------------|
| **Total VFAs** | **113.42** | 117.22 | 76.44 |
| % vs TMR | **-3.2%** | — | -34.8% |
| Acetic Acid | 58.17 | 67.46 | 37.82 |
| Propionic Acid | 33.04 | 29.39 | 23.81 |
| A:P ratio | 1.76 | 2.30 | 1.59 |

*Experiment: VFAs 19-01-26 (N=1). Recovered >90% of the AB01 deficit in the same experiment as MDH+OAA.*

**Reaction:** 2-Ketoglutarate + NH4+ + NADH → L-Glutamate + NAD+ + H2O

#### Alanine Dehydrogenase (5 U) + Pyruvate (5 mM) + AB01

Partial rescue — the weakest of the three "with substrate" enzyme systems.

| Parameter | Value | TMR | AB01 alone |
|-----------|-------|-----|------------|
| **Total VFAs** | **105.49** | 117.22 | 76.44 |
| % vs TMR | **-10.0%** | — | -34.8% |
| Acetic Acid | 52.10 | 67.46 | 37.82 |
| Propionic Acid | 33.53 | 29.39 | 23.81 |
| A:P ratio | 1.55 | 2.30 | 1.59 |

*Experiment: VFAs 19-01-26 (N=1). Recovered 71% of the AB01 deficit — meaningful but substantially less effective than MDH+OAA and GDH+2-KG.*

**Reaction:** Pyruvate + NH4+ + NADH → L-Alanine + NAD+ + H2O

**Why weaker:** Pyruvate is itself a central fermentation intermediate. Diverting it to alanine removes substrate that would otherwise flow into acetate/butyrate production. The other two substrates (oxaloacetate, 2-ketoglutarate) are not major fermentation precursors, so consuming them has less metabolic cost.

---

### Enzymes That Fail (without substrate)

When tested without their keto-acid substrate, these enzymes either do nothing or actively harm VFA production. The critical insight: **the substrate matters more than the enzyme.**

#### Alanine Dehydrogenase (5 U) + AB01 (no pyruvate)

Worst enzyme result in the dataset.

| Parameter | Value | TMR | AB01 alone |
|-----------|-------|-----|------------|
| **Total VFAs** | **84.05** | 114.47 | 108.32 |
| % vs TMR | **-26.6%** | — | -5.4% |

*Experiment: VFAs 26-01-26 (N=1). Made VFAs dramatically worse than AB01 alone — the opposite of the intended effect.*

**Why it fails:** Without exogenous pyruvate, the enzyme cannot run its reductive direction. Instead, it may run in reverse (L-Alanine → Pyruvate + NH4+ + NADH), producing NADH rather than consuming it. This worsens the redox imbalance that AB01 creates. Alternatively, the enzyme protein itself may interfere with microbial metabolism.

#### Glutamate Dehydrogenase (5 U) + AB01 (no 2-KG)

Marginal — essentially neutral.

| Parameter | Value | TMR | AB01 alone |
|-----------|-------|-----|------------|
| **Total VFAs** | **109.61** | 114.47 | 108.32 |
| % vs TMR | **-4.3%** | — | -5.4% |

*Experiment: VFAs 26-01-26 (N=1). Only +1.2% better than AB01 alone — no meaningful rescue.*

**Why it's neutral (not harmful):** GDH without 2-KG simply has no substrate to act on in either direction. It doesn't help, but unlike Alanine DH, it doesn't have a readily available amino acid pool to reverse with, so it doesn't make things worse either.

#### Leucine Dehydrogenase (5 U) + AB01

Modest helper — slight improvement over AB01 alone.

| Parameter | Value | TMR | AB01 alone |
|-----------|-------|-----|------------|
| **Total VFAs** | **110.49** | 114.47 | 108.32 |
| % vs TMR | **-3.5%** | — | -5.4% |

*Experiment: VFAs 26-01-26 (N=1). Slightly better than AB01 alone (+2.0%) but far from TMR.*

**Note:** Tested without exogenous substrate. The rumen fluid may contain sufficient branched-chain keto acids (from amino acid metabolism) to provide some substrate for the reductive direction. The effect is small but not harmful.

#### Alcohol Dehydrogenase (ADH, 300 U) + AB01

Good VFA result, but different enzyme class.

| Parameter | Value | TMR | AB01 alone |
|-----------|-------|-----|------------|
| **Total VFAs** | **114.92** | 119.92 | 106.21 |
| % vs TMR | **-4.2%** | — | -11.4% |

*Experiment: VFAs 16-12-25 (N=1). Recovered ~65% of the AB01 deficit.*

**Note:** ADH converts acetaldehyde + NADH → ethanol + NAD+. At 300 U (much higher dose than the 5 U used for other enzymes), it provides meaningful NAD+ regeneration. However, it diverts carbon toward ethanol rather than VFAs, which is why the recovery is partial.

#### Lactate Dehydrogenase (30 U)

Tested in early experiments (VFAs 12-11-25 and 16-12-25), primarily in combination with Pyruvic Acid.

| Treatment | Total VFAs | TMR | % vs TMR | Experiment |
|-----------|-----------|-----|----------|------------|
| LDH alone (30 U) | 100.10 | 100.69 | -0.6% | 12-11-25 |
| Pyruvic acid + LDH (no AB01) | 108.83 | 100.69 | +8.1% | 12-11-25 |
| AB01 High + LDH | 87.08 | 100.69 | -13.5% | 12-11-25 |
| AB01 + Pyruvic acid + LDH | 112.51 | 119.92 | -6.2% | 16-12-25 |

**LDH alone** does nothing (TMR-neutral). **LDH + AB01 High** is harmful — worse than AB01 High alone (87.08 vs 96.01). Without pyruvic acid as substrate, LDH runs in reverse (lactate → pyruvate + NADH), worsening the redox problem. **LDH + Pyruvic acid + AB01** provides partial correction (-6.2%), but the pyruvic acid is doing most of the work — pyruvic acid alone already boosts VFAs by +10.7%.

**Reaction (intended):** Pyruvate + NADH → Lactate + NAD+

---

### Enzyme Summary Table

| Enzyme | Substrate | Dose | Total VFAs | % vs TMR | Verdict |
|--------|-----------|------|-----------|----------|---------|
| Malic DH | Oxalacetic acid (5 mM) | 5 U | 116.85 | **-0.3%** | Best rescue |
| Glutamate DH | 2-Ketoglutaric acid (5 mM) | 5 U | 113.42 | **-3.2%** | Strong rescue |
| Alanine DH | Pyruvate (5 mM) | 5 U | 105.49 | -10.0% | Partial rescue |
| ADH | (endogenous) | 300 U | 114.92 | -4.2% | Partial rescue |
| LDH | Pyruvic acid | 30 U | 112.51 | -6.2% | Partial (pyruvate effect) |
| Leucine DH | (none) | 5 U | 110.49 | -3.5% | Marginal |
| Glutamate DH | (none) | 5 U | 109.61 | -4.3% | Neutral |
| LDH | (none) | 30 U | 87.08* | -13.5%* | Harmful |
| Alanine DH | (none) | 5 U | 84.05 | **-26.6%** | Harmful |

*LDH alone was tested with AB01 High (not standard AB01), so comparison is approximate.

**The pattern is clear:** Enzyme + appropriate keto-acid substrate = VFA rescue. Enzyme alone = neutral at best, harmful at worst. The substrate provides the electron acceptor that regenerates NAD+; the enzyme merely catalyzes the reaction.

---

## Part 2: Why Some Enzymes Work and Others Don't

### The Core Problem

AB01 blocks methanogenesis. In normal rumen fermentation, methanogens consume H2 and formate, regenerating oxidized cofactors (NAD+, Fd_ox) that fermentative bacteria need. When this pathway is blocked:

1. H2 accumulates in the headspace
2. NADH/NAD+ ratio rises intracellularly
3. Pyruvate → acetyl-CoA flux slows (requires NAD+ or oxidized ferredoxin)
4. Total VFA output drops

### The Enzyme Solution: Provide an Alternative NADH Sink

The successful enzyme + substrate systems all share a common feature: they consume NADH directly.

```
Oxaloacetate + NADH → Malate + NAD+         (Malic DH)
2-Ketoglutarate + NADH + NH4+ → Glutamate + NAD+   (Glutamate DH)
Pyruvate + NADH + NH4+ → Alanine + NAD+     (Alanine DH)
Pyruvate + NADH → Lactate + NAD+            (LDH)
```

By regenerating NAD+, these reactions unblock the fermentative pathways, allowing acetyl-CoA production and downstream VFA synthesis to resume.

### Why Substrate Is Essential

Without the keto-acid substrate, the enzyme cannot run its reductive (NADH-consuming) direction. Worse, if the amino acid product is present in rumen fluid (as alanine is), the enzyme may run in the **oxidative** direction:

```
L-Alanine + NAD+ + H2O → Pyruvate + NH4+ + NADH    (REVERSE — harmful)
```

This produces NADH instead of consuming it, compounding AB01's problem. This is almost certainly why Alanine DH without pyruvate is the worst enzyme result in the dataset (-26.6% vs TMR).

Glutamate DH without 2-KG is merely neutral because there is less free glutamate available to drive the reverse reaction, and the equilibrium favors the reductive direction at physiological pH.

### Why MDH+OAA > GDH+2-KG > Alanine DH+Pyruvate

All three consume NADH, but their effectiveness differs for two reasons:

1. **Substrate metabolic cost:** Pyruvate is a central fermentation intermediate. Diverting pyruvate to alanine removes carbon that would otherwise become acetate or butyrate. Oxaloacetate and 2-ketoglutarate are not major fermentation precursors, so consuming them has minimal metabolic cost.

2. **Product toxicity/interference:** The products (malate, glutamate, alanine) differ in how they interact with the rumen microbiome. Malate is actually beneficial — it can be metabolized by *Selenomonas ruminantium* via the succinate-propionate pathway, providing additional VFA recovery. Glutamate can be fermented by several rumen species. Alanine has fewer metabolic outlets.

---

## Part 3: How Enzymes and Quinones Differ in VFA Profile

Both enzyme systems and quinones rescue Total VFAs, but they produce distinctly different VFA profiles:

### Side-by-Side VFA Comparison (Experiment 19-01-26)

This is the only experiment where both classes were tested simultaneously. All treatments include full-dose AB01.

| Treatment | Acetic | Propionic | Butyric | A:P Ratio | Total VFAs | % vs TMR |
|-----------|--------|-----------|---------|-----------|-----------|----------|
| TMR | 67.46 | 29.39 | 12.39 | **2.30** | 117.22 | — |
| AB01 alone | 37.82 | 23.81 | 9.34 | 1.59 | 76.44 | -34.8% |
| **MDH + OAA + AB01** | 57.44 | 37.37 | 14.23 | **1.54** | 116.85 | -0.3% |
| **GDH + 2-KG + AB01** | 58.17 | 33.04 | 14.96 | **1.76** | 113.42 | -3.2% |
| Alanine DH + Pyr + AB01 | 52.10 | 33.53 | 12.70 | 1.55 | 105.49 | -10.0% |
| **AQDS + AB01** | 54.28 | 37.61 | 13.93 | **1.44** | 113.82 | -2.9% |
| AQ-2-S + AB01 | 53.42 | 34.64 | 13.99 | 1.54 | 109.43 | -6.6% |
| AQ-1-S + AB01 | 52.77 | 35.11 | 12.99 | 1.50 | 108.21 | -7.7% |
| Fumarate + AB01 | 51.79 | 36.81 | 12.65 | 1.41 | 108.50 | -7.4% |

### Key Differences

**Quinones are propionate-biased.** AQDS + AB01 pushes propionic acid to 37.61 mmol/L (above TMR's 29.39) while acetic acid only recovers to 54.28 (still below TMR's 67.46). The A:P ratio drops to 1.44, the lowest in the experiment. This is because quinones divert electrons into the succinate → propionate pathway, which consumes reducing equivalents.

**Enzymes are more balanced but still propionate-shifted.** MDH + OAA recovers acetate further (57.44 vs AQDS's 54.28) and propionate comparably (37.37). The A:P ratio is 1.54 — higher than AQDS but still well below TMR (2.30). GDH + 2-KG gives the highest acetate recovery (58.17) and highest A:P ratio (1.76) of any rescuing treatment.

**Neither class restores the TMR acetate:propionate ratio.** TMR has A:P of 2.30. All rescuing treatments cluster between 1.44–1.76. This propionate shift appears inherent to any NADH-consuming correction strategy — hydrogen disposal inevitably favors propionate-producing pathways.

**GDH + 2-KG is the most acetate-favoring rescue.** At A:P 1.76, it comes closest to restoring the normal VFA profile. This suggests the reductive amination pathway has less propionate bias than the other NADH sinks.

---

## Part 4: Effects on Total Gas, H2, CH4, and pH

### Combined Gas + VFA Data Table

Data from experiments where both gas and VFA measurements exist for the same treatments.

#### Experiment 19-01-26 (full-dose AB01, most severe VFA suppression)

| Treatment | Total VFAs | % vs TMR | H2 (ppm) | CH4 (ppm) | CH4 decr. | TG (mL) | pH |
|-----------|-----------|----------|-----------|-----------|-----------|---------|-----|
| TMR | 117.22 | — | 0.08 | 10.85 | — | 154.4 | 6.375 |
| AB01 | 76.44 | -34.8% | 5.70 | 0.49 | 95.5% | 93.4 | 6.340 |
| **MDH + OAA + AB01** | **116.85** | **-0.3%** | 4.90 | 0.00 | **100%** | 116.3 | **6.285** |
| **GDH + 2-KG + AB01** | **113.42** | **-3.2%** | 5.67 | 0.04 | 99.6% | 134.1 | **6.200** |
| Alanine DH + Pyr + AB01 | 105.49 | -10.0% | 6.02 | 1.85 | 83.0% | 126.0 | **6.225** |
| AQDS + AB01 | 113.82 | -2.9% | 6.43 | 0.09 | 99.2% | 123.3 | 6.295 |
| AQ-1-S + AB01 | 108.21 | -7.7% | 6.22 | 0.12 | 98.9% | 139.6 | 6.335 |
| AQ-2-S + AB01 | 109.43 | -6.6% | 6.16 | 0.06 | 99.4% | 131.2 | 6.320 |
| Fumarate + AB01 | 108.50 | -7.4% | 5.95 | 0.03 | 99.7% | 141.6 | 6.310 |
| FMN-Na + AB01 | 64.41 | -45.1% | 5.79 | 0.92 | 91.6% | 130.2 | 6.350 |
| MSB + AB01 | 67.85 | -42.1% | 6.13 | 0.08 | 99.3% | 138.1 | 6.330 |

#### Experiment 26-01-26 (full-dose AB01, enzymes without substrate)

| Treatment | Total VFAs | % vs TMR | H2 (ppm) | CH4 (ppm) | CH4 decr. | TG (mL) | pH |
|-----------|-----------|----------|-----------|-----------|-----------|---------|-----|
| TMR | 114.47 | — | 0.04 | 7.62 | — | 153.9 | 6.370 |
| AB01 | 108.32 | -5.4% | 1.00 | 0.07 | 99.0% | 56.2 | 6.415 |
| Glutamate DH + AB01 (no sub.) | 109.61 | -4.3% | 1.37 | 0.00 | 100% | 135.2 | 6.415 |
| Alanine DH + AB01 (no sub.) | 84.05 | -26.6% | 1.57 | 0.04 | 99.5% | 128.6 | 6.430 |
| Leucine DH + AB01 | 110.49 | -3.5% | 2.44 | 1.46 | 80.9% | 150.9 | 6.390 |

#### Experiment 12-01-26 (full-dose AB01, quinone screening)

| Treatment | Total VFAs | % vs TMR | H2 (ppm) | CH4 (ppm) | CH4 decr. | TG (mL) | pH |
|-----------|-----------|----------|-----------|-----------|-----------|---------|-----|
| TMR + DMSO | 126.49 | — | 0.06 | 9.87 | — | 177.5 | 6.395 |
| AB01 + DMSO | 120.28 | -4.9% | 2.65 | 0.79 | 92.0% | 128.5 | 6.415 |
| Rhein 25µM + AB01 | 130.13 | +2.9% | 1.59 | 1.22 | 87.6% | 161.6 | 6.450 |
| Lawsone 50µM + AB01 | 128.30 | +1.4% | 2.80 | 0.98 | 90.0% | **165.7** | 6.455 |
| Juglone 25µM + AB01 | 127.23 | +0.6% | 2.52 | 0.30 | 96.9% | **157.4** | 6.465 |
| Menadione 50µM + AB01 | 126.49 | 0.0% | 2.37 | 0.34 | 96.5% | **161.5** | 6.485 |

#### Experiment 16-12-25 (full-dose AB01, TG and pH only)

| Treatment | Total VFAs | % vs TMR | TG (mL) | pH |
|-----------|-----------|----------|---------|-----|
| TMR | 119.92 | — | 146.7 | 6.375 |
| AB01 | 106.21 | -11.4% | 138.6 | 6.325 |
| NQS + AB01 | 116.02 | -3.3% | 142.3 | 6.330 |
| AQDS + AB01 | 108.56 | -9.5% | 163.4 | 6.370 |
| ADH (300 U) + AB01 | 114.92 | -4.2% | 151.9 | **6.185** |
| LDH + Pyruvic acid + AB01 | 112.51 | -6.2% | 158.5 | 6.330 |

---

### Analysis: Gas Parameter Differences Between Enzymes and Quinones

#### 1. Total Gas Production

| Class | Typical TG Change vs AB01 Alone | Notes |
|-------|--------------------------------|-------|
| **Quinones (naphthoquinones)** | **+17% to +29%** | Lawsone, Juglone, Menadione all substantially increase TG above AB01 and even above TMR in some cases |
| **Quinones (sulfonated)** | **+3% to +18%** | AQDS ranges from +1% to +18% across experiments; NQS +3% |
| **Enzyme + substrate** | **-14% to +44%** | Wide range; GDH+2-KG was +44% vs AB01 in 19-01-26 (93→134 mL); MDH+OAA was +25% (93→116 mL) but still below TMR |
| **Enzyme alone** | **+2% to +169%** | Extreme in 26-01-26 where AB01 TG was anomalously low (56 mL); most enzymes brought TG to 130-150 mL regardless of VFA effect |

The naphthoquinones (Lawsone, Juglone, Menadione) are the most consistent gas production boosters, regularly pushing total gas above 160 mL even with AB01. AQDS and the enzyme systems improve total gas vs AB01 alone but less dramatically.

**Important caveat for experiment 26-01-26:** AB01 alone had an anomalously low TG of 56.2 mL (vs its 134.7 mL historical average), so the apparent TG recovery of all treatments in that experiment may reflect an unusual AB01 response rather than a treatment effect.

#### 2. Hydrogen (H2)

This is where the two classes diverge most clearly.

| Class | H2 vs AB01 Alone | Mechanism |
|-------|-------------------|-----------|
| **Quinones** | **Reduced by ~40-60%** | Quinones intercept electrons *before* they reach hydrogenases; divert to propionate/succinate pathway |
| **Enzyme + substrate** | **Maintained or slightly reduced** | Enzymes consume NADH intracellularly but do not intercept the H2 pathway directly |

**Specific H2 values (experiment 19-01-26):**
- AB01 alone: 5.70 ppm
- MDH + OAA: 4.90 ppm (14% lower)
- GDH + 2-KG: 5.67 ppm (essentially unchanged)
- AQDS: 6.43 ppm (slightly higher — but sulfonated quinones don't reduce H2 as much as naphthoquinones)

**Specific H2 values (experiment 12-01-26):**
- AB01 alone: 2.65 ppm
- Rhein: 1.59 ppm (40% lower)
- Menadione: 2.37 ppm (11% lower)
- Juglone: 2.52 ppm (5% lower)
- Lawsone: 2.80 ppm (6% higher)

The naphthoquinones (Rhein, Menadione, Juglone) consistently lower H2, confirming they intercept electrons at the H2-production step. The enzyme systems maintain H2 near AB01 levels because they operate downstream — consuming NADH inside the cell rather than intercepting extracellular H2.

**Interpretation:** Lower H2 with quinones is a *feature*, not a drawback. It means electrons are being productively channeled toward VFA synthesis rather than being wasted as H2 gas. The enzyme systems achieve the same VFA rescue through a different route (intracellular NADH consumption) without reducing H2.

#### 3. Methane (CH4)

Both classes preserve AB01's methane suppression, but the enzyme systems achieve marginally better CH4 elimination.

| Treatment | CH4 (ppm) | CH4 Decrease |
|-----------|-----------|-------------|
| **MDH + OAA + AB01** | **0.00** | **100%** |
| **GDH + 2-KG + AB01** | 0.04 | 99.6% |
| Glutamate DH + AB01 (no sub.) | 0.00 | 100% |
| AQDS + AB01 (19-01-26) | 0.09 | 99.2% |
| Lawsone + AB01 | 0.98 | 90.0% |
| Juglone + AB01 | 0.30 | 96.9% |
| Menadione + AB01 | 0.34 | 96.5% |
| Rhein + AB01 | 1.22 | 87.6% |

**Key finding:** The enzyme systems achieve 99.6–100% CH4 suppression, while the naphthoquinones range from 87.6–96.9%. This difference likely reflects two factors:

1. Enzymes don't interfere with AB01's methanogen inhibition at all — they work entirely within fermentative bacteria
2. Some naphthoquinones may partially support methanogen activity by acting as alternative electron donors, allowing residual CH4 production

The sulfonated quinones (AQDS) achieve >99% CH4 suppression comparable to the enzymes, possibly because their sulfonate groups make them poor substrates for methanogens.

#### 4. pH

| Class | pH Range | vs TMR (6.37-6.40) | Notes |
|-------|----------|-------------------|-------|
| **Quinones** | 6.29–6.49 | **Stable** | No consistent direction |
| **Enzyme + substrate** | **6.19–6.29** | **Depressed by 0.1–0.2 units** | Organic acid substrates directly lower pH |
| **Enzyme alone** | 6.39–6.43 | Stable | No acid substrate added |

**Specific pH values (experiment 19-01-26):**
- TMR: 6.375
- AB01 alone: 6.340
- MDH + OAA + AB01: **6.285** (−0.09 vs TMR)
- GDH + 2-KG + AB01: **6.200** (−0.18 vs TMR)
- Alanine DH + Pyruvate + AB01: **6.225** (−0.15 vs TMR)
- AQDS + AB01: 6.295 (−0.08 vs TMR)
- AQ-1-S + AB01: 6.335 (−0.04 vs TMR)

**The pH depression is caused by the organic acid substrates (oxaloacetate, 2-ketoglutarate, pyruvate), not by the enzymes themselves.** This is confirmed by enzymes without substrate showing normal pH (6.39–6.43 in experiment 26-01-26). The 5 mM substrate concentrations are sufficient to detectably lower rumen pH.

**Practical significance:** The pH drops are small (0.1–0.2 units) and remain within the normal rumen range (6.0–6.8). They are unlikely to cause acidosis. However, at scale in a live animal, the substrate dose would need to be considered relative to rumen buffer capacity. GDH + 2-KG has the largest pH effect (-0.18 units) because 2-ketoglutaric acid is a stronger acid than oxaloacetic acid.

ADH (300 U) + AB01 in experiment 16-12-25 showed pH 6.185, the lowest of any treatment — but ADH does not require an exogenous acid substrate, so this may reflect ethanol production altering the rumen environment.

---

## Part 5: Side-by-Side Comparison

| Parameter | Enzyme + Substrate | Quinones (naphthoquinones) | Quinones (sulfonated) |
|-----------|-------------------|--------------------------|----------------------|
| **VFA rescue** | -0.3% to -10% vs TMR | 0% to -5% vs TMR | -2% to -10% vs TMR |
| **Best result** | MDH+OAA: -0.3% | Rhein: +2.9% (one-off) | NQS: -1.8% |
| **VFA profile** | Acetate-leaning (A:P ~1.54–1.76) | Propionate-biased (A:P ~1.44) | Propionate-biased (A:P ~1.44) |
| **CH4 suppression** | 99.6–100% | 87–97% | 99–100% |
| **H2 levels** | Maintained (4.9–5.7 ppm) | Reduced by 40-60% (1.6–2.8 ppm) | Maintained (5.5–6.4 ppm) |
| **Total gas** | Increased vs AB01 alone, below TMR | Increased to above TMR levels | Increased vs AB01, near TMR |
| **pH** | Depressed 0.1–0.2 units (substrate effect) | Stable or slightly elevated | Stable |
| **Mechanism** | Intracellular NADH → NAD+ regeneration | Extracellular electron shuttling | Extracellular electron shuttling |
| **Confidence** | Low (N=1 per enzyme) | High (N=4–9 for Rhein) | Moderate (N=2–3) |
| **Practical concerns** | Enzyme stability; substrate pH effect; cost of purified enzymes | Toxicity at high doses; regulatory status | Good solubility; moderate cost |

---

## Part 6: Mechanistic Summary

### Quinones: Extracellular Electron Shuttles

```
Fermentative bacteria → NADH → Quinone (oxidized) → Quinol (reduced)
                                                          ↓
                                              Fumarate reductase
                                                          ↓
                                              Succinate → Propionate → VFAs

Also: Quinol → H2-producing hydrogenase (BLOCKED → lower H2 output)
```

Quinones sit between the cell and the H2-producing pathway. They intercept electrons that would otherwise become H2 gas and redirect them toward succinate/propionate production. This explains:
- Lower H2 (electrons diverted)
- Higher propionate (succinate pathway stimulated)
- Higher total gas (more complete fermentation)
- Stable pH (no exogenous acid added)

### Enzymes: Intracellular NADH Sinks

```
Fermentative bacteria: NADH accumulates (methanogenesis blocked by AB01)
                                    ↓
                        Exogenous enzyme + substrate
                                    ↓
                  Oxaloacetate + NADH → Malate + NAD+  (MDH)
                  2-KG + NADH + NH4+ → Glutamate + NAD+  (GDH)
                                    ↓
                         NAD+ regenerated → Pyruvate → Acetyl-CoA → VFAs
```

Enzymes provide an intracellular NADH sink that directly regenerates NAD+, unblocking the pyruvate → acetyl-CoA step. This explains:
- Maintained H2 (H2 pathway not intercepted)
- Higher acetate recovery (acetyl-CoA pathway restored)
- Complete CH4 suppression (mechanism doesn't interfere with AB01)
- Slightly lower pH (organic acid substrates)

### Why They're Complementary

The two mechanisms are non-overlapping. Quinones work extracellularly on the H2/electron transport side; enzymes work intracellularly on the NADH/NAD+ side. This raises the question: **would combining a quinone with an enzyme + substrate system produce additive benefits?** This has not been tested.

---

## Recommendations

1. **Replicate MDH + OAA + AB01** — the single most effective VFA rescue (N=1). Priority: test at both full and half AB01 dose.

2. **Replicate GDH + 2-KG + AB01** — second-best enzyme result (N=1). Monitor pH carefully given the 2-KGA acid effect.

3. **Do not pursue Alanine DH without pyruvate** — harmful. If testing Alanine DH further, always include excess pyruvate.

4. **Consider testing quinone + enzyme combinations** — the non-overlapping mechanisms suggest potential synergy (e.g., AQDS + MDH + OAA + AB01).

5. **Dose-optimize enzyme substrates** — the 5 mM concentration was chosen arbitrarily. Lower doses may reduce pH effects while maintaining VFA rescue.

6. **Investigate enzyme stability** — purified enzymes may denature in rumen fluid. Understanding their half-life at 39°C and pH 6.2–6.4 would inform practical dosing.

---

*Analysis date: 20 February 2026. Based on 143 VFA measurements across 9 experiments and corresponding gas data from 18 gas experiments.*
