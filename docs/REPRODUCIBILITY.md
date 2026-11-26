# Reproducibility Guide

## 1. Reproducibility Scope

This repository preserves the implementation and aggregate
findings of the Autumn 2026 Stanford CS230 research project.

It supports inspection of the research methodology,
experimental design, frozen results and publication figures.

It is not a fully automated raw-data-to-results pipeline.

A clean end-to-end execution in a newly provisioned
environment has not been verified.

## 2. Original Research Environment

The original research used Python 3.10.13.

The seven core experimental package versions are recorded
in `research_environment.json`.

The repository-level `requirements.txt` preserves these
versions and records supporting packages observed during
repository preparation.

Jupyter support packages are not pinned.

The requirements file is a direct-dependency specification,
not a fully resolved dependency lockfile.

## 3. Environment Setup

From the repository root, create an isolated environment.

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

These are proposed setup instructions. Successful
installation in a fresh environment has not been verified.

The original experimental package versions should not be
silently changed to resolve installation problems.

If package compatibility issues occur, record any version
changes and distinguish the resulting environment from
the frozen experimental environment.

## 4. Configure External Research Data

Set the external MAUDE data directory:

```bash
export MAUDE_DATA_ROOT="/path/to/MAUDE_data"
```

Launch Jupyter from the activated environment:

```bash
python -m jupyterlab
```

The CS230 notebooks include a portable configuration
cell that reads MAUDE_DATA_ROOT.

Some upstream notebooks retain historical relative paths
and may require manual path configuration.

See [Data Preparation Guide](DATA_PREPARATION.md).

## 5. Conceptual Execution Sequence

| Stage | Notebook |
|---|---|
| Master event preparation | data_preparation/01_load_maude_master.ipynb |
| Device preparation | data_preparation/02_load_device.ipynb |
| Monthly panel construction | data_preparation/03_load_deviceproblem.ipynb |
| Statistical target construction | data_preparation/10_Final_nelson_hybrid_model.ipynb |
| Numerical temporal modeling | notebooks/01_cs230_Data_Inventory.ipynb |
| Narrative fusion and evaluation | notebooks/02_cs230_Narrative_Preparation.ipynb |

The sequence above describes the research workflow.

It is not a guarantee that all notebooks can be executed
using Run All from a clean data directory.

Review the notebook cells and their intermediate file
dependencies before execution.

Historical exploratory cells may depend on previously
generated artifacts or non-linear execution order.

## 6. Experimental Configuration

The selected numerical-plus-availability Transformer uses:

| Configuration | Value |
|---|---|
| Random seed | 42 |
| Sequence length | 12 |
| Numerical features | 6 |
| Availability features | 1 |
| Hidden dimension | 32 |
| Encoder layers | 2 |
| Attention heads | 4 |
| Feed-forward dimension | 64 |
| Dropout | 0.1 |
| Batch size | 64 |
| Optimizer | AdamW |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Maximum training epochs | 40 |
| Early stopping patience | 7 |
| Gradient clipping norm | 1.0 |
| Training objective | Binary cross-entropy with logits |
| Model selection | Validation average precision |

The original numerical-only Transformer used a different
weight-decay setting and maximum epoch count.

Consequently, the architecture comparisons are not
strictly controlled for every training hyperparameter.

The experiments are single-run evaluations and do not
establish multi-seed statistical significance.

## 7. Hardware Considerations

The original narrative embedding generation used
Apple Silicon MPS acceleration.

Generating 447,534 unique narrative embeddings requires
substantial computation and local storage.

Different hardware, numerical kernels, pretrained model
revisions and dependency versions may affect runtime
and numerical reproducibility.

Exact bitwise reproduction across hardware platforms
is not guaranteed.

## 8. Frozen Evaluation Protocol

The evaluation protocol and recorded model-selection
decisions are documented in:

- [Evaluation manifest](evaluation_manifest.json)
- [Consolidated research summary](consolidated_research_summary.json)

The held-out prediction period is January 2023 through
October 2025.

