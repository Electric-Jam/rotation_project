# Bastarache et al. 2018 — PheRS

**Summary**: PheRS (Phenotype Risk Score) maps 1,204 Mendelian disease clinical features from HPO to EHR phecodes to compute a weighted sum score, identifying patients with unrecognised Mendelian disease patterns and enabling rare variant association discovery at biobank scale.

**Sources**: raw/bastarache-phers-2018.pdf

**Last updated**: 2026-04-19

---

## Citation

Bastarache L, Hughey JJ, Hebbring S, Marlo J, Zhao W, Ho WT, Van Driest SL, McGregor TL, Mosley JD, Wells QS, Temple M, Ramirez AH, Carroll R, Osterman T, Edwards T, Ruderfer D, Velez Edwards DR, Hamid R, Cogan J, Glazer A, Wei WQ, Feng Q, Brilliant M, Zhao ZJ, Cox NJ, Roden DM, Denny JC. "Phenotype risk scores identify patients with unrecognized Mendelian disease patterns." *Science* 359(6381):1233–1239, March 2018. DOI: 10.1126/science.aal4043. PMCID: PMC5959723.

## What PheRS Does

PheRS creates a **phenotype risk score** for each of 1,204 Mendelian diseases by mapping the disease's clinical features (from OMIM/HPO) to phecodes extractable from the EHR (source: bastarache-phers-2018.pdf):

**Construction**:
1. Map HPO terms for each Mendelian disease → ICD billing codes (phecodes)
2. Define PheRS as a weighted sum of observed phecodes for an individual:
   ```
   PheRS = Σ_{feature f observed}  log(1 / prevalence_f)
   ```
   Higher weight for rarer features (log inverse prevalence weighting)

**Application**: Applied to 21,701 genotyped individuals from Vanderbilt's BioVU EHR biobank. Tested for association between each Mendelian disease PheRS and 6,188 rare variants (MAF < 1%) in the causative genes using linear regression (dominant model).

## Key Results

- 18 significant associations between rare variants and Mendelian disease PheRS profiles (q < 0.1)
- 8 of 807 individuals with significant variants were already clinically diagnosed with the Mendelian disease
- 16 patients had severe outcomes (organ transplants, end-stage disease) related to their Mendelian condition — largely undiagnosed
- Replicated in two independent cohorts (Marshfield Clinic, Vanderbilt non-European cohort)
- PheRS correctly predicted upcoming hemochromatosis diagnosis in one individual 6 months before formal clinical diagnosis
- Biologic validation confirmed novel variant function for SH2B3, TG, and SUOX variants

## Methodology Distinctions

PheRS is a rules-based, expert-curated approach — not a learned model:
- The mapping of HPO terms to phecodes is curated manually from OMIM clinical synopses
- The weighting (log inverse prevalence) is a fixed formula, not learned from data
- Applied to Mendelian diseases only — one score per Mendelian condition, not complex polygenic diseases
- Genotype data used only downstream for association testing; the PheRS itself is computed from EHR alone

## Critical Distinctions from Direction 1 of [[research-directions-beyond-clinical-notes]]

| Feature | PheRS | Direction 1 |
|---|---|---|
| Disease scope | Mendelian (monogenic) | Complex polygenic cancer (EOCRC) |
| Score construction | Rules-based HPO→phecode mapping + fixed weighting | Deep learning model trained on EHR trajectories |
| Genomic supervision | No — genome is used only for downstream RVAT | Yes — per-individual WGS pathway burden is the **training target** |
| EHR use | Cross-sectional phecode presence/absence | Longitudinal temporal sequence (trajectory) |
| Latent case discovery | Implicit (high PheRS = likely Mendelian carrier) | Explicit (model predicts genetic burden → flag latent cases) |
| Scalability | 1,204 Mendelian diseases | Any phenotype with sufficient WGS+EHR overlap |

PheRS is an important conceptual precursor showing that EHR-derived phenotype patterns can identify patients with unrecognised genetic disease. Direction 1 extends this principle to complex diseases, replaces the rules-based HPO mapping with learned temporal representations, and inverts the training direction so that the genome (not a clinical label) supervises the EHR model.

## Related pages

- [[research-directions-beyond-clinical-notes]]
- [[phenotype-imputation]]
- [[ehr-bias-confounding]]
- [[gwas]]
- [[phe-was]]
- [[garg-milton-2024]]
- [[clarke-deeprvat-2024]]
