# EADSS: Explainable Artificial Intelligence Decision Support System

This repository contains the benchmark dataset and supplementary materials associated with the development and computational evaluation of an Explainable Artificial Intelligence Decision Support System (EADSS) for engineering decision-making.

## Benchmark Dataset

The benchmark consists of 40 semi-synthetic engineering decision scenarios, with four candidate alternatives considered in each scenario, resulting in 160 candidate alternatives in total.

Each candidate is characterized by eight variables:

- Technical Feasibility
- Cost Efficiency
- Sustainability
- Resilience
- Customer Requirement Fit
- Supply Risk Handling
- Manufacturability
- Explainability

## Compared Decision-Support Frameworks

- Rule-Based Decision Support System (RBDS)
- AI-only Decision Support System (AI-DS)
- Explainable Artificial Intelligence Decision Support System (EADSS)

## Primary Evaluation Metric

Ground-Truth Selection Accuracy (GTSA) was used as the primary decision-quality endpoint.

The benchmark results were:

| Framework | Correct Selections | Total Scenarios | GTSA |
|---|---:|---:|---:|
| RBDS | 17 | 40 | 42.5% |
| AI-DS | 22 | 40 | 55.0% |
| EADSS | 36 | 40 | 90.0% |

## Software

The computational implementation was developed in Python 3.12 using XGBoost, SHAP, Pandas, NumPy, SciPy, Matplotlib, and Streamlit.

## Data Availability

The benchmark dataset is provided in this repository for research and reproducibility purposes.

## Citation

Please cite the associated research article and the Zenodo record when using these materials.
