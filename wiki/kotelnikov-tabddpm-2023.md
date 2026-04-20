# TabDDPM: Modelling Tabular Data with Diffusion Models

**Summary**: ICML 2023 paper (Kotelnikov et al.) demonstrating that denoising diffusion probabilistic models (DDPMs) can be applied to tabular data with mixed feature types, outperforming GAN and VAE alternatives on standard benchmarks.

**Sources**: raw/kotelnikov-tabddpm-2023.pdf

**Last updated**: 2026-04-19

---

## Overview

Denoising diffusion probabilistic models (DDPMs), which have achieved state-of-the-art performance in image generation, can be extended to tabular data (source: kotelnikov-tabddpm-2023.pdf). TabDDPM handles the two main challenges of tabular data:

- **Heterogeneity**: features can be continuous or categorical — TabDDPM uses Gaussian diffusion for continuous features and multinomial diffusion for categorical features
- **Small dataset size**: unlike vision/NLP where massive extra data exists online, tabular datasets are often small, requiring careful regularization

## Method

### Gaussian diffusion (continuous features)
Forward process gradually adds Gaussian noise; reverse process learns to denoise:
- Forward: q(xₜ|xₜ₋₁) = N(xₜ; √(1−βₜ)xₜ₋₁, βₜI)
- Reverse: pθ(xₜ₋₁|xₜ) = N(xₜ₋₁; μθ(xₜ,t), Σθ(xₜ,t))
- Trained with simplified MSE objective: L_simple = E[||ε − εθ(xₜ,t)||²]

### Multinomial diffusion (categorical features)
Corrupts categorical variables by replacing with uniform noise; reverse learns to denoise categorical distribution (source: kotelnikov-tabddpm-2023.pdf).

## Results

TabDDPM outperforms GAN-based (CTGAN, CopulaGAN) and VAE-based (TVAE) alternatives on most benchmarks (source: kotelnikov-tabddpm-2023.pdf). Notably, the paper also shows that simple interpolation methods (SMOTE) produce surprisingly competitive synthetic data for ML efficiency tasks — but TabDDPM produces better quality data for privacy-preserving use cases where generated data must substitute for real data that cannot be shared.

## Relevance

In the context of biobank research, synthetic tabular data is increasingly important for (source: kotelnikov-tabddpm-2023.pdf):
- Privacy-preserving data sharing under GDPR-like regulations
- Augmenting rare disease case counts
- Training downstream models when real patient data is restricted

TabDDPM is relevant to the [[project-proposal-oncogenic-aou]] context: if real clinical note access is unavailable (see [[clinical-notes-aou]]), synthetic augmentation of phenotypic features could partially compensate. See [[synthetic-tabular-data]].

## Related pages

- [[synthetic-tabular-data]]
- [[phenotype-imputation]]
- [[clinical-notes-aou]]
- [[project-proposal-oncogenic-aou]]
