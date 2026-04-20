# Research Directions: Overcoming Clinical Note Suppression in All of Us

**Summary**: Brainstorming and methodological planning for novel approaches to replace the NLP-on-clinical-notes strategy (Phase III of the project proposal) using AoU's structured data — genomics and EHR trajectories.

**Sources**: raw/project-proposal-oncogenic-aou.pdf, raw/aou-cdr-v8-data-dictionary.xlsx, raw/an-autocomplete-2023.pdf, raw/gu-pixant-2025.pdf, raw/di-edgar-ehr-2026.pdf, raw/shmatko-delphi-2m-2024.pdf, raw/zhou-saige-gene-plus-2022.pdf, raw/lee-skat-o-2012.pdf, raw/dutta-gauss-2021.pdf, raw/garg-milton-2024.pdf, raw/clarke-deeprvat-2024.pdf, raw/taleb-contig-2022.pdf, raw/bastarache-phers-2018.pdf

**Last updated**: 2026-04-20

---

## Background and Motivation

The [[project-proposal-oncogenic-aou]] Phase III is built around extracting pre-diagnostic signals and cancer subtypes from ~300,000 clinical notes via NVIDIA NeMo (BioMegatron). This phase cannot be executed because the `note` and `note_nlp` OMOP tables are **fully suppressed** in the All of Us Controlled Tier CDR v8 (see [[clinical-notes-aou]] and [[aou-cdr-v8-data-dictionary]]).

The reason clinical notes mattered was not the text itself — it was that they carry *biological signal that precedes administrative ICD coding*: pre-diagnostic symptom descriptions, positive assertions of malignancy before a formal code is assigned, and the narrative context needed to distinguish biologically distinct cancer sub-types that share the same ICD code.

The core question is: **what else in AoU's structured data carries the same pre-diagnostic biological signal, orthogonal to EHR coding behavior?**

The answer is a resource that existing [[phenotype-imputation]] methods have not fully exploited: **the genome**. Rare variant burdens in cancer driver gene sets encode true biological risk, determined at birth and completely immune to healthcare-seeking bias.

---

## Prior Work and Novelty Positioning

A literature search (April 2026) found no published work combining the specific elements proposed in Directions 1 and 3. The closest papers are catalogued below, with precise articulation of where each falls short.

### Prior work relevant to Direction 1 (Latent Case Discovery)

**[[bastarache-phers-2018]] — PheRS (Science 2018)**
The conceptual ancestor of Direction 1. Maps 1,204 Mendelian disease clinical features (HPO → ICD phecodes) into a weighted EHR risk score to identify patients with unrecognised Mendelian disease. Applied to 21,701 genotyped BioVU participants; found 18 rare variant associations.
- Gap 1: **Rules-based, not learned** — the HPO→phecode mapping is curated manually; no model is trained on EHR trajectories.
- Gap 2: **Mendelian diseases only** — single-gene, high-penetrance conditions. Not applicable to polygenic complex cancer with pathway-level burden.
- Gap 3: **No genomic supervision** — the genome is used only downstream for RVAT; PheRS itself is computed from EHR alone with no WGS training signal.

**[[garg-milton-2024]] — MILTON (Nature Genetics 2024)**
The closest published analogue. Ensemble XGBoost trained on 67 quantitative clinical biomarkers + Olink proteomics (~3k proteins) to predict disease for 3,213 ICD10 codes in UK Biobank. Flags "cryptic cases" (undiagnosed individuals with high predicted probability), augments GWAS case sets, and finds 182 gene-disease associations not reaching significance in the baseline cohort.
- Gap 1: **Clinical features predict clinical labels — supervision is circular.** MILTON's training target is the ICD diagnosis code. The model learns that biomarkers associated with a disease predict that disease — but the ICD code itself is a product of healthcare-seeking behavior, which is heritable and socially stratified. MILTON cannot distinguish a biologically at-risk person from a person who simply interacts frequently with the healthcare system.
- Gap 2: **Cross-sectional biomarkers, not longitudinal EHR trajectory.** MILTON inputs 67 time-averaged quantitative measurements. It does not model the *sequence* and *temporal ordering* of diagnoses, prescriptions, and labs over years — the pre-diagnostic trajectory that encodes biological progression.
- Gap 3: **No WGS rare variant burden.** The genome appears in MILTON only via 36 common-variant PRS features in ablations; rare variant pathway burden is not used.

**[[di-edgar-ehr-2026]] — EDGAR (medRxiv 2026)**
Deep learning framework trained on EHR code sequences to predict lifetime disease liability. Identifies and removes a heritable EHR-systemic-bias factor (healthcare utilisation) that confounds GWAS.
- Gap: EDGAR predicts disease liability supervised by **clinically validated labels** from chart review. It partially addresses EHR bias by modelling it explicitly, but still requires some participants with confirmed diagnoses to anchor the training. Direction 1 requires no clinical labels at all — the WGS burden vector is the entire supervision signal.

