# Wiki Log

Append-only record of all operations.

---

## 2026-04-19 — Initial ingest

**Sources ingested:**
- `raw/sudlow-uk-biobank-2015.pdf` (renamed from `pmed.1001779.pdf`) — Sudlow et al. 2015, PLoS Medicine
- `raw/all-of-us-genomics-2024.pdf` (renamed from `s41586-023-06957-x.pdf`) — All of Us Research Program Genomics Investigators 2024, Nature

**Pages created:**
- `wiki/sudlow-uk-biobank-2015.md` — source summary for UK Biobank paper
- `wiki/all-of-us-genomics-2024.md` — source summary for All of Us genomics paper
- `wiki/prospective-cohort-study.md` — concept page
- `wiki/biobank.md` — concept page
- `wiki/gwas.md` — concept page
- `wiki/whole-genome-sequencing.md` — concept page
- `wiki/population-diversity-genomics.md` — concept page
- `wiki/open-access-research-data.md` — concept page
- `wiki/index.md` — table of contents
- `wiki/log.md` — this file

---

## 2026-04-19 — Second ingest (10 sources)

**Sources renamed and ingested:**
- `raw/shmatko-delphi-2m-2024.pdf` (from `2024.06.07.24308553v2.full.pdf`) — Shmatko et al. 2025, medRxiv
- `raw/di-edgar-ehr-2026.pdf` (from `2026.02.15.26346336v1.full.pdf`) — Di & Cai 2026, medRxiv
- `raw/kotelnikov-tabddpm-2023.pdf` (from `kotelnikov23a.pdf`) — Kotelnikov et al. 2023, ICML
- `raw/lee-skat-o-2012.pdf` (from `main.pdf`) — Lee et al. 2012, AJHG
- `raw/project-proposal-oncogenic-aou.pdf` (from `project proposal.pdf`) — user's own proposal
- `raw/gu-pixant-2025.pdf` (from `s41467-024-55496-0.pdf`) — Gu et al. 2025, Nature Communications
- `raw/zhou-saige-2018.pdf` (from `s41588-018-0184-y.pdf`) — Zhou et al. 2018, Nature Genetics
- `raw/zhou-saige-gene-plus-2022.pdf` (from `s41588-022-01178-w.pdf`) — Zhou et al. 2022, Nature Genetics
- `raw/an-autocomplete-2023.pdf` (from `s41588-023-01558-w.pdf`) — An et al. 2023, Nature Genetics
- `raw/aou-cdr-v8-data-dictionary.xlsx` (from `All of Us Controlled Tier Dataset v8 CDR Data Dictionary (C2024Q3R9).xlsx`) — All of Us data dictionary

**Source summary pages created:**
- `wiki/shmatko-delphi-2m-2024.md`
- `wiki/di-edgar-ehr-2026.md`
- `wiki/zhou-saige-2018.md`
- `wiki/zhou-saige-gene-plus-2022.md`
- `wiki/lee-skat-o-2012.md`
- `wiki/an-autocomplete-2023.md`
- `wiki/gu-pixant-2025.md`
- `wiki/kotelnikov-tabddpm-2023.md`
- `wiki/aou-cdr-v8-data-dictionary.md`
- `wiki/project-proposal-oncogenic-aou.md`

**Concept pages created:**
- `wiki/saige.md`
- `wiki/skat-o.md`
- `wiki/generative-health-models.md`
- `wiki/ehr-bias-confounding.md`
- `wiki/phenotype-imputation.md`
- `wiki/clinical-notes-aou.md`
- `wiki/llm-phenotyping.md`
- `wiki/synthetic-tabular-data.md`

**Pages updated:**
- `wiki/gwas.md` — added SAIGE, SKAT-O, EHR bias sections and links
- `wiki/all-of-us-genomics-2024.md` — added CDR v8 clinical note suppression note
- `wiki/index.md` — added all new pages

**Key finding noted:**
The `note` and `note_nlp` tables in All of Us CDR v8 are fully suppressed. The project proposal's Phase III (LLM phenotype refinement from ~300,000 clinical notes) cannot be executed in the Controlled Tier under CDR v8 as currently documented.

---

