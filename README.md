# IBM Employee Attrition Analysis

A reproducible statistical analysis of attrition among 1,470 employees in the IBM HR Analytics dataset. The notebook uses logistic regression to examine associations and Gaussian mixture models (GMM) to profile employee groups.

## Project credits

- **Researcher** · Hyunjoon Kim, Kookmin University
- **Major** · Department of Commerce and Finance
- **Second major** · Department of AI, Big Data & Management
- **Faculty advisor** · Yeojin Chung, Professor, Department of AI, Big Data & Management, Kookmin University
- **Project period** · September–December 2025

## Findings

| Result | Observed value |
| --- | --- |
| Overall attrition | 237 of 1,470 employees (16.1%) |
| Job Level 1 attrition | 52.6% with overtime vs. 15.8% without overtime |
| Job Level 1 overtime odds ratio | 5.92 |
| GMM model selection | Six clusters by BIC and nine by AIC |
| Attrition in the two overtime clusters | 34.45% in Cluster 2 and 20.51% in Cluster 3 |

These results describe associations in one dataset. The analysis does not establish causation or validate an individual employee risk score.

## What's included

- [Analysis notebook](employee_attrition_analysis.ipynb) — exploratory charts, logistic regression and VIF diagnostics, overtime interactions, GMM cluster profiling, job involvement analysis, and 16 reproduction checks.
- [Employee Attrition.csv](Employee%20Attrition.csv) — the sole input. See the notebook for the IBM variables and inclusion criteria.
- [requirements.txt](requirements.txt) — packages used to run the notebook.

## Reproduce the analysis

Use Python 3.11–3.13 to install the pinned packages and launch JupyterLab from the repository directory.

```shell
python -m pip install -r requirements.txt
python -m jupyter lab employee_attrition_analysis.ipynb
```

Select **Kernel → Restart Kernel and Run All Cells**. The last cell compares the computed statistics with the rounded values from the original presentation and supplementary material. The original supplement included an external HR table absent from the IBM CSV. The notebook shows the analogous IBM job involvement and satisfaction breakdowns.