**[[clarke-deeprvat-2024]] — DeepRVAT (Nature Genetics 2024)**
Deep set neural network that learns a trait-agnostic gene impairment score from rare variant annotations, optimised end-to-end against phenotype labels (34 quantitative + 63 binary traits in UK Biobank WES). Yields 35% more gene-trait associations than burden/SKAT combined.
- Gap 1: **Phenotype-supervised.** DeepRVAT's gene impairment module is trained by backpropagating a phenotype prediction loss. The resulting scores are tuned to explain phenotypic variance, not to serve as phenotype-free supervision for an EHR model.
- Gap 2: **No latent case discovery.** DeepRVAT produces per-gene impairment scores for use in association tests and risk prediction — it does not identify individuals whose EHR pattern predicts high genetic burden in the absence of a diagnosis code.

**[[an-autocomplete-2023]] — AutoComplete (Nature Genetics 2023) and [[gu-pixant-2025]] — PIXANT (Nature Communications 2025)**
Phenotype imputation methods that predict missing binary phenotypes from observed ones (clinical→clinical). AutoComplete uses an autoencoder with copy-masking on 1,400+ binary UKB traits; PIXANT uses random forests on multi-phenotype sets.
- Gap: Both predict clinical phenotypes from clinical data — the supervision circularity is identical to MILTON. No genomic signal enters the training objective.

---

**Summary gap for Direction 1**: No published method uses per-individual phenotype-free WGS rare variant pathway burden scores as the *regression target* to train a model on *longitudinal EHR trajectories* for latent cancer case discovery.

---

### Prior work relevant to Direction 3 (Contrastive Genetic Sub-typing)

**[[taleb-contig-2022]] — ContIG (CVPR 2022)**
The only published work using gene-level rare variant burden scores within a contrastive learning framework. Aligns retinal fundus images with three genetic modalities (raw SNPs, polygenic risk scores, gene-level pLOF burden scores) using InfoNCE loss in UK Biobank (155,238 individuals). Positive pairs = different modalities of the same individual; negatives = same modality of different individuals.
- Gap 1: **Encodes images, not EHR trajectories.** ContIG's purpose is to improve visual representations — the image is the primary modality, and genetics are used to enrich it. Direction 3 encodes pre-diagnostic EHR sequences, which carry temporally structured clinical signal absent from fundus images.
- Gap 2: **Positive pairs are defined by individual identity, not burden similarity.** In ContIG, the image and genetic data of the *same person* are a positive pair regardless of whether their genetic profile resembles any other patient's. Direction 3 defines positive pairs as *different patients* who share similar pathway burden profiles — this is what enables within-phenotype sub-type discovery.
- Gap 3: **No sub-typing or clustering.** ContIG produces better image representations for downstream classification tasks. It does not discover sub-types within a disease.
- Gap 4: **Binary pLOF burden (0/1 per gene), not continuous weighted pathway burden.** ContIG's burden scores are binary indicators of pLOF presence. Direction 3 uses continuous GAUSS-adapted pathway-level burden vectors capturing the *magnitude* of disruption across a biologically meaningful gene set.

**[[shmatko-delphi-2m-2024]] — Delphi-2M (medRxiv 2025)**
Modified GPT-2 trained autoregressively on UK Biobank ICD code sequences, predicts 1,256 disease trajectory tokens. Provides continuous age positional encoding used as the backbone for Direction 3's EHR encoder.
- Gap: Delphi-2M is self-supervised (next-token prediction); it has no genomic supervision signal and does not distinguish cancer sub-types. Direction 3 uses its architectural idea (continuous age positional encoding, token-per-event) but replaces the autoregressive objective with supervised contrastive learning guided by WGS burden similarity.

**Multi-omics contrastive cancer sub-typing (DEDUCE, OmicsCL, DMCL, etc., 2023–2025)**
A cluster of papers applying contrastive or self-supervised learning to TCGA-style multi-omics (gene expression, DNA methylation, miRNA, CNV) for cancer sub-type discovery.
- Gap 1: **Tissue-level molecular data required.** All these methods require RNA-seq or methylation arrays from tumour biopsies — unavailable in population biobanks like AoU.
- Gap 2: **No EHR trajectories.** The input is molecular omics, not longitudinal clinical records.
- Gap 3: **No germline rare variant input.** Somatic or expression data, not germline WGS burden.

---

**Summary gap for Direction 3**: No published method uses cosine similarity of germline rare variant pathway burden vectors to define contrastive positive/negative pairs for training an EHR trajectory encoder for within-ICD cancer sub-type discovery.

---

### Consolidated novelty claims

