# SAIGE and SAIGE-GENE+

**Summary**: A family of scalable generalised mixed model methods for biobank-scale genetic association studies — SAIGE for single-variant tests and SAIGE-GENE+ for set-based rare variant tests — designed to handle severe case-control imbalance and population relatedness.

**Sources**: raw/zhou-saige-2018.pdf, raw/zhou-saige-gene-plus-2022.pdf

**Last updated**: 2026-04-19

---

## Why Standard Methods Fail in Biobanks

In PheWAS across thousands of binary phenotypes in large biobanks, most diseases have heavily unbalanced case-control ratios (often 1:100 or worse). Linear mixed models inflate type I error for binary traits; logistic mixed models (GMMAT) require O(N²) computation and memory, making them infeasible at N > 100K (source: zhou-saige-2018.pdf).

## SAIGE (Single-Variant)

**SAIGE** = Scalable and Accurate Implementation of GEneralized mixed model (source: zhou-saige-2018.pdf).

- Uses **saddlepoint approximation (SPA)** to calibrate score test statistics — uses all cumulants, not just mean/variance, giving accurate p-values for any case-control ratio
- Fits null model with O(MN) complexity using PCG instead of inverting the N×N GRM
- Stores raw genotypes in binary vectors: memory O(M₁N/4 bytes) rather than float GRM
- Gold standard for AoU and UK Biobank PheWAS

## SAIGE-GENE+ (Set-Based / Rare Variant)

SAIGE-GENE+ extends SAIGE to gene-based tests by running SKAT, burden, and [[skat-o|SKAT-O]] simultaneously (source: zhou-saige-gene-plus-2022.pdf).

- Fixes type I error inflation for ultra-rare variants (MAF ≤ 0.1%) by collapsing variants with MAC ≤ 10 before testing
- 1,407× faster than SAIGE-GENE; uses C++ sparse matrix libraries
- Supports multiple MAF cutoffs and functional annotations in a single pass

## Use in the Project Proposal

The [[project-proposal-oncogenic-aou]] uses both tools in Aim 1 (source: project-proposal-oncogenic-aou.pdf):
- SAIGE → single-variant GWAS for common variants
- SAIGE-GENE+ → gene-based rare variant testing (SKAT-O)
- SKAT-Common-Rare → combines SAIGE + SAIGE-GENE+ to capture full mutational burden

SAIGE is specifically chosen for All of Us because the platform has heavy case-control imbalance and population relatedness that invalidate standard methods.

## Related pages

- [[zhou-saige-2018]]
- [[zhou-saige-gene-plus-2022]]
- [[skat-o]]
- [[gwas]]
- [[phe-was]]
- [[project-proposal-oncogenic-aou]]
