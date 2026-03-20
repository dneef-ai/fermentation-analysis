# Combined Gas + VFA Analysis — 16 March 2026

**Two experiments run simultaneously on different systems:**
- **System 1 (AB04):** Nitrogen/Protein Screen — 13 standalone compounds, unfiltered RF
- **System 2 (AB03):** WLP Acetate Recovery — AB02 + 7 WLP cofactors/substrates, filtered RF

**All results N=1 (averaged from 2 replicate bottles). No definitive claims — treat as screening data.**

**Note on VFA levels:** Both TMR controls are below historical mean (97.9 and 99.8 mM vs historical 115.5 mM). Results are normalized to within-experiment TMR but absolute values are ~85% of typical.

---

## Experiment 1: AB04 Nitrogen Screen (System 1, Unfiltered RF)

### Purpose
Screen anti-protozoal compounds, protease inhibitors, and PEP mutase inhibitors for effects on methanogenesis and fermentation.

### Within-Experiment Baselines
| | CH4 (mL) | TG (mL) | CH4/TG | H2 (mL) | H2/TG | Total VFA | Propionic | A:P |
|---|----------|---------|--------|----------|-------|-----------|-----------|-----|
| **TMR** | **11.30** | **159.7** | **0.0707** | **0.047** | **0.0003** | **97.9** | **25.2** | **2.17** |
| **AB02** | **3.55** | **161.5** | **0.0220** | **2.59** | **0.0160** | **108.9** | **34.0** | **1.58** |
| DMSO Vehicle | 9.75 | 160.0 | 0.0609 | 0.034 | 0.0002 | 108.6 | 27.8 | 2.20 |

AB02 in this experiment: 69% CH4/TG reduction with PRESERVED fermentation (101% TMR TG, 111% TMR VFA). Strong propionate shift (135% TMR). Consistent with prior data.

### Compound Results — Gas + VFA Combined

| Treatment | CH4/TG vs TMR | TG vs TMR | Total VFA vs TMR | Prop vs TMR | A:P | Key Signal |
|-----------|---------------|-----------|------------------|-------------|-----|------------|
| **Monensin 10 µM** | 59% | 79% | **149%** | **196%** | **1.48** | Ionophore benchmark |
| **IOD 0.5 mM** | **2.4%** | 71% | 88% | 121% | **1.30** | Near-complete CH4 kill |
| **PMSF 3 mM** | 71% | 98% | 93% | 99% | 1.99 | Moderate CH4, VFA hit |
| **Curcumin 25 µM** | 83% | 103% | 112% | 112% | 2.18 | VFA boost, weak CH4 |
| **Berberine 100 µM** | 90% | 97% | 109% | 110% | 2.15 | Mild effect |
| **2,2-DMS 1 mM** | 83% | 102% | 107% | 108% | 2.14 | Mild effect |
| Fenbendazole 50 µM | 92% | 103% | 105% | 107% | 2.12 | Minimal |
| DPA 1 mM | 104% | 95% | 107% | 109% | 2.11 | No CH4 effect |
| Picolinic acid 1 mM | 101% | 96% | 106% | 107% | 2.16 | No CH4 effect |
| Orotic acid 1 mM | 115%* | 78%* | 106% | 109% | 2.11 | Leak artifact* |

*Orotic acid gas data includes bottle 35 (TG=75.5 mL, suspected leak vs partner 173.1). True CH4/TG likely ~75% and TG ~108%. VFA data unaffected.

### AB04 Key Findings

**1. IOD (iodoacetamide) — the standout anti-methanogenic**
- Near-complete CH4 elimination (2.4% of TMR CH4/TG) — comparable to AB01
- Mechanism: alkylates cysteine residues in methanogen coenzyme M methyltransferase
- A:P ratio of 1.30 is the lowest in the experiment — strong propionate shift
- **BUT:** TG = 71% TMR, Total VFA = 88% — fermentation impaired
- IOD is a general thiol alkylator, not methanogen-specific. The VFA/TG hit suggests collateral damage to other rumen microbes
- **Not a realistic feed additive** (reactive chemical, not selective), but useful as a mechanistic tool. The thiol-alkylation mechanism for methanogen inhibition is validated.