| Claim | Status |
|---|---|
| Phenotype-free WGS burden as regression target for EHR model training | Not published |
| EHR trajectory model applied to discover latent undiagnosed cancer cases | Not published (MILTON uses cross-sectional biomarkers + clinical labels) |
| Germline rare variant burden *similarity* defining contrastive pairs | Not published (ContIG uses identity-based pairing) |
| Contrastive EHR encoder for within-ICD cancer sub-typing via WGS | Not published |
| GAUSS-adapted individual-level pathway burden (phenotype-free) | Not published |

---

## Summary of Proposed Directions

| Direction | Core idea | Key data used | Novelty |
|---|---|---|---|
| 1 | Genome-anchored latent case discovery | WGS burden + EHR | Genome as unbiased oracle for case rescue |
| 3 | Contrastive genetic sub-typing | WGS pathway burden + EHR | Genetic similarity as contrastive supervision signal |
| 4 | Wearable-anchored pre-diagnostic trajectory | Wearables + EHR | Multimodal temporal model on AoU's unique data |

**Direction 4 is noted but not fully developed**: AoU Fitbit data (see [[aou-fitbit-data]]) is available in seven BigQuery tables covering heart rate (daily + minute-level), sleep stages (daily + epoch-level), activity (daily + intraday steps), and device metadata. Participants enrolled via the WEAR Study or BYOD consent. Signals of interest include pre-diagnostic activity decline, heart rate variability trends, and sleep stage disruption — all measurable years before a cancer ICD code is assigned. A multimodal temporal model combining Fitbit + EHR trajectories would be architecturally novel in AoU specifically. The key outstanding feasibility question is **sample overlap**: how many participants have both Fitbit data and WGS. This requires a query on the Researcher Workbench before investing in design. Adherence bias (non-wear days) must also be handled via the heart rate algorithm or step compliance filter (see [[aou-fitbit-data]]).

**Directions 1 and 3 are the primary focus.** They share the same upstream computation (rare variant pathway burden scores) and can be integrated into a single pipeline.

---

## Direction 1: Genome-Anchored Latent Case Discovery

### The Key Insight

Every prior [[phenotype-imputation]] method predicts a clinical label from clinical features — this is circular. [[garg-milton-2024|MILTON]] predicts disease status from cross-sectional clinical biomarkers supervised by ICD codes; [[bastarache-phers-2018|PheRS]] scores EHR patterns against curated Mendelian disease features; [[an-autocomplete-2023|AutoComplete]] and [[gu-pixant-2025|PIXANT]] impute missing phenotypes from observed ones. [[di-edgar-ehr-2026|EDGAR]] predicts disease liability from EHR trajectory supervised by clinically validated deep phenotypes. All require either a clinical label or a curated disease definition as the training target — they cannot discover cases that the healthcare system has not yet labelled, because the labelling process is baked into the supervision signal.

The genome does. A person's rare variant burden in cancer driver genes was fixed at conception and is independent of whether they ever sought care or received an ICD code. Using the genome as supervision for an EHR-based model breaks the circularity of EHR bias.

### Method

**Step 1 — Compute per-individual pathway burden scores (input: WGS only, no phenotype)**

> **Important**: this step does NOT run SAIGE-GENE+ as an association test (which requires a phenotype). It computes raw individual-level weighted burden scores directly from the VCF:
>
> ```
> burden(i, gene g) = Σ_j  w_j × G_{i,j}
> ```
>
> where j = rare variants in gene g, G_{i,j} = individual i's allele count (0/1/2), w_j = variant weight (e.g., CADD score or 1/√MAF(1−MAF)). This is purely a count of damaging rare variants per person per gene — entirely phenotype-free. SAIGE-GENE+ uses these same individual-level scores internally as input to its association test; here we use them directly as features without ever running the association test.

Aggregate to pathway level using a **GAUSS-adapted core subset selection** ([[dutta-gauss-2021|Dutta et al. 2021, AJHG]]). For individual i and pathway k containing genes g_1, ..., g_m:

1. Sort genes in pathway k by individual i's burden score in decreasing order: b_(1) ≥ b_(2) ≥ ... ≥ b_(m)
2. Compute S_l^{(i)} = (b_(1) + b_(2) + ... + b_(l)) / √l for l = 1, ..., m
3. Assign pathway score: **v_i[pathway k] = max_l S_l^{(i)}**

```
v_i[pathway k] = max_{l ∈ {1,...,m}}  (Σ_{r=1}^{l} b_(r)) / √l
v_i ∈ R^K   (K = number of oncogenic pathways, e.g. Wnt, MMR, TGF-β, PI3K/AKT)
```

> **Why GAUSS-adapted over simple mean**: MAGMA's pathway aggregation requires GWAS summary statistics (phenotype-dependent) and a mean over all genes dilutes signal from sparse pathway activation — biologically, cancer driver pathways are typically disrupted by a small active subset of genes. GAUSS's core subset logic rewards concentrated per-person burden. The gene set membership lists (which genes belong to which pathway: MSigDB Hallmarks, KEGG cancer pathways) are still used as a lookup table — only the within-pathway aggregation function changes. All computation remains entirely phenotype-free.

