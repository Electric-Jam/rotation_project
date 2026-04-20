# Research Proposal: Enhancement of Discovering Oncogenic Inheritance via LLM-Refined Phenotyping

**Summary**: User's own research proposal to use the All of Us dataset for a multi-modal genomic study of oncogenic pathways, integrating SAIGE-based GWAS, rare variant testing (SKAT-O), transcriptomic imputation (TWAS), and LLM-driven phenotype refinement from clinical notes.

**Sources**: raw/project-proposal-oncogenic-aou.pdf

**Last updated**: 2026-04-19

---

## Subtitle

Integrating Multi-Tiered Genomic Testing, Inferred Transcriptomics, and NLP-Driven Pathway Subtyping in the All of Us Cohort.

## Background and Significance

The proposal identifies a "phenotypic gap" in current large-scale genomic research: ICD-10 billing codes (structured EHR data) are administrative rather than biological, creating three specific problems (source: project-proposal-oncogenic-aou.pdf):

1. **Diagnostic lag and under-coding**: pre-diagnostic symptoms appear in physician notes years before a formal ICD code (e.g., C18.9 for colorectal cancer) is assigned
2. **Administrative noise**: controls often harbour undiagnosed or sub-clinical disease states, diluting statistical signal
3. **Oncogenic heterogeneity**: a single cancer ICD code covers biologically distinct molecular subtypes; e.g., early-onset colorectal cancer (EOCRC) likely has distinct genetic triggers not captured by standard GWAS

## Specific Aims

| Aim | Method | Goal |
|---|---|---|
| 1: Integrated Genomic Discovery | [[saige]] + [[zhou-saige-gene-plus-2022]] ([[skat-o]]) + SKAT-Common-Rare + [[gauss]] (phenotype-free) / MAGMA (association test) | Common and rare variant identification; gene set analysis |
| 2: Functional Transcriptomic Mapping | [[twas]] (JTI or PrediXcan) | Map genetic variants to tissue-specific expression changes |
| 3: AI-Driven Phenotype Refinement | NVIDIA NeMo (BioMegatron) + longitudinal EHR | Extract clinical features from notes; rescue sub-clinical cases |
| 4: Pipeline Benchmarking | LDSC (h²) + DeLong Test (AUC-ROC) | Quantify improvement over [[polygenic-risk-score]] |

## Research Plan

### Phase I: Multimodal Genomic Engine

Using 414,830 WGS participants (source: project-proposal-oncogenic-aou.pdf):
- **SAIGE**: single-variant GWAS for common variants; handles case-control imbalance and relatedness in AoU
- **SAIGE-GENE+ (SKAT-O)**: gene-based rare variant testing; adaptively combines burden and kernel tests
- **SKAT-Common-Rare**: joint common + rare variant effect analysis per gene
- **[[gauss]]**: gene set analysis to move from individual variants to biological systems (e.g., DNA Repair pathways). For phenotype-free individual-level pathway burden (Directions 1 and 3 of [[research-directions-beyond-clinical-notes]]), use the GAUSS-adapted core subset aggregation; MAGMA requires phenotype-dependent GWAS summary statistics.

### Phase II: Functional Transcription Mapping (TWAS)

- JTI (Joint Tissue Imputation) or PrediXcan to impute tissue-specific expression levels for all 414,000 participants
- Validates whether genetic "hits" have correlating transcriptomic consequences in oncogenic tissues

### Phase III: AI-Driven Phenotype Refinement ⚠️

- **NLP Rescue**: use NVIDIA NeMo (BioMegatron) to scan physician notes for positive assertions of malignancy lacking a formal ICD code
- **Pathway Sub-typing**: use longitudinal EHR to sub-categorise identical ICD codes into biologically distinct trajectories
- **Outlier Re-evaluation**: identify participants with high genetic burden but no cancer code

> **⚠️ Critical data availability issue**: This phase assumes access to ~300,000 clinical notes in CDR v8. However, the [[aou-cdr-v8-data-dictionary]] confirms that both the `note` table (raw free-text) and `note_nlp` table are **fully suppressed and inaccessible** in the All of Us Controlled Tier CDR v8. The proposal's stated rationale — "clinical notes (CDR v8), which became available on the All of Us Researcher Workbench in February 2026" — does not match the current data dictionary. **Phase III cannot be executed as written.** See [[clinical-notes-aou]] for details and potential alternatives.

### Phase IV: Statistical Benchmarking

- **LDSC (LD Score Regression)**: measure SNP-heritability (h²) of AI-refined vs ICD-only phenotype
- **DeLong Test**: compare AUC-ROC of PRS with AI-refined vs ICD-only labels

## Feasibility: AoU 2026 Data Stack

| Data Type | N | Research Role |
|---|---|---|
| srWGS | 414,830 | SKAT-O + rare variant gene sets |
| Genotyping Array | 447,278 | Common-variant GWAS + PRS |
| Clinical Notes (Text) | ~300,000 | ⚠️ NeMo phenotype refinement — **suppressed in CDR v8** |
| EHR | 393,596 | Longitudinal sub-typing |
| Olink Proteomics | ~10,000 | Protein pathway validation |

## Expected Outcomes

1. Novel oncogenic pathway discovery via SAIGE-GENE+ (SKAT-O) and MAGMA
2. Increased statistical power and heritability through AI-refined phenotyping
3. Precision sub-typing via longitudinal EHR trajectories (e.g., metabolic-driven vs inflammatory-driven colorectal cancer)

## Related pages

- [[saige]]
- [[zhou-saige-2018]]
- [[zhou-saige-gene-plus-2022]]
- [[lee-skat-o-2012]]
- [[skat-o]]
- [[clinical-notes-aou]]
- [[aou-cdr-v8-data-dictionary]]
- [[all-of-us-genomics-2024]]
- [[llm-phenotyping]]
- [[ehr-bias-confounding]]