**2. Monensin 10 µM — the ionophore benchmark**
- 146.3 mM total VFAs (149% TMR) and 49.4 mM propionate (196% TMR) — by far the highest VFA production
- A:P = 1.48, comparable to AB01 + Rhein combinations
- CH4/TG = 59% TMR — moderate methane reduction, consistent with literature (~30% for monensin)
- TG = 79% — fermentation suppressed, as expected for ionophores
- **The massive VFA increase despite lower TG is classic monensin:** shifts bacterial population from gram-positive (acetate producers) to gram-negative (propionate producers)
- This sets the VFA benchmark — any companion molecule should aim for monensin-like VFA shifts

**3. PMSF 3 mM — protease inhibitor with moderate anti-methanogenic activity**
- CH4/TG = 71% TMR — meaningful reduction
- TG preserved (98%) — fermentation not impaired
- VFA pattern essentially unchanged (A:P = 1.99 vs TMR 2.17)
- PMSF degrades rapidly in water (t½ ~1h at rumen pH). The 29% CH4 reduction may be front-loaded
- Serine protease inhibition → reduced protozoal predation on bacteria? Consistent with AB04 hypothesis
- Not a realistic additive (unstable), but suggests protease inhibition pathway has merit

**4. PEP mutase inhibitors — no effect on methanogenesis**
- DPA, picolinic acid, orotic acid, 2,2-dimethylsuccinic acid: all CH4/TG = 95-115% of TMR
- Hypothesis was that blocking PEP mutase (phosphonate biosynthesis) would disrupt methanogens
- **Result: hypothesis not supported.** These compounds don't affect CH4 at these concentrations
- VFA profiles are unremarkable (105-109% TMR, A:P ≈ 2.11-2.16)
- **Recommendation: drop all four PEP mutase inhibitors**

**5. Curcumin 25 µM — mild but interesting**
- Only 17% CH4/TG reduction but excellent TG (103%) and best VFA total among non-ionophore treatments (112% TMR)
- The VFA boost without fermentation suppression is worth noting
- Known anti-protozoal at higher doses; 25 µM may be sub-threshold for protozoal effects but still improving bacterial efficiency
- Compare to first AB04 experiment: Berberine was tested at 25 and 100 µM and showed protozoal effects at higher dose

**6. Berberine 100 µM — repeat comparison**
- Previously tested in AB04 02-03-26 at 25 µM and 100 µM
- This experiment: CH4/TG = 90% TMR, VFA = 109% TMR, TG = 97%
- Prior 100 µM (N=2, AB04): CH4% = 9.39% (vs TMR 7.07% = ~133% TMR), TG = 99.5 mL
- Results are somewhat inconsistent — prior experiment showed higher variability. Combined N=4 should help clarify. Berberine at 100 µM appears to have a mild VFA-boosting effect without meaningful CH4 suppression.

**7. Fenbendazole 50 µM — minimal effect**
- Only 8% CH4/TG reduction, VFA essentially at TMR levels
- Known anthelmintic but 50 µM may be insufficient for rumen protozoa
- Higher doses could be tested but compound is primarily anti-nematode, not anti-protozoal

---

## Experiment 2: AB03 WLP Acetate Recovery (System 2, Filtered RF)

### Purpose
Test whether Wood-Ljungdahl pathway (WLP) cofactors and substrates can redirect H2 into acetate when combined with AB02, improving VFA recovery.

### Within-Experiment Baselines
| | CH4 (mL) | TG (mL) | CH4/TG | H2 (mL) | H2/TG | Total VFA | Propionic | A:P |
|---|----------|---------|--------|----------|-------|-----------|-----------|-----|
| **TMR** | **8.00** | **148.7** | **0.0538** | **0.05** | **0.0004** | **99.8** | **26.7** | **2.05** |
| **AB02** | **3.62** | **144.6** | **0.0250** | **2.03** | **0.0140** | **95.1** | **29.5** | **1.59** |

AB02 this week: 54% CH4/TG reduction, TG well-preserved (97%), VFA 95% TMR with propionate shift (110% TMR prop, A:P 1.59). Consistent.

### Companion Results — Gas + VFA Combined

| AB02 + | CH4/TG vs TMR | TG vs TMR | H2/TG vs AB02 | Total VFA vs TMR | Prop vs TMR | Prop vs AB02 | A:P |
|--------|---------------|-----------|---------------|------------------|-------------|--------------|-----|
| *(AB02 alone)* | *46%* | *97%* | *100%* | *95%* | *110%* | *100%* | *1.59* |
| **2-KG 5 mM** | **40%** | **111%** | **78%** | **97%** | 104% | 94% | 1.80 |
| **Nickel chloride 20 µM** | **39%** | **103%** | 95% | 95% | **112%** | **102%** | **1.56** |
| **OAA 5 mM** | 44% | 96% | 100% | 96% | 110% | 100% | 1.62 |
| **Sodium formate 10 mM** | 47% | 89% | 172% | 91% | 110% | 100% | **1.50** |
| Calcium folinate 10 µM | 67%* | 67%* | 143%* | 92% | 107% | 97% | 1.58 |
| Vitamin B12 9 µM | 46% | 95% | 106% | **86%** | 102% | 92% | 1.53 |
| **Malonic acid 10 mM** | **39%** | **103%** | 95% | **90%** | **93%** | **84%** | **1.94** |

