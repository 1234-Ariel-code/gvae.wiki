# gVAE Wiki

Welcome to the wiki for **gVAE: Genomic Variational Autoencoder**.

This wiki explains how the repository is organized, what the main entry points are, how to reproduce the manuscript analyses, and how the different parts of the codebase relate to one another.

## What this repository contains

This repository currently includes four main components:

1. **The user-facing Python package** (`gvae/`)  
   This is the lightweight software-facing part of the project, intended for packaging, demonstrations, and future clean modular use.

2. **The manuscript experiment pipeline** (`archive/`)  
   This contains the main real-data training, analysis, and SLURM-based experiment scripts used for the paper.

3. **Figure-generation code** (`figures/`)  
   This contains the scripts used to generate manuscript figures, mostly written in R.

4. **Simulation/demo code**  
   Because the real genotype datasets used in the manuscript cannot be publicly redistributed, the repository also includes simulation-based code for external testing and demonstration.

## Important clarification

The repository contains both:
- a **software package / demo layer**, and
- a **paper reproduction / HPC layer**.

These serve different purposes.

If you are trying to understand the manuscript experiments, the most relevant code is under **`archive/`** and the figure-generation scripts under **`figures/`**.

If you are trying to explore the project as a Python package, start with **`gvae/`**.

## Start here

- See **[Repository Structure](https://github.com/1234-Ariel-code/gvae/wiki/Repository-Structure)** for a map of the repo.
- See **[Entrypoints and Workflows](https://github.com/1234-Ariel-code/gvae/wiki/Entrypoints-and-Workflows)** to understand what to run.
- See **[Compute Requirements](https://github.com/1234-Ariel-code/gvae/wiki/Compute-Requirements)** for hardware and runtime expectations.
- See **[Simulation vs Real-Data Pipelines](https://github.com/1234-Ariel-code/gvae/wiki/Simulation-vs-Real-Data-Pipelines)** for clarification on what uses real genomic data versus simulated examples.

## Why this wiki exists

This wiki is intended to be the main navigation and documentation layer for the repository, so that users do not have to infer project structure from multiple local README files.