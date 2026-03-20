# Analyze Experiment

You are helping a lab scientist analyze results from an in vitro rumen fermentation experiment. Walk them through each step below, one at a time. Be friendly and clear — explain your reasoning but keep it digestible.

## Before Starting

Pull the latest changes:
```bash
cd ~/Projects/Fermentation-Analysis
git pull origin main
```

## Step 1: Which Experiment?

Ask: "Which experiment date do you want to analyze?" (format: DD-MM-YYYY)

Then **check the planning project** for context:
```bash
ls ~/Projects/In\ vitro\ Planning/DD-MM-YYYY/
```
Read the YAML config files to understand:
- Which molecules were tested and at what concentrations
- Which systems were used (System 1 / System 2)
- Sample naming scheme
- Any special notes (direct mass additions, non-standard vehicles, etc.)

If the planning folder doesn't exist, ask the user to describe what was tested.

## Step 2: What Data Do We Have?

Ask: "Do you have gas data, VFA data, or both for this experiment?"

For each type available:
- Ask for the data source: Google Sheets link, CSV file path, or "already in Airtable"
- If Google Sheets: use Google Workspace MCP tools to read the sheet
- If CSV: read the file from the data folder
- If already in Airtable: skip to Step 4

## Step 3: Upload to Airtable

For **gas data**, upload to the Gas Analysis base:
- Base ID: `appSwI8b8IFXEVGUx`
- First create an Experiment record in the Experiments table (`tblFhmKLqFM7oraoA`)
- Then create Gas Results records in `tbleWKHPCeJ6eASSo`
- Fields: Name, Sample Number, Experiment (linked), Molecule 1, Concentration 1, Molecule 2, Concentration 2, H2 avg 24h, CH4 avg 24h, Total Gas Production 24h, pH
- Calculate derived fields: H2/TG, CH4/TG, H2 increase %, CH4 decrease %
- Tag each record with Fermentation System

For **VFA data**, upload to the VFA Analysis base:
- Base ID: `appflDkmC1beAJRvO`
- First create an Experiment record in `tbl2WgeDRNcdorJqT`
- Then create VFA Results records in `tblNuqAbSK8pYd5Z3`
- Fields: Name, Sample Number, Experiment (linked), Molecule 1, Concentration 1, Molecule 2, Concentration 2, Acetic Acid, Propionic Acid, Isobutyric Acid, Butyric Acid, Isovaleric Acid, Valeric Acid, Total VFAs

**Important:** Match sample names against the experiment plan YAML. If names don't match exactly, confirm with the user before uploading.

After uploading, save the raw CSV to the appropriate folder:
- Gas: `data/gas/Gas_Results_YYYY-MM-DD.csv`
- VFA: `data/vfa/VFAs_YYYY-MM-DD.csv`

## Step 4: Analyze the Results

### Always Apply These Normalizations

1. **TMR normalization** (mandatory for ALL comparisons):
   - Calculate: `treatment mean / TMR mean × 100` for each metric
   - Report all values as "% of TMR" — this accounts for inoculum variability between experiments
   - Never compare raw values across different experiment dates

2. **CH4/TG composition** (mandatory for gas analysis):
   - `CH4/TG = CH4 avg / Total Gas Production` — the fraction of gas that is methane
   - `H2/TG = H2 avg / Total Gas Production` — the fraction that is hydrogen
   - A treatment that crashes fermentation will show low raw CH4 simply because nothing is fermenting — CH4/TG catches this
   - CH4/TG vs TMR (%) is the most reliable metric for selective methane inhibition

3. **AB01/AB02 baseline comparison** (for companion molecule experiments):
   - The product is AB01 + companion. Compare companions against AB01-alone, not just TMR.
   - AB01 baseline (N=22): CH4/TG = 0.0031, TG = 135.5 mL, H2/TG = 0.044
   - AB01 VFA baseline (N=7): Total = 107.1 mM, Propionic = 34.2, A:P = 1.53
   - Ask: "Does this companion add value ON TOP of AB01?"

### Ranking Criteria (in priority order)
1. Propionic acid boost vs AB01 alone (propionate → gluconeogenesis → productivity)
2. A:P ratio — lower is better
3. Total VFA recovery vs AB01 alone
4. H2 redirection — lower H2/TG vs AB01
5. TG preservation — higher is better
6. Confidence (N) — always report sample size; flag N<3 results
7. Safety/regulatory — use as filters, not equal-weight criteria

### Present Results As

A summary table:
| Treatment | CH4/TG (% TMR) | H2/TG (% TMR) | TG (% TMR) | Total VFA (% TMR) | Propionic (% TMR) | A:P Ratio | N |
|-----------|----------------|----------------|------------|-------------------|-------------------|-----------|---|

Highlight:
- Best performers (green flags)
- Concerning results (fermentation suppression, VFA deficit)
- Surprising findings that warrant follow-up

### Safety Check for New Molecules

If this is the first time a molecule appears in results:
1. Look up on PubChem (use pubchem MCP tools)
2. Check: genotoxicity (Ames test), carcinogenicity (IARC), regulatory status (EU feed register, FDA GRAS)
3. Classify: Favorable / Conditional / Disqualified
4. Update Safety Classification + Safety Notes in BOTH Airtable Treatment Summary tables

## Step 5: Write the Report

Create a markdown report in `reports/`:
- Filename: `Gas_VFA_Analysis_DD-MM-YY_[Experiment_Name].md` (or `Gas_Analysis_...` / `VFA_Analysis_...` if only one type)
- Structure:
  1. **Header**: Experiment date, system(s), rumen fluid type, number of treatments
  2. **Summary**: 2-3 sentence overview of key findings
  3. **Results table**: The normalized comparison table from Step 4
  4. **Key findings**: Bullet points — what worked, what didn't, what was surprising
  5. **Safety notes**: For any new molecules
  6. **Recommendations**: What to test next, dose adjustments, follow-up experiments

Show the user the draft report for review before saving.

## Step 6: Update Treatment Summaries

Update the Airtable Treatment Summary tables with new data:
- Gas: `tblSy4C4Bz2FGTT7Y` in base `appSwI8b8IFXEVGUx`
- VFA: `tblkm4gT8NqlX8kiq` in base `appflDkmC1beAJRvO`

For each treatment:
- Search if it already exists (match on Molecule 1 + Conc 1 + Molecule 2 + Conc 2)
- If exists: update N, recalculate means and SDs
- If new: create record with all fields
- Update Safety Classification and Safety Notes if this is a new molecule

## Step 7: Save and Share

1. Save any new CSV files to `data/gas/` or `data/vfa/`
2. Commit everything:
   ```bash
   git add data/ reports/
   git commit -m "analysis: DD-MM-YYYY [brief description of findings]"
   git push origin main
   ```
3. Tell the user: "Analysis complete and pushed to GitHub. Daniel can see it at https://github.com/dneef-ai/fermentation-analysis"

## Important Rules

- **Never compare raw values across experiments** — always normalize to within-experiment TMR
- **Compound form matters** — menadione ≠ MSB, riboflavin ≠ FMN-Na. Note the exact form tested.
- **N<3 caveat** — always flag results with fewer than 3 replicates
- **VFA experiment 2026-01-26 is problematic** — all values ~30% below normal. Flag anything from this date.
- **Two fermentation systems exist** ("Old" and "New") with different baselines. Don't mix them in comparisons without noting it.