**Step 2 — Train: EHR trajectory → genetic risk score**

Using confirmed cancer cases as the training set (where you have both EHR history and WGS), train a model to predict the pathway burden vector v_i from the structured EHR trajectory up to 3 years before the cancer ICD code. The model learns: "what does the EHR of someone with high MMR-pathway burden look like in the years before diagnosis?"

**Step 3 — Apply to undiagnosed participants**

Apply the trained model to all participants without a cancer ICD code. Participants whose EHR trajectories predict a high cancer pathway burden but who have no diagnosis code are the **latent cases** — biologically at-risk individuals not yet captured by administrative coding.

### Performance Measurement

This is the hardest design challenge because there is no ground truth label for sub-clinical cancer. Four complementary strategies:

**1. Temporal conversion rate (strongest)**
Among participants flagged as latent cases at time T, what fraction receive a cancer ICD code during T+1 through T+5 in the longitudinal EHR? AoU has ongoing EHR linkage — this validation requires no new data collection. Flagged participants should convert to diagnosed cases at a significantly higher rate than unflagged participants with equivalent genetic risk.

**2. ClinVar enrichment (internal consistency)**
Rank all undiagnosed participants by the model's latent-case score. In the top-K ranked individuals, compute the enrichment of known pathogenic cancer predisposition variants annotated in ClinVar (e.g., *APC*, *MLH1*, *BRCA2*). The model should concentrate known variant carriers near the top of the ranking even when they lack an ICD code. No follow-up required.

**3. Heritability delta**
Compare LDSC SNP-heritability (h²) for three phenotype definitions:
- ICD-only cases (baseline)
- ICD cases + flagged latent cases
- ICD cases + randomly added non-flagged controls (negative control)

If adding latent cases increases h² and random additions decrease it, the latent cases are genetically enriched for the trait and the model is identifying biologically real cases. This is the same benchmarking framework already in the project proposal's Phase IV — it can be reused directly.

---

## Direction 3: Contrastive Genetic Sub-typing (Primary Novel Direction)

### The Core Problem

Multiple biologically distinct cancer sub-types can share a single ICD code. For example, early-onset colorectal cancer (EOCRC) includes at least:
- **MMR-deficient (dMMR/MSI-H)**: driven by DNA mismatch repair pathway mutations; better prognosis; responds to immunotherapy
- **Wnt/APC-driven (MSS)**: driven by APC/CTNNB1 inactivation; classical adenoma-to-carcinoma sequence; does not respond to immunotherapy
- **Metabolic/inflammatory-driven**: associated with obesity, metabolic syndrome, inflammatory bowel disease trajectory

Clinical notes would have captured the pre-diagnostic narrative that distinguishes these. Without notes, standard GWAS treats all three as one phenotype — diluting all three genetic signals simultaneously.

This direction discovers these sub-types unsupervised, using genetic pathway similarity as the organising signal.

### Step 1: Construct Contrastive Pairs from Genetic Burden Similarity

#### 1a. Biological rationale for burden similarity as sub-type proxy

The core claim is: **two patients who carry rare damaging variants in the same oncogenic pathways are more likely to share the same biological cancer sub-type than two patients whose variant burden falls in different pathways.**

This holds because germline pathway disruption shapes tumour biology. A patient with rare variant burden concentrated in the MMR pathway (*MLH1*, *MSH2*, *MSH6*, *PMS2*) has a constitutional predisposition toward MMR-deficient tumours — regardless of whether a formal dMMR diagnosis was made or whether tissue was ever tested. Similarly, high burden in the Wnt/APC pathway (*APC*, *CTNNB1*, *AXIN1*) predisposes toward classical adenoma-to-carcinoma CRC. These predispositions are encoded at birth in the germline and are entirely orthogonal to the EHR coding behavior we want to transcend.

The pathway burden vector v_i (computed by GAUSS-adapted aggregation — see Direction 1 Step 1) therefore acts as a **biological fingerprint** for which oncogenic mechanism is constitutionally active in patient i.

#### 1b. Cosine similarity as the distance metric

For two patients i and j with pathway burden vectors v_i, v_j ∈ R^K:

```
sim(v_i, v_j) = (v_i · v_j) / (‖v_i‖ · ‖v_j‖)
```

Cosine similarity is preferred over Euclidean distance because:
- It is scale-invariant: a patient with two highly damaging MMR variants and a patient with four moderately damaging ones both have "high MMR burden" — cosine similarity treats them as similar; Euclidean distance would not.
- It captures the *pattern* of pathway disruption (which pathways are active), not the absolute magnitude, which can vary with sequencing depth and variant annotation completeness.

#### 1c. Pair construction rules

