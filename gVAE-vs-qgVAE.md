# Naming: gVAE vs qgVAE

A recurring source of confusion in this repository is the appearance of both the names **gVAE** and **qgVAE**.

This page explains the relationship between them.

## Short answer

In this project:

- **gVAE** is the manuscript-facing name of the method,
- **qgVAE** reflects an earlier or more internal naming convention used during development.

## Why both names appear

During development, the model was often referred to as **qgVAE**, emphasizing the quantile-gated latent aggregation idea.

As the project matured, the manuscript-facing presentation adopted the broader and cleaner name:

- **gVAE = Genomic Variational Autoencoder**

This better reflects the full scope of the method as a genomic representation-learning framework.

## What users should assume

If you see `qgVAE` in code, scripts, or filenames, it usually refers to the same underlying methodological family described in the manuscript as **gVAE**.

In practice, this means that some legacy filenames, script names, variable names, or comments may still use `qgVAE`.

## Why this happened

This is common in active research codebases:
- internal naming stabilizes early,
- manuscript naming evolves later,
- scripts and outputs may preserve older names for continuity and reproducibility.

## Recommended interpretation

### Manuscript terminology
Use:
- **gVAE**

### Legacy code terminology
You may still encounter:
- `qgVAE`
- `qgvae`
- filenames or outputs using earlier naming

These should generally be interpreted as referring to the same core method unless explicitly stated otherwise.

## Future cleanup

A longer-term cleanup may further harmonize naming across the codebase. For now, the main rule is:

> **gVAE is the paper-facing name; qgVAE is a legacy/internal development name.**

## Why this page matters

This clarification helps explain why code may appear “split” or inconsistently named even when the underlying model concept is the same.

## Related pages

- See **[Repository Structure](https://github.com/1234-Ariel-code/gvae/wiki/Repository-Structure)** for how the repo is organized.
- See **[Entrypoints and Workflows](https://github.com/1234-Ariel-code/gvae/wiki/Entrypoints-and-Workflows)** for which code paths matter most for manuscript reproduction.
- See **[FAQ](https://github.com/1234-Ariel-code/gvae/wiki/FAQ)** for common interpretation questions.