# Generative Health Models

**Summary**: AI models — primarily transformer-based — trained on longitudinal electronic health records to model, predict, and generate complete disease trajectories across many conditions simultaneously.

**Sources**: raw/shmatko-delphi-2m-2024.pdf

**Last updated**: 2026-04-19

---

## Concept

Generative health models treat a patient's medical history as a sequence — analogous to tokens in natural language — and learn the statistical dependencies between past diagnoses, demographics, and future disease events. Unlike single-disease prediction models, they model the full spectrum of human disease simultaneously, capturing co-morbidity patterns and temporal dynamics.

## Delphi-2M

The primary example in this wiki. Delphi-2M (**Del**phi **L**arge **P**redictive **H**ealth **I**nference, 2M = 2 million parameters) is a modified GPT-2 trained on 400,000 UK Biobank participants' health trajectories (source: shmatko-delphi-2m-2024.pdf):

- **Input**: sequence of top-level ICD-10 codes + sex, BMI, smoking/alcohol tokens, each tagged with continuous age
- **Output**: rates for all 1,256 disease tokens and death; time to next event
- **Generative**: can sample complete 20-year future trajectories from any point in a patient's life
- **Validated**: AUC 0.76 (UK Biobank), 0.67 (Denmark, zero-shot)

Key architectural modifications over GPT-2:
1. Continuous age encoding (sine/cosine) replacing discrete positional encoding
2. Exponential waiting time output head for absolute rate estimation
3. Causal continuous time masking

See [[shmatko-delphi-2m-2024]] for full details.

## Relationship to EHR Bias

Delphi-2M is trained solely on EHR-coded events, which means it learns the biases in those records along with true disease biology. [[di-edgar-ehr-2026|EDGAR]] shows that EHR phenotypes are poor proxies for true lifetime disease liability (macro-AUC ~0.64), and that Delphi-2M achieves comparable accuracy (0.76) to EDGAR's EHR-only model — suggesting both are bounded by the information ceiling of raw EHR codes. See [[ehr-bias-confounding]].

## Relevance to Project Proposal

The [[project-proposal-oncogenic-aou]] proposes using longitudinal EHR data to sub-categorise cancer trajectories. This is conceptually related to Delphi-2M's trajectory-sampling capability — but applied to All of Us EHR data rather than UK Biobank, and with the specific goal of sub-typing oncogenic pathways rather than general disease prediction.

## Related pages

- [[shmatko-delphi-2m-2024]]
- [[ehr-bias-confounding]]
- [[di-edgar-ehr-2026]]
- [[llm-phenotyping]]
- [[project-proposal-oncogenic-aou]]
- [[sudlow-uk-biobank-2015]]
