# Max Planck Institute for Molecular Genetics (MPIMG) — Nanocourse: Imaging

## Fluorescence Microscopy Image Analysis

**Authors:** Rana Özdoğan, Syrlene Bouabdallah, Pino D'Ambrosio, Bisma Bisma

**Institution:** Max Planck Institute for Molecular Genetics (MPIMG), Berlin — Imaging Nanocourse

Quantitative image analysis for a BRCA2 knockdown experiment using fluorescence microscopy. Images were acquired with ZEN (Zeiss) and segmentation was performed within ZEN before exporting to CSV for downstream analysis in R.

## Experiment

- **Cell line:** Human cells with BRCA2 knockdown (siRNA)
- **Treatment:** CPT (camptothecin, topoisomerase I inhibitor) vs DMSO control
- **Conditions:** WT+DMSO, WT+CPT, KD+DMSO, KD+CPT
- **Channels:** DAPI (nuclei), AF488 (actin/cell body), AF647
- **Magnification:** 10X (cell counting) and 40X (cytoplasmic area, DNA content)

## Questions

1. How many cells are in each well? (10X, DAPI nuclei counting)
2. What is the cytoplasmic area per condition? (40X, actin-defined cell boundaries)
3. Does CPT shift the DNA content distribution differently in BRCA2-KD vs WT? (DAPI intensity sum)

## Folder structure

```
data/
  raw/          ZEN CSV exports (semicolon-delimited, European decimal format)
notebooks/      R Jupyter notebooks (.ipynb, IRkernel)
figures/        PDF plots output by the notebooks
results/        summary tables and KS test outputs
```

## Requirements

R packages: `tidyverse`, `ggbeeswarm`, `gridExtra`

To run the notebooks you need an R kernel for Jupyter:

## Data files

| File                     | Content                                           | Magnification |
| ------------------------ | ------------------------------------------------- | ------------- |
| `table_10X.csv`          | DAPI nuclei segmentation, all 4 wells             | 10X           |
| `Region nucleus.csv`     | Nucleus objects with area measurements            | 40X           |
| `Region cell.csv`        | Cell objects (actin-segmented)                    | 40X           |
| `Region nucleus_new.csv` | Nucleus objects with multi-channel intensity sums | 40X           |

Raw data files are not tracked by git (see `.gitignore`). Ask the data owner for access.

## Notes

- ZEN exports have a units row on line 2 — use `read.csv2(..., skip=1)` in R
- Well naming: A2=WT+DMSO, A3=WT+CPT, B2=KD+DMSO, B3=KD+CPT
- n=1 well per condition — cell-level statistics are descriptive only (pseudo-replicates)
