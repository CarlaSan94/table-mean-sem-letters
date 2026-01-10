_Pipeline outputs: (1) ttest_all_pairs.csv → (2) statistical_letters_sequential.csv → (3) mean_sem_with_letters.csv_

# Table Mean ± SEM with Statistical Letters (Metabolomics) — Python

## Objective
This repository provides a reproducible pipeline to generate publication-ready summary tables
reporting **Mean ± SEM** with **statistical grouping letters** for metabolomics (or other quantitative)
datasets organised in tidy/long format.

The workflow is designed to support:
- clear statistical comparison across multiple experimental conditions
- compact representation of significant differences via letter-based grouping
- direct usability in scientific manuscripts, theses, and supplementary materials

## Scope
The code:
- computes **mean** and **standard error of the mean (SEM)** for each metabolite × treatment group
- performs **pairwise statistical comparisons** between treatments for each metabolite
- assigns **compact letter displays** (e.g., a, b, c) such that treatments sharing ≥1 letter are not
  significantly different under the chosen α
- exports a final formatted table where each cell contains **Mean ± SEM** plus superscript letters
  (e.g., `1.23e-03 ± 2.10e-04ᵃᵇ`)

The focus of this repository is **table generation** (not visualisation, PCA, or multivariate modelling).

## Statistical approach (current implementation)
- For each metabolite, all treatment pairs are compared using an **independent two-sample t-test**
  (`scipy.stats.ttest_ind`).
- **Significance threshold:** α = 0.05 (configurable).
- Letters are assigned from the pairwise p-value matrix:
  - groups sharing at least one letter are **not significantly different**
  - groups with no letters in common are **significantly different**
  
**Important assumptions:**
- independent replicates within and across treatments
- (if using the default t-test) **equal variances** between groups  
  *If this is not appropriate, consider switching to Welch’s t-test (recommended for many omics datasets).*
- multiple testing inflation can occur when analysing many metabolites; consider applying a correction
  strategy if required by your reporting standards.

## Dataset
A synthetic example dataset is included to allow full reproducibility without sharing real experimental data.

**File:** `data/metabolomics_example_A-I_tidy.csv`

**Dataset characteristics**
- format: tidy / long
- treatments anonymised as A–I
- 3 replicates per treatment
- values generated to mimic realistic metabolomics variability

**Required columns**
| Column     | Description                                |
|-----------|--------------------------------------------|
| Metabolite| Metabolite name / feature identifier       |
| Treatment | Experimental condition (e.g., A–I)         |
| Replicate | Replicate index (e.g., 1–3)                |
| Value     | Measured abundance (numeric)               |

⚠️ This dataset is synthetic and provided for demonstration only.

## How to run
1. Open `table_Mean±SEM_letters.ipynb` in Jupyter.
2. Ensure the input CSV path is correct.
3. Run cells sequentially to generate outputs.

## Outputs
- `ttest_all_pairs.csv`  
  Pairwise p-values for each metabolite across all treatment pairs.
- `statistical_letters_sequential.csv`  
  Compact letter display table (letters per metabolite × treatment).
- `mean_sem_with_letters.csv`  
  Final publication-ready table (Mean ± SEM with superscript letters).

Example cell format:
`0.00123 ± 0.00015ᵇ`

## Citation
If you use this pipeline, please cite the associated protocols.io protocol (DOI will be added after publication).