The selected Transformer was chosen using validation
average precision.

The original numerical-only checkpoint was unavailable
for the final held-out evaluation.

The shuffled narrative control was evaluated on
validation data only.

These missing results are retained as missing rather
than replaced with post-hoc retraining.

## 9. Expected Frozen Results

| Metric | Recorded result |
|---|---:|
| Held-out prediction windows | 3,024 |
| Positive prediction windows | 427 |
| Test prevalence | 0.1412 |
| Selected Transformer AP | 0.2707 |
| Selected Transformer ROC-AUC | 0.6278 |
| Historical z-score AP | 0.2198 |
| Historical z-score ROC-AUC | 0.5746 |
| Monthly investigation slots | 5 |
| Total investigation slots | 170 |
| Transformer investigation precision | 0.3706 |
| Transformer distinct events detected | 65 |
| Reachable statistical alarm events | 269 |
| Transformer event recall | 0.2416 |

These are recorded retrospective research results.

They are not guaranteed outputs of a new training run.

## 10. Aggregate Evaluation Artifacts

The `results/` directory contains 14 frozen aggregate
evaluation tables.

They cover:

- Model comparison.
- Precision at K.
- Yearly temporal performance.
- Alert duplication and unique-pair ranking.
- Monthly investigation simulation.
- Cooldown policy analysis.
- Event-level evaluation.
- Statistical baseline comparisons.
- Random prioritization simulations.
- Statistical and Transformer complementarity.

The `figures/` directory contains nine publication
figures in both PDF and PNG formats.

These figures can be inspected without regenerating
the full research pipeline.

## 11. Verify Repository Integrity

Run the following from the repository root using Python:

```python
from pathlib import Path
import csv
import hashlib

root = Path.cwd()

manifest = (
    root / "docs" /
    "repository_artifact_manifest.csv"
)

with manifest.open(newline="", encoding="utf-8") as f:

    records = list(csv.DictReader(f))

for row in records:

    path = root / row["artifact"]

    assert path.is_file(), row["artifact"]

    assert path.stat().st_size == int(
        row["size_bytes"]
    ), row["artifact"]

    actual = hashlib.sha256(
        path.read_bytes()
    ).hexdigest()

    assert actual == row["sha256"], row["artifact"]

print("Verified repository artifacts:", len(records))
```

The repository manifest records the published artifact
inventory and excludes itself.

The original frozen research manifest is retained
separately for provenance and includes artifacts that
are not distributed in this repository.

See [Artifact Provenance](ARTIFACT_PROVENANCE.md).

## 12. Notebook Preparation

The public notebook copies have been prepared by:

- Clearing saved execution outputs.
- Resetting execution counters.
- Removing identified machine-specific absolute paths.
- Adding portable CS230 data-root configuration.
- Removing appended administrative audit cells.
- Replacing historical package installation commands
  with non-executing comments.

The original research notebooks remain unchanged.

Static parsing checks passed for the staged notebook
Python sources after excluding notebook magic and
shell-command lines.

These checks do not establish runtime correctness.

## 13. Known Reproducibility Limitations

The repository does not include:

- The complete historical raw-data snapshot.
- Full intermediate processed datasets.
- Individual narrative records and embeddings.
- Trained model checkpoints.
- A complete transitive dependency lockfile.
- A verified clean-environment execution record.

Some upstream notebook cells retain exploratory
dependencies and historical execution assumptions.

A future engineering release should provide a formal
data schema, deterministic ingestion scripts, pinned
model revisions, pipeline orchestration and automated
reproduction tests.

## 14. Research Interpretation

The study predicts statistical reporting alarms rather
than clinically confirmed medical device safety signals.

Narrative creation and revision timestamps are unavailable,
limiting claims about prospective narrative availability.

Operational evaluation represents retrospective simulation
under a fixed investigation budget.

The descriptive union of statistical and Transformer
alerts is not a budget-matched hybrid policy.

This repository is intended for research and educational
use, not clinical or regulatory decision-making.
