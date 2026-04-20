# Genomic Data in the All of Us Research Program

**Summary**: A 2024 Nature paper describing the release of 245,388 whole-genome sequences from the All of Us Research Program, notable for its exceptional diversity and cloud-based open access model.

**Sources**: raw/all-of-us-genomics-2024.pdf

**Last updated**: 2026-04-19

---

## Overview

The All of Us Research Program is a US-based longitudinal [[prospective-cohort-study]] aiming to enrol at least one million diverse individuals to accelerate biomedical research (source: all-of-us-genomics-2024.pdf). National enrolment began in 2018. This paper describes the fifth data release, covering 245,388 whole-genome sequences (WGS) and genotyping arrays on 312,925 participants.

## Diversity as a Core Design Principle

A defining feature of All of Us is its intentional diversity (source: all-of-us-genomics-2024.pdf):

- 77% of participants are from communities historically under-represented in biomedical research (UBR)
- 46% self-identify with a racial or ethnic minority group
- 51.1% of the WGS dataset is from individuals of non-European ancestry

This directly addresses a key limitation of earlier [[biobank]] resources like [[sudlow-uk-biobank-2015|UK Biobank]], which skewed heavily toward European-ancestry participants. See [[population-diversity-genomics]].

## Data Resources

Participants provide (source: all-of-us-genomics-2024.pdf):

- **Electronic health records (EHRs)**: harmonised using the [[omop|OMOP]] Common Data Model, available for 287,000+ participants from 50+ health care provider organisations as of the 2024 paper; CDR v8 reports 393,596 EHR participants (source: aou-cdr-v8-data-dictionary.xlsx)
- **Survey responses**: demographics, lifestyle, family history
- **Physical measurements**: height, weight, blood pressure
- **Biospecimens**: blood, saliva, urine → DNA for [[whole-genome-sequencing]]
- **Wearables**: activity and health data

99% of WGS participants also have survey data and physical measurements; 84% also have EHR data (source: all-of-us-genomics-2024.pdf).

## Genomic Data Generation

- WGS libraries built with Illumina Kapa HyperPrep kit, sequenced on Illumina NovaSeq 6000 (source: all-of-us-genomics-2024.pdf)
- Analysis pipeline: Illumina DRAGEN; joint calling across the entire dataset
- Coverage: ≥30× mean across Genome Centers
- >1 billion genetic variants identified; >250 million previously unreported
- 3,912,832 coding variants identified; 99.98% are rare (allele frequency <0.01)

## Genetic Ancestry

Ancestry inference used a 16-dimensional PCA classifier trained on gnomAD reference data (source: all-of-us-genomics-2024.pdf). Six major ancestry groups:

| Group | N |
|---|---|
| White (European) | 125,843 |
| Black or African American | 50,064 |
| Hispanic or Latino | 41,938 |
| Asian | 7,422 |
| Middle Eastern or North African | 1,301 |
| Native Hawaiian or Other Pacific Islander | 237 |
| More than one population | 9,216 |

## GWAS Validation

As a quality benchmark, a [[gwas]] for LDL cholesterol in 91,749 participants with LDL-C measurements identified 20 well-established loci, with effect sizes highly correlated with the NHLBI TOPMed study (R²=0.98, n=194 independent variants) (source: all-of-us-genomics-2024.pdf).

## Cloud-Based Access Model

All genomic data are available only through the All of Us Researcher Workbench, a secure cloud environment (source: all-of-us-genomics-2024.pdf). Access is governed by a data passport model based on researcher identity, institutional affiliation, and compliance training — not per-project approval. Median time from registration to data access: 29 hours. As of August 2023, 556 institutions have agreements in place with 5,000+ approved researchers on 4,400+ projects. See [[open-access-research-data]].

Central cloud storage saves an estimated US$16.5 million/year compared to distributing data copies to institutions (source: all-of-us-genomics-2024.pdf).

## CDR v8 Data Availability Note

As of the CDR v8 data dictionary (C2024Q3R9), the following tables are **fully suppressed and inaccessible** in the Controlled Tier (source: aou-cdr-v8-data-dictionary.xlsx):
- `note` (free-text clinical notes)
- `note_nlp` (NLP output on clinical notes)

This is a critical constraint for any research plan relying on unstructured clinical text. See [[clinical-notes-aou]] and [[aou-cdr-v8-data-dictionary]].

## Related pages

- [[prospective-cohort-study]]
- [[biobank]]
- [[gwas]]
- [[whole-genome-sequencing]]
- [[population-diversity-genomics]]
- [[open-access-research-data]]
- [[clinical-notes-aou]]
- [[aou-cdr-v8-data-dictionary]]
- [[project-proposal-oncogenic-aou]]
- [[sudlow-uk-biobank-2015]]
