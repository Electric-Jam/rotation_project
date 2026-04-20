# Learning the Natural History of Human Disease with Generative Transformers (Delphi-2M)

**Summary**: A medRxiv preprint (Shmatko et al. 2025) introducing Delphi-2M, a modified GPT-2 architecture trained on UK Biobank health records to model and generate complete lifetime disease trajectories across 1,000+ ICD-10 diseases simultaneously.

**Sources**: raw/shmatko-delphi-2m-2024.pdf

**Last updated**: 2026-04-19

---

## Overview

Delphi-2M (**Del**phi **L**arge **P**redictive **H**ealth **I**nference) is a [[generative-health-models|generative transformer model]] trained on the sequential health records of 400,000 UK Biobank participants to predict the rates of 1,256 ICD-10 disease tokens (top-level codes) and death (source: shmatko-delphi-2m-2024.pdf). Unlike single-disease prediction models, Delphi-2M models the entire disease landscape simultaneously, capturing co-morbidity clusters and temporal dependencies between diagnoses.

## Architecture

Delphi-2M extends GPT-2 with three modifications required for continuous-time health data (source: shmatko-delphi-2m-2024.pdf):

1. **Age encoding**: replaces GPT's discrete positional encoding with a continuous sine/cosine encoding of age, since ICD-10 events occur on a continuous time axis
2. **Exponential waiting time head**: adds a second output head predicting time-to-next-event using an exponential distribution, enabling absolute rate estimation
3. **Causal time masking**: resolves ties between tokens recorded at the same age without implying causal ordering

Vocabulary: 1,256 tokens = 1,000+ ICD-10 top-level disease codes + sex, BMI, smoking/alcohol indicators + "no event" padding tokens. Optimal model: 2.2M parameters (120 embedding dims, 12 layers, 12 heads).

## Training and Validation

| Dataset | N | Role |
|---|---|---|
| UK Biobank (80%) | 400,000 | Training |
| UK Biobank (20%) | 102,485 | Validation / hyperparameter tuning |
| UK Biobank (all alive Jul 2020) | 471,057 | Longitudinal testing to Jul 2022 |
| Danish national registries (age 50–80) | 1,931,630 | External testing (no fine-tuning) |

## Performance

- Predicts 97% of diagnoses (source: shmatko-delphi-2m-2024.pdf)
- AUC 0.76 (sd 0.08) for next diagnosis prediction (UK Biobank internal)
- AUC 0.73 (sd 0.08) for 1-year ahead prediction (UK Biobank)
- AUC 0.69 (sd 0.09) on Denmark (1-year gap, no fine-tuning)
- Performance comparable to existing single-disease models despite predicting 1,000+ diseases simultaneously

## Generative Capability

Because Delphi predicts absolute event rates, it can sample complete future health trajectories auto-regressively from any point in a patient's life course (source: shmatko-delphi-2m-2024.pdf). This enables:

- Estimating 20-year future disease burden for individuals or populations
- Generating synthetic health trajectories for training other AI models without using real patient data
- Interpretability: explainable AI methods reveal temporal co-morbidity clusters across disease chapters

## Limitations Noted

- Training data biases (differences in healthcare source data in UK Biobank) are learned and highlighted by the model's interpretability analysis (source: shmatko-delphi-2m-2024.pdf)
- Operates on top-level ICD-10 codes only — does not capture subclinical or undiagnosed states; this is a key gap addressed by [[llm-phenotyping]] approaches

## Relevance to Project Proposal

Delphi-2M demonstrates that EHR sequences can power generative disease models. It is cited in [[di-edgar-ehr-2026]] as a strong baseline (macro-AUC 0.76) for comparison with the EDGAR disease liability prediction framework. The [[project-proposal-oncogenic-aou]] proposes using longitudinal EHR data for sub-typing oncogenic trajectories — a related paradigm.

## Related pages

- [[generative-health-models]]
- [[ehr-bias-confounding]]
- [[di-edgar-ehr-2026]]
- [[project-proposal-oncogenic-aou]]
- [[sudlow-uk-biobank-2015]]
- [[gwas]]
