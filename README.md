
# Interpretable Machine Learning-Guided Design of Magnesium-Based Hydrides for Hydrogen Storage

## Overview

This repository contains the curated experimental datasets associated with our research on the machine learning-guided design of Mg-based hydrogen storage materials.

The objective of this work is to develop an interpretable machine learning framework for predicting two essential hydrogen storage properties:

- Hydrogenation enthalpy (kJ/mol H₂)
- Gravimetric hydrogen storage capacity (wt%)

The proposed framework combines machine learning, feature importance stability analysis, SHAP interpretation, and multi-objective Pareto optimization to identify promising Mg-based alloy compositions.

## Experimental Datasets

The experimental datasets were constructed from the Hydpark database and an extensive survey of the scientific literature.

| Dataset | Number of samples | Target property |
|---|---:|---|
| Hydrogenation_enthalpy.csv | 231 | Hydrogenation enthalpy (kJ/mol H₂) |
| Gravimetric_capacity.csv | 320 | Gravimetric hydrogen storage capacity (wt%) |

The gravimetric capacity dataset also includes the corresponding hydrogen absorption temperatures (K).

Both datasets provide the corresponding publication titles and DOIs to ensure data traceability and reproducibility.

## Machine Learning Methodology

The proposed framework includes:

- Composition-based feature generation using Matminer.
- Machine learning models: CatBoost, XGBoost, and Random Forest.
- Repeated alloy-family-disjoint nested cross-validation.
- Hyperparameter optimization using Optuna.
- Feature importance stability analysis.
- SHAP dependence analysis.
- Sigmoid fitting and bootstrap estimation of inflection points.
- Applicability domain assessment.
- Multi-objective Pareto optimization.

## Model Performance

CatBoost achieved the best mean predictive performance for both target properties under repeated alloy-family-disjoint nested cross-validation.

| Target property | MAE | R² |
|---|---:|---:|
| Hydrogenation enthalpy | 6.32 ± 0.29 kJ/mol H₂ | 0.8015 ± 0.0133 |
| Gravimetric capacity | 0.60 ± 0.04 wt% | 0.7596 ± 0.0384 |

The reported values correspond to the mean and standard deviation across 10 repetitions.

## Research Objectives

- Predict hydrogenation enthalpy and gravimetric hydrogen capacity.
- Identify the most consistently influential material descriptors.
- Investigate composition–property relationships.
- Reduce extrapolation risks through applicability domain assessment.
- Identify promising compositions that balance hydrogen storage capacity and thermodynamic stability.

## Limitations

The predicted properties of hypothetical compositions represent machine learning estimates rather than experimentally validated results. Further theoretical and experimental investigations are required to establish their phase stability and hydrogen storage performance.

## Citation

If you use these datasets in your research, please cite our associated manuscript:

**Interpretable Machine Learning-Guided Design of Magnesium-Based Hydrides for Hydrogen Storage**

Manuscript currently under review.

## Data Availability

The experimental datasets are made available to support scientific transparency, reproducibility, and further research on Mg-based hydrogen storage materials.
