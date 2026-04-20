# Learning Lifetime Disease Liability Reveals and Removes Genetic Confounding in EHRs (EDGAR)

**Summary**: A 2026 medRxiv preprint (Di & Cai) proposing EDGAR, a deep learning framework that recovers true lifetime disease liability from EHR codes by aligning them with clinically validated measures, and uses this to identify and remove a heritable systemic-bias factor from EHR-based GWAS.

**Sources**: raw/di-edgar-ehr-2026.pdf

**Last updated**: 2026-04-19

---

## Core Problem

EHR diagnostic codes reflect not just disease biology but also a patient's propensity to engage with the healthcare system and institutional coding practices. This creates systemic biases that are heritable (driven by behavioral and socioeconomic traits) and replicate across EHR systems, producing spurious but reproducible GWAS signals — a "circularity of bias" (source: di-edgar-ehr-2026.pdf). See [[ehr-bias-confounding]].

Raw EHR phenotypes are poor proxies for true lifetime disease liability: macro-AUC for predicting clinically validated deep phenotypes from EHR codes ranges from 0.64 (Pearson's r = 0.10–0.64), with only diabetes (DBT) achieving high consistency (AUC 0.94) (source: di-edgar-ehr-2026.pdf).

## EDGAR Framework

**EDGAR** = **EHR** **D**isease liability prediction for **G**enetic **A**rchitecture **R**ecovery.

It is a multi-layer perceptron (MLP) architecture adapted from [[an-autocomplete-2023|AutoComplete]] that takes:
- **Input**: EHR event counts (diagnosis codes from GP and hospital records), disease-relevant lab/questionnaire measures
- **Supervision**: Clinically validated deep phenotypes (diagnostic biomarkers or CIDI questionnaire responses)
- **Output**: Predicted lifetime disease liability scores for each individual

Active learning prioritizes which individuals to call back for expensive deep phenotyping, dramatically improving label efficiency (source: di-edgar-ehr-2026.pdf).

### Model performance on 9 diseases (337,129 UK Biobank participants)

| Conditions studied | EHR phenotype (macro-AUC) | EDGAR EHR-only (macro-AUC) | EDGAR + disease features (macro-AUC) |
|---|---|---|---|
| GAD, MDD, ANEM, COPD, HLDL, NAFLD, DBT, HTN, OST | 0.64 | 0.74 | 0.98 |

Delphi-2M transformer baseline (EHR sequences only) achieves comparable 0.76 to EDGAR's EHR-only model, but is trained for next-event prediction rather than liability (source: di-edgar-ehr-2026.pdf).

## EHR Systemic Bias Factor

EDGAR enables isolation of a genetic factor that accounts for systemic biases in EHR codes (source: di-edgar-ehr-2026.pdf):

- This factor distorts cross-disease correlations and drives spurious associations with behavioral/socioeconomic traits
- It generalizes across EHR systems: identified in UK Biobank EHR, it can be removed from GWAS summary statistics from a different EHR without individual-level data retraining
- Removing this factor improves specificity of EHR-based GWAS

## Key Feature Ablation Findings

Stepwise augmentation of EDGAR model inputs reveals (source: di-edgar-ehr-2026.pdf):
1. Binary diagnosis codes → macro-AUC 0.56
2. + Diagnosis counts → 0.68 (more counts = higher liability)
3. + Original GP code format (Read2/CTV3, not mapped to ICD-10) → 0.69
4. + Age at diagnosis → 0.71
5. + Target-specific loss → 0.74

## Relevance to Project Proposal

The [[project-proposal-oncogenic-aou]] shares EDGAR's core motivation: standard ICD-10 billing codes create "phenotypic noise" that buries true biological signal. However, EDGAR proposes correcting bias at the EHR-code level, while the proposal proposes rescuing signal from clinical notes via NLP — an approach that is currently blocked by [[clinical-notes-aou|clinical note suppression in AoU CDR v8]].

## Related pages

- [[ehr-bias-confounding]]
- [[generative-health-models]]
- [[an-autocomplete-2023]]
- [[shmatko-delphi-2m-2024]]
- [[gwas]]
- [[project-proposal-oncogenic-aou]]
- [[clinical-notes-aou]]
