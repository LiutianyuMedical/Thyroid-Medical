# Thyroid Cancer RAIR Analysis

## Project Overview

This project presents a comprehensive analysis of Radioactive Iodine Refractory (RAIR) thyroid cancer, integrating multi-omics patient data with cell line drug response data to identify molecular signatures and potential therapeutic targets.

## Datasets

### Patient Cohorts
- **TCGA-THCA**: RNA-seq and multi-omics data from The Cancer Genome Atlas Thyroid Carcinoma cohort
- **GEO RAIR cohorts**: 
  - GSE151179: RAIR vs RAI-avid comparison
  - GSE112202: TERT mutation status analysis
- **GEO ATC cohorts**: Multiple datasets (GSE27155, GSE33630, GSE53072, GSE65144, GSE85457) for Anaplastic Thyroid Carcinoma analysis

### Cell Line Data
- **DepMap**: Expression profiles and annotations for thyroid cancer cell lines
- **PRISM**: Drug sensitivity screening data (AUC values) for thyroid cell lines
- **GDSC**: Additional drug response data for validation

## Analysis Pipeline

The analysis workflow includes:

1. **Data Preprocessing**: TCGA-THCA, GEO RAIR/ATC cohorts, and cell line data integration
2. **Differential Expression Analysis**: Identification of RAIR and ATC-specific gene modules
3. **Pathway Enrichment**: Hallmark pathway analysis using MSigDB
4. **Signature Scoring**: RAIR signature score calculation across patient and cell line datasets
5. **Drug Response Analysis**: Association between RAIR signature and targeted drug sensitivity
6. **Machine Learning Models**: Multi-modal prediction models for drug response

## Main Results

- RAIR signature modules derived from patient cohorts
- RAIR score associations with Hallmark pathways (EMT, Angiogenesis, Inflammatory Response, etc.)
- Drug class-level sensitivity patterns in RAIR-high vs RAIR-low thyroid cell lines
- Multi-modal ML models for drug response prediction

## Code Structure

The main analysis code is consolidated in `github-code.ipynb`, which includes:
- Step 1: Data preprocessing (TCGA, GEO cohorts)
- Step 2: Differential expression and pathway analysis
- Step 3-4: DepMap and PRISM data integration
- Step 5: Drug response analysis and visualization
- Figures: Generation of publication-quality figures
- Tables: Summary statistics and results tables

## Requirements

- R (>= 4.0)
- Key R packages: data.table, dplyr, limma, fgsea, GSVA, ggplot2, patchwork
- Python (for ML models): scikit-learn, pandas, numpy

## Usage

1. Set working directory to project root
2. Run cells sequentially in `github-code.ipynb`
3. Ensure data files are placed in the `data/` directory structure

## License

This project is for research purposes only.