All pairs are constructed **within the same ICD code** (e.g., all EOCRC patients together). This is the critical constraint: without it, a patient with colorectal cancer and high MMR burden would form a positive pair with a lung cancer patient who also happens to have high MMR burden — the encoder would then learn to cluster by cancer type rather than by sub-type within colorectal cancer.

```
Positive pair  (i, j):  same ICD code  AND  sim(v_i, v_j) > τ_high
Negative pair  (i, j):  same ICD code  AND  sim(v_i, v_j) < τ_low
Discarded      (i, j):  same ICD code  AND  τ_low ≤ sim(v_i, v_j) ≤ τ_high
```

The discarded middle band represents patients who share some but not all pathway signatures — likely sub-type-ambiguous individuals, or patients whose cancer is driven primarily by somatic events not captured by germline burden. Forcing these into either class would inject noise into the contrastive signal.

#### 1d. Ancestry matching within pairs

This is a non-negotiable constraint. Germline rare variant burden differs systematically by ancestry — variants that are rare in European populations may be common in African populations, and vice versa. Without ancestry matching, cosine similarity of burden vectors can reflect shared ancestry rather than shared sub-type biology. The encoder would then learn to separate patients by ancestry, not biology.

**Implementation**: restrict each pair (i, j) to individuals within the same ancestry group (e.g., both EUR, both AFR, both AMR), defined by ancestry PCs from the AoU [[all-of-us-genomics-2024|genomics release]] (HDBSCAN-based ancestry clusters). Within-ancestry pairs are then filtered by the similarity thresholds above.

Alternatively, include the first 10 ancestry PCs as additional features in the EHR encoder (Step 2) so the model can condition on ancestry when processing EHR sequences — but this is secondary to ancestry-matched pair construction.

#### 1e. Threshold calibration

The thresholds τ_high and τ_low should be calibrated rather than set arbitrarily. Three complementary approaches:

**1. Distribution inspection**: plot the empirical distribution of all pairwise sim(v_i, v_j) within the target cancer ICD code (ancestry-matched pairs). A bimodal distribution — one peak of high-similarity pairs and another of low-similarity pairs with a trough in between — indicates genuine sub-type structure in the data and natural threshold placement. A unimodal distribution would suggest insufficient germline rare variant heterogeneity for this cancer type and is a go/no-go signal before investing in encoder training.

**2. Permutation baseline**: compute the same pairwise similarity distribution for ancestry-matched *non-cancer* controls. The similarity distribution among controls reflects background rare variant co-occurrence unrelated to cancer biology. Set τ_high at the 95th percentile of the control distribution (pairs more similar than expected by chance) and τ_low at the 5th percentile (pairs less similar than expected by chance).

**3. Known sub-type calibration (if available)**: a small fraction of EOCRC patients in AoU may have MSI/MMR status from clinical records (e.g., pathology reports coded as secondary diagnoses or procedure codes). Use these to validate: do known dMMR patients form high-similarity pairs with each other and low-similarity pairs with known MSS patients? This provides direct empirical validation of the threshold before full training.


### Step 2: Multi-modal EHR Encoder

#### 2a. Temporal scope: pre-diagnostic only

Each patient's EHR input is **strictly truncated at the first cancer ICD code assignment**. All events on or after that date are excluded. Including post-diagnostic EHR would leak sub-type information through treatment codes — immunotherapy prescriptions directly reveal dMMR status, defeating the purpose. The encoder must learn sub-type signal entirely from the pre-diagnostic trajectory.

#### 2b. Tokenization: ICD codes with continuous age encoding

Following [[shmatko-delphi-2m-2024|Delphi-2M]], each diagnosis event is represented as a single token — the top-level ICD-10 code — paired with the patient's age (in fractional years) at that event. Standard transformer positional encoding assigns integer positions (1, 2, 3, ...) to tokens, which is wrong for EHR: the same two codes occurring 6 months apart vs. 6 years apart carry very different clinical meaning. Continuous age encoding preserves this temporal structure.

Each token's position is encoded as a sinusoidal function of age:

```
PE(age) = [sin(age / 10^(2k/d)),  cos(age / 10^(2k/d))]   for k = 0, 1, ..., d/2

  age  = patient age at event, in fractional years (e.g. 24.3)
  k    = frequency index — k=0 is the fastest clock, k=d/2 is the slowest
  d    = embedding dimension (e.g. 512); larger d → more frequency pairs
```

**What this means intuitively**: the formula runs multiple sine/cosine pairs at progressively slower frequencies — think of it as multiple clocks running at different speeds. Fast-frequency pairs distinguish events that are months apart; slow-frequency pairs capture decade-scale position. Together they uniquely encode any age and preserve relative time differences: two events close in time produce similar PE vectors, two events far apart produce dissimilar ones. This lets the transformer learn patterns like "colitis appearing 7 years before cancer is different from colitis appearing 1 year before cancer" without any hard-coding.

