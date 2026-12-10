# Data Appendix - Created with ChatGPT

## 1. Original Study

East, C. N., & Velásquez, A. (2024). Unintended Consequences of Immigration Enforcement: Household Services and High-Educated Mothers' Work. *Journal of Human Resources*, 59(5), 1458–1502.

Original replication repository: https://github.com/cneast/East_Velasquez_2022

## 2. Input Data

### IPUMS Microdata

The primary data source is IPUMS USA, consisting of the 2000 Census and the 2005–2014 American Community Survey (ACS).

| File | Description |
|---|---|
| `usa_00001.dta` | IPUMS Census and ACS individual-level microdata |

The original extract contains 44,507,778 observations. Due to its size, the dataset is processed in chunks of 250,000 observations.

### IPUMS USA Microdata Acquisition

The original microdata extract is not distributed with this repository due to file size and IPUMS data redistribution restrictions. The extract can be reconstructed using the following specifications.

**Source:** https://usa.ipums.org/usa/

### Sample Selection

Select the following 11 samples:

- 2000 Census — 5% sample
- 2005 ACS — 1-year sample
- 2006 ACS — 1-year sample
- 2007 ACS — 1-year sample
- 2008 ACS — 1-year sample
- 2009 ACS — 1-year sample
- 2010 ACS — 1-year sample
- 2011 ACS — 1-year sample
- 2012 ACS — 1-year sample
- 2013 ACS — 1-year sample
- 2014 ACS — 1-year sample

### Variable Selection

The original extract contains the following 37 variables, including automatically included IPUMS identifiers and detailed variable versions.

| Category | Variables |
|---|---|
| Sample identifiers | YEAR, SAMPLE, SERIAL, CBSERIAL, PERNUM |
| Weights and survey design | HHWT, PERWT, CLUSTER, STRATA |
| Geography | STATEFIP, PUMA, CPUMA0010 |
| Household characteristics | GQ, NCHILD, NCHLT5, YNGCH |
| Demographics | SEX, AGE, MARST, RACE, RACED, HISPAN, HISPAND |
| Immigration and citizenship | BPL, BPLD, CITIZEN, YRIMMIG |
| Education | EDUC, EDUCD |
| Employment | EMPSTAT, EMPSTATD, CLASSWKR, CLASSWKRD, OCC1990 |
| Labor supply and income | WKSWORK2, UHRSWORK, INCWAGE |

### Extract Settings

- Data structure: Rectangular, person-level.
- File format: Stata (.dta).
- Case selection: No additional restrictions.
- Variable coding: Original IPUMS numeric codes.

Download and decompress the completed extract, rename it `usa_00001.dta`, and place it at:

    data/raw/usa_00001.dta

### Data Validation

The original extract used in this replication contains 44,507,778 observations and 37 variables.

| Year | Observations |
|---|---:|
| 2000 | 14,081,466 |
| 2005 | 2,878,380 |
| 2006 | 2,969,741 |
| 2007 | 2,994,662 |
| 2008 | 3,000,657 |
| 2009 | 3,030,728 |
| 2010 | 3,061,692 |
| 2011 | 3,112,017 |
| 2012 | 3,113,030 |
| 2013 | 3,132,795 |
| 2014 | 3,132,610 |
| **Total** | **44,507,778** |

These counts provide a reference for validating a reconstructed extract. Future IPUMS data revisions may introduce minor differences.

The extract specifications were reconstructed directly from the metadata and sample composition of the original Stata dataset.

All analytical sample restrictions, variable transformations, and intermediate dataset construction are performed within the replication notebooks.

## External Data Acquisition

The replication requires five external datasets in addition to the IPUMS USA microdata extract. All external inputs should be placed in `data/external/` using the exact filenames below.

| Filename | Source | Purpose |
|---|---|---|
| `287g_SC_EVerify_5_13_22_cpuma0010.dta` | Original replication materials | Immigration enforcement exposure and policy controls |
| `CPUMA0010_summary.xls` | Original replication materials | Consistent PUMA geographic crosswalk and baseline population information |
| `final_bartik_acs_cpuma0010_updated.dta` | Original replication materials | Bartik labor demand controls |
| `hpi_ACS_cpuma0010.dta` | Original replication materials | Geographic house price index controls |
| `state_unemployment.csv` | UConn Python for Economists, Lecture 16, HuskyCT | State-level unemployment information used in the empirical Bayes reconstruction |

Original replication repository:

https://github.com/cneast/East_Velasquez_2022

