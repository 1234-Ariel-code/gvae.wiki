# SLURM / HPC Usage

This page explains how the repository uses SLURM and high-performance computing (HPC).

## Why HPC is used

The manuscript experiments in this repository involve high-dimensional genomic data. Depending on the task, workflows may require:

- large-memory compute nodes,
- long runtimes,
- multi-configuration sweeps,
- repeated disease-specific analyses,
- large intermediate files.

For this reason, many of the full manuscript-scale runs were executed through **SLURM job submission scripts**.

## Where the SLURM scripts live

Most manuscript-related SLURM job scripts are associated with the real-data experiment pipeline under:

- `archive/`

Some additional helper or HPC-related scripts may also appear elsewhere in the repository depending on development stage, but the manuscript-facing job logic is primarily tied to the `archive/` workflows.

## What the SLURM scripts typically do

These scripts are used to launch tasks such as:

- model training,
- disease-by-disease sweeps,
- hyperparameter exploration,
- downstream classification analysis,
- figure-support table generation,
- large-scale evaluation jobs.

## Why some jobs request large RAM

Some SLURM scripts in this project request substantial memory because:

- genotype matrices can be very large,
- multiple configurations may be evaluated,
- some workflows aggregate many outputs,
- downstream interpretation and figure-preparation steps can also be memory intensive.

These requirements reflect the manuscript-scale use case and should not be interpreted as required for all repository usage.

## Important distinction

### Lightweight tasks
May be run locally:
- browsing the package,
- running demos,
- using small simulation examples,
- inspecting outputs,
- reading code.

### Heavy tasks
Typically need HPC:
- full real-data training,
- broad parameter sweeps,
- large disease panels,
- full reproduction of manuscript experiments.

## Practical advice for users

Before submitting SLURM jobs, users should:

1. identify the relevant pipeline script,
2. verify the required input data exist,
3. confirm expected output locations,
4. inspect requested runtime and memory,
5. adjust resource requests for their own environment if needed.

## Why the presence of a web app is still sensible

The repository includes interactive/demo-facing components for exploration, but those are not meant to replace the HPC workflows. The app layer is mainly for:

- inspection,
- demonstration,
- exploration,
- presentation.

The full training pipeline remains an HPC-scale workflow for large datasets.

## Recommended interpretation

- **Use the app/package layer for exploration**
- **Use SLURM scripts for full-scale manuscript experiments**

## Related pages

- See **[Compute Requirements](https://github.com/1234-Ariel-code/gvae/wiki/Compute-Requirements)** for expected resource levels.
- See **[Entrypoints and Workflows](https://github.com/1234-Ariel-code/gvae/wiki/Entrypoints-and-Workflows)** for how the SLURM scripts fit into the main pipeline.
- See **[Reproducibility Guide](https://github.com/1234-Ariel-code/gvae/wiki/Reproducibility-Guide)** for manuscript reproduction context.