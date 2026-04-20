# Taleb et al. 2022 — ContIG

**Summary**: ContIG is a self-supervised multimodal contrastive learning framework that aligns retinal fundus images with genetic modalities (SNPs, polygenic risk scores, rare variant burden scores) in a shared embedding space using per-individual identity as the positive pairing signal.

**Sources**: raw/taleb-contig-2022.pdf

**Last updated**: 2026-04-19

---

## Citation

Taleb A, Kirchler M, Monti R, Lippert C. "ContIG: Self-supervised Multimodal Contrastive Learning for Medical Imaging with Genetics." *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*, 2022. arXiv: 2111.13424

## What ContIG Does

ContIG learns representations of **retinal fundus images** by aligning them with genetic data in a shared embedding space using a contrastive loss. The key design principle: different modalities of the **same individual** are treated as positive pairs; modalities from different individuals are negative pairs (source: taleb-contig-2022.pdf).

**Genetic modalities used** (three encoders):
- **Raw SNPs** (x_g1): uniformly sampled every 100th SNP across 22 chromosomes → 7,854 common variant SNPs per person
- **Polygenic risk scores** (x_g2): 481 PGS scores for a wide range of traits and diseases (from PGS Catalog)
- **Burden scores** (x_g3): binary indicators for 18,574 protein-coding genes — whether individual has ≥1 predicted loss-of-function variant (pLOF, MAF < 1%). Shape: 18,574-dimensional binary vector per person.

**Architecture**: ResNet50 image encoder + fully connected genetic encoders per modality → projection heads → shared embedding space.

**Contrastive loss** (InfoNCE, per modality pair):
```
L(v, g) = -Σ_j log [ exp(cos(z_v^j, z_g^j) / τ) / Σ_{k≠j} exp(cos(z_v^j, z_g^k) / τ) ]
```
Generalised to multiple genetic modalities: L(v, g_1, ..., g_M) = Σ_m L_cont(v, g_m).

## Key Results

Evaluated on UK Biobank, 155,238 retinal fundus images paired with genetics (source: taleb-contig-2022.pdf):

- Outperforms SimCLR, BYOL, Barlow Twins, SimSiam, NNCLR on all downstream tasks after fine-tuning:
  - Diabetic Retinopathy Detection (APTOS): best QwKappa
  - Retinal Fundus Disease Classification (RFMiD, 46 classes): best ROC-AUC
  - Cardiovascular Risk Prediction (UKB): best MSE/AUC for 6 risk factors
  - Pathological Myopia Segmentation (PALM): best Dice score
- GWAS on learned image features: recovers known image-genetics associations (e.g., optic disc traits, retinal vessel density) without supervision

## Critical Distinction from Direction 3

ContIG is the closest published work to using rare variant burden scores in a contrastive learning framework. However, it differs from Direction 3 of [[research-directions-beyond-clinical-notes]] in all key respects:

| Aspect | ContIG | Direction 3 |
|---|---|---|
| Modality being encoded | Retinal fundus images | Longitudinal pre-diagnostic EHR (ICD codes, labs, medications, surveys) |
| Genetic signal type | Binary pLOF burden (0/1 per gene) | Weighted continuous burden (GAUSS-adapted pathway score vectors) |
| Positive pair definition | Same individual across modalities | Patients with similar pathway burden profiles (cosine sim > τ_high) |
| Negative pair definition | Different individuals across modalities | Patients with dissimilar pathway burden profiles (cosine sim < τ_low) — within same ICD code |
| Cancer application | None | EOCRC sub-typing |
| Clustering | None | HDBSCAN on learned embeddings |
| Goal | Better image representations for downstream tasks | Discover biologically distinct cancer sub-types |

The specific novelty of Direction 3 that ContIG does not contain: **using inter-patient cosine similarity of rare variant pathway burden vectors to define the positive/negative contrastive structure** — i.e., burden similarity drives pair membership, not individual identity. This enables within-phenotype sub-type discovery rather than cross-modal representation learning.

## Related pages

- [[research-directions-beyond-clinical-notes]]
- [[gauss]]
- [[gwas]]
- [[polygenic-risk-score]]
- [[clarke-deeprvat-2024]]
- [[phenotype-imputation]]