### State Unemployment Data

The original geographic unemployment control, `urate_ACS_cpuma0010.dta`, was unavailable. Consequently, an alternative unemployment control was constructed using IPUMS microdata and monthly state-level unemployment information.

The state-level dataset was obtained from Lecture 16 of the Python for Economists course at the University of Connecticut through HuskyCT on November 30, 2026.

The dataset contains the following columns:

| Variable | Description |
|---|---|
| Date | Monthly observation date |
| state | State name |
| LaborForce | State labor force |
| UnemploymentRate | State unemployment rate, expressed as a percentage |

The dataset covers all 50 states from 2000 through 2017. Annual state unemployment rates are calculated using monthly labor force weights.

The underlying public-data provider has not been independently verified.

This dataset is used to construct state-level prior means for the empirical Bayes unemployment estimates described in Notebook 01.

### Data Distribution

External replication inputs may be included in the repository where redistribution is permitted. Course-provided materials that cannot be redistributed must be obtained separately.

The original IPUMS microdata and all intermediate processed datasets are excluded from version control. Intermediate datasets are regenerated by executing Notebooks 01 and 02.

The complete analysis code, documentation, regression results, and figures are included in the repository.

## 3. Sample Construction

The primary analysis uses ACS observations from 2005–2014 and restricts individuals to ages 20–63.

The original female analysis sample consists of US-born women with at least a bachelor's degree. Separate indicators identify:

- All eligible women.
- Mothers.
- Mothers with children under five.
- Women without children in their household.

The main outcome is usual weekly working hours, including zero hours for nonworking individuals. Additional outcomes capture employment and alternative working-hour categories.

Individual-level regressions use ACS person weights. Standard errors are clustered at the consistent PUMA level.

## 4. Intermediate Datasets

All intermediate datasets are generated by Notebooks 01 and 02 and stored in `data/processed/` in Parquet format.

| File | Description |
|---|---|
| `char_for_trends.parquet` | Geographic characteristic changes between 2000 and 2005 |
| `eventstudy.parquet` | Geographic treatment timing and event time |
| `temp_pop.parquet` | Baseline geographic population weights |
| `temp_pop2.parquet` | Annual geographic population denominators |
| `analysis_data.parquet` | Individual-level analysis data and constructed variables |
| `puma_controls.parquet` | Geographic treatment variables, controls, and characteristic trends |
| `data_mechanisms.parquet` | Aggregated household service employment and working-hour outcomes |

The constructed individual-level analysis dataset contains 17,438,014 observations before imposing the final regression-specific sample restrictions.

## 5. Unemployment Data Reconstruction

The original replication code references a geographic unemployment dataset that was unavailable in the replication materials used for this project.

To address this limitation, PUMA-level unemployment rates were reconstructed using IPUMS microdata. An empirical Bayes shrinkage estimator was subsequently implemented using state-level unemployment changes as prior means.

This approach reduces the influence of sampling variability in smaller geographic areas while retaining PUMA-level variation.

The preferred unemployment measure uses individuals aged 20–63. Alternative age restrictions and unadjusted unemployment estimates were also examined.

This reconstruction represents a methodological departure from the original replication rather than an exact reproduction of the unavailable dataset. The full procedure and its limitations are documented in Notebook 01.

## 6. Geographic Sample Restrictions

The unrestricted analysis contains 1,078 consistent PUMAs.

During replication, discrepancies between the unrestricted sample sizes and the published fully controlled specifications were traced to PUMA 415 in Louisiana.

Excluding this PUMA reproduces the published sample sizes across the fully controlled Table 3 specifications and the Table 6 mechanism regressions.

The precise reason for its exclusion in the original analysis could not be independently established. The exclusion is therefore treated as an inferred replication restriction and is documented explicitly in the notebooks.

## 7. Excluded Data and Analyses

TRAC detention data and American Time Use Survey data were excluded in accordance with the scope of the replication assignment.

Certain intermediate datasets and merges appearing in the original Stata scripts were also omitted when they did not contribute to the outcomes, regressors, or explicit sample restrictions of the assigned specifications.

These departures are documented in the relevant notebooks.

## 8. Data Availability and Reproducibility

Raw and intermediate datasets are excluded from the GitHub repository due to their size and applicable data redistribution restrictions.

To reproduce the analysis, users must obtain the required IPUMS extract and external datasets, place them in the appropriate directories, and execute the notebooks sequentially.

The repository includes the Python notebooks, generated tables, figures, and documentation.