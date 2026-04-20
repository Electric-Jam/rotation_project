# Nam et al. 2024 — RareEffect

**Summary**: RareEffect is an empirical Bayesian method that estimates gene/region-level heritability and per-variant effect sizes from rare variant data using a variance component model, enabling more accurate rare-variant PRS construction than burden-based weights.

**Sources**: raw/nam-rareeffect-2024.pdf

**Last updated**: 2026-04-20

---

## Method Overview

RareEffect operates in three steps (source: nam-rareeffect-2024.pdf):

**Step 1 — Null GLMM**: Fit a null generalised linear mixed model (no genotype effects) using AI-REML, identical to SAIGE step 1. Produces covariate-adjusted working residuals ỹ.

**Step 2 — Variance component estimation**: Model rare variants in gene j as random effects with prior β_j ~ MVN(0, τΣ). Estimate the variance component τ (gene-level heritability) using FaST-LMM, which reduces computation from O(n³) to O(nk²) by exploiting low rank of the genetic relatedness matrix.

**Step 3 — Variant-level effect sizes (BLUP)**: Given the estimated τ, compute per-variant effect sizes via Best Linear Unbiased Predictor (BLUP):

```
β̂_j = τΣ G_j^T V^{-1} ỹ
```

These are shrinkage estimates — variants with weak or inconsistent signal are shrunk toward zero. Prediction error variance (PEV) is also computed to assess reliability.

For binary traits, Firth bias correction is applied as a fast post-processing step to handle case-control imbalance (reduces complexity from O(Mnk_F) to O(n_nz k_F)).

Ultra-rare variants (MAC ≤ 10) are collapsed into super-variants per functional group, matching the SAIGE-GENE+ strategy.

## Functional Categories

Three annotation categories are modelled separately and then combined:
1. Loss-of-function (LoF) variants
2. Missense variants
3. Synonymous variants (null signal reference)

Variance components are estimated per category using method of moments (MoM), then combined for gene-level heritability.

## Key Results (UK Biobank WES)

Applied to 5 quantitative traits (HDL-C, LDL-C, triglycerides, height, BMI) and 5 binary traits (breast cancer, prostate cancer, lymphoid leukemia, T2D, coronary atherosclerosis) in UKB (source: nam-rareeffect-2024.pdf):

- RMSE for variant-level effect size estimation: 0.1703 vs 0.1770 (ridge regression) and 0.1881 (linear regression)
- PRS_RE (rare-variant PRS from RareEffect weights) outperforms PRS_burden for quantitative traits: R² of 0.4737 vs 0.3683 for HDL-C in top/bottom 0.5% individuals
- PRS_RE and PRS_common identify largely non-overlapping high-risk individuals, making them complementary
- For binary traits, marginal AUC improvement — limited by ultra-rare variant collapsing complicating true causal variant estimation

## Relationship to Our Variant Weighting (Direction 1)

Our Direction 1 Step 1 burden computation uses phenotype-free annotation weights:

```
burden(i, gene g) = Σ_j  w_j × G_{i,j}
  w_j = CADD score  or  1/√(MAF(1−MAF))
```

RareEffect's BLUP effect sizes provide an alternative source of w_j with two advantages over annotation-based weights:

1. **Directionality**: BLUP estimates carry sign — some variants increase risk, others decrease it. CADD/MAF-based weights are always positive, which can dilute signal when a gene contains variants with opposing effects (as demonstrated for SLC12A3 in the paper).
2. **Data-driven shrinkage**: rare variants with low evidence are shrunk toward zero, reducing noise from variants that are rare by chance rather than functionally important.

**Critical constraint**: RareEffect requires a phenotype label to estimate variance components. Using cancer labels as the phenotype to derive weights for our burden vectors would reintroduce the supervision circularity we are trying to avoid. Two approaches that preserve phenotype-freedom:

- Use RareEffect weights estimated from a **proxy phenotype** orthogonal to the cancer label (e.g., IBD burden for colorectal cancer pathway weighting — related biology, distinct label)
- Use annotation-based weights (CADD) for phenotype-freedom by default, and treat RareEffect weights as a **sensitivity analysis** to test whether directionality changes the sub-type structure

## Comparison with Other Methods in the Wiki

| Method | Variant weights | Phenotype required? | Output |
|---|---|---|---|
| Burden test | 1/√MAF or uniform | No | Gene-level p-value |
| [[skat-o]] | Kernel (Beta(1,25)) | No | Gene-level p-value |
| [[gauss]] | Phenotype-free burden | No | Core subset gene-level score |
| RareEffect | BLUP (empirical Bayes) | **Yes** | Variant-level effect size + gene heritability |
| [[clarke-deeprvat-2024\|DeepRVAT]] | Neural net (phenotype-supervised) | **Yes** | Gene impairment score |

RareEffect sits between annotation-based methods (phenotype-free, less precise) and DeepRVAT (phenotype-supervised, most expressive). Its shrinkage approach is more principled than simple burden weights while being more interpretable than a neural network.

## Related pages

- [[nam-rareeffect-2024]]
- [[saige]]
- [[zhou-saige-gene-plus-2022]]
- [[skat-o]]
- [[gauss]]
- [[dutta-gauss-2021]]
- [[clarke-deeprvat-2024]]
- [[research-directions-beyond-clinical-notes]]
- [[polygenic-risk-score]]
