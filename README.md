# Eliquis ADR Underreporting Analysis — Python/Jupyter

**Author:** Jonathan Kim | jk3sa  
**Course:** CHIP 705  
**Data:** FDA FAERS Q4 2025 (Oct–Dec 2025)

## Project Overview
This repository contains a Python-based analysis of adverse drug reaction (ADR)
underreporting for Eliquis (apixaban). It compares FDA FAERS post-marketing surveillance
data against ADR rates documented in the Eliquis prescribing information from the
pre-approval AMPLIFY clinical trial (N=2,676).

## Research Questions
1. How do the rates of specific ADRs reported in FAERS post-marketing surveillance data
   for Eliquis compare to the ADR rates documented in the Eliquis prescribing information
   from pre-approval clinical trials?
2. Which types of adverse events are most likely to be underreported for Eliquis?

## Repository Structure
```
eliquis-adr-analysis/
├── eliquis_adr_analysis.ipynb      ← Main analysis notebook (fully executed)
├── faers_eliquis_adr_counts.csv    ← Aggregated ADR frequency output
├── faers_pi_comparison.csv         ← PI vs FAERS comparison table (8 benchmark ADRs)
├── plot1_pi_vs_faers_comparison.png ← RQ1 visualization
├── plot2_top20_faers_adrs.png       ← RQ2 visualization
├── requirements.txt                ← Python dependencies
└── README.md                       ← This file
```

> **Note** The three raw FAERS .txt files serving as the foundational data needed for analysis ('DEMO25Q4.txt', 'DRUG25Q4.txt', 'REAC25Q4.txt')
> are not included in this repository due to file size.
> Download them from (https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html) by navigating to the 2025 section
> and downloading the ASCII zip file for October - December 2025.
> Place the downloaded file in the same directory as the notebook before running.
## How to Run

### Option 1 — Local (recommended)
```bash
# 1. Clone the repository
git clone https://github.com/kimjonat/eliquis-adr-analysis.git
cd eliquis-adr-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Place FAERS .txt files in this directory (DEMO25Q4.txt, DRUG25Q4.txt, REAC25Q4.txt)

# 4. Launch Jupyter
jupyter notebook eliquis_adr_analysis.ipynb
```

### Option 2 — GitHub (view only)
The notebook is fully executed — all cell outputs including tables and charts
are visible directly on GitHub without running any code.

## Dependencies
```
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
jupyter>=1.0
nbconvert>=7.0
```

## Key Findings
- **All 8 AMPLIFY benchmark ADRs** were underreported in FAERS Q4 2025 — none exceeded their PI rate
- **Menorrhagia** had zero FAERS primary-suspect reports despite a 1.42% rate in the clinical trial
- **Top FAERS ADRs** were Death (4.33%), Treatment noncompliance (2.36%), and Off-label use (2.30%) — none of which appear in the PI's ≥1% ADR list

## Data Source
U.S. Food and Drug Administration. (2025). *FDA Adverse Event Reporting System (FAERS)
public dashboard*.