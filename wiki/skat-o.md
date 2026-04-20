# SKAT-O: Optimal Unified Rare-Variant Association Test

**Summary**: SKAT-O is a unified statistical test for rare genetic variant associations that adaptively combines the burden test and SKAT (kernel-based) to maximise power regardless of whether causal variants act in the same or different directions.

**Sources**: raw/lee-skat-o-2012.pdf, raw/zhou-saige-gene-plus-2022.pdf

**Last updated**: 2026-04-19

---

## The Burden–SKAT Tradeoff

| Test | When powerful | When underpowered |
|---|---|---|
| Burden | Most variants causal, same effect direction | Many non-causal variants, or mixed directions |
| SKAT | Mixed directions, many non-causal variants | Most variants causal in same direction |

Neither test dominates in all scenarios (source: lee-skat-o-2012.pdf).

## SKAT-O Solution

SKAT-O finds the **optimal linear combination** of burden and SKAT statistics using the data itself to select the mixing weight ρ (source: lee-skat-o-2012.pdf):

Q_SKAT-O = (1−ρ) × Q_SKAT + ρ × Q_burden

- Proven to be the uniformly most powerful test within the extended SKAT family
- When variant effects are homogeneous → behaves like burden
- When effects are mixed → behaves like SKAT
- Small-sample adjustment for case-control studies controls type I error precisely without resampling

## Implementation in Biobanks

SKAT-O is implemented in:
- **SAIGE-GENE+** (see [[zhou-saige-gene-plus-2022]]) — scales to biobank-sized WGS data with correct type I error under severe case-control imbalance
- R package `SKATpackage`

## Relevance to Oncogenomics

For oncogenic phenotypes, rare coding variants may have heterogeneous effects (some increase cancer risk, some are protective or neutral modifiers). This mixed-direction scenario is precisely where SKAT-O outperforms pure burden tests (source: lee-skat-o-2012.pdf). This is the central statistical justification for using SKAT-O in the [[project-proposal-oncogenic-aou]].

## Related pages

- [[lee-skat-o-2012]]
- [[saige]]
- [[zhou-saige-gene-plus-2022]]
- [[gwas]]
- [[whole-genome-sequencing]]
- [[project-proposal-oncogenic-aou]]
