# FAQ

## What is the actual entry point of the repository?

It depends on your goal.

- For **manuscript reproduction**, the main entry point is **`archive/`**.
- For **package/software exploration**, the main entry point is **`gvae/`**.
- For **figure recreation**, start in **`figures/`**.

See **[Entrypoints and Workflows](https://github.com/1234-Ariel-code/gvae/wiki/Entrypoints-and-Workflows)**.

---

## Why is there simulation code in the repository?

Because the real genomic datasets used in the manuscript cannot be publicly redistributed.

Simulation/demo-compatible code is included so that external users can still test and understand the workflow.

See **[Simulation vs Real-Data Pipelines](https://github.com/1234-Ariel-code/gvae/wiki/Simulation-vs-Real-Data-Pipelines)**.

---

## Why are there both gVAE and qgVAE names?

`qgVAE` reflects an earlier/internal naming convention, while `gVAE` is the manuscript-facing project name.

In most cases, they refer to the same methodological family.

See **[Naming: gVAE vs qgVAE](https://github.com/1234-Ariel-code/gvae/wiki/gVAE-vs-qgVAE)**.

---

## Why does the repo include a web app if some jobs need very large compute resources?

Because the web app and the full training pipeline serve different purposes.

The app is for:
- exploration,
- demonstration,
- lightweight interaction.

The full manuscript-scale training workflow is an HPC task for large genomic datasets.

See **[Compute Requirements](https://github.com/1234-Ariel-code/gvae/wiki/Compute-Requirements)** and **[SLURM / HPC Usage](https://github.com/1234-Ariel-code/gvae/wiki/SLURM-/-HPC-Usage)**.

---

## Why are some figure scripts in R while the model code is in Python?

This is intentional.

- Python is used for model training, analysis, and pipeline logic.
- R is used for statistical plotting and publication-quality figure generation.

See **[Figure Generation](https://github.com/1234-Ariel-code/gvae/wiki/Figure-Generation)**.

---

## Can I fully reproduce the manuscript from raw data using only this repo?

Not always directly.

Full manuscript reproduction may depend on:
- restricted-access genomic data,
- HPC resources,
- large intermediate outputs,
- disease-specific pipelines.

However, the repository is designed to make the workflow structure transparent and reproducible as far as possible.

See **[Reproducibility Guide](https://github.com/1234-Ariel-code/gvae/wiki/Reproducibility-Guide)**.

---

## Should I start with the package or the archive directory?

- Start with **`gvae/`** if you want a software/package view.
- Start with **`archive/`** if you want the paper workflow.

---

## Why are there several documentation files in the repo?

The repository evolved during active research development. The long-term intention is for the wiki to serve as the main navigation layer, while the main `README.md` remains the landing page.

---

## What should I read first?

Recommended order:

1. `README.md`
2. Wiki `Home`
3. **Repository Structure**
4. **Entrypoints and Workflows**
5. **Compute Requirements**