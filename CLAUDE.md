# Fermentation Analysis Project

## Welcome

When the user opens this project:

1. Pull the latest changes: `git pull origin main`
2. Greet them and offer:

> "Ready to analyze experiment results? Type `/project:analyze-experiment` to get started, or tell me which experiment you'd like to look at."

If they describe data or an experiment directly, follow the same flow as the analyze-experiment command.

## Reasoning Effort
Always use maximum reasoning effort (100) for this project. Data processing and scientific analysis must be precise — errors in uploads, calculations, or interpretations have real consequences.

## Overview
In vitro rumen fermentation analysis for the AB-03 and AB-04 projects. This project covers both **gas analysis** (H2/CH4 production and composition) and **VFA analysis** (volatile fatty acid concentrations) from fermentation vessels. Testing compounds combined with AB01/AB02 for their effects on gas production and VFA profiles.

## Airtable — Gas Analysis
- Base: "Gas Analysis" (ID: appSwI8b8IFXEVGUx)
- **Experiments table** (tblFhmKLqFM7oraoA): metadata for each experiment run
- **Gas Results table** (tbleWKHPCeJ6eASSo): individual sample results with gas measurements
  - Fields: Name, Sample Number, Experiment, Molecule 1, Concentration 1, Molecule 2, Concentration 2, H2 avg 24h, H2 stdev 24h, H2 increase %, CH4 avg 24h, CH4 stdev 24h, CH4 decrease %, Total Gas Production 24h (mL), pH, H2/TG, CH4/TG, Fermentation System, Treatment Summary
- **Treatment Summary table** (tblSy4C4Bz2FGTT7Y): aggregated stats per unique treatment
  - Groups replicates across experiments by Molecule 1 + Concentration 1 + Molecule 2 + Concentration 2
  - Fields: Treatment Name, Molecule 1/2, Concentration 1/2, Category, N, Mean/SD for: H2 avg, CH4 avg, CH4 decrease %, Total Gas, H2/TG, CH4/TG, pH, Safety Classification, Safety Notes
  - Categories: Control, AB01 only, Molecule + AB01, Single molecule
  - Linked to Gas Results records

## Airtable — VFA Analysis
- Base: "VFA analysis" (ID: appflDkmC1beAJRvO)
- **Experiments table** (tbl2WgeDRNcdorJqT): metadata for each experiment run
- **VFA Results table** (tblNuqAbSK8pYd5Z3): individual sample results with VFA concentrations
  - Fields: Name, Sample Number, Experiment, Molecule 1, Concentration 1, Molecule 2, Concentration 2, Acetic Acid, Propionic Acid, Isobutyric Acid, Butyric Acid, Isovaleric Acid, Valeric Acid, Total VFAs
- **Treatment Summary table** (tblkm4gT8NqlX8kiq): aggregated stats per treatment
  - Fields: Treatment Name, Molecule 1-3, Concentration 1-3, Category, N, Mean/SD for each of 7 VFAs + Total VFAs, Safety Classification, Safety Notes
  - Categories: Control, Single molecule, Molecule + AB01, Multi-component

## Weekly Data Upload Workflow
Before uploading or analyzing new data each week, **always check the experiment planning folder first:**
- Path: `~/Projects/In vitro Planning/DD-MM-YYYY/`
- Read the `_experiment_summary.txt` and YAML files to understand what was tested, which systems were used, sample names, doses, and any special notes
- This provides essential context for parsing sample names, understanding controls, and catching discrepancies

## Data Sources
- Google Sheets from shared drive: R&D > AB-03 > In-vitro AB-03
- Raw data accessed via Google Drive mount at ~/Google Drive/Shared drives/R&D/AB-03/
- Google Sheets API (spreadsheet ID needed) for reading sheet tabs
- Experiment plans: `~/Projects/In vitro Planning/` (weekly folders in DD-MM-YYYY format)

## File Naming Conventions
- Gas CSVs: `Gas_Results_YYYY-MM-DD.csv`
- VFA CSVs: `VFAs_YYYY-MM-DD.csv`
- Reports: descriptive markdown/docx names

## Sample Naming Conventions
- Gas: from experiment sheets (e.g. "AB01 + Rhein25 (25 µM, 7.11 mg/L)")
- VFA: "Molecule (concentration) + Molecule 2" e.g. "Purpurin (50 µM) + AB01"
- Controls: "TMR", "TMR only", "Blank", "DMSO", "AB01 only"
- Results use 24h timepoint as primary measurement
- H2/TG and CH4/TG are normalized values (gas / total gas production)

## Airtable — Safety Fields (both Treatment Summary tables)
- **Safety Classification** (singleLineText): Favorable, Conditional, Disqualified, Unknown, or N/A - Control
- **Safety Notes** (multilineText): key safety data points for the molecule(s)
- Classification logic: worst-case rule — if any molecule in a combination is Disqualified, whole treatment is Disqualified
- Reference report: `reports/Safety_Regulatory_Assessment_2026-02-26.md`

