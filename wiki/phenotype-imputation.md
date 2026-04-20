# Phenotype Imputation

**Summary**: Statistical and machine learning methods for filling in missing phenotype measurements in large biobanks, enabling GWAS on more complete datasets and increasing statistical power for genetic discovery.

**Sources**: raw/an-autocomplete-2023.pdf, raw/gu-pixant-2025.pdf

**Last updated**: 2026-04-19

---

## Why Phenotypes Are Missing

In population-scale biobanks, phenotype missingness is pervasive and non-random:
- Some measurements (imaging, fitness tests, dietary recall) are only collected in subsets
- Individuals may not attend follow-up assessments
- Some questionnaire modules are administered at different visits
- Missing rates in UK Biobank range from 0.11% to 98.35% (source: an-autocomplete-2023.pdf)

Missing phenotypes directly reduce GWAS power because fewer samples contribute to each association test.

## Key Methods Compared

| Method | Approach | Biobank scale? | Notes |
|---|---|---|---|
| MICE | Chained equations | No — slow | Standard; computationally prohibitive at N > 10K |
| missForest | Random forests | No | Accurate but slow |
| PHENIX | Multivariate normal | Marginal | Months of runtime, >1 TB memory for UKB |
| **AutoComplete** | Deep learning autoencoder + copy-masking | Yes | Best for complex high-dimensional missingness; 57 new GWAS loci in UKB |
| **PIXANT** | Mixed fast random forest | Yes | Orders of magnitude faster than PHENIX; 18.4% more GWAS loci in UKB |

## AutoComplete

Deep learning autoencoder trained with copy-masking to handle realistic (non-MCAR) missingness patterns. Handles both continuous and binary phenotypes simultaneously. 1.8× effective sample size increase; 57 new GWAS loci in 300K UK Biobank participants (source: an-autocomplete-2023.pdf). See [[an-autocomplete-2023]].

## PIXANT

Mixed fast random forest using Knuth-based bootstrap resampling; 24.45× faster than PHENIX with lower memory. Applied to 277K UK Biobank participants, 425 traits: 8,710 vs 7,355 GWAS loci (+18.4%) (source: gu-pixant-2025.pdf). See [[gu-pixant-2025]].

## Relationship to Other Approaches

- Phenotype imputation addresses missing observed measurements — distinct from [[ehr-bias-confounding|EHR bias correction]] which addresses what is recorded in the first place
- EDGAR ([[di-edgar-ehr-2026]]) predicts lifetime disease *liability* from existing EHR codes; its MLP backbone is derived from AutoComplete but serves a different goal
- Phenotype imputation is complementary to LLM-based phenotype rescue ([[llm-phenotyping]]): imputation fills gaps in structured data; LLM phenotyping extracts signal from unstructured text

## Related pages

- [[an-autocomplete-2023]]
- [[gu-pixant-2025]]
- [[gwas]]
- [[ehr-bias-confounding]]
- [[llm-phenotyping]]
- [[synthetic-tabular-data]]