This replaces the standard learned positional embedding entirely.

A special **[CLS] token** is prepended to every sequence. The encoder is a bidirectional transformer (BERT-style, not autoregressive like Delphi-2M); the final hidden state of [CLS] is the patient embedding z_i ∈ R^d, summarising the full pre-diagnostic trajectory.

#### 2c. Worked example: a hypothetical EOCRC patient

Consider a patient diagnosed with colorectal cancer at age 31.0. Their pre-diagnostic EHR produces the following token sequence (everything before age 31.0):

```
Position:   0        1        2        3        4        5
Token:    [CLS]    K51      K57      K92      Z12      K63
Age:        —      24.3     25.1     27.6     28.4     29.2

K51  →  Ulcerative colitis                    (age 24.3)
K57  →  Diverticular disease of intestine     (age 25.1)
K92  →  Other diseases of digestive system    (age 27.6)
Z12  →  Screening for malignant neoplasm      (age 28.4)
K63  →  Polyp of colon                        (age 29.2)
--- C18 (colorectal cancer, age 31.0) is the cutoff — excluded ---
```

The PE vectors for these tokens (d=4, two frequency pairs) illustrate how timing is encoded:

| Token | Age | Fast clock sin/cos | Slow clock sin/cos |
|---|---|---|---|
| K51 | 24.3 | −0.88, −0.47 | 0.65, −0.76 |
| K57 | 25.1 | −0.57, 0.82 | 0.59, −0.81 |
| K63 | 29.2 | −0.74, −0.67 | 0.25, −0.97 |

K51 and K57 are only 0.8 years apart — their fast-clock values already differ noticeably, so the model can detect the short gap. Their slow-clock values are nearly identical (0.65 vs 0.59), correctly reflecting that 0.8 years is negligible at a decade scale. K51 and K63 are 5 years apart — the slow clock now shows a clear difference (0.65 vs 0.25).

A late-onset patient whose colitis appeared at age 56.3 would have sin(56.3) ≈ −0.43 for K51 — a completely different fast-clock value from −0.88 at age 24.3. The same ICD code at a different life stage is treated as a distinct input.

The continuous age encoding for K51 at age 24.3 (with d = 4 for illustration):

```
PE(24.3) = [sin(24.3/1),   cos(24.3/1),   sin(24.3/10),  cos(24.3/10)]
         = [sin(24.3),     cos(24.3),     sin(2.43),     cos(2.43)  ]
         ≈ [-0.88,         -0.47,          0.65,          -0.76      ]
```

This vector is added to the K51 token embedding before being passed into the transformer. The 5-year-earlier K51 event at age 19.3 would produce a different PE vector, so the model sees the same ICD code but at a different age as a distinct input — the trajectory timing matters.

For comparison, a patient diagnosed at age 62.0 whose colitis appeared at age 56.3 would have K51 encoded at age 56.3 — a numerically distinct PE vector — signalling a late-onset inflammatory trajectory rather than a young-onset one.

#### 2d. Future extensions

The baseline encoder uses ICD codes only, following Delphi-2M. Once this foundation is validated, natural extensions include adding lab value trajectories (CBC, CEA, CRP), medication history (ATC codes), and AoU survey (PPI) responses as additional token types in the same sequence. These would provide richer sub-type signal — pre-diagnostic CEA elevation or long-term NSAID use are not captured by ICD codes alone — but introduce missing-data and vocabulary complexity that should be addressed after the core approach is shown to work.

#### 2e. Projection head

Following standard contrastive learning practice (SimCLR, SupCon), a 2-layer MLP projection head maps z_i → h_i ∈ R^{128}. The contrastive loss (Step 3) is computed on h_i; the projection head is discarded after training, and z_i is used for clustering (Step 4). This decouples the contrastive training objective from the downstream embedding geometry.

### Step 3: Contrastive Objective

#### 3a. Why supervised contrastive loss (not NT-Xent / SimCLR)

Standard self-supervised contrastive losses (NT-Xent in SimCLR, MoCo) treat exactly one other sample as the positive for each anchor — typically the same data point under a different augmentation. Here, a patient i can have *multiple* positive partners: all patients j whose pathway burden similarity sim(v_i, v_j) > τ_high. Treating only one positive per anchor would discard information and introduce false negatives (a highly similar patient treated as a negative simply because they weren't selected as the anchor's single positive).

The **supervised contrastive loss** (Khosla et al. 2020) handles multiple positives per anchor correctly:

```
L = Σ_i  (-1/|P(i)|)  Σ_{p ∈ P(i)}  log [ exp(h_i · h_p / τ) / Σ_{a ∈ A(i)} exp(h_i · h_a / τ) ]

  i    = anchor patient
  p    = one positive partner of i  (same ICD, sim(v_i, v_p) > τ_high, ancestry-matched)
  P(i) = all positive partners of i in the current batch
  A(i) = all patients in the batch except i  (positives + negatives)
  h_i  = L2-normalised projection head output for patient i  (∈ R^128)
  τ    = temperature  (low → sharp separation; high → soft gradients; see 3b)
```

