# Garg et al. 2024 — MILTON

**Summary**: MILTON (Machine Learning with phenotype associations) is an ensemble ML framework that uses 67 quantitative clinical biomarkers plus Olink proteomics (~3k proteins) to predict disease status across 3,213 ICD10 phenotypes in UK Biobank, identifying "cryptic cases" (undiagnosed individuals) that augment GWAS case sets and improve gene discovery.

**Sources**: raw/garg-milton-2024.pdf

**Last updated**: 2026-04-19

---

## Citation

Garg M, Karpinski M, Matelska D, Middleton L, Burren OS, Hu F, Wheeler E, Smith KR, Fabre MA, Mitchell J, O'Neill A, Ashley EA, Harper AR, Wang Q, Dhindsa RS, Petrovski S, Vitsios D. "Disease prediction with multi-omics and biomarkers empowers case–control genetic discoveries in the UK Biobank." *Nature Genetics* 56:1821–1831, September 2024. https://doi.org/10.1038/s41588-024-01898-1

## What MILTON Does

MILTON trains a disease-specific **ensemble XGBoost classifier** for each of 3,213 ICD10 codes. Each model learns a "disease signature" from a panel of quantitative features and predicts which unlabelled UKB participants are likely undiagnosed cases (source: garg-milton-2024.pdf).

**Features used (67 quantitative traits)**:
- 30 blood biochemistry measures (LDL, HbA1c, creatinine, cystatin C, etc.)
- 20 blood count measures (CBC)
- 4 urine assay measures
- 3 spirometry measures
- 4 body size measures (BMI, waist circumference)
- 3 blood pressure and fasting time measures
- Optionally: ~3,000 Olink plasma proteomics measurements (subset of ~49K UKB participants)

**Time models**: three variants — diagnostic (samples before diagnosis), prognostic (samples after diagnosis), and time-agnostic (all samples) — to handle the variable timing of UKB biomarker collection relative to diagnosis (source: garg-milton-2024.pdf).

## Key Results

- Median AUC ≥ 0.7 for 1,091 ICD10 codes; AUC ≥ 0.8 for 384 codes; AUC ≥ 0.9 for 121 codes (European ancestry, time-agnostic models)
- Among 1,740 ICD10 codes with minimum 30 training cases: 97.41% (1,695) showed significant enrichment of high-scoring individuals for future ICD diagnosis — validating prospective identification of cryptic cases
- Significantly outperforms disease-specific PRS on 111/151 ICD10 codes (AUC 0.71 vs 0.66)
- Adding 3k Olink proteins improved AUC for 52 phenotypes by ≥0.1, with largest gains for C90 (multiple myeloma: 0.63 → 0.85) and C61 (prostate cancer)
- Augmented case sets improved known gene–disease PheWAS signals (88 associations P < 1×10⁻⁸ improved) and found 182 gene–disease relationships not significant in baseline cohorts

## Cryptic Case Discovery and GWAS Augmentation

MILTON identifies four expanded case cohorts (L0–L3) at different probability thresholds. These augmented case sets are then used in rare-variant collapsing analyses (PheWAS on 484,230 WGS samples + 46,327 Olink samples), improving genetic discovery by boosting effective sample size and resolving phenotyping noise (source: garg-milton-2024.pdf).

Disease biomarker signatures show ancestry-specific patterns — some (type 1 diabetes, chronic renal failure) have similar top features across EUR/SAS/AFR; others (congestive heart failure) diverge substantially.

## Critical Distinctions from Direction 1 of [[research-directions-beyond-clinical-notes]]

| Feature | MILTON | Direction 1 |
|---|---|---|
| Input modality | Cross-sectional clinical biomarkers (labs, CBC, BMI, spirometry) | Longitudinal EHR trajectory (ICD sequences, medications, labs over time) |
| Training target | ICD10 binary disease label | Per-individual rare variant pathway burden vector (WGS-derived, phenotype-free) |
| Genomic role | WGS used only downstream for GWAS on augmented cohorts | WGS burden is the **supervision signal** for EHR model training |
| Supervision circularity | Yes — EHR features predict clinical labels (circular) | No — genetic burden is independent of coding behaviour |
| Method | XGBoost ensemble | Deep learning on temporal sequence |

MILTON is the closest published analogue to Direction 1 and should be cited as the primary baseline. The key advance of Direction 1 is using the genome — not a clinical label — as the training supervision signal, breaking the circularity that MILTON inherits.

## Related pages

- [[research-directions-beyond-clinical-notes]]
- [[phenotype-imputation]]
- [[ehr-bias-confounding]]
- [[gwas]]
- [[all-of-us-genomics-2024]]
- [[clarke-deeprvat-2024]]
- [[taleb-contig-2022]]
- [[bastarache-phers-2018]]
- [[polygenic-risk-score]]
