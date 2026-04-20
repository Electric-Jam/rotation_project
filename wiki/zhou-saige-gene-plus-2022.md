# SAIGE-GENE+ Improves the Efficiency and Accuracy of Set-Based Rare Variant Association Tests

**Summary**: Nature Genetics 2022 brief communication (Zhou et al.) introducing SAIGE-GENE+, which fixes type I error inflation for ultra-rare variants (MAF ≤ 0.1% or 0.01%) in large-scale biobanks and reduces compute by 1,407× over SAIGE-GENE.

**Sources**: raw/zhou-saige-gene-plus-2022.pdf

**Last updated**: 2026-04-19

---

## Problem with SAIGE-GENE

SAIGE-GENE performs variance component set-based tests (SKAT, [[skat-o|SKAT-O]], Burden) for rare variants. It performs well for variants with MAF ≤ 1%, but type I error inflation appears when restricting to MAF ≤ 0.1% or MAF ≤ 0.01% with case-control imbalance (source: zhou-saige-gene-plus-2022.pdf). This is critical for whole-exome and whole-genome sequencing studies targeting ultra-rare pathogenic variants.

Computationally, testing the largest gene (TTN, 16,227 variants) with three MAF cutoffs and three functional annotations in SAIGE-GENE required 164 CPU hours and 65 GB memory.

## SAIGE-GENE+ Solution

Key innovation: **collapse ultra-rare variants (MAC ≤ 10) together** before testing, then test the collapsed ultra-rare burden jointly with all other variants (MAC > 10) (source: zhou-saige-gene-plus-2022.pdf). This:

- Dramatically reduces data sparsity from ultra-rare variants
- Controls type I error in all tested scenarios including 1:267 case-control ratios
- Reduces the number of variants tested per gene set

Additional optimizations: C++ sparse matrix libraries, reads genotypes once per gene set, multiple MAF cutoff tests in a single pass.

## Performance

| Metric | SAIGE-GENE | SAIGE-GENE+ |
|---|---|---|
| CPU hours (TTN, 3 annotations) | 9,851 | 7 min |
| Memory (TTN) | 65 GB | 2.1 GB |
| Type I error (MAF ≤ 0.01%) | Inflated | Controlled |

## Discoveries in UKBB WES

Applied to 160,000 white British UK Biobank WES participants, 30 quantitative and 141 binary traits: identified 551 gene-phenotype associations (source: zhou-saige-gene-plus-2022.pdf).

## Role in the Project Proposal

SAIGE-GENE+ (running SKAT-O) is the designated tool for Aim 1 gene-based rare variant testing in the [[project-proposal-oncogenic-aou]], specifically to capture rare loss-of-function and missense variants in oncogenic gene sets from the All of Us 414,830-participant WGS cohort. See [[saige]].

## Related pages

- [[saige]]
- [[zhou-saige-2018]]
- [[skat-o]]
- [[gwas]]
- [[whole-genome-sequencing]]
- [[project-proposal-oncogenic-aou]]
