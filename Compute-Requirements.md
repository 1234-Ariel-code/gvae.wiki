# Compute Requirements

This page clarifies the expected compute requirements for different parts of the repository.

## Important distinction

The repository includes both:

- a **lightweight exploration/demo layer**, and
- a **full manuscript-scale training pipeline**.

These do **not** have the same hardware requirements.

## 1. Lightweight usage

Examples:
- reading code,
- inspecting package structure,
- using the Streamlit/demo interface,
- running small toy/simulated examples,
- testing utility functions.

These tasks can typically be done on a standard local machine.

## 2. Moderate-scale usage

Examples:
- running limited experiments on smaller datasets,
- testing reduced configurations,
- figure generation from existing result tables.

These may run on a workstation or a modest compute node, depending on the size of the input data.

## 3. Full manuscript-scale training and evaluation

Examples:
- large genomic training runs,
- broad hyperparameter sweeps,
- multiple disease/configuration comparisons,
- full latent-space analyses on high-dimensional genotype data.

These workflows may require:

- HPC access,
- large memory nodes,
- multi-hour or multi-day runtimes,
- SLURM job submission,
- substantial storage for intermediate outputs.

Some scripts in the repository request very large memory allocations because the real datasets used in the paper are high-dimensional and certain workflows can be memory intensive.

## Why there is still a web app / demo layer

The app is intended for:
- lightweight interaction,
- exploration,
- demonstration,
- inspection of outputs.

It is **not** meant to imply that full training is lightweight or suitable for casual browser-based execution.

## Recommendation for users

Before running anything substantial, users should determine which category their intended usage falls into:

### Local machine is usually enough for:
- package inspection,
- demos,
- simulation-based examples,
- reading or lightly testing code.

### HPC is recommended for:
- real-data manuscript experiments,
- large training runs,
- configuration sweeps,
- memory-intensive downstream analyses.

## Practical advice

If you are unsure where to begin:
- start with the package/demo layer first,
- then move to the manuscript pipeline only if you need full reproduction.

For details on where those entry points are, see **[Entrypoints and Workflows](https://github.com/1234-Ariel-code/gvae/wiki/Entrypoints-and-Workflows)**.