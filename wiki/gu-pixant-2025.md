# Rapid and Accurate Multi-Phenotype Imputation for Millions of Individuals (PIXANT)

**Summary**: Nature Communications 2025 paper (Gu et al.) introducing PIXANT, a mixed fast random forest algorithm for multi-phenotype imputation that is orders of magnitude faster than PHENIX while maintaining higher accuracy, enabling 18.4% more GWAS loci to be discovered in UK Biobank.

**Sources**: raw/gu-pixant-2025.pdf

**Last updated**: 2026-04-19

---

## Problem

Multi-phenotype imputation at biobank scale is computationally prohibitive. PHENIX, a state-of-the-art method, would require several months of runtime and over 1 TB of computer memory for a full UK Biobank analysis. MICE and missForest are similarly slow or memory-heavy. This leaves many biobank phenotypes unimputed and their GWAS power untapped (source: gu-pixant-2025.pdf).

## PIXANT Method

**PIXANT** = **P**henotype **I**mputation via fast random forest with mi**X**ed effect**s** for **A**ccurate multi-**N**otype analysis and **T**raits.

Key design choices (source: gu-pixant-2025.pdf):

1. **Mixed fast random forest (RF)**: models both linear (b) and nonlinear (u) effects across multiple phenotypes; builds fast RF trees using the Knuth algorithm for bootstrap resampling
2. **Sample score (SC)**: individual-level metric measuring the phenotype missing rate for each person; used to determine final imputation quality
3. **Node-based data structure**: avoids repeated raw data access, releasing memory early during tree construction
4. Selects reference phenotypes correlated with the target phenotype, imputes using projected observable reference phenotypes

### Speed vs PHENIX (sample size = 20,000, p = 30 phenotypes)

| | PIXANT | PHENIX |
|---|---|---|
| Runtime | 1× (reference) | 24.45× slower |
| Memory | 1× | ~10,000× more |

## Validation

Applied to 277,301 unrelated white British UK Biobank participants, 425 traits (source: gu-pixant-2025.pdf):
- GWAS on imputed phenotypes: **8,710 loci** vs **7,355 loci** without imputation (+18.4%)
- New candidate genes identified: *RNF220*, *SCN10A*, *RGS6* (heart rate phenotypes)
- PIXANT accuracy higher than PHENIX across all simulation scenarios

## Comparison to AutoComplete

Both PIXANT and [[an-autocomplete-2023|AutoComplete]] address phenotype imputation in biobanks. PIXANT uses mixed fast random forests; AutoComplete uses a deep learning autoencoder. PIXANT emphasises computational scalability; AutoComplete demonstrated larger GWAS gains on deeply missing phenotypes with complex correlations. See [[phenotype-imputation]] for a comparison.

## Related pages

- [[phenotype-imputation]]
- [[an-autocomplete-2023]]
- [[gwas]]
- [[sudlow-uk-biobank-2015]]
