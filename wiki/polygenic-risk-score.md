# Polygenic Risk Score (PRS)

**Summary**: A single numerical score summarising an individual's inherited genetic risk for a trait or disease, calculated as a weighted sum of risk alleles across many genetic variants identified by GWAS.

**Sources**: raw/project-proposal-oncogenic-aou.pdf, raw/all-of-us-genomics-2024.pdf

**Last updated**: 2026-04-19

---

## Overview

A polygenic risk score (PRS) aggregates the small effects of many common genetic variants into a single per-individual score:

PRS = Σ (βᵢ × Gᵢ)

where βᵢ is the effect size of variant i from a GWAS, and Gᵢ is the individual's allele count (0, 1, or 2) at that variant. Individuals in the top percentile of PRS have substantially elevated disease risk compared to those at the median.

## Key Properties

- Derived from [[gwas]] summary statistics — does not require individual-level training data from the target cohort
- Predictive value depends heavily on the ancestry match between the discovery GWAS and the target population (see [[population-diversity-genomics]])
- Complements rare variant testing ([[skat-o|SKAT-O]]): PRS captures common variant architecture; SKAT-O captures rare variant burden

## Diversity Problem

PRS trained on European-ancestry GWAS transfer poorly to non-European populations — a central motivation for diversifying biobanks like All of Us (source: all-of-us-genomics-2024.pdf). Ancestry-specific PRS or multi-ancestry PRS methods are needed for equitable clinical utility.

## Role in the Project Proposal

The [[project-proposal-oncogenic-aou]] uses PRS in two ways (source: project-proposal-oncogenic-aou.pdf):
1. **Genotyping array (447,278 participants)** provides the common-variant basis for PRS calculation (Aim 1)
2. **Phase IV benchmarking**: the DeLong Test is used to show that a PRS trained on AI-refined phenotype labels has higher AUC-ROC than a PRS trained on ICD-only labels, demonstrating the value of LLM-refined phenotyping

## Related pages

- [[gwas]]
- [[population-diversity-genomics]]
- [[skat-o]]
- [[project-proposal-oncogenic-aou]]
- [[all-of-us-genomics-2024]]
