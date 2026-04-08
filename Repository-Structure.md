# Repository Structure

This page explains the role of the major folders in the repository.

## Top-level structure

### `gvae/`
This is the main Python package directory. It is intended to provide the software-facing implementation of the project in a more modular form.

Typical contents may include:
- model definitions,
- utility functions,
- package-level APIs,
- demo-compatible code,
- simulation-compatible code for public use.

**Important:** some code in this directory is included to support public demonstration and testing because the real genotype data used in the manuscript cannot be distributed.

### `archive/`
This is the main **manuscript experiment directory**.

It contains the real-data analysis pipeline used for the paper, including:
- training scripts,
- evaluation scripts,
- downstream analysis code,
- manuscript-specific experiment logic,
- SLURM submission scripts.

If you want to understand how the paper’s main experiments were run, this is the most important directory.

### `figures/`
This directory contains the code used to generate the main manuscript figures.

In this project, many figure-generation scripts are written in **R**, even though the model/training pipeline is mainly in **Python**.

This separation is intentional:
- Python is used for model training and analysis,
- R is used for statistical plotting and publication-quality figure assembly.

### `scripts/`
This may contain helper scripts, HPC utilities, wrappers, or additional development scripts. Some historical code may still remain here and may overlap in purpose with code under `archive/`.

### `streamlit` or app-related files
These provide a lightweight interactive interface for exploring or demonstrating parts of the project. They are **not** intended to imply that full manuscript-scale training is lightweight.

### `README.md`
The main repository landing page. This should remain the quick-start overview.

### `reproducibility.md`
A guide focused on how the manuscript experiments were reproduced.

## Conceptual separation

The repository is easiest to understand if viewed as having two layers:

### Layer 1: software/demo layer
- `gvae/`
- app/demo components
- simulation-compatible utilities

### Layer 2: manuscript/HPC layer
- `archive/`
- `figures/`
- SLURM workflows
- real-data analysis pipelines

## Recommendation for users

- If you want to **use or inspect the package**, start with `gvae/`.
- If you want to **reproduce the manuscript**, start with `archive/` and `figures/`.
- If you want to understand which scripts are the actual entry points, see **[Entrypoints and Workflows](https://github.com/1234-Ariel-code/gvae/wiki/Entrypoints-and-Workflows)**.