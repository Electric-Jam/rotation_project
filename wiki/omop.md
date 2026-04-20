# OMOP Common Data Model

**Summary**: The Observational Medical Outcomes Partnership (OMOP) Common Data Model (CDM) is a standardised schema for representing observational health data, enabling federated analyses across EHR systems from different institutions.

**Sources**: raw/all-of-us-genomics-2024.pdf, raw/aou-cdr-v8-data-dictionary.xlsx

**Last updated**: 2026-04-19

---

## Overview

OMOP CDM (currently v5.3.1 in All of Us) transforms heterogeneous EHR data from different health systems into a common table structure, using standardised vocabularies (SNOMED, ICD-10, RxNorm, LOINC) for concepts (source: aou-cdr-v8-data-dictionary.xlsx). This allows a single analysis script to run against data from multiple institutions without manual harmonisation.

## Key Tables (relevant to genomic research)

| Table | Content |
|---|---|
| `person` | Demographics per participant |
| `condition_occurrence` | Diagnoses (ICD-10/SNOMED codes) |
| `drug_exposure` | Medications and prescriptions |
| `measurement` | Lab values, vitals, physical measurements |
| `observation` | Survey responses, clinical observations |
| `visit_occurrence` | Healthcare encounter records |
| `note` | Free-text clinical notes — **suppressed in AoU CDR v8** |
| `note_nlp` | NLP output on clinical notes — **suppressed in AoU CDR v8** |

## Use in All of Us

All of Us harmonises EHR data from 50+ health care provider organisations using OMOP CDM (source: all-of-us-genomics-2024.pdf). As of the 2024 paper, 287,000+ participants had EHR data; CDR v8 reports 393,596 participants with EHR. The All of Us Researcher Workbench provides OMOP-structured data via BigQuery in the Controlled Tier.

## Privacy Modifications in Controlled Tier

The All of Us CDR v8 applies several modifications to OMOP tables (source: aou-cdr-v8-data-dictionary.xlsx):
- `note` and `note_nlp` tables fully dropped (see [[clinical-notes-aou]])
- Multiple fields nulled: `provider_id`, `care_site_id`, birth date components
- Concept-level suppressions and generalisations applied for re-identification protection

## Related pages

- [[all-of-us-genomics-2024]]
- [[aou-cdr-v8-data-dictionary]]
- [[clinical-notes-aou]]
- [[ehr-bias-confounding]]
- [[open-access-research-data]]