The loss pulls h_i toward every positive partner simultaneously and pushes it away from all negatives. The 1/|P(i)| factor prevents anchors with many positives from dominating the gradient.

#### 3b. Temperature parameter τ

τ controls the concentration of the learned embedding space:
- **Low τ** (e.g., 0.07): the model is forced to make fine-grained distinctions; gradients are dominated by the hardest negatives (patients most similar to the anchor but labelled as negative). This encourages tight, well-separated clusters but can cause training instability if the pair labels are noisy.
- **High τ** (e.g., 0.5): softer gradients; the model spreads its attention across all negatives more uniformly. More stable training, but less discriminative embeddings.

Given that the genetic similarity labels are proxies (not ground-truth sub-type labels), starting with a moderate τ ≈ 0.2–0.3 and annealing downward during training is a reasonable strategy.

#### 3c. Batch construction

Two constraints must hold simultaneously for each training batch:

1. **Same ICD code**: all patients in a batch share the target cancer ICD code (e.g., all EOCRC). This is the critical constraint from Step 1 — the contrastive signal must distinguish sub-types within a cancer type, not cancer types from each other.

2. **Ancestry-matched**: all patients in a batch come from the same ancestry group (or ancestry PCs are included as model inputs — see Step 1d). Without this, the model may learn ancestry-driven structure in the EHR rather than sub-type biology.

Additionally, each batch must contain **at least one positive pair per anchor** to produce a non-trivial gradient. Since the fraction of high-similarity pairs after threshold filtering may be modest, batches should be sampled with a bias toward including known positive partners. A practical approach: for each batch, sample a core set of patient triplets (anchor, positive, negative) and pad to the full batch size with additional same-ICD patients.

#### 3d. Training procedure

The encoder is warm-started from Delphi-2M weights (pre-trained on UKB ICD sequences), then briefly continued on AoU EHR sequences via next-token prediction before switching to contrastive fine-tuning. This avoids training from scratch — Delphi-2M has already learned general ICD co-occurrence patterns; contrastive fine-tuning specialises the representations toward sub-type structure.

Each gradient step:
1. Sample a batch of same-ICD, ancestry-matched patients (Step 3c)
2. Encode each patient's pre-diagnostic EHR sequence → z_i
3. Project z_i → h_i ∈ R^128 via the projection head; L2-normalise h_i
4. Look up pre-computed pair labels for each anchor i
5. Compute L (Step 3a) and backpropagate through projection head and encoder

After training, discard the projection head. Use z_i directly for clustering (Step 4).

### Step 4: Sub-type Discovery

After training, embed all patients with the target cancer ICD code. Apply **HDBSCAN** clustering (preferred over k-means because: no need to pre-specify k; handles irregular cluster shapes; identifies outliers rather than forcing every point into a cluster).

The resulting clusters are data-driven biological sub-types.

### Step 5: Characterising and Validating Sub-types

**Genetic characterisation (primary)**
For each discovered cluster, which pathway burden scores are highest? This tells you the biological mechanism:
- High MMR pathway burden → dMMR/MSI-H sub-type
- High Wnt pathway burden → APC-driven CRC
- High PI3K/metabolic pathway burden → metabolic-driven CRC

The sub-type labels emerge directly from the genetic signal that supervised the clustering.

**EHR trajectory characterisation (interpretability)**
Apply SHAP values or attention weights to identify which pre-diagnostic EHR features most distinguish each cluster. These are the "physician notes" the model has reconstructed from structure:
- Cluster 1: IBD diagnoses + NSAID prescriptions 5 years prior → inflammatory trajectory
- Cluster 2: metabolic syndrome codes + BMI trajectory → metabolic trajectory
- These are testable, interpretable, and publishable as clinical findings

**Survival divergence**
Kaplan-Meier curves by cluster. dMMR colorectal cancer has better prognosis and responds to immunotherapy; MSS does not. If clusters recapitulate known prognostic differences, this is strong biological validation requiring no external data.

**Cluster-specific GWAS (closes the loop)**
Run SAIGE separately for each cluster vs. all controls. If cluster-specific GWAS hits fall in the same pathway genes that defined the cluster's genetic burden profile, the method is internally self-consistent: it discovered the phenotype and the genetic architecture simultaneously, without any external labels or clinical notes.

### What Makes This Genuinely Novel

