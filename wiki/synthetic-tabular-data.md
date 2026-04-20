# Synthetic Tabular Data Generation

**Summary**: Methods for generating realistic synthetic versions of tabular datasets — including biobank phenotype tables — to enable privacy-preserving data sharing, augmentation of rare cases, and training of downstream models.

**Sources**: raw/kotelnikov-tabddpm-2023.pdf

**Last updated**: 2026-04-19

---

## Motivation

In biomedical research, real patient data is subject to privacy regulations (GDPR, HIPAA) that restrict sharing. Synthetic data that accurately mimics the statistical properties of real data could enable:
- Sharing datasets without exposing individual participants
- Augmenting rare disease case counts for GWAS power
- Training ML models in settings where real data cannot leave a secure environment

## TabDDPM

The primary method documented in this wiki for tabular synthesis. TabDDPM adapts denoising diffusion probabilistic models to tabular data by using:
- **Gaussian diffusion** for continuous features
- **Multinomial diffusion** for categorical features

It outperforms GAN-based (CTGAN) and VAE-based (TVAE) alternatives on standard benchmarks (source: kotelnikov-tabddpm-2023.pdf). See [[kotelnikov-tabddpm-2023]] for full details.

Notably, simple SMOTE-based interpolation also produces competitive synthetic data for pure ML efficiency tasks — but TabDDPM's advantage is in producing high-quality synthetic data where the goal is privacy-preserving substitution for real data.

## Comparison to Phenotype Imputation

Synthetic data generation and [[phenotype-imputation]] are related but distinct:

| | Synthetic data (TabDDPM) | Phenotype imputation (AutoComplete, PIXANT) |
|---|---|---|
| Goal | Generate plausible new rows | Fill missing values in existing rows |
| Input | Real data distribution | Observed features for same individual |
| Output | New synthetic participants | Imputed values for real participants |
| GWAS use | Training/testing; augmentation | Directly used in GWAS |

## Relevance to Clinical Notes Workaround

If [[clinical-notes-aou|clinical notes remain inaccessible in AoU]], synthetic generation of note-like phenotypic features conditioned on structured EHR data is theoretically possible but remains unvalidated for genomic studies. This would require validating that synthetic phenotype labels preserve genetic signal (heritability), which is a non-trivial requirement not yet demonstrated for TabDDPM-style methods applied to clinical phenotyping.

## Related pages

- [[kotelnikov-tabddpm-2023]]
- [[phenotype-imputation]]
- [[clinical-notes-aou]]
- [[ehr-bias-confounding]]
