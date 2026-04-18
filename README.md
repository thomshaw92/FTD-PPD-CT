# Longitudinal CT-derived Brain Atrophy in bvFTD vs Phenocopies

Statistical analysis code for:

> **Differentiating behavioural variant frontotemporal dementia from phenocopies using longitudinal CT-derived brain atrophy**
>
> Shaw T, et al.

## Overview

This repository contains the analysis pipeline for a retrospective
proof-of-concept study investigating whether longitudinal CT data can
distinguish bvFTD-spectrum disorders from psychiatric phenocopies. The
pipeline processes volumetric data extracted from serial CT scans using
SynthSR (CT-to-synthetic-MRI synthesis) and FastSurfer (longitudinal
stream segmentation).

## Pipeline Summary

1. **Data preparation**: Load FastSurfer-derived regional volumes, verify
   eTIV consistency across sessions, filter to subjects with both timepoints
2. **ROI composites**: Compute bilateral anterior frontotemporal (aFT) and
   whole frontotemporal (wFT) volumes from Desikan-Killiany parcellations
3. **Annualised change**: Calculate eTIV-normalised annualised atrophy rates
4. **Group comparisons**: Welch t-test / Wilcoxon rank-sum with BH-FDR
   correction, Hedges' g effect sizes
5. **ANCOVA**: Age-adjusted models to account for group age differences
6. **ROC analysis**: Diagnostic performance with Youden, rule-in, and
   rule-out thresholds; optimism correction via stratified bootstrap
7. **Sensitivity analysis**: Leave-one-out assessment of influential cases

## Region Definitions

Composite frontotemporal regions (bilateral, Desikan-Killiany atlas):

| Composite | Regions |
|-----------|---------|
| Anterior Frontal (aF) | rostralmiddlefrontal, rostralanteriorcingulate, superiorfrontal, medialorbitofrontal, lateralorbitofrontal |
| Anterior Temporal (aT) | entorhinal, parahippocampal, fusiform, inferiortemporal, middletemporal, superiortemporal |
| Whole Frontal (wF) | aF regions + caudalmiddlefrontal, parsopercularis, parsorbitalis, parstriangularis, precentral, paracentral, caudalanteriorcingulate |
| Whole Temporal (wT) | aT regions + supramarginal, transversetemporal |

- **aFT** = aF + aT (11 ROIs per hemisphere)
- **wFT** = wF + wT (20 ROIs per hemisphere)

## Requirements

R (>= 4.1) with the following packages:

```r
install.packages(c(
  "dplyr", "tidyr", "readr", "lubridate",
  "effsize", "pROC", "binom",
  "ggplot2", "patchwork", "gt", "broom"
))
```

## Usage

1. Place data files in `data/` (see `data/README.md` for required format)
2. Open `analysis/ct_analysis.Rmd` in RStudio
3. Knit to HTML:

```r
rmarkdown::render("analysis/ct_analysis.Rmd")
```

Output tables (CSV) are saved to `analysis/` and figures to `figures/`.

## Data Availability

Patient data are not included in this repository. The analysis requires
three input files described in `data/README.md`. Data may be available
from the authors upon reasonable request and subject to ethics approval.

## License

MIT
