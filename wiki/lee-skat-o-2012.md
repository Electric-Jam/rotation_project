# Optimal Unified Approach for Rare-Variant Association Testing (SKAT-O)

**Summary**: AJHG 2012 paper (Lee et al.) proposing SKAT-O, an optimal unified rare-variant association test that adaptively combines the burden test and SKAT to maximise power regardless of the direction of variant effects, with a small-sample adjustment for case-control sequencing studies.

**Sources**: raw/lee-skat-o-2012.pdf

**Last updated**: 2026-04-19

---

## Background: Burden vs SKAT

Two main classes of rare-variant tests exist (source: lee-skat-o-2012.pdf):

- **Burden tests**: collapse rare variants in a region into a single score variable; powerful when most variants are causal and effects are in the same direction; lose power when effects are mixed or non-causal variants are numerous
- **SKAT** (Sequence Kernel Association Test): aggregates variant-level score statistics via a kernel matrix; powerful when many variants are non-causal or effects are in different directions; can lose power vs burden when most variants are causal in the same direction

Neither dominates in all scenarios.

## SKAT-O: The Unified Optimal Test

SKAT-O finds the **optimal linear combination of the burden test statistic and SKAT** by using the data to select the combination weight ρ (source: lee-skat-o-2012.pdf):

- When data support same-direction causal variants → SKAT-O behaves like a burden test
- When data support mixed or non-causal variants → SKAT-O behaves like SKAT
- The unified test belongs to an extended SKAT family and maintains power in both scenarios

This optimality is proven analytically: SKAT-O is the uniformly most powerful test within the extended SKAT family.

## Small-Sample Adjustment

Standard SKAT produces conservative type I error rates in small case-control sequencing studies (source: lee-skat-o-2012.pdf). SKAT-O includes an analytic small-sample adjustment that precisely estimates the reference null distribution by computing variance and kurtosis of score statistics, enabling proper type I error control without resampling. Validated on the NHLBI GRAND ESP acute-lung-injury exome data (88 cases).

## Application in the Project Proposal

SKAT-O is central to Aim 1 of the [[project-proposal-oncogenic-aou]], implemented through [[saige|SAIGE-GENE+]] (which runs SKAT-O tests internally). The rationale: for oncogenic phenotypes, some causal variants will increase risk while others may act as protective modifiers, making the mixed-direction scenario precisely the use case where SKAT-O outperforms burden tests. The SKAT-Common-Rare approach in the proposal further combines common-variant GWAS (via SAIGE) with SKAT-O gene-based tests to capture the full mutational spectrum.

## Related pages

- [[saige]]
- [[zhou-saige-gene-plus-2022]]
- [[gwas]]
- [[project-proposal-oncogenic-aou]]
- [[whole-genome-sequencing]]
