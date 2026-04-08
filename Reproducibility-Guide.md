# Reproducibility Guide

This page explains how to think about reproducibility in this repository.

## Reproducibility in this project has two layers

Because this repository is based on real genomic analyses, reproducibility has to be understood in two related but distinct ways:

1. **software reproducibility**
2. **manuscript experiment reproducibility**

## 1. Software reproducibility

This refers to being able to:

- inspect the implementation,
- understand the workflow,
- run code paths that do not require restricted real data,
- execute simulations or demos,
- verify how the method is structured.

This level of reproducibility is supported through the public codebase.

## 2. Manuscript experiment reproducibility

This refers to reproducing the actual experiments reported in the paper, including:

- training on disease datasets,
- evaluation across configurations,
- downstream biological interpretation,
- figure generation.

This level of reproduction may depend on:
- data access restrictions,
- HPC availability,
- large compute resources,
- precomputed intermediate files.

## Why simulation code exists

The real genotype datasets used in the manuscript cannot be publicly redistributed. Therefore, the repository includes simulation/demo-compatible code so external users can still understand and test the workflow.

## What is the main manuscript workflow

The primary manuscript reproduction path is based on:

- `archive/` for real-data experiment logic,
- `figures/` for manuscript figure generation,
- SLURM scripts for full-scale execution on HPC.

## What users can usually reproduce directly

Users can generally reproduce:

- code structure,
- workflow logic,
- model implementation,
- simulation-based examples,
- figure generation from available intermediate outputs,
- portions of the manuscript pipeline when appropriate inputs are available.

## What may require additional access or infrastructure

Users may need access to:
- restricted genomic datasets,
- cluster resources,
- large-memory nodes,
- disease-specific intermediate outputs.

to fully recreate all manuscript-scale results from raw input to final figure.

## Best way to use this repository

### For general understanding
Start with:
- `README.md`
- this wiki
- `gvae/`

### For manuscript reproduction
Start with:
- `archive/`
- figure scripts in `figures/`
- SLURM workflows
- disease-specific outputs and summary tables

## Suggested reproducibility sequence

1. understand the repository structure,
2. identify the relevant workflow,
3. determine whether the task is simulation/demo or manuscript-scale,
4. verify compute needs,
5. run the upstream analysis,
6. generate downstream tables and figures.

## Important note

This repository is designed to be transparent about workflow structure even where exact raw-data reproduction is limited by data-sharing constraints.

## Related pages

- See **[Simulation vs Real-Data Pipelines](https://github.com/1234-Ariel-code/gvae/wiki/Simulation-vs-Real-Data-Pipelines)** for why public and manuscript workflows differ.
- See **[SLURM / HPC Usage](https://github.com/1234-Ariel-code/gvae/wiki/SLURM-HPC-Usage)** for the role of cluster execution.
- See **[Figure Generation](https://github.com/1234-Ariel-code/gvae/wiki/Figure-Generation)** for downstream manuscript figures.