## 2026-04-19 — Lint pass

**Issues fixed:**
- Broken wiki-links in markdown table cells (4 instances in `biobank.md` and `project-proposal-oncogenic-aou.md`): rewritten to avoid `\|` escape inside links
- Stale EHR count in `all-of-us-genomics-2024.md`: annotated 287K figure as 2024-paper snapshot; noted CDR v8 figure of 393,596
- Added `[[synthetic-tabular-data]]` to related pages of `clinical-notes-aou.md` and `phenotype-imputation.md` (near-island fix)

**Concept pages created:**
- `wiki/phe-was.md` — PheWAS concept
- `wiki/omop.md` — OMOP Common Data Model
- `wiki/twas.md` — Transcriptome-Wide Association Study
- `wiki/polygenic-risk-score.md` — Polygenic Risk Score (PRS)

**Links added** to resolve new orphans and boost low-inbound pages: `phe-was` linked from `gwas`, `saige`; `omop` linked from `aou-cdr-v8-data-dictionary`; `polygenic-risk-score` linked from `gwas`, `population-diversity-genomics`; `twas` linked from `gwas`.

**Final state:** 30 pages, 0 broken links, 0 orphans.

---

## 2026-04-19 — Research brainstorming session

**Context**: User asked for novel approaches to overcome clinical note suppression in AoU CDR v8, replacing Phase III of the project proposal.

**Page created:**
- `wiki/research-directions-beyond-clinical-notes.md` — full brainstorming and methodological plan

**Key directions documented:**
1. Genome-anchored latent case discovery (genome as unbiased oracle for case rescue; performance via temporal conversion, ClinVar enrichment, heritability delta)
2. Proteomics-bridged imputation (deprioritised — Olink N ~10K too small for training; retained as validation instrument)
3. Contrastive genetic sub-typing (rare variant pathway burden as contrastive supervision signal for EHR encoder; HDBSCAN clustering; validated via proteomics, survival, cluster-specific GWAS)
4. Wearable-anchored trajectory modelling (noted, not fully developed)

**Integrated pipeline sketched**: Directions 1 and 3 share upstream SAIGE-GENE+ burden computation and can feed a unified enriched case set into Aims 1–2 of the original proposal.

---

## 2026-04-19 — GAUSS ingest and pathway aggregation update

**Source renamed and ingested:**
- `raw/dutta-gauss-2021.pdf` (from `PIIS0002929721000586.pdf`) — Dutta et al. 2021, AJHG

**Pages created:**
- `wiki/dutta-gauss-2021.md` — source summary for GAUSS paper
- `wiki/gauss.md` — concept page: original GAUSS method + adaptation for phenotype-free individual-level pathway burden

**Pages updated:**
- `wiki/research-directions-beyond-clinical-notes.md` — Step 1 of Direction 1 and Direction 3 now use GAUSS-adapted core subset aggregation instead of MAGMA mean aggregation; integrated pipeline diagram updated; GAUSS added to Related pages and Open Questions
- `wiki/index.md` — added `dutta-gauss-2021` and `gauss` entries

---

## 2026-04-20 — Related work ingest (4 papers)

**Context**: Literature search identified key prior work overlapping with Directions 1 and 3 of the research plan. Papers downloaded and ingested as related-work citations.

**Sources renamed and ingested:**
- `raw/garg-milton-2024.pdf` (from `s41588-024-01898-1.pdf`) — Garg et al. 2024, Nature Genetics
- `raw/clarke-deeprvat-2024.pdf` (from `s41588-024-01919-z.pdf`) — Clarke et al. 2024, Nature Genetics
- `raw/taleb-contig-2022.pdf` (downloaded from arXiv 2111.13424) — Taleb et al. 2022, CVPR
- `raw/bastarache-phers-2018.pdf` (from nihms959791.pdf) — Bastarache et al. 2018, Science

**Source summary pages created:**
- `wiki/garg-milton-2024.md` — MILTON: closest published analogue to Direction 1
- `wiki/clarke-deeprvat-2024.md` — DeepRVAT: phenotype-supervised rare variant impairment scores; baseline comparison for Direction 1 burden scores
- `wiki/taleb-contig-2022.md` — ContIG: closest published analogue to Direction 3 (uses burden scores in contrastive framework but per-individual identity pairs, not burden-similarity pairs)
- `wiki/bastarache-phers-2018.md` — PheRS: conceptual precursor to Direction 1 for Mendelian diseases; rules-based, not learned

