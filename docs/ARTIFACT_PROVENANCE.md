# Research Metadata and Artifact Provenance

This directory contains metadata from the frozen CS230
research archive.

## Original research archive

- consolidated_research_summary.json records the consolidated
  research findings, evaluation tables and limitations.
- evaluation_manifest.json records the evaluation protocol.
  Its final_results_path has been changed to a
  repository-relative path.
- research_environment.json describes the original
  experimental environment.
- frozen_research_artifact_manifest.csv records the hashes
  of the original 30 frozen research artifacts.
- publication_figure_manifest.csv records the original
  publication figure hashes and dimensions.
- report_figure_selection.json records the original
  figure selection plan.

The original frozen research manifest is retained for
provenance. It is not an inventory of the public repository.

Raw MAUDE records, narrative text, intermediate embeddings,
prediction-level datasets and model checkpoints are not
included in this initial repository release.

## Repository integrity

repository_artifact_manifest.csv records SHA-256 hashes
and sizes for the staged research files and metadata.

Paths in that manifest are relative to the repository root.
The manifest excludes itself and will be regenerated after
the README, documentation and final report are added.

## Reproducibility scope

The repository preserves the research implementation,
aggregate results, evaluation protocol and publication
figures. End-to-end reproduction from raw MAUDE data has
not yet been independently verified.

The results describe retrospective prediction of
statistical reporting alarms, not confirmed clinical
device failures or prospectively validated safety signals.
