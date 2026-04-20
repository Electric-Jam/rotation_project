# Clinical Notes in All of Us

**Summary**: Free-text physician notes (clinical notes) in the All of Us dataset — their research potential, and the critical fact that they are fully suppressed and inaccessible in the Controlled Tier CDR v8.

**Sources**: raw/aou-cdr-v8-data-dictionary.xlsx, raw/project-proposal-oncogenic-aou.pdf

**Last updated**: 2026-04-19

---

## Research Value

Clinical notes contain information that structured EHR codes miss: pre-diagnostic symptom descriptions, physician reasoning, clinical context, and sub-clinical findings recorded years before a formal ICD-10 code is assigned. In oncology, a positive assertion of malignancy or biopsy-confirmed precursor may appear in a note long before the diagnosis code is entered (source: project-proposal-oncogenic-aou.pdf).

For NLP-driven phenotype refinement — a key goal of the [[project-proposal-oncogenic-aou]] — clinical notes would enable:
- **NLP rescue**: identifying cases missed by ICD codes
- **Pathway sub-typing**: distinguishing biologically distinct trajectories sharing the same ICD code
- **Control cleaning**: identifying controls who harbour sub-clinical disease

## Status in All of Us CDR v8

**Both clinical note tables are fully suppressed in the Controlled Tier CDR v8** (source: aou-cdr-v8-data-dictionary.xlsx, "Table Suppressions" sheet):

| Table | Content | Status |
|---|---|---|
| `note` | Raw free-text notes from EHR providers | **Dropped — not accessible** |
| `note_nlp` | NLP-processed output of clinical notes | **Dropped — not accessible** |

This is a privacy suppression, not a data availability issue — All of Us does receive clinical notes from EHR partners, but they are not released to researchers in the Controlled Tier due to re-identification risk from free text.

## Impact on the Project Proposal

The [[project-proposal-oncogenic-aou]] Phase III is built around ~300,000 clinical notes. The proposal states these "became available on the All of Us Researcher Workbench in February 2026," but this conflicts with the CDR v8 data dictionary (C2024Q3R9), which shows both tables as suppressed. **Phase III cannot be executed in the Controlled Tier under CDR v8.**

## Potential Paths Forward

1. **Structured EHR only**: redesign Phase III to use longitudinal structured EHR data (diagnosis counts, medication trajectories, measurement trends) as proxies for note-derived phenotypes — this is consistent with what [[di-edgar-ehr-2026|EDGAR]] does
2. **All of Us Registered Tier**: check whether note data is available in a different access tier (needs verification)
3. **Synthetic notes**: generate synthetic clinical narratives conditioned on structured EHR data — experimental and not validated
4. **Alternative dataset**: apply NLP phenotyping pipeline to a different EHR dataset where clinical notes are accessible

## Related pages

- [[aou-cdr-v8-data-dictionary]]
- [[project-proposal-oncogenic-aou]]
- [[llm-phenotyping]]
- [[ehr-bias-confounding]]
- [[synthetic-tabular-data]]
- [[all-of-us-genomics-2024]]
- [[open-access-research-data]]
