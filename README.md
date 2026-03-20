# Fermentation Analysis

Data analysis and reporting for in vitro rumen fermentation experiments (AB-03 and AB-04 projects). Processes gas analysis (H2, CH4, total gas) and VFA analysis (volatile fatty acids), generates normalized comparison reports, and maintains experiment databases in Airtable.

## Quick Start

```bash
git clone https://github.com/dneef-ai/fermentation-analysis.git "Fermentation-Analysis"
cd Fermentation-Analysis
```

Then open the folder in Claude Code and type `/project:analyze-experiment` to analyze new results.

## First-Time Setup

See [SETUP.md](SETUP.md) for a detailed walkthrough — paste it into a Claude Code session and it will guide you through everything (including Airtable connection).

## How It Works

1. New gas/VFA data comes in from the lab (Google Sheets or CSV)
2. Claude uploads results to Airtable (Gas Analysis + VFA Analysis bases)
3. Claude analyzes: TMR normalization, CH4/TG composition, companion molecule ranking
4. A markdown report is generated with findings and recommendations
5. Airtable Treatment Summary tables are updated with aggregated statistics

## Folder Structure

```
Fermentation-Analysis/
├── CLAUDE.md                    # Project instructions and analysis methodology
├── data/
│   ├── gas/                     # Gas analysis CSVs (Gas_Results_YYYY-MM-DD.csv)
│   ├── vfa/                     # VFA analysis CSVs (VFAs_YYYY-MM-DD.csv)
│   └── Treatment_Summary.csv    # Aggregated treatment metadata
└── reports/                     # Markdown analysis reports
```

## Airtable Bases

- **Gas Analysis**: `appSwI8b8IFXEVGUx` — H2, CH4, total gas, pH data
- **VFA Analysis**: `appflDkmC1beAJRvO` — 7 VFA types per sample

## Related

- [In Vitro Planning](https://github.com/dneef-ai/in-vitro-planning) — Experiment design and lab sheet generation (run first, analyze second)
