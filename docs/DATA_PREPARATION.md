# Data Preparation Guide

## 1. Data Source

This research uses the publicly available FDA Manufacturer
and User Facility Device Experience (MAUDE) database.

Official FDA downloadable data files:

https://www.fda.gov/medical-devices/medical-device-reporting-mdr-how-report-medical-device-problems/mdr-data-files

The source research archive covers MAUDE records from
2010 through 2025, with the CS230 evaluation restricted
to breast implant product codes FTR and FWM.

MAUDE is a passive reporting database. Report counts do
not directly measure clinical incidence or device failure
rates because device exposure denominators are unavailable.

## 2. Data Access and Distribution

Raw MAUDE files are not included in this repository.

The original research workflow uses master event records,
device records, device problem information and narrative
text records.

Users must obtain the appropriate FDA source files
independently.

The original download snapshot and complete raw-file
checksums are not included in this release. Newly
downloaded MAUDE records may differ from the historical
research snapshot because records can be updated.

## 3. Local Data Organization

The CS230 notebooks use a configurable MAUDE_DATA_ROOT
environment variable.

An illustrative external data directory is:

```text
MAUDE_data/
|-- raw/
|-- processed/
|   |-- features_baseline_month_all_plus_serious_nelson4.parquet
|   `-- cs230/
|       |-- Intermediate narrative artifacts
|       |-- Aligned temporal datasets
|       |-- Model checkpoints
|       `-- Evaluation outputs
```

This is a conceptual directory layout, not a complete
raw-data ingestion specification.

The upstream notebooks retain historical relative paths
and intermediate dependencies. Review their file-loading
and file-writing cells before execution.

The external data directory should be kept separate from
the public Git repository.

## 4. Upstream Data Preparation

The following notebooks preserve the research lineage
from the preceding statistical surveillance project.

| Notebook | Primary responsibility |
|---|---|
| 01_load_maude_master.ipynb | Master event record preparation |
| 02_load_device.ipynb | Device record preparation |
| 03_load_deviceproblem.ipynb | Device-problem aggregation and baseline features |
| 10_Final_nelson_hybrid_model.ipynb | Statistical alarm and future-target construction |

These notebooks are located in `data_preparation/`.

They contain historical exploratory operations and may
require previously generated intermediate files.

Their filenames indicate the conceptual preparation
sequence, not a verified clean execution order.

The Nelson hybrid notebook also contains earlier
modeling operations from the preceding research project.
Those historical model results are not presented as
CS230 held-out model results.

## 5. Monthly Device-Problem Panel

The CS230 breast implant cohort contains:

| Metric | Value |
|---|---:|
| Monthly observations | 10,741 |
| Distinct device-problem pairs | 227 |
| Product codes | FTR, FWM |
| Sequence length | 12 months |

Each observation represents a device-problem pair in a
calendar month.

The primary temporal features are:

| Feature | Definition |
|---|---|
| n_reports | Total monthly report count |
| n_reports_serious | Monthly serious report count |
| serious_rate | Serious reports divided by total reports |
| ser_lag1 | Serious report count one month earlier |
| ser_lag2 | Serious report count two months earlier |
| tot_lag1 | Total report count one month earlier |

Zero-report months receive a zero serious-report rate.

Historical lag features refer to preceding calendar months
within the same device-problem pair.

## 6. Statistical Alarm Construction

The prediction target is derived from four upper-sided
Nelson-style rules.

For each device-problem pair, the serious-report count
is standardized using a trailing six-month historical
baseline, excluding the current observation.

The historical rolling baseline requires at least three
prior observations.

The original implementation uses population standard
deviation and an epsilon of 1e-6 in the denominator.

Let q(t) denote the standardized serious-report count.
Missing standardized values are replaced with zero
before applying the final statistical rules.

| Rule | Alarm condition |
|---|---|
| Rule 1 | Current q(t) is strictly greater than 3 |
| Rule 2 | Nine consecutive observations above zero |
| Rule 5 | At least two of the last three observations above 2 |
| Rule 6 | At least four of the last five observations above 1 |

The monthly statistical alarm is the logical OR of
these four rules.

The supervised prediction target is positive when a
statistical alarm occurs in either of the following
two calendar months.

The final upstream artifact used by CS230 is:

`features_baseline_month_all_plus_serious_nelson4.parquet`

The target-construction audit verified 10,353 observations
with complete future horizons and found no label
construction mismatches.

The 388 observations with incomplete future horizons
were excluded from that complete-horizon audit.

These statistical alarms are proxy outcomes, not
clinically confirmed device failures.

## 7. Narrative Processing

Narrative preparation is implemented in:

`notebooks/02_cs230_Narrative_Preparation.ipynb`

The narrative pipeline consists of:

1. Load and clean adverse-event narrative text.
2. Deduplicate narrative text for embedding generation.
3. Encode unique narratives using BiomedBERT.
4. Apply attention-mask-aware mean pooling.
5. Aggregate narrative embeddings at the MDR report level.
6. Aggregate report embeddings at the device-problem-month level.
7. Align monthly embeddings to the numerical temporal panel.
8. Construct a binary narrative-availability indicator.

The pretrained model is:

`microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext`

| Narrative processing metric | Value |
|---|---:|
| Cleaned narrative rows | 813,459 |
| Unique narratives embedded | 447,534 |
| Distinct MDR reports | 259,886 |
| Embedding dimension | 768 |
| Maximum token length | 256 |
| Monthly narrative embeddings | 4,428 |
| Matched monthly observations | 4,243 |
| Observations without narrative embeddings | 6,498 |

Narrative availability is equivalent to positive report
presence in the evaluated cohort.

Consequently, the availability indicator does not provide
independent semantic narrative information.

## 8. Temporal Sequence Construction

The numerical and narrative inputs are aligned into
12-month consecutive sequences.

The study uses chronological partitioning:

| Split | Prediction period | Windows | Positive windows |
|---|---|---:|---:|
| Training | Before November 2021 | 3,896 | 682 |
| Validation | January-October 2022 | 1,041 | 192 |
| Test | January 2023-October 2025 | 3,024 | 427 |

A two-month embargo separates the prediction periods
to account for the two-month prediction horizon.

Numerical normalization is fitted on training data only.

Model selection uses validation average precision.

## 9. Historical Statistical Evaluation Baseline

The historical z-score ranking comparator is distinct
from the six-month Nelson-style target construction.

It compares the current serious-report count with the
mean and population standard deviation of the preceding
12 calendar months.

The standard deviation is floored at one.

This comparator uses historical counts without future
count information.

Its retrospective construction does not establish
prospective availability of every source record.

## 10. Data Quality and Limitations

The research audits examined:

- Monthly sequence continuity.
- Duplicate device-problem-month observations.
- Historical lag consistency.
- Future-target construction.
- Narrative-to-report date alignment.
- Narrative availability and repeated text patterns.

Narrative creation and revision timestamps are not
available in the evaluated records.

Alignment to report receipt dates therefore does not
establish that all narrative text was available at the
historical prediction date.

Repeated generic narrative templates may reduce the
event-specific information captured by pooled embeddings.

See [consolidated research findings](consolidated_research_summary.json)
for the recorded evaluation results and limitations.

## 11. Distribution Boundaries

This repository intentionally excludes:

- Raw MAUDE files.
- Individual adverse-event narratives.
- Full processed temporal datasets.
- Intermediate narrative embeddings.
- Individual prediction records.
- Trained model checkpoints.

Only reviewed implementation notebooks, aggregate results,
publication figures and research metadata are distributed.

The current release does not claim complete automated
reproduction from newly downloaded raw MAUDE files.
