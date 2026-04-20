# Genome-Wide Association Study (GWAS)

**Summary**: A study that scans hundreds of thousands to millions of genetic variants across the genome to identify those statistically associated with a trait or disease in a large population.

**Sources**: raw/sudlow-uk-biobank-2015.pdf, raw/all-of-us-genomics-2024.pdf, raw/zhou-saige-2018.pdf, raw/lee-skat-o-2012.pdf

**Last updated**: 2026-04-19

---

## Method

A GWAS tests each of hundreds of thousands to millions of single nucleotide polymorphisms (SNPs) for statistical association with a phenotype using a linear or logistic regression model. The genome-wide significance threshold is conventionally P < 5×10⁻⁸ to control for multiple testing.

## Scale Requirements

GWAS for common diseases require very large sample sizes to reliably detect variants with small effect sizes (OR 1.3–1.5). The UK Biobank was designed with GWAS power calculations in mind, targeting 5,000–10,000 cases per condition (source: sudlow-uk-biobank-2015.pdf). Genome-wide genotyping arrays with ~800,000 markers, combined with imputation, can cover common variation across the genome.

## Validation Example: LDL-C in All of Us

The [[all-of-us-genomics-2024|All of Us]] programme conducted a GWAS for LDL cholesterol as a quality benchmark. Among 91,749 participants with LDL-C measurements, 20 well-established loci were identified. Effect sizes showed R²=0.98 correlation with the NHLBI TOPMed study (n=194 independent variants at P < 5×10⁻⁸) (source: all-of-us-genomics-2024.pdf).

## Diversity in GWAS

Most historical GWAS were conducted in populations of European ancestry, limiting generalisability. [[population-diversity-genomics]] is a central concern: variants discovered in European populations may not replicate in other ancestries, and novel variants relevant to non-European populations may be missed. All of Us was specifically designed to address this gap (source: all-of-us-genomics-2024.pdf).

## Statistical Methods for Biobank GWAS

Standard logistic regression fails for binary traits with severe case-control imbalance. Two key solutions:

- **[[saige|SAIGE]]** (single-variant): generalised mixed model with saddlepoint approximation; O(MN) complexity; gold standard for biobank PheWAS with unbalanced case-control ratios (source: zhou-saige-2018.pdf)
- **[[skat-o|SKAT-O]]** (rare variant gene sets): optimal combination of burden and kernel tests; maximises power regardless of variant effect direction (source: lee-skat-o-2012.pdf)

## EHR-Based GWAS and Bias

An important limitation: GWAS that use EHR diagnostic codes as phenotypes may detect heritable confounders (healthcare engagement, socioeconomic factors) rather than true disease biology. See [[ehr-bias-confounding]] for details and approaches to address this.

## Related pages

- [[whole-genome-sequencing]]
- [[population-diversity-genomics]]
- [[biobank]]
- [[phe-was]]
- [[saige]]
- [[skat-o]]
- [[twas]]
- [[polygenic-risk-score]]
- [[ehr-bias-confounding]]
- [[phenotype-imputation]]
- [[sudlow-uk-biobank-2015]]
- [[all-of-us-genomics-2024]]
