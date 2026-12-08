# Cancer Gene Expression Analysis

## Project Overview

This project investigates differences in gene expression between normal and breast cancer tissue samples using microarray data.

The project also explores whether machine learning models can distinguish normal tissue samples from cancer tissue samples based on their gene expression profiles.

## Research Questions

1. Which microarray probes show different expression levels between normal and cancer tissue?
2. Can gene expression patterns distinguish normal samples from cancer samples?
3. Which probes are considered important by a Random Forest classifier?

## Dataset

- **Dataset:** GSE15852
- **Source:** NCBI Gene Expression Omnibus (GEO)
- **Platform:** Affymetrix HG-U133A (GPL96)
- **Samples:** 43 matched normal and cancer tissue pairs
- **Total tissue samples:** 86

Dataset link: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE15852

## Methods

### 1. Data Preparation
- Downloaded microarray data from GEO.
- Explored sample metadata and expression measurements.
- Matched normal and cancer samples by patient.
- Applied a log2 transformation to expression measurements.

### 2. Differential Expression Analysis
- Compared matched normal and cancer samples using paired t-tests.
- Applied Benjamini-Hochberg correction to account for multiple testing.
- Used adjusted p-values to identify statistically significant probes.
- Visualized results using a volcano plot and heatmap.

### 3. Machine Learning

Two classification models were explored:

**Logistic Regression**
- Selected up to 100 features using `SelectKBest`.
- Standardized selected features.
- Trained and evaluated using grouped cross-validation.

**Random Forest**
- Selected up to 100 features.
- Trained an ensemble of 300 decision trees.
- Examined feature importance scores.

Five-fold Stratified Group Cross-Validation was used to keep samples from the same patient together during training and testing.

### 4. Model Evaluation

Models were evaluated using:
- Accuracy
- Balanced accuracy
- F1 score
- ROC-AUC
- Confusion matrices

## Logistic Regression Results

| Metric | Score |
|---|---:|
| Accuracy | 0.896 |
| Balanced Accuracy | 0.896 |
| F1 score | 0.901 |
| ROC-AUC | 0.982 |

## Random Forest Results

Add the Random Forest evaluation scores here after completing the comparison.

## Key Findings

- Differential expression analysis was used to identify probes with different expression levels between normal and cancer tissue.
- Logistic Regression achieved an accuracy of 0.896 and ROC-AUC of 0.982 in grouped cross-validation.
- Random Forest feature importance was used to explore which selected probes contributed to classification.

## Limitations

This study used 43 independent patients, with each patient contributing a matched normal and cancer tissue sample. Although there were 86 tissue samples, the number of independent patients was 43.

The dataset contains thousands of microarray probes compared with a relatively small number of patients, creating a risk of overfitting.

Feature selection and preprocessing were performed within machine learning pipelines during cross-validation to reduce data leakage. Grouped cross-validation kept samples from the same patient together.

Despite these precautions, performance estimates may be uncertain and may not generalize to independent patient populations or other microarray platforms.

External validation using an independent dataset would be required to assess model generalizability. The findings do not establish that any probe causes cancer or is a clinically validated biomarker.

## Tools and Libraries

- Python
- Google Colab
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- GEOparse

## Repository Contents

- `cancer_gene_expression_analysis.ipynb`: Complete analysis notebook
- `results/`: Differential expression and machine learning result tables
- `figures/`: Volcano plot, model comparison and feature-importance visualizations

## Future Improvements

- Map microarray probe IDs to gene symbols.
- Validate findings using an independent gene-expression dataset.
- Investigate biological pathways associated with significant genes.
- Explore additional classification models and validation strategies.