**Key novelty confirmed by search:**
- No published paper uses rare variant pathway burden vectors to define contrastive positive/negative pairs for EHR encoder training (Direction 3)
- No published paper uses WGS burden scores as the regression target to train an EHR trajectory model for latent case discovery (Direction 1)
- MILTON is the primary baseline for Direction 1 (uses clinical biomarkers, not genomic supervision)
- ContIG is the primary baseline for Direction 3 (uses burden as input modality, not as pair-defining signal)

---

## 2026-04-20 — Fitbit data ingest

**Source renamed and ingested:**
- `raw/aou-fitbit-data-guide.md` (from `Resources for Using Fitbit Data.md`) — All of Us official Fitbit data documentation

**Pages created:**
- `wiki/aou-fitbit-data.md` — 7 BigQuery tables (heart rate daily+minute, sleep daily+stage, activity daily+steps, device), adherence bias preprocessing (HR algorithm, step compliance definition), heart rate zones, source unit quirks (Vibrent vs CareEvolution)

**Pages updated:**
- `wiki/research-directions-beyond-clinical-notes.md` — Direction 4 note expanded with confirmed data availability and adherence bias handling
- `wiki/aou-cdr-v8-data-dictionary.md` — wearables row now links to [[aou-fitbit-data]]

---

## 2026-04-20 — Prior work section added to research directions page

**Page updated:** `wiki/research-directions-beyond-clinical-notes.md`

Added full "Prior Work and Novelty Positioning" section before the directions summary, covering:
- Direction 1 baselines: PheRS (rules-based Mendelian, no learned EHR model), MILTON (cross-sectional biomarkers + ICD supervision, no WGS burden target), EDGAR (EHR trajectory but clinical label supervision), DeepRVAT (phenotype-supervised rare variant scores), AutoComplete/PIXANT (clinical→clinical imputation)
- Direction 3 baselines: ContIG (imaging+burden but identity pairs, not burden-similarity pairs), Delphi-2M (autoregressive EHR, no genomic supervision), multi-omics sub-typing methods (tissue-required)
- Consolidated novelty claims table (5 claims, all confirmed unpublished)

Also expanded Direction 3 novelty table to include specific papers, and updated Direction 1 Key Insight paragraph to explicitly reference MILTON, PheRS, AutoComplete, PIXANT, EDGAR.

Sources added to page header: garg-milton-2024.pdf, clarke-deeprvat-2024.pdf, taleb-contig-2022.pdf, bastarache-phers-2018.pdf.

---

## 2026-04-20 — Direction 3 Step 2 simplified with worked example

**Page updated:** `wiki/research-directions-beyond-clinical-notes.md`

Step 2 rewritten to follow Delphi-2M's encoding approach as the baseline (ICD codes + continuous age positional encoding only). Multi-modal extensions (labs, medications, surveys) moved to a "Future extensions" subsection (2d). Added concrete worked example (2c): a hypothetical EOCRC patient with 5 pre-diagnostic ICD codes, showing the token sequence, age values, and a numerical illustration of the sinusoidal PE vector for one token.

---

## 2026-04-20 — Direction 3 Steps 1–3 expanded

**Page updated:** `wiki/research-directions-beyond-clinical-notes.md`

Step 1 (1f, 1g dropped per user request). Steps 2 and 3 rewritten from stubs into full subsections:

Step 2 now covers: (2a) temporal truncation at diagnosis date and why post-diagnostic EHR must be excluded; (2b) tokenization of all five modalities with binning strategy and missing-modality handling; (2c) continuous age positional encoding formula and why integer positions are inadequate for EHR; (2d) transformer architecture details including Delphi-2M warm-start initialisation and projection head for contrastive loss decoupled from downstream embedding.

