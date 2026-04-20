# Clarke et al. 2024 — DeepRVAT

**Summary**: DeepRVAT is a deep set neural network that learns a trait-agnostic gene impairment score from rare variant annotations and phenotype labels, enabling more powerful rare variant association tests and improved phenotype prediction in biobank-scale WES datasets.

**Sources**: raw/clarke-deeprvat-2024.pdf

**Last updated**: 2026-04-19

---

## Citation

Clarke B, Holtkamp E, Öztürk H, Mück M, Wahlberg M, Meyer K, Munzlinger F, Brechtmann F, Hölzlwimmer F, Lindner J, Chen Z, Gagneur J, Stegle O. "Integration of variant annotations using deep set networks boosts rare variant association testing." *Nature Genetics* 56:2271–2280, October 2024. https://doi.org/10.1038/s41588-024-01919-z

## What DeepRVAT Does

DeepRVAT is an end-to-end **genotype-to-phenotype** model with two modules (source: clarke-deeprvat-2024.pdf):

**Gene impairment module** (trait-agnostic):
- Input: per-individual rare variants in a gene + their annotations (MAF, CADD, SIFT, PolyPhen2, AlphaMissense, SpliceAI, PrimateAI, AbSplice, ENCODE/Roadmap epigenetic marks, RNA-binding propensities)
- Architecture: deep set network (permutation-invariant aggregation over variable numbers of variants) → gene impairment score per individual per gene
- Trained on a set of seed genes identified by conventional RVAT for training traits

**Phenotype module** (trait-specific):
- Input: gene impairment scores from all genes
- Output: continuous or binary trait prediction
- Learned as linear projection of impairment scores

## Key Results

Applied to 161,822 UK Biobank WES individuals (34 quantitative + 63 binary traits, MAF < 0.1%) (source: clarke-deeprvat-2024.pdf):
- 272 replicated gene–trait associations (FWER < 5%) vs. 201 for burden/SKAT combined — a 35% increase
- 88 novel associations on 63 binary traits across 469,382 UKBB individuals
- Gene impairment scores as rare-variant PRS: 3.61% greater enrichment of extreme phenotype individuals vs. common-variant PRS alone; up to 258% AUPRC improvement for extreme-value prediction
- Training time: 1× (pretrained) vs. 47× for STAAR

## Critical Distinction from Direction 1

DeepRVAT learns gene impairment scores from genotype data, but requires **phenotype labels as training supervision**. The gene impairment module is optimised to explain phenotypic variation. This means:
- Impairment scores are trait-specific (tuned to predict the training phenotype)
- Cannot be applied to undiagnosed individuals to discover latent cases without circular reasoning
- Does not identify cryptic/undiagnosed cases

Direction 1 of [[research-directions-beyond-clinical-notes]] differs fundamentally: the per-individual burden scores are computed **phenotype-free** from the VCF (Σ_j w_j × G_{i,j}, with GAUSS-adapted pathway aggregation), and then used as the *target* to train an EHR model. The genotype → phenotype direction is inverted.

DeepRVAT is the appropriate baseline for the quality of per-gene individual-level scores: Direction 1's simpler weighted burden scores are deliberately phenotype-free, accepting lower per-gene precision in exchange for the ability to supervise an EHR model without phenotype labels.

## Related pages

- [[research-directions-beyond-clinical-notes]]
- [[gauss]]
- [[dutta-gauss-2021]]
- [[saige]]
- [[skat-o]]
- [[zhou-saige-gene-plus-2022]]
- [[lee-skat-o-2012]]
- [[gwas]]
- [[taleb-contig-2022]]
- [[garg-milton-2024]]
