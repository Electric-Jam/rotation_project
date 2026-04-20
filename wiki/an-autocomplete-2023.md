# Deep Learning-Based Phenotype Imputation on Population-Scale Biobank Data Increases Genetic Discoveries (AutoComplete)

**Summary**: Nature Genetics 2023 technical report (An et al.) introducing AutoComplete, an autoencoder-based method for imputing missing phenotypes in large biobanks, which yields 1.8× effective sample size increase and discovered 57 new GWAS loci in UK Biobank.

**Sources**: raw/an-autocomplete-2023.pdf

**Last updated**: 2026-04-19

---

## Problem

Biobank phenotypes are often massively missing: in UK Biobank, missing rates range from 0.11% to 98.35% depending on the phenotype (source: an-autocomplete-2023.pdf). This directly reduces GWAS power. Standard imputation methods (MICE, missForest, PHENIX) either cannot scale to biobank sizes, assume entries are missing completely at random (MCAR), or handle only continuous/binary traits separately.

## AutoComplete Method

AutoComplete is a feed-forward **encoder-decoder autoencoder** that:
- Simultaneously handles both continuous and binary phenotypes
- Learns complex nonlinear dependencies among phenotypes via a hidden representation layer
- Employs **copy-masking**: randomly masks observed values at training time to simulate realistic missingness patterns present in the data, forcing the model to learn to reconstruct without seeing all inputs

Loss function: minimises reconstruction error over both masked (copy-masked) and originally missing values (source: an-autocomplete-2023.pdf).

## Validation

Applied to two UK Biobank collections (~300,000 unrelated white British individuals):

| Collection | N phenotypes | Missing rate |
|---|---|---|
| Cardiometabolic | 230 | Median ~47% |
| Psychiatric (MDD study) | 372 | Median ~67% |

AutoComplete outperforms SoftImpute by 18% (average r²) for continuous phenotypes and 45% for binary phenotypes (source: an-autocomplete-2023.pdf).

## GWAS Impact

GWAS on AutoComplete-imputed phenotypes (source: an-autocomplete-2023.pdf):
- 57 new associated loci discovered beyond those found with observed data only
- 1.8-fold increase in effective sample size on average
- Imputed phenotypes genetically concordant with observed phenotypes in external studies (polygenic architecture preserved)

For three specific traits (direct bilirubin, LifetimeMDD, cannabis ever taken): imputation had 21%, 80%, 67% missing respectively; GWAS on imputed phenotypes replicated and extended known associations.

## Role in EDGAR

The EDGAR framework ([[di-edgar-ehr-2026]]) uses AutoComplete's architecture as its MLP backbone for predicting lifetime disease liability, adapting the autoencoder for supervised phenotype prediction rather than unsupervised imputation (source: di-edgar-ehr-2026.pdf).

## Related pages

- [[phenotype-imputation]]
- [[gu-pixant-2025]]
- [[di-edgar-ehr-2026]]
- [[gwas]]
- [[sudlow-uk-biobank-2015]]
