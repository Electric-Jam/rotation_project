# All of Us Controlled Tier Dataset v8 CDR Data Dictionary

**Summary**: The official data dictionary for the All of Us Controlled Tier CDR v8 (C2024Q3R9), documenting all available OMOP tables, fields, and the suppressions and generalizations applied for participant privacy — including the full suppression of clinical note tables.

**Sources**: raw/aou-cdr-v8-data-dictionary.xlsx

**Last updated**: 2026-04-19

---

## Overview

The CDR (Curated Data Repository) v8 is the current data release for the All of Us Controlled Tier on the Researcher Workbench. The data model is based on OMOP CDM v5.3.1 with custom extensions for non-EHR data types (source: aou-cdr-v8-data-dictionary.xlsx).

## Table Suppressions (Critical)

The following entire OMOP tables are **dropped and inaccessible** in the Controlled Tier (source: aou-cdr-v8-data-dictionary.xlsx, "Table Suppressions" sheet):

| Table | Description | Privacy Action |
|---|---|---|
| **`note`** | Free-text clinical notes recorded by providers | **Dropped — not accessible** |
| **`note_nlp`** | NLP output on clinical notes | **Dropped — not accessible** |
| `location` | Physical address of persons and care sites | Dropped |
| `care_site` | Healthcare delivery sites | Dropped |
| `provider` | Individual healthcare providers | Dropped |

### Impact on Research

The suppression of the `note` and `note_nlp` tables means **no access to free-text physician notes or their NLP derivatives** in the CDR v8 Controlled Tier. This directly affects any research plan relying on clinical narrative data. See [[clinical-notes-aou]].

## Field (Column) Suppressions

Several fields within retained tables are nulled out (source: aou-cdr-v8-data-dictionary.xlsx, "Field (Column) Suppressions" sheet):
- `person`: month_of_birth, day_of_birth, birth_datetime, location_id, provider_id, care_site_id, person_source_value (all nulled)
- `observation`: value_as_string, value_source_value (nulled, except first 3 digits of zip codes)
- Multiple tables: all `provider_id` and `care_site_id` foreign keys nulled

## Available Data

What remains accessible in CDR v8:

| Data type | N participants | Notes |
|---|---|---|
| WGS (srWGS) | 414,830 | Primary genomic data |
| Genotyping arrays | 447,278 | For common-variant GWAS |
| EHR (OMOP tables) | 393,596 | Structured diagnosis, medication, measurement data — no free text |
| Surveys (PPI) | 413,370+ | Demographics, lifestyle, health history |
| Physical measurements | 337,540+ | Height, weight, blood pressure |
| Wearables (Fitbit) | Subset | Heart rate, sleep, activity, device — 7 BigQuery tables; see [[aou-fitbit-data]] |
| Olink proteomics | ~10,000 | Circulating proteins |

## Change Log

- Change 1 (2025-02-18): Off-cycle release — Exploring the Mind
- Change 2 (2026-02-11): Updated src_id additional notes

## Project Proposal Implication

The [[project-proposal-oncogenic-aou]] Phase III explicitly plans to use ~300,000 clinical notes for NLP-driven phenotype rescue. This is **not possible** under CDR v8: both the `note` table (raw text) and `note_nlp` table (processed output) are fully suppressed. The proposal must be revised — either by revising Phase III to rely on structured EHR data only, or by seeking access to a different All of Us data tier that may include notes.

## Related pages

- [[clinical-notes-aou]]
- [[omop]]
- [[all-of-us-genomics-2024]]
- [[project-proposal-oncogenic-aou]]
- [[open-access-research-data]]
