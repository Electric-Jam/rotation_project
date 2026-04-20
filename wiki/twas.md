# TWAS: Transcriptome-Wide Association Study

**Summary**: A method that integrates GWAS summary statistics with reference expression quantitative trait loci (eQTL) data to identify genes whose predicted tissue-specific expression levels are associated with a trait, bridging genetic variants and their functional gene targets.

**Sources**: raw/project-proposal-oncogenic-aou.pdf

**Last updated**: 2026-04-19

---

## Overview

GWAS identifies genetic variants associated with a trait but does not directly reveal the causal genes or mechanisms. TWAS bridges this gap by:

1. Using a reference panel (e.g., GTEx) to train a model predicting each gene's expression from nearby genetic variants (eQTLs)
2. Imputing predicted expression levels for all GWAS participants from their genotype data
3. Testing the association between predicted expression and the phenotype

This moves discovery from individual SNPs to genes, and grounds associations in transcriptomic biology.

## Key Tools

- **PrediXcan**: trains tissue-specific expression prediction models; tests each gene–tissue combination
- **JTI (Joint Tissue Imputation)**: multi-tissue version of PrediXcan that borrows information across tissues for improved power
- **S-PrediXcan / S-MultiXcan**: summary-statistic versions that don't require individual-level genotype data

## Role in the Project Proposal

Aim 2 of the [[project-proposal-oncogenic-aou]] uses JTI or PrediXcan to impute tissue-specific expression levels for all 414,000 All of Us WGS participants (source: project-proposal-oncogenic-aou.pdf). A genetic association is considered "functionally validated" if the variant burden correlates significantly with the inferred expression of the target gene in oncogenic tissues. This step is designed to ensure that genetic hits from Aim 1 ([[saige]] + [[skat-o|SKAT-O]]) are biologically active at the transcriptomic level.

## Related pages

- [[gwas]]
- [[saige]]
- [[skat-o]]
- [[project-proposal-oncogenic-aou]]
- [[whole-genome-sequencing]]
