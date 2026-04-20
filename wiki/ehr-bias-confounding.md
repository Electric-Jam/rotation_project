# EHR Bias and Confounding in Genetic Studies

**Summary**: Systematic biases in electronic health record (EHR) diagnostic codes — arising from healthcare-seeking behaviour, institutional coding practices, and socioeconomic factors — that confound EHR-based GWAS and produce spurious but replicable genetic associations.

**Sources**: raw/di-edgar-ehr-2026.pdf, raw/shmatko-delphi-2m-2024.pdf, raw/project-proposal-oncogenic-aou.pdf

**Last updated**: 2026-04-19

---

## The Problem

EHR diagnostic codes do not record only disease biology. An individual's diagnostic history reflects (source: di-edgar-ehr-2026.pdf):

1. **True disease liability** — the underlying biological risk
2. **Healthcare engagement** — propensity to seek care (driven by behavioral and socioeconomic traits)
3. **Institutional coding practices** — heterogeneous ICD coding conventions across providers; billing incentives
4. **Operational factors** — implicit coding biases, differences between hospital and GP records

Crucially, factors 2–4 are themselves heritable (associated with genetic variants), so they produce genetic associations in [[gwas|GWAS]] that appear biologically significant but reflect systemic bias rather than disease etiology. This "circularity of bias" means EHR-based GWAS findings replicate across datasets while still being confounded (source: di-edgar-ehr-2026.pdf).

## Evidence of Bias

From the EDGAR framework applied to 9 diseases in 337K UK Biobank participants (source: di-edgar-ehr-2026.pdf):

- Raw EHR phenotypes predict clinically validated deep phenotypes poorly: macro-AUC 0.64 (Pearson's r = 0.10–0.64)
- Except diabetes (DBT, AUC 0.94) — where biochemical biomarkers (HbA1c) are reliably coded
- A single heritable "EHR-systemic-bias factor" distorts cross-disease correlations and drives spurious associations with behavioral and socioeconomic traits
- This factor generalises across EHR systems and can be removed from external GWAS summary statistics without individual-level data

Delphi-2M also identifies that biases from different healthcare sources in UK Biobank are learned by the model (source: shmatko-delphi-2m-2024.pdf), and explainability analyses highlight these as temporal artifacts rather than biology.

## The "Phenotypic Gap" in Oncogenomics

The [[project-proposal-oncogenic-aou]] specifically frames this as a "phenotypic gap" in oncogenomics (source: project-proposal-oncogenic-aou.pdf):

- ICD-10 codes are "billing wrappers" — they record diagnosis only after clinical recognition
- Pre-diagnostic symptoms are recorded in physician notes (now suppressed in AoU CDR v8 — see [[clinical-notes-aou]])
- Controls often harbour undetected sub-clinical disease, diluting case-control contrast
- One cancer ICD code covers biologically heterogeneous subtypes (e.g., metabolic-driven vs inflammatory-driven colorectal cancer)

## Approaches to Address Bias

| Approach | Method | Source |
|---|---|---|
| Recover lifetime liability from EHR | EDGAR (deep phenotype supervision) | [[di-edgar-ehr-2026]] |
| Extract signal from clinical notes | LLM phenotyping (NeMo/BioMegatron) | [[project-proposal-oncogenic-aou]] ⚠️ blocked |
| Longitudinal trajectory sub-typing | EHR sequence modelling | [[shmatko-delphi-2m-2024]], proposal |
| Phenotype imputation | AutoComplete, PIXANT | [[an-autocomplete-2023]], [[gu-pixant-2025]] |

## Related pages

- [[di-edgar-ehr-2026]]
- [[shmatko-delphi-2m-2024]]
- [[gwas]]
- [[clinical-notes-aou]]
- [[llm-phenotyping]]
- [[project-proposal-oncogenic-aou]]
- [[phenotype-imputation]]
