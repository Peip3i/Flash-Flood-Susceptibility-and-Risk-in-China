# Code for "Seasonal Mismatch Characteristics of Flash Flood Susceptibility and Risk in China"

This repository provides analysis code for the study "Seasonal Mismatch Characteristics of Flash Flood Susceptibility and Risk in China". It is a code-only public release. The required input data are not redistributed in this GitHub repository; please refer to the manuscript Availability Statement for the relevant download links and source addresses and prepare the local inputs accordingly.

## Contents

- `codes/`: Python scripts for flash flood susceptibility, flash flood risk, zonal area statistics, and risk-susceptibility mismatch processing
- `notebooks/`: random forest model development, SHAP analysis, and harmonic-mean sensitivity analysis
- `config/`: example workflow configuration
- `requirements.txt`: Python dependencies

## Workflow

The main scripts are:

```bash
python codes/01_predict_monthly_FFS.py
python codes/02_build_monthly_FFR.py
python codes/03_compute_mismatch_12m.py
python codes/04_compute_area_stats.py
python codes/05_compute_mismatch_zonal_stats.py
```

Here, FFS denotes flash flood susceptibility and FFR denotes flash flood risk. These scripts cover monthly FFS prediction, population-exposure-integrated monthly FFR construction, zonal area statistics for classified rasters, and risk-susceptibility mismatch analysis.

The repository also includes the following notebooks:

- [`01_model_building.ipynb`](notebooks/01_model_building.ipynb) covers random forest model training and performance evaluation (Fig. 2).
- [`06_shap_analysis.ipynb`](notebooks/06_shap_analysis.ipynb) explains model predictions using SHAP (Fig. 4).
- [`07_robustness_checks.ipynb`](notebooks/07_robustness_checks.ipynb) computes monthly FFS–FFR mismatch maps and area statistics for China and six geomorphic regions using the harmonic mean (Fig. S1).

The five-weight geometric-mean sensitivity analysis shown in Fig. S2 is not included in this release.

## Local execution

Keep `config/workflow.example.json` as the public template. To run the workflow locally, copy it to `config/workflow.local.json` and replace all placeholder paths with your own private local paths.

The scripts do not use `workflow.example.json` directly. They require `config/workflow.local.json` or an explicit `--config` path.

For the harmonic-mean analysis (Fig. S1), set the paths to the 12 monthly FFS climatology rasters (`FFS_MEAN_DIR`), annual population rasters (`POP_DIR`), and geomorphic region shapefile (`REGION_SHP`) in the first code cell of `07_robustness_checks.ipynb`. The `robustness_checks` section of `config/workflow.example.json` provides a template. The notebook does not read the configuration file automatically.

## Environment

This code package was tested on Windows with Python 3.10, `rasterio 1.4.3`, `fiona 1.10.1`, and `scikit-learn 1.6.1`.
