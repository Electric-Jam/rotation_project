# Dutta et al. 2021 — GAUSS

**Summary**: GAUSS (Gene set Analysis Using Sparse Signals) is a subset-based gene set association method that identifies the minimal "core subset" of genes within a pathway that maximally drives the association signal, using GWAS summary statistics as input.

**Sources**: raw/dutta-gauss-2021.pdf

**Last updated**: 2026-04-19

---

## Citation

Dutta D, VandeHaar P, Fritsche LG, Zöllner S, Boehnke M, Scott LJ, Lee S. "A powerful subset-based method identifies gene set associations and improves interpretation in UK Biobank." *The American Journal of Human Genetics* 108:669–681, April 1, 2021. https://doi.org/10.1016/j.ajhg.2021.02.016

## Key Problem Addressed

Most gene set association (GSA) tests assume all or most genes in a pathway contribute to a phenotype association. In practice, only a sparse subset of genes are "active" (i.e., have non-zero effects). Using all genes dilutes the association signal and reduces power. Existing methods (MAGMA, SKAT-Pathway, aSPUpath) suffer from this when the causal fraction is small (source: dutta-gauss-2021.pdf).

## Method Overview

GAUSS constructs a gene-level test statistic optimised over all possible subsets of the pathway (source: dutta-gauss-2021.pdf):

**Step 1 — Gene-based p-values to Z statistics**

For each gene g in gene set H, compute a gene-based p-value (e.g., via SKAT-Common-Rare from GWAS summary statistics), then convert to a Z statistic:

```
z_g = Φ⁻¹(1 − Pvalue_g)
```

**Step 2 — GAUSS test statistic via adaptive subset selection**

Rather than summing over all m genes in H, the GAUSS statistic is the maximum over all non-empty subsets B ⊆ H of the normalised sum:

```
GAUSS(H) = max_{B ⊆ H}  (Σ_{g ∈ B} z_g) / √|B|
```

A key result: this maximum is always achieved by taking the top-k genes by Z statistic. This reduces the search from 2^m subsets to m candidates:

1. Order genes by Z statistic descending: z_(1) ≥ z_(2) ≥ ... ≥ z_(m)
2. Compute S_k = (z_(1) + z_(2) + ... + z_(k)) / √k for k = 1, ..., m
3. GAUSS(H) = max_k S_k

The subset B* = {top k* genes} where k* achieves this maximum is the **core subset (CS)** — the genes that most drive the gene set association.

**Step 3 — p-value via fast simulation**

LD between genes creates correlated Z statistics. GAUSS estimates the null correlation structure from a reference panel (1000 Genomes Europeans) and simulates the null distribution efficiently using multivariate normal draws. For very small p-values (p < 5×10⁻⁶), it fits a generalised Pareto distribution (GPD) to the tail.

## Inputs Required

| Input | Description |
|---|---|
| Gene-based p-values | From SKAT-Common-Rare, SAIGE, TWAS-FUSION, or prediXcan |
| LD reference panel | Pre-computed genotype correlation matrix (e.g., 1000 Genomes EUR) |
| Gene set membership | MSigDB, GO, KEGG, Reactome, BioCarta |

**Note**: GAUSS requires GWAS summary statistics derived from a phenotype. It is a phenotype-dependent gene set association test, not a phenotype-free method (source: dutta-gauss-2021.pdf).

## Core Subset (CS) and Interpretability

The core subset identifies which specific genes drive the gene set association. This is GAUSS's key interpretability advantage over competing methods: it reports not just whether pathway X is associated, but *which genes within pathway X* are responsible (source: dutta-gauss-2021.pdf).

In UK Biobank analysis (1,403 binary phenotypes, 10,679 gene sets):
- 13,466 significant phenotype–gene set pairs identified at Bonferroni threshold 5×10⁻⁶
- Average core subset size: 17.2 genes (max 405)
- 53.6% of associations driven by a single CS gene
- 24.6% driven by ≥5 CS genes

## Performance vs. Competing Methods

Simulation on UK Biobank genotypes (N=5,000) with realistic LD (source: dutta-gauss-2021.pdf):
- GAUSS most powerful when causal fraction is small (2–6 active genes out of 123)
- Power gap largest with 2 active genes: GAUSS 0.37 vs aSPUpath 0.23 vs MAGMA 0.21 vs SKAT-Pathway 0.15
- GAUSS and MAGMA converge when many genes are active (20+)
- Type I error well-controlled at α = 10⁻⁴, 10⁻⁵, 5×10⁻⁶

## Adaptation for Phenotype-Free Individual-Level Use

See [[gauss]] for how the core subset selection logic can be adapted to compute phenotype-free individual-level pathway burden scores. The key insight is that the cumulative sorted gene burden formula S_k = (b_(1) + ... + b_(k)) / √k can be applied to individual genotype burden scores rather than GWAS Z statistics.

## Limitations

- Requires GWAS summary statistics → phenotype-dependent in its original form
- Reference panel must match study ancestry for accurate LD estimation
- Core subset sensitivity decreases with increasing number of active genes (source: dutta-gauss-2021.pdf)

## Related pages

- [[gauss]]
- [[saige]]
- [[skat-o]]
- [[gwas]]
- [[phenotype-imputation]]
- [[research-directions-beyond-clinical-notes]]
- [[zhou-saige-gene-plus-2022]]
- [[lee-skat-o-2012]]