Step 3 now covers: (3a) why supervised contrastive loss (Khosla 2020) is necessary over NT-Xent — multiple positives per anchor; full loss formula on projection head outputs; (3b) temperature τ and how to set it given noisy genetic similarity labels; (3c) batch construction constraints — same ICD code AND ancestry-matched, with positive-pair-biased sampling; (3d) optional soft pair weighting by burden similarity magnitude.

---

## 2026-04-20 — Direction 3 Step 1 expanded

**Page updated:** `wiki/research-directions-beyond-clinical-notes.md`

Step 1 (Construct Contrastive Pairs) rewritten from a 4-line stub into a full subsection covering:
- 1a: Biological rationale for why germline pathway burden similarity implies cancer sub-type similarity
- 1b: Cosine similarity formula and justification over Euclidean distance (scale-invariance)
- 1c: Pair construction rules with same-ICD-code constraint explained
- 1d: Ancestry matching as a non-negotiable constraint (rare variant frequencies differ by ancestry; unmatched pairs would produce ancestry-driven clusters)
- 1e: Three threshold calibration approaches (distribution inspection for bimodality, permutation baseline vs non-cancer controls, known sub-type validation if available)
- 1f: Expected pair counts for EOCRC in AoU (~500K–2M labelled pairs after filtering — sufficient for contrastive training)
- 1g: Limitation — germline burden captures hereditary sub-types most clearly; sporadic cases may form a low-signal cluster

---

## 2026-04-20 — Lint pass (related-work ingest)

**Issues fixed:**
1. Broken link syntax in `project-proposal-oncogenic-aou.md` (lines 27, 30): `[[skat-o\|SKAT-O]]` and `[[polygenic-risk-score\|PRS]]` — removed backslash escapes
2. MAGMA/GAUSS ambiguity in `project-proposal-oncogenic-aou.md`: table and Phase I text now distinguish GAUSS (phenotype-free individual-level use) from MAGMA (association test only); `[[gauss]]` link added
3. Orphan fix: `taleb-contig-2022.md` had no inbound links — added links from `garg-milton-2024.md` and `clarke-deeprvat-2024.md`
4. Direction 4 gap: added explanatory note in `research-directions-beyond-clinical-notes.md` explaining why Direction 4 (wearables) is not fully developed

**Final state:** 37 pages, 0 broken links, 0 orphans.

---

## 2026-04-20 — RareEffect ingest

**Source renamed and ingested:**
- `raw/nam-rareeffect-2024.pdf` (from `2024.06.23.24309366v1.full.pdf`) — Nam et al. 2024, medRxiv

**Page created:**
- `wiki/nam-rareeffect-2024.md` — source summary; method overview (3-step GLMM + BLUP), functional categories, UK Biobank results, comparison table with SKAT-O/GAUSS/DeepRVAT

**Page updated:**
- `wiki/research-directions-beyond-clinical-notes.md` — Direction 1 Step 1 now notes RareEffect BLUP estimates as an alternative to annotation-based variant weights, with the phenotype-circularity constraint documented
- `wiki/index.md` — added nam-rareeffect-2024 entry

**Key overlap finding:**
RareEffect uses the same genotype matrix representation (G_{i,j} = minor allele counts) as our Direction 1 burden computation. Its BLUP variant effect sizes could replace our CADD/MAF-based weights with two improvements: directionality (signed effects) and data-driven shrinkage. The constraint: RareEffect requires a phenotype label, so weights must be derived from a proxy phenotype orthogonal to the cancer label to preserve phenotype-freedom.

---

**Key methodological change:**
The pathway aggregation step (per-individual burden vector v_i) now uses GAUSS's core subset selection logic adapted to individual genotype burden scores:

```
v_i[pathway k] = max_{l ∈ {1,...,m}}  (b_(1) + ... + b_(l)) / √l
```

This replaces the earlier MAGMA mean aggregation. Rationale: (1) MAGMA's own aggregation step requires phenotype-dependent GWAS summary statistics; (2) a mean over all pathway genes dilutes signal when only a sparse subset of genes is biologically active per individual; (3) GAUSS's maximum over cumulative sorted scores rewards concentrated burdens in a small number of highly damaged genes — consistent with how cancer driver pathways are typically disrupted. Entirely phenotype-free.
