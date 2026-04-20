# PheWAS: Phenome-Wide Association Study

**Summary**: A study design that tests a single genetic variant (or set of variants) for association across hundreds or thousands of phenotypes simultaneously, complementing GWAS by discovering the full phenotypic consequences of a given genetic variant.

**Sources**: raw/zhou-saige-2018.pdf

**Last updated**: 2026-04-19

---

## Overview

Where a [[gwas]] scans the genome for variants associated with one phenotype, a PheWAS holds the variant fixed and scans across many phenotypes. The two approaches are conceptually inverse and highly complementary:

- GWAS: many variants × one phenotype
- PheWAS: one variant × many phenotypes

PheWAS is typically conducted in biobanks with electronic health record (EHR) linkage, where ICD-10 or billing codes provide hundreds to thousands of binary phenotype definitions across the cohort (source: zhou-saige-2018.pdf).

## Scale and Challenges

Biobank-scale PheWAS (e.g., across 1,400+ binary phenotypes in UK Biobank) presents a severe statistical challenge: the vast majority of disease conditions are rare, producing heavily unbalanced case-control ratios (1:10 to 1:100 or worse). Standard logistic regression and linear mixed models fail in this regime. [[saige|SAIGE]] was specifically developed to address this problem (source: zhou-saige-2018.pdf).

Multiple testing is controlled by Bonferroni correction or FDR adjustment across all tested phenotypes.

## Applications

- Characterising pleiotropic effects of a variant (a single variant affecting multiple traits)
- Drug target validation: checking whether genetic perturbation of a drug target has adverse off-target phenotypic effects
- Replication of known phenotype–genotype relationships at scale
- Identifying control phenotypes for genetic studies

## Relation to Project Proposal

[[saige|SAIGE]] is described as the gold standard for AoU PheWAS in the [[project-proposal-oncogenic-aou]] — specifically because All of Us has the same case-control imbalance problem that motivated SAIGE's development.

## Related pages

- [[gwas]]
- [[saige]]
- [[ehr-bias-confounding]]
- [[biobank]]
- [[sudlow-uk-biobank-2015]]
