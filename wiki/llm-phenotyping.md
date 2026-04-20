# LLM-Driven Phenotype Refinement

**Summary**: The use of large language models (LLMs) to extract richer, biologically meaningful phenotype definitions from clinical notes and unstructured EHR text, going beyond what ICD-10 billing codes can capture.

**Sources**: raw/project-proposal-oncogenic-aou.pdf

**Last updated**: 2026-04-19

---

## Concept

Standard genomic studies use ICD-10 diagnostic codes as phenotype definitions. These codes are administrative and capture diagnosis only at formal recognition — missing pre-diagnostic signals, sub-clinical states, and biological heterogeneity within a single code. LLM phenotyping proposes to extract richer clinical evidence directly from physician notes, replacing or augmenting ICD-code phenotypes with text-derived ones. See [[ehr-bias-confounding]].

## Proposed Pipeline (from Project Proposal)

The [[project-proposal-oncogenic-aou]] outlines three LLM applications (source: project-proposal-oncogenic-aou.pdf):

1. **NLP Rescue**: use NVIDIA NeMo (BioMegatron) to scan physician notes for "positive assertions" of malignancy or biopsy-confirmed precursors that lack a formal ICD code — recovering missed cancer cases
2. **Pathway Sub-typing**: use longitudinal note sequences to sub-categorise identical ICD codes into distinct biological trajectories (e.g., "inflammatory-driven chronic colitis → colorectal cancer" vs "metabolic-driven BMI/glucose trajectory → colorectal cancer")
3. **Outlier Re-evaluation**: identify participants with high genetic risk burden but no clinical cancer code — searching notes for sub-clinical signatures

## Data Dependency and Current Blockage

This entire pipeline depends on access to clinical notes. In All of Us, **both the `note` and `note_nlp` tables are suppressed in CDR v8** (see [[clinical-notes-aou]] and [[aou-cdr-v8-data-dictionary]]). The pipeline cannot run as designed until either:
- A future CDR version restores note access
- An alternative data source with accessible clinical notes is used

## Relationship to EDGAR

[[di-edgar-ehr-2026|EDGAR]] addresses the same underlying problem (EHR bias, poor phenotype quality) but through a different route: aligning structured EHR codes with clinically validated biomarkers rather than mining unstructured text. EDGAR is therefore a viable alternative pathway when clinical notes are unavailable.

## Related pages

- [[ehr-bias-confounding]]
- [[clinical-notes-aou]]
- [[project-proposal-oncogenic-aou]]
- [[di-edgar-ehr-2026]]
- [[generative-health-models]]