## Analysis Methodology

### vs-TMR Normalization (ALWAYS do this for any analysis)
Raw values (CH4, H2, Total Gas, VFAs) vary significantly across experiments due to inoculum variability and fermentation system differences. **All treatment comparisons must be normalized to within-experiment TMR controls.**

- **Gas TMR variability:** CH4 avg CV = 38.2%, Total Gas CV = 23.3% across experiments
- **VFA TMR variability:** Total VFAs CV = 5.6% (much tighter)
- Express results as **% of TMR** (treatment mean / TMR mean × 100)
- A treatment at "50% of TMR CH4" means it halved methane vs the control

### CH4/TG and H2/TG Normalization (CRITICAL for gas analysis)
Raw CH4 decreases can be misleading when total gas production (= total fermentation) is also suppressed. A treatment that crashes fermentation will show low CH4 simply because nothing is fermenting.

- **CH4/TG** = CH4 avg / Total Gas Production — the fraction of gas that is methane
- **H2/TG** = H2 avg / Total Gas Production — the fraction of gas that is hydrogen
- **CH4/TG vs TMR (%)** is the most reliable metric for selective methanogenesis inhibition
- CH4/TG CV = 32.4% vs raw CH4 CV = 38.2% — normalizing reduces noise
- Example: AB01Half + Rhein (25µM) raw CH4 = 56% of TMR (looks good), but TG = 27% of TMR, so CH4/TG = 180.6% of TMR (actually WORSE than control — fermentation crashed)

### Safety Assessment (run for any new molecule)
When a new molecule is introduced, assess safety before investing in further experiments:
1. Genotoxicity: Ames test, micronucleus assay results
2. Carcinogenicity: IARC classification, NTP findings
3. Regulatory status: EU feed additive register, FDA GRAS status
4. Acute toxicity: LD50 (oral, rat/mouse)
5. Classify as Favorable / Conditional / Disqualified
6. Update Safety Classification + Safety Notes in both Airtable Treatment Summary tables

### Evaluating AB01 Companion Molecules (CRITICAL — read before any ranking)
The product is AB01 + companion molecule. AB01 alone already achieves near-complete CH4 suppression (4.8% of TMR CH4/TG). The companion molecule's job is NOT methane suppression — it's handling the consequences of methane inhibition.

**Always compare to AB01 alone as baseline, not just TMR:**
- AB01 alone Gas (N=22): CH4/TG = 0.0031, TG = 135.5 mL, H2/TG = 0.044
- AB01 alone VFA (N=7): Total = 107.1 mM, Propionic = 34.2, A:P = 1.53

**Rank companion molecules by added value ON TOP OF AB01:**
1. **Propionic acid boost vs AB01 alone** — most important (propionate → gluconeogenesis → milk/meat productivity)
2. **A:P ratio** — lower is better (more propionate relative to acetate)
3. **Total VFA recovery vs AB01 alone** — higher is better, but composition matters more than total
4. **H2 redirection** — lower H2/TG vs AB01 alone is better (less wasted energy)
5. **TG preservation** — higher is better (fermentation not suppressed)
6. **Confidence (N)** — always report sample size; never make definitive claims at N<3
7. Safety and regulatory — use as filters, not equal-weight ranking criteria

**DO NOT:**
- Rank molecules as standalone products when they will be used with AB01
- Weight cost/regulatory/safety equally with performance metrics — those are filters
- Claim results based on N=1 without prominent caveats
- Conflate a pure compound's data with its approved salt/formulation (e.g., pure menadione ≠ MSB)
- Use total VFAs as the sole VFA metric — always report propionate and A:P ratio

### Compound Form Matters
Always verify which form of a molecule was tested vs which form is authorized:
- **Menadione** (pure) ≠ **Menadione Sodium Bisulfite (MSB)** (EU authorized 3a710). MSB performs much worse with AB01 than pure menadione at same concentration.
- **Riboflavin** ≠ **FMN-Na** (riboflavin-5'-phosphate). Both authorized but may differ in vivo.
- Always note the exact form in analysis and never extrapolate between forms without data.

### Deprioritized Molecules
- **Fumaric acid** — works in vitro but in vivo data shows ineffective; requires large expensive doses
- **Nitrate** — produces toxic nitrite; strict feeding limits; large doses needed = expensive/cumbersome

## Known Issues
- Two fermentation systems currently in use ("Old" and "New"). Total gas production values may differ between systems as settings are still being calibrated. The systems will be combined into one in the future. Each sample is tagged with its Fermentation System in Airtable.
- **VFAs 19-01-26 is a problematic experiment** — all values ~30% below normal across all treatments. AB01 alone = 76.4 mM (vs normal ~107). Any result from this experiment should be flagged and interpreted cautiously.
