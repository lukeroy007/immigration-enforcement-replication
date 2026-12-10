# Immigration Enforcement and Maternal Labor Supply

**Author:** Luke Roy  
**Course:** ECON 5314 — Causal Program Evaluation w/ David Simon 
**Program:** M.S. in Quantitative Economics, University of Connecticut  
**Semester:** Fall 2026

## Project Overview

This project replicates and extends the empirical analysis of:

East, C. N., & Velásquez, A. (2024). Unintended Consequences of Immigration Enforcement: Household Services and High-Educated Mothers' Work. *Journal of Human Resources*, 59(5), 1458–1502.

The original study investigates how the expansion of immigration enforcement through the Secure Communities program affected the labor supply of highly educated US-born mothers through changes in the household services labor market.

The original Stata replication code is adapted into Python, including data construction, econometric estimation, visualization, and four empirical extensions.

Original replication repository: https://github.com/cneast/East_Velasquez_2022

## Research Objectives

- Reconstruct the original analysis datasets using IPUMS Census and ACS microdata.
- Replicate Tables 1, 2, 3, 4, and 6, and Figures 2 and 3.
- Address missing data and computational limitations.
- Investigate the robustness of the original findings through four alternative empirical specifications.

## Repository Structure

    immigration-enforcement-replication/
    ├── data/
    │   ├── raw/
    │   ├── external/
    │   └── processed/
    ├── notebooks/
    │   ├── 01_characteristic_trends.ipynb
    │   ├── 02_data_construction.ipynb
    │   ├── 03_replication_results.ipynb
    │   └── 04_extensions.ipynb
    ├── output/
    │   ├── figures/
    │   │   └── extensions/
    │   └── tables/
    │       └── extensions/
    ├── documentation/
    │   ├── data_appendix.md
    │   └── replication_notes.md
    ├── requirements.txt
    └── README.md

## Notebook Guide

| Notebook | Description |
|---|---|
| 01 — Characteristic Trends | Constructs geographic characteristic changes and reconstructs the missing unemployment control using empirical Bayes shrinkage. |
| 02 — Data Construction | Constructs individual-level analysis data, geographic controls, treatment timing, population weights, and household services outcomes. |
| 03 — Replication Results | Replicates the assigned tables and figures using weighted fixed-effects regressions and geographically clustered standard errors. |
| 04 — Extensions | Investigates alternative event study normalizations, educational restrictions, race and ethnicity controls, and PUMA-specific linear time trends. |

Each notebook contains methodological explanations, executable code, results, and interpretations.

## Main Replication Results

The replication closely reproduces the principal published regression estimates despite several data availability challenges.

| Result | Replication accuracy |
|---|---|
| Table 1 | 53 of 55 reported means match at published precision. with theories about what went wrong with the 2/55 that weren't close |
| Table 2 | Published sample size and reported R-squared reproduced. |
| Table 3 | All 16 sample sizes match; coefficient discrepancies below 0.003 hours. |
| Table 4 | All 15 sample sizes match; maximum coefficient discrepancy approximately 0.006. |
| Table 6 | All six sample sizes match; maximum coefficient discrepancy approximately 0.0016. |
| Figures 2 and 3 | Principal qualitative findings reproduced. |

The primary Table 3 estimate for mothers with children under five is a reduction of 0.4234 weekly working hours, compared with the published estimate of 0.421 hours.

Empirical Extensions

Extension

Main finding

Event Study Normalization

Dynamic treatment estimates are sensitive to normalization choices.

Educational Sample Restrictions

Negative estimated effects extend beyond college-educated mothers.

Race and Ethnicity Controls

Alternative demographic controls produce minimal changes in the estimated effects.

PUMA-Specific Linear Trends

More flexible geographic trends substantially attenuate the estimated effects and reduce statistical significance.

The extensions support the robustness of the original findings to alternative demographic specifications while highlighting sensitivity to assumptions about underlying temporal trends.

Methodological Contributions

Beyond translating the original Stata analysis into Python, this project incorporates several independent methodological and computational adaptations:

Empirical Bayes reconstruction of an unavailable geographic unemployment control.

Identification of an undocumented geographic sample restriction through systematic comparison of published sample sizes.

Memory-efficient processing of approximately 44.5 million individual observations.

Weighted residualization using the Frisch-Waugh-Lovell theorem to estimate models with PUMA-specific linear trends.

These adaptations and their limitations are documented throughout the notebooks and supporting documentation.

Reproducing the Analysis

1. Install Dependencies

pip install -r requirements.txt

2. Obtain Data

Obtain the required IPUMS USA microdata extract and external datasets described in the Data Appendix.

Place the input datasets in their corresponding data/raw/ and data/external/ directories.

Create the required data and output directories if they are not already present.

3. Execute Notebooks

Run the four notebooks sequentially:

01_characteristic_trends.ipynb

02_data_construction.ipynb

03_replication_results.ipynb

04_extensions.ipynb

Intermediate datasets are stored in Parquet format. Generated tables and figures are exported to the output/ directory.

Software

The analysis is implemented in Python using:

pandas

NumPy

PyArrow

PyFixest

statsmodels

SciPy

Matplotlib

Jupyter

Documentation

Data Appendix

Replication Notes

Data Availability and Limitations

Raw and processed datasets are not distributed through this repository due to their size and applicable data redistribution restrictions.

This project is an independent academic replication. Certain unavailable datasets were reconstructed or omitted, and some sample restrictions were inferred from published results. Consequently, the analysis should not be interpreted as an exact reproduction of every original specification.

All substantive departures from the original methodology are documented in the notebooks and accompanying documentation.

Acknowledgments

This project was completed as part of ECON 5314 — Causal Program Evaluation at the University of Connecticut.

Credit for the original research and replication materials belongs to Chloe N. East and Andrea Velásquez.

## Data Availability and Limitations

The repository contains the complete analysis code, executed notebooks, documentation, generated tables, and figures.

External replication datasets are included where redistribution is permitted.

Raw IPUMS USA microdata are excluded due to file size and applicable data redistribution restrictions. Detailed instructions for reconstructing the original 44.5-million-observation extract, including sample selection, variable selection, and validation counts, are provided in the [Data Appendix](documentation/data_appendix.md).

Processed datasets are excluded from version control and are automatically regenerated by executing the notebooks sequentially.

The state-level unemployment dataset used in the empirical Bayes reconstruction was obtained from course materials. Acquisition details are provided in the Data Appendix.

This project is an independent academic replication. Certain unavailable datasets were reconstructed or omitted, and some sample restrictions were inferred from published results. Consequently, the analysis should not be interpreted as an exact reproduction of every original specification.

All substantive departures from the original methodology are documented in the notebooks and accompanying documentation.