# Simulation vs Real-Data Pipelines

A common source of confusion in this repository is the presence of both simulation-related code and real-data manuscript code.

This page explains why both exist.

## Why simulation code is present

The real genotype datasets used in the manuscript cannot be publicly redistributed.

For that reason, the repository includes simulation-compatible or lightweight demo code so that external users can still:
- understand the workflow,
- test the code structure,
- run examples,
- evaluate the software behavior without access to restricted human genomic data.

## Why this can look confusing

If a user enters the repository through the package layer alone, simulation-related code can appear to be part of the main manuscript workflow.

That is not the intended interpretation.

## Correct interpretation

### Simulation/demo code
This is included for:
- public usability,
- demonstration,
- external testing,
- examples when real data are unavailable.

### Real-data manuscript code
This is the code path used for the paper’s actual experiments.

That workflow is mainly represented in:
- `archive/`
- SLURM job scripts
- figure-generation scripts under `figures/`

## What users should assume

If you are looking at:
- public demo-style data generation,
- simplified examples,
- lightweight data utilities,

you are likely in the **simulation/demo layer**.

If you are looking at:
- disease-specific runs,
- manuscript figure pipelines,
- HPC scripts,
- large-scale experimental outputs,

you are likely in the **real-data manuscript layer**.

## Why this distinction matters

This distinction affects:
- what the real entry point is,
- what compute is required,
- whether the results correspond directly to the manuscript,
- whether the code is meant for public demonstration or full reproduction.

## Bottom line

The repository contains both:
- a **public-facing simulation/demo path**, and
- a **restricted-data manuscript reproduction path**.

This is a practical compromise to make the repository usable even when the underlying real genomic datasets cannot be shared.