| Prior work | Input modality encoded | Supervision/pairing signal | Cancer sub-typing? |
|---|---|---|---|
| SimCLR / MoCo (vision) | Images | Augmentation (crop, colour jitter) | No |
| Contrastive EHR models (e.g., CLOCS) | EHR | Temporal or demographic splits | No |
| [[taleb-contig-2022\|ContIG]] (CVPR 2022) | Retinal fundus images | Per-individual identity across modalities | No |
| DEDUCE / OmicsCL / DMCL (2023–2025) | RNA-seq, methylation, miRNA | Augmentation or multi-view omics | Yes — but tissue required |
| [[di-edgar-ehr-2026\|EDGAR]] (medRxiv 2026) | EHR codes | Clinically validated deep phenotype labels | No |
| [[shmatko-delphi-2m-2024\|Delphi-2M]] (medRxiv 2025) | EHR codes | Autoregressive next-token (self-supervised) | No |
| **This work (Direction 3)** | **Pre-diagnostic EHR trajectory (multi-modal)** | **Rare variant pathway burden cosine similarity** | **Yes — no tissue required** |

The specific claim to novelty: **using inter-patient cosine similarity of germline rare variant pathway burden vectors to define contrastive positive/negative pairs, training a multi-modal EHR trajectory encoder for within-ICD cancer sub-type discovery in a population biobank.** ContIG (the closest prior work) uses burden scores as an input modality with identity-based pairing — not as the pair-defining supervision signal — and encodes images, not EHR.

---

## Integration: A Unified Pipeline

Directions 1 and 3 share the same upstream computation and can be combined into a single pipeline:

```
WGS (414K)
    │
    ▼
Per-individual raw weighted burden scores per gene
    (phenotype-free: Σ_j w_j × G_{i,j} from VCF directly)
    │
    ▼
Gene set membership (MSigDB/KEGG lookup) + GAUSS-adapted core subset selection → v_i
    v_i[k] = max_l [ (b_(1)+...+b_(l)) / √l ]  for pathway k  (phenotype-free)
    │
    ├──────────────────────────────────┐
    ▼                                  ▼
Direction 1:                      Direction 3:
  v_i used as regression target     pairwise sim(v_i, v_j) defines
  → train EHR → v_i predictor       positive/negative pairs
  → apply to undiagnosed pop         → train contrastive EHR encoder
  → flag latent cases                → cluster embeddings → sub-types
    │                                  │
    └──────────────┬───────────────────┘
                   ▼
          Combined enriched case set:
          ICD-coded cases + flagged latent cases,
          sub-typed into biologically distinct groups
                   │
                   ▼
          Direction 1+3 GWAS:
          Run SAIGE with sub-type-specific case definitions
          → higher h², more specific loci, ancestry-stratified
                   │
                   ▼
          Validation:
          Temporal conversion rates (Direction 1)
          Survival analysis (Direction 3)
          Cluster-specific GWAS replication (Direction 3)
```

The combined output is a set of genetically and clinically characterised cancer sub-phenotypes — exactly what Phase III of the original proposal aimed to produce from clinical notes, but derived from the genome and structured EHR alone.

---

## Open Questions and Next Steps

1. **Pathway selection**: which gene sets to include in the burden vector? Too broad introduces noise; too narrow may miss novel pathways. Start with curated oncogenic gene sets (MSigDB Hallmarks, KEGG cancer pathways) and expand. Gene set membership is used as a lookup table; the GAUSS-adapted aggregation selects the active subset within each pathway automatically.

2. **Contrastive pair sampling**: the quality of the genetic similarity signal depends on the cancer type having sufficient rare variant heterogeneity. EOCRC is a good candidate. Validate that the pairwise burden similarity distribution is bimodal (genuinely separable subtypes) before investing in encoder training.

3. **Ancestry stratification**: pathway burden scores and EHR patterns differ by ancestry. Contrastive pairs should be matched on ancestry (or ancestry PCs included as covariates) to avoid the encoder learning ancestry rather than biology.

4. **Integration with Aims 1 and 2**: the sub-typed case definitions from Direction 3 can directly replace the ICD-only phenotypes in Aim 1 (SAIGE) and Aim 2 (TWAS). This turns the novelty into a complete proposal revision rather than an add-on.

---

## Related pages

- [[project-proposal-oncogenic-aou]]
- [[clinical-notes-aou]]
- [[aou-cdr-v8-data-dictionary]]
- [[ehr-bias-confounding]]
- [[saige]]
- [[zhou-saige-gene-plus-2022]]
- [[skat-o]]
- [[shmatko-delphi-2m-2024]]
- [[di-edgar-ehr-2026]]
- [[phenotype-imputation]]
- [[an-autocomplete-2023]]
- [[llm-phenotyping]]
- [[polygenic-risk-score]]
- [[twas]]
- [[all-of-us-genomics-2024]]
- [[gauss]]
- [[dutta-gauss-2021]]
- [[garg-milton-2024]]
- [[clarke-deeprvat-2024]]
- [[taleb-contig-2022]]
- [[bastarache-phers-2018]]
