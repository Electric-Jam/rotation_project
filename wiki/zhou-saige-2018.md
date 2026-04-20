# Efficiently Controlling for Case-Control Imbalance and Sample Relatedness in Large-Scale Genetic Association Studies (SAIGE)

**Summary**: Nature Genetics 2018 paper (Zhou et al.) introducing SAIGE, a scalable generalised mixed model that uses saddlepoint approximation to produce accurate p-values for binary traits even with severely unbalanced case-control ratios, enabling genome-wide PheWAS across biobank-scale datasets.

**Sources**: raw/zhou-saige-2018.pdf

**Last updated**: 2026-04-19

---

## Problem

In biobank-scale PheWAS with thousands of binary phenotypes, many disease conditions are rare, producing heavily unbalanced case-control ratios (e.g., 1:100 or worse). Standard approaches fail:

- **Linear mixed models (LMMs)**: not designed for binary traits; inflate type I error rates with unbalanced ratios
- **Logistic mixed model (GMMAT)**: more robust, but O(MN²) computation and O(N²) memory make it infeasible for datasets with hundreds of thousands of samples

(source: zhou-saige-2018.pdf)

## SAIGE Method

**SAIGE** = **S**calable and **A**ccurate **I**mplementation of **GE**neralized mixed model.

Two-step procedure (source: zhou-saige-2018.pdf):

1. **Fit null logistic mixed model** (no genetic variant): estimates variance components using AI-REML. Uses PCG (preconditioned conjugate gradient) instead of inverting the N×N GRM, reducing complexity to O(MN). Stores raw genotypes in binary vectors rather than a GRM float matrix — memory drops from 669 GB to 9.56 GB for N=408,961.
2. **Test each variant**: uses the **saddlepoint approximation (SPA)** to calibrate score test statistics against the logistic mixed model distribution. SPA uses all cumulants (not just mean and variance), providing accurate p-values even for severely unbalanced ratios.

### Computational complexity

| Method | Step 1 time | Step 2 time | Memory |
|---|---|---|---|
| SAIGE | O(PM₁N^1.5) | O(MN) | M₁N/4 bytes |
| BOLT-LMM | O(PM₁N^1.5) | O(MN) | M₁N/4 bytes |
| GMMAT | O(PN²) | O(MN²) | FN² |

## Validation

Applied to 408,961 white British UK Biobank participants across >1,400 binary phenotypes (source: zhou-saige-2018.pdf):
- Efficiently controls inflated type I error in binary traits with unbalanced case-control ratios
- Computation: 517 CPU hours for coronary artery disease (PheCode 411) on 71M genetic variants

## Role in the Project Proposal

SAIGE is the designated tool for single-variant GWAS (Aim 1) in the [[project-proposal-oncogenic-aou]], specifically chosen because All of Us has heavy case-control imbalance and population relatedness that invalidate standard methods. It is the gold standard for AoU analyses (source: project-proposal-oncogenic-aou.pdf). See also [[saige]].

## Related pages

- [[saige]]
- [[zhou-saige-gene-plus-2022]]
- [[skat-o]]
- [[gwas]]
- [[project-proposal-oncogenic-aou]]
- [[sudlow-uk-biobank-2015]]
