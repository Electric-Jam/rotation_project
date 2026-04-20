# GAUSS — Gene set Analysis Using Sparse Signals

**Summary**: GAUSS is a subset-based gene set association method from Dutta et al. 2021 that identifies the minimal "core subset" of active genes within a pathway by maximising a normalised cumulative score over adaptively chosen gene subsets. Its core selection logic can also be adapted for phenotype-free individual-level pathway burden scoring.

**Sources**: raw/dutta-gauss-2021.pdf

**Last updated**: 2026-04-19

---

## Original GAUSS: Gene Set Association Test

GAUSS was designed as a phenotype-dependent gene set association test taking GWAS summary statistics as input (source: dutta-gauss-2021.pdf). See [[dutta-gauss-2021]] for full details.

The central insight: not all genes in a pathway are causally active. The GAUSS statistic is the maximum over adaptive subset sizes of the normalised gene score sum:

```
GAUSS(H) = max_{k ∈ {1,...,m}}  S_k
         where  S_k = (z_(1) + z_(2) + ... + z_(k)) / √k
```

z_(1) ≥ z_(2) ≥ ... ≥ z_(m) are the gene-level Z statistics sorted in decreasing order. The subset achieving the maximum is the **core subset (CS)** — the genes driving the association.

**Key mathematical property**: the maximum over all 2^m subsets is always achieved at a top-k prefix, reducing the search to O(m) (source: dutta-gauss-2021.pdf).

## Adaptation: Phenotype-Free Individual-Level Pathway Burden

For use in [[research-directions-beyond-clinical-notes]] (Directions 1 and 3), the core subset selection logic is adapted to compute per-individual pathway burden scores without any phenotype (source: dutta-gauss-2021.pdf — adapted):

**Step 1 — Per-gene burden scores from VCF (phenotype-free)**

For individual i and gene g, compute the raw weighted burden score:

```
b(i, g) = Σ_j  w_j × G_{i,j}
```

where j = rare variants in gene g, G_{i,j} = allele count (0/1/2), w_j = variant weight (e.g., CADD score or 1/√(MAF(1−MAF))). This is purely genotype-derived.

**Step 2 — GAUSS-inspired pathway aggregation**

For individual i and pathway k containing genes g_1, ..., g_m:

1. Sort genes by b(i, g) in decreasing order: b_(1) ≥ b_(2) ≥ ... ≥ b_(m)
2. Compute S_k^{(i)} = (b_(1) + b_(2) + ... + b_(k)) / √k for k = 1, ..., m
3. Individual pathway score: **v_i[pathway k] = max_k S_k^{(i)}**

This produces a vector v_i ∈ R^K (one score per oncogenic pathway k), entirely from genotype data with no phenotype required.

**Why this is better than simple mean aggregation**:

| Aggregation | What it measures | Problem |
|---|---|---|
| Mean over all genes | Average burden across entire pathway | Diluted by zero-burden genes; ignores biological sparsity |
| Max single gene | Single highest-burden gene | Ignores cumulative multi-gene effects |
| GAUSS-adapted | Adaptive subset: highest-k cumulative burden / √k | Rewards concentrated multi-gene burdens; biologically motivated by pathway sparsity |

**Biological rationale**: cancer driver pathways are typically activated by mutations in a sparse subset of their component genes. A person with two severely disrupted MMR genes is at higher risk than someone with mild disruption across ten MMR genes, even if both have the same total variant count. The GAUSS-adapted score captures this concentration.

## Differences From the Original Method

| Property | Original GAUSS | Adapted for individual burden |
|---|---|---|
| Input | GWAS Z statistics (phenotype-dependent) | Per-gene burden scores (phenotype-free) |
| Output | Gene set association p-value + core subset | Per-individual pathway score vector v_i |
| LD correction | Required (reference panel) | Not applicable (individual genotype, not summary stats) |
| Core subset | Fixed for the dataset | Person-specific (each individual has their own k*) |

## Use in the Research Pipeline

The adapted GAUSS pathway scores v_i feed directly into two directions:

- **Direction 1** (genome-anchored latent case discovery): v_i is the regression target; an EHR model is trained to predict v_i from structured EHR trajectory
- **Direction 3** (contrastive genetic sub-typing): pairwise cosine similarity sim(v_i, v_j) defines positive/negative contrastive pairs for the EHR encoder

Gene set membership (which genes belong to which oncogenic pathway) uses MSigDB Hallmarks or KEGG cancer pathways as a lookup table.

## Comparison With MAGMA in This Context

MAGMA in its standard form requires GWAS summary statistics (phenotype-dependent). In the original `research-directions-beyond-clinical-notes.md`, MAGMA was noted as "used only as a lookup table" — but this understates the issue. MAGMA's own pathway aggregation (linear regression over gene-level statistics) is also phenotype-dependent. The GAUSS-adapted approach replaces both the pathway membership lookup strategy and the aggregation function with a single phenotype-free operation.

## Related pages

- [[dutta-gauss-2021]]
- [[research-directions-beyond-clinical-notes]]
- [[saige]]
- [[skat-o]]
- [[zhou-saige-gene-plus-2022]]
- [[gwas]]
- [[phenotype-imputation]]
