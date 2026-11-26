# Early Detection of Medical Device Reporting Spikes Using Temporal Transformers

### Narrative Fusion and Capacity-Constrained Surveillance

Stanford CS230 — Deep Learning | Autumn 2026

![Python](https://img.shields.io/badge/Python-Research-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-orange)
![Transformer](https://img.shields.io/badge/Architecture-Transformer-blue)
![FDA MAUDE](https://img.shields.io/badge/Dataset-FDA%20MAUDE-lightgrey)
![Research](https://img.shields.io/badge/Study-Retrospective-lightgrey)

## 1. Project Overview

Post-market medical device surveillance requires investigators
to identify emerging reporting patterns across large volumes
of adverse-event reports under limited investigation capacity.

This project investigates whether temporal deep learning and
biomedical narrative representations can improve the early
identification of statistical reporting alarms.

The study integrates longitudinal reporting features,
BiomedBERT narrative embeddings, temporal Transformer
architectures, statistical baselines and capacity-constrained
investigation simulations.

The objective is to prioritize device–problem pairs that may
experience a statistical reporting alarm within the next
one or two months.

This is an independent academic research project using
public FDA MAUDE data. It is not a clinically validated
medical device safety system.

## 2. Research Questions

1. Can temporal Transformers improve the ranking of future
   statistical reporting alarms?

2. Do biomedical narrative embeddings provide incremental
   predictive value beyond numerical reporting features?

3. How does model performance translate into investigation
   outcomes under a fixed monthly review capacity?

4. Do statistical and deep learning methods identify
   complementary reporting patterns?

## 3. Key Results

| Research metric | Result |
|---|---:|
| Monthly device–problem observations | 10,741 |
| Distinct device–problem pairs | 227 |
| Unique narratives embedded | 447,534 |
| Held-out prediction windows | 3,024 |
| Held-out positive windows | 427 |
| Test prevalence | 14.12% |
| Selected Transformer test AP | 0.2707 |
| Selected Transformer test ROC-AUC | 0.6278 |
| AP relative to test prevalence | 1.92x |
| Monthly investigation precision | 37.06% |
| Unique statistical alarm events detected | 65 of 269 |

### Principal findings

- The selected numerical-plus-availability Transformer
  achieved higher global average precision than the
  evaluated historical statistical baselines.

- Correctly aligned biomedical narrative embeddings did
  not demonstrate incremental predictive value over the
  selected numerical-plus-availability architecture.

- Under a fixed investigation budget, the Transformer
  achieved higher investigation precision than the
  historical z-score baseline.

- Event-level recall was similar between the Transformer
  and historical z-score methods, despite differences
  in global ranking performance.

- Statistical and Transformer rankings identified
  complementary alarm events, motivating future
  budget-matched hybrid prioritization.

## 4. Research Architecture

![Research architecture](figures/research_architecture_pipeline.png)

The research pipeline consists of:

1. FDA MAUDE data ingestion and device–problem aggregation.
2. Monthly numerical feature engineering.
3. Nelson-style statistical alarm and target construction.
4. Biomedical narrative cleaning and embedding generation.
5. Device–problem–month narrative aggregation.
6. Temporally aligned supervised sequence construction.
7. Transformer training and modality ablation.
8. Held-out ranking and operational evaluation.

## 5. Dataset

The study uses publicly available FDA Manufacturer and User
Facility Device Experience (MAUDE) data, with a focus on
breast implant product codes FTR and FWM.

Official data source:

https://www.fda.gov/medical-devices/mandatory-reporting-requirements-manufacturers-importers-and-device-user-facilities/manufacturer-and-user-facility-device-experience-maude

### Dataset representation

Each observation represents a device–problem pair in a
calendar month.

The supervised learning task uses 12 consecutive months
of historical observations to predict whether a statistical
reporting alarm occurs during either of the next two months.

### Numerical features

| Feature | Description |
|---|---|
| `n_reports` | Monthly report count |
| `n_reports_serious` | Monthly serious report count |
| `serious_rate` | Proportion of serious reports |
| `ser_lag1` | Serious report count, one month earlier |
| `ser_lag2` | Serious report count, two months earlier |
| `tot_lag1` | Total report count, one month earlier |

### Narrative representation

Narrative text is encoded using:

`microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext`

The narrative processing pipeline uses attention-mask-aware
mean pooling, followed by aggregation at the report and
device–problem–month levels.

| Representation | Value |
|---|---:|
| Unique cleaned narratives embedded | 447,534 |
| Embedding dimension | 768 |
| Aggregated monthly narrative embeddings | 4,428 |
| Matched breast implant monthly observations | 4,243 |

Raw narratives and intermediate embeddings are not
distributed in this repository.

## 6. Mathematical Formulation

For device–problem pair \(i\), let \(x_{i,t}\) denote the
numerical feature vector observed in month \(t\).

The model receives a 12-month sequence:

\[
X_{i,t} =
[x_{i,t-11}, \ldots, x_{i,t}]
\]

Let \(s_{i,t}\) denote the binary statistical alarm
indicator derived from four upper-sided Nelson-style rules.

The prediction target is:

\[
y_{i,t} =
\mathbf{1}
\left[
s_{i,t+1}=1
\;\lor\;
s_{i,t+2}=1
\right]
\]

The selected model additionally receives a binary
narrative-availability indicator \(m_{i,t}\).

Its input representation is:

\[
u_{i,t} = [x_{i,t};m_{i,t}]
\]

The Transformer produces a probability estimate:

\[
\hat{p}_{i,t} =
\sigma\left(f_\theta(U_{i,t})\right)
\]

Model training minimizes binary cross-entropy.

Importantly, the prediction target represents a statistical
reporting alarm, not a confirmed device failure or
clinically adjudicated safety signal.

## 7. Model Architecture

The selected numerical-plus-availability Transformer uses:

| Hyperparameter | Configuration |
|---|---|
| Sequence length | 12 months |
| Input dimension | 7 |
| Hidden dimension | 32 |
| Encoder layers | 2 |
| Attention heads | 4 |
| Feed-forward dimension | 64 |
| Dropout | 0.1 |
| Positional representation | Learned |
| Optimizer | AdamW |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Batch size | 64 |
| Training objective | Binary cross-entropy |
| Trainable parameters | 18,337 |

The seven input features consist of six numerical features
and one binary narrative-availability indicator.

The selected model does not consume narrative embedding
vectors.

## 8. Experimental Design

### Temporal data partitioning

| Split | Prediction period | Windows | Positive windows |
|---|---|---:|---:|
| Training | Before November 2021 | 3,896 | 682 |
| Validation | January–October 2022 | 1,041 | 192 |
| Test | January 2023–October 2025 | 3,024 | 427 |

A two-month embargo separates the training, validation
and test prediction periods to account for the prediction
horizon.

Numerical normalization is fitted using training data only.

Model selection is based on validation average precision.

### Modality ablation

The experiments evaluate:

- Numerical-only Transformer.
- Narrative-only Transformer.
- Original gated narrative fusion.
- Residual gated narrative fusion.
- Numerical-plus-availability Transformer.
- Shuffled narrative residual fusion control.

## 9. Narrative Fusion Results

![Narrative fusion ablation](figures/narrative_fusion_modality_ablation.png)

| Model | Validation AP | Test AP |
|---|---:|---:|
| Numerical + availability | **0.4053** | **0.2707** |
| Numerical-only Transformer | 0.3989 | Unavailable |
| Shuffled residual fusion | 0.3953 | Not evaluated |
| Residual gated fusion | 0.3900 | 0.2601 |
| Original gated fusion | 0.3502 | 0.2066 |
| Narrative-only Transformer | 0.2652 | 0.1751 |

The evaluated narrative fusion architectures did not
outperform the selected numerical-plus-availability model.

The narrative availability indicator is equivalent to
positive report presence in this cohort. Consequently,
it does not constitute independent narrative information.

The unavailable numerical-only test checkpoint prevents
quantification of the incremental held-out contribution
of the availability indicator.

The shuffled narrative control is evaluated on validation
data and is not presented as a held-out test result.

These findings motivate investigation-oriented uses of
narrative intelligence rather than assuming that narrative
embeddings necessarily improve temporal prediction.

## 10. Held-Out Ranking Performance

![Global ranking comparison](figures/global_ranking_comparison.png)

| Ranking method | Average precision | ROC-AUC |
|---|---:|---:|
| Numerical + availability Transformer | **0.2707** | **0.6278** |
| Historical 12-month z-score | 0.2198 | 0.5746 |
| Serious report volume | 0.1453 | 0.5289 |
| No-skill reference | 0.1412 | 0.5000 |

The historical z-score uses the current serious report
count relative to the preceding 12 months, with a
standard-deviation floor of one.

The Transformer improves average precision by
approximately 23% relative to this statistical baseline.

These comparisons are descriptive retrospective results,
not evidence of statistical significance.

### Precision at K

![Precision at K](figures/precision_at_k_and_lift.png)

Full-period ranking demonstrates concentration of positive
prediction windows among highly ranked observations.

This retrospective ranking is distinct from the monthly
investigation policy evaluated below.

## 11. Capacity-Constrained Surveillance

A central objective of this research is to evaluate model
performance in terms of investigation outcomes rather than
classification metrics alone.

Each ranking method receives the same review budget:

- Five investigation slots per month.
- 34 held-out months.
- 170 total investigation slots.

![Operational comparison](figures/operational_baseline_comparison.png)

| Method | Investigation precision | Events detected | Event recall |
|---|---:|---:|---:|
| Transformer | **37.06%** | **65** | **24.16%** |
| Historical z-score | 32.35% | 64 | 23.79% |
| Serious report volume | 8.82% | 9 | 3.35% |
| Random prioritization | 15.28% | 29.22 | 10.86% |

Random prioritization results represent means across
1,000 monthly investigation simulations.

Investigation precision is the proportion of selected
prediction windows associated with a future statistical
reporting alarm.

Event recall measures coverage of distinct reachable
device–problem–month statistical alarm events.

The Transformer achieves approximately 2.43 times the
investigation precision of random prioritization.

However, its event recall is only marginally higher
than that of the historical z-score baseline.

## 12. Statistical and Transformer Complementarity

![Complementarity](figures/statistical_transformer_complementarity.png)

Among 269 reachable statistical alarm events:

| Detection category | Events |
|---|---:|
| Detected by both methods | 42 |
| Transformer only | 23 |
| Historical z-score only | 22 |
| Detected by neither | 182 |

The retrospective union covers 87 distinct alarm events,
but requires 273 unique investigation windows.

This union is not a budget-matched hybrid policy and
must not be interpreted as an achieved hybrid model result.

It motivates future evaluation of hybrid ranking methods
under a fixed investigation budget.

## 13. Investigation Cooldown Analysis

![Cooldown policy](figures/cooldown_policy_tradeoff.png)

A three-month cooldown policy increases the number of
distinct device–problem pairs reviewed from 57 to 78.

However, investigation precision decreases from 37.06%
to 24.71%, and event recall decreases from 24.16%
to 21.19%.

This illustrates the trade-off between investigation
diversity and repeated monitoring of high-priority pairs.

## 14. Temporal Robustness

![Yearly robustness](figures/yearly_temporal_robustness.png)

Performance varies across the held-out calendar years.

| Year | Prevalence | AP | ROC-AUC |
|---|---:|---:|---:|
| 2023 | 0.1321 | 0.2635 | 0.6521 |
| 2024 | 0.0967 | 0.1978 | 0.6300 |
| 2025 (Jan–Oct) | 0.2317 | 0.3685 | 0.5899 |

Changes in average precision must be interpreted alongside
changes in outcome prevalence.

The results motivate additional temporal robustness and
prospective validation studies.

## 15. Repository Structure

```text
maude-temporal-narrative-fusion/
|
|-- data_preparation/
|   |-- 01_load_maude_master.ipynb
|   |-- 02_load_device.ipynb
|   |-- 03_load_deviceproblem.ipynb
|   `-- 10_Final_nelson_hybrid_model.ipynb
|
|-- notebooks/
|   |-- 01_cs230_Data_Inventory.ipynb
|   `-- 02_cs230_Narrative_Preparation.ipynb
|
|-- results/
|   `-- Aggregate research evaluation tables
|
|-- figures/
|   `-- Publication figures in PDF and PNG formats
|
|-- docs/
|   |-- Research metadata
|   |-- Evaluation protocol
|   |-- Artifact provenance
|   `-- SHA-256 integrity manifests
|
`-- README.md
```

The upstream data preparation notebooks preserve the
research lineage of the statistical target construction.

They may also contain historical exploratory operations
from the preceding research workflow.

## 16. Reproducibility

The repository includes the research implementation,
aggregate evaluation tables, publication figures,
experimental metadata and artifact integrity manifests.

The original experiments used Python, PyTorch, pandas,
NumPy, scikit-learn and Hugging Face Transformers.

The CS230 notebooks support a configurable local data root:

```bash
export MAUDE_DATA_ROOT="/path/to/MAUDE_data"
```

The external data directory is expected to contain
the required raw and processed MAUDE artifacts.

Some upstream preparation notebooks retain relative
paths and historical intermediate dependencies.

A clean end-to-end execution from newly downloaded raw
MAUDE files has not been independently verified.

Model checkpoints, full processed datasets, individual
prediction records and narrative embeddings are excluded
from the initial release.

Consequently, the repository provides research transparency
and aggregate-result verification, but does not claim
fully automated raw-data-to-results reproduction.

See:

- [Data preparation guide](docs/DATA_PREPARATION.md)
- [Reproducibility guide](docs/REPRODUCIBILITY.md)
- [Research environment](docs/research_environment.json)
- [Evaluation protocol](docs/evaluation_manifest.json)
- [Consolidated findings](docs/consolidated_research_summary.json)
- [Artifact provenance](docs/ARTIFACT_PROVENANCE.md)
- [Repository integrity manifest](docs/repository_artifact_manifest.csv)

## 17. Limitations

- MAUDE is a passive adverse-event reporting database.
- Reporting counts do not provide device exposure denominators
  or clinical incidence estimates.
- Statistical reporting alarms are proxy outcomes rather
  than clinically adjudicated safety signals.
- Narrative creation and revision timestamps are unavailable.
- Retrospective narrative alignment does not establish
  prospective text availability.
- Narrative boilerplate may dilute event-specific information.
- Numerical-only held-out model results are unavailable.
- The shuffled narrative control is validation-only.
- The experiments do not establish multi-seed statistical
  significance.
- The evaluated cohort is restricted to breast implants.
- Operational investigation outcomes are retrospective
  simulations rather than measured clinical outcomes.
- The descriptive statistical–Transformer union is not
  evaluated under a matched investigation budget.

## 18. Future Work

Future research directions include:

1. Budget-matched hybrid statistical and Transformer ranking.
2. Event-specific biomedical narrative representations.
3. Narrative-assisted investigation and explanation.
4. Multi-seed and uncertainty-aware evaluation.
5. Cross-device-category generalization.
6. Prospective data availability and temporal validation.
7. Human-in-the-loop investigation workflows.

These directions provide a foundation for future
SignalIQ AI research and engineering development.

SignalIQ AI is a proposed downstream research prototype,
not a validated capability of the current experiments.

## 19. Academic Context

Developed as an independent Stanford CS230 Deep Learning
course project during Autumn 2026.

This research extends prior work on statistical surveillance
and supervised learning for early detection of medical
device reporting patterns.

The work is academic and does not represent an official
FDA or Stanford clinical surveillance system.

## 20. References

- FDA MAUDE — Manufacturer and User Facility Device Experience.
- Vaswani et al. Attention Is All You Need. 2017.
- Gu et al. Domain-Specific Language Model Pretraining for
  Biomedical Natural Language Processing.
- Loshchilov and Hutter. Decoupled Weight Decay
  Regularization. 2019.

## Disclaimer

This repository is intended for academic research and
educational purposes.

It is not intended for clinical decision-making, regulatory
signal confirmation, patient-level risk estimation or
automated medical device safety determinations.