*Calcium folinate gas data includes suspected leak bottle (TG=64.9 vs 134.5). Gas metrics unreliable.

### AB03 Key Findings

**1. 2-Ketoglutaric acid (2-KG) 5 mM — best TG, lowest H2**
- **Best total gas preservation** (111% TMR) — fermentation actually ENHANCED
- **Lowest H2/TG** (78% of AB02) — genuine hydrogen redirection, the most of any companion this week
- **Lowest CH4/TG** (40% TMR) — slightly better methane suppression than AB02 alone
- **BUT A:P ratio worsened** (1.80 vs AB02's 1.59). The recovered VFAs are acetate-biased (50.0 mM acetic vs 47.0 AB02)
- **Mechanism:** 2-KG is the substrate for glutamate dehydrogenase: 2-KG + NH4+ + NADH → glutamate + NAD+. This consumes H2 (via NADH) while producing amino acids. The acetate bias aligns with the enzyme-substrate mechanism from prior findings (Rule: enzymes/substrates → acetate-biased recovery)
- **Verdict:** Interesting for H2 redirection and TG preservation but not ideal for productivity (propionate didn't improve). The gas results are genuinely promising; VFA composition is the weakness.

**2. Nickel chloride 20 µM — best all-round companion**
- **Lowest CH4/TG** (39% TMR, tied with malonic acid) — best methane suppression
- Good TG (103%)
- **Highest propionate** (30.04 mM, 112% TMR, 102% vs AB02) — the only companion that INCREASED propionate above AB02 alone
- A:P = 1.56 — best A:P of the group (excluding sodium formate)
- **Mechanism:** Nickel is a cofactor for urease and several methanogen enzymes. At 20 µM, it might be influencing methanogen metalloenzyme activity or bacterial urease. The propionate boost is unexpected and warrants mechanistic investigation.
- **Verdict: Most promising companion molecule in this experiment.** Good across all metrics. BUT N=1 — needs replication urgently.

**3. OAA (Oxaloacetic acid) 5 mM — neutral companion**
- All metrics essentially identical to AB02 alone: CH4/TG 44% vs 46%, TG 96% vs 97%, VFA 96% vs 95%, Prop 110% vs 110%
- OAA was tested as the substrate for Malic DH (the best enzyme from 09-03-26). The hypothesis was: OAA alone (without enzyme) might still serve as an electron sink
- **Result: OAA alone does nothing beyond AB02.** This contrasts with the Malic DH + OAA combination which showed activity. Suggests the enzyme IS needed to catalyze the reaction at rumen rates — the substrate alone is not sufficient.
- **Important mechanistic insight for the enzyme-substrate program**

**4. Malonic acid 10 mM — SDH inhibitor confirms propionate mechanism**
- CH4/TG = 39% (good), TG = 103% (good)
- **Propionate CRASHED** to 24.89 mM (93% TMR, 84% AB02) — worst in the experiment
- A:P = 1.94 — worst A:P, approaching TMR levels
- **This was the intended result.** Malonic acid inhibits succinate dehydrogenase (SDH), blocking the succinate → fumarate step in the TCA cycle. The fact that AB02's propionate boost was abolished confirms that **AB02 drives propionate through the succinate/propionate pathway**
- **Not a useful companion** but highly informative mechanistically

**5. Sodium formate 10 mM — more H2, better A:P, less total VFA**
- H2/TG = 172% of AB02 — formate → H2 + CO2 reaction worked as expected, dumping extra H2
- A:P = 1.50 (best in experiment) — but driven by LOWER acetate (44.1 mM vs 47.0 AB02), not higher propionate
- Total VFA = 91% TMR — lower than AB02 alone
- TG = 89% — some fermentation suppression
- Sodium formate provides electrons but they're going to H2, not to useful VFA pathways
- **Not a useful companion** — increases H2 waste rather than redirecting it

**6. Vitamin B12 9 µM — no benefit, possible harm**
- Lowest total VFA in the experiment (85.5 mM, 86% TMR)
- Propionate = 27.2 mM (92% of AB02) — WORSE than AB02 alone
- **Consistent with CoB12 antagonism** found with AB01 (Gas 09-03-26, N=4). B12 partially rescues methanogenesis when combined with methane inhibitors, reducing the inhibitor's effectiveness
- CH4/TG appears similar to AB02 alone (46%) but VFA loss suggests disrupted fermentation
- **Recommendation: avoid combining ANY B12 source with AB01 or AB02.** This applies to both cyanocobalamin and methylcobalamin forms.

**7. Calcium folinate 10 µM — inconclusive (leak)**
- Gas data unreliable due to suspected leak bottle (TG = 64.9 vs 134.5 mL)
- VFA data (92% TMR, A:P 1.58) is slightly below AB02 alone — no positive signal
- Calcium folinate (5-formyl-THF) is a WLP cofactor providing C1 units
- **Needs repeat** to get clean gas data, but VFA signal is not encouraging

---

## Cross-Experiment Comparisons

### AB02 Performance Across Experiments

| Experiment | CH4/TG vs TMR | TG vs TMR | Total VFA vs TMR | Prop vs TMR | N |
|------------|---------------|-----------|------------------|-------------|---|
| Gas/VFA 23-02-26 | 47% / - | 87% / - | - / 93% | - / 104% | 2 |
| Gas/VFA 16-03-26 (AB04) | 31% | 101% | 111% | 135% | 1 |
| Gas/VFA 16-03-26 (AB03) | 46% | 97% | 95% | 110% | 1 |

AB02's methane suppression varies (31-47% of TMR) but VFA preservation is consistent (95-111%). The propionate shift (110-135%) confirms AB02 consistently drives propionate via the succinate pathway (now confirmed by malonic acid experiment).

### Berberine — Cross-Experiment (now N=4 gas, N=2 VFA in AB04 base)
- Gas: CH4% highly variable across experiments (9.39% SD=3.65 at N=2 → now N=4)
- VFA: 106.4 mM this week vs historical mean unknown (first AB04 VFA)
- Berberine at 100 µM shows mild anti-protozoal activity but insufficient for meaningful CH4 reduction
- Consider higher doses (200-500 µM) if pursuing

---

## Actionable Conclusions

### Promote / Investigate Further

1. **Nickel chloride 20 µM + AB02** — Only companion that improved propionate above AB02 alone while maintaining CH4 suppression and TG. Replicate immediately (N=1). If it holds, investigate mechanism (urease modulation? methanogen metalloenzyme effects?).

2. **2-KG 5 mM + AB02** — Best gas metrics (TG 111%, H2 78% of AB02) but acetate-biased VFA recovery. Consider testing WITH Malic DH (the enzyme that uses 2-KG for reductive amination). The enzyme+substrate combo may give better VFA composition than substrate alone.

3. **IOD mechanism** — Not a real additive candidate, but the thiol-alkylation mechanism for methanogen inhibition + the propionate shift (A:P 1.30) is worth understanding. Could inform next-generation inhibitor design.

### Drop / Deprioritize

4. **PEP mutase inhibitors (DPA, picolinic acid, orotic acid, 2,2-DMS)** — No anti-methanogenic effect at 1 mM. The PEP mutase pathway does not appear to be a viable target at these concentrations. Drop all four.

5. **Vitamin B12 + AB02** — Confirms B12 antagonism pattern seen with AB01. No B12 source should be combined with either inhibitor.

6. **Malonic acid + AB02** — Mechanistically informative (confirmed succinate/propionate pathway) but not a useful companion (kills propionate).

7. **Sodium formate + AB02** — Increases H2 waste instead of redirecting it. No VFA benefit.

8. **Calcium folinate + AB02** — No positive VFA signal, needs repeat for gas data, but deprioritize.

9. **Fenbendazole 50 µM** — Minimal effect at this dose. Not worth pursuing unless dose-escalated.

### Next Steps

- **Priority 1:** Repeat nickel chloride 20 µM + AB02 (need N≥3)
- **Priority 2:** Test 2-KG + Malic DH + AB02 combination
- **Priority 3:** Monensin + AB02 combination — monensin's VFA profile is outstanding; does it synergize with AB02's CH4 suppression?
- **Resolve:** NH3 data from this experiment (awaiting Madeleine on unit discrepancy)
- **Update safety:** Run safety assessment on nickel chloride for feed use (EU feed additive register status)
