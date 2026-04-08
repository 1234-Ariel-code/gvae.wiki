# Entrypoints and Workflows

One of the most important clarifications for this repository is that it has more than one practical entry point depending on the user’s goal.

## 1. If your goal is to understand the manuscript experiments

The primary entry point is the **real-data experimental pipeline under `archive/`**.

This is where the manuscript-scale workflows live, including:
- model training,
- evaluation,
- downstream analyses,
- job submission scripts for HPC environments.

In other words:

> For paper reproduction, `archive/` is the main operational entry point.

## 2. If your goal is to explore the Python package

The primary entry point is the **`gvae/` package**.

This is the cleaner software-facing layer of the project, intended for:
- modular code organization,
- package-level use,
- demonstration,
- public-facing examples,
- future cleanup and generalization.

## 3. If your goal is to generate manuscript figures

Use the scripts under **`figures/`**.

These scripts are separate from the training pipeline because many of the publication figures were generated in R.

## 4. If your goal is to test functionality without real genomic data

Use the simulation/demo-compatible code under the package layer.

This exists because the real genotype datasets used in the manuscript cannot be publicly redistributed.

## Typical workflows

### Workflow A — manuscript reproduction
1. Start in `archive/`
2. Identify the relevant training / analysis script
3. Use the associated `.slurm` job script if running on HPC
4. Generate summary outputs
5. Use `figures/` to recreate final manuscript plots

### Workflow B — software/package exploration
1. Start in `gvae/`
2. Review the package structure and exposed functions
3. Run small-scale examples or demo workflows
4. Use simulation/demo data where needed

### Workflow C — figure-only reproduction
1. Start in `figures/`
2. Confirm the expected input tables/files
3. Run the corresponding R scripts
4. Export publication figures

## Important note on confusion between directories

Historically, some code evolved in parallel during development:
- package-facing code,
- paper-facing code,
- SLURM/HPC scripts,
- figure scripts,
- simulation helpers.

This wiki is meant to make those roles explicit.

## Bottom line

- **`archive/` = main real-data manuscript workflow**
- **`gvae/` = software/package-facing workflow**
- **`figures/` = manuscript figure generation**