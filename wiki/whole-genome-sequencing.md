# Whole-Genome Sequencing (WGS)

**Summary**: The process of determining the complete DNA sequence of an organism's genome, enabling comprehensive discovery of all types of genetic variants including rare ones.

**Sources**: raw/all-of-us-genomics-2024.pdf, raw/sudlow-uk-biobank-2015.pdf

**Last updated**: 2026-04-19

---

## Overview

Whole-genome sequencing (WGS) reads all ~3 billion base pairs of an individual's genome, as opposed to genotyping arrays which interrogate only a fixed set of known common variants. WGS captures:

- Common SNPs (also detected by arrays)
- Rare variants (allele frequency <1%)
- Insertions, deletions, copy number variations (CNVs)
- Structural variants

## All of Us WGS Pipeline

All of Us generated 245,388 clinical-grade WGS sequences using (source: all-of-us-genomics-2024.pdf):

- **Library prep**: Illumina Kapa HyperPrep kit (PCR-free)
- **Sequencer**: Illumina NovaSeq 6000
- **Analysis**: Illumina DRAGEN pipeline; multi-level QC
- **Coverage**: ≥30× mean (clinical-grade standard)
- **Joint calling**: carried out across the full dataset using the Genomic Variant Store (GVS), a cloud-native schema

Key outputs: >1 billion variants total; >250 million novel; 3,912,832 coding variants (source: all-of-us-genomics-2024.pdf).

## UK Biobank Genotyping

UK Biobank used genotyping arrays rather than full WGS for its initial data release: a dense chip with >800,000 markers including ~250,000 SNPs (whole-genome array), ~200,000 CNV markers, ~150,000 exome markers, and previously identified risk-factor variants (source: sudlow-uk-biobank-2015.pdf). Full WGS data became available in later releases (after the 2015 paper).

## WGS vs Genotyping Arrays

| | WGS | Genotyping array |
|---|---|---|
| Variants captured | All (common + rare) | Pre-selected common variants |
| Rare variant discovery | Yes | No (requires imputation) |
| Cost per sample | Higher | Lower |
| Data volume | Very large | Manageable |

## Related pages

- [[gwas]]
- [[population-diversity-genomics]]
- [[biobank]]
- [[all-of-us-genomics-2024]]
- [[sudlow-uk-biobank-2015]]
