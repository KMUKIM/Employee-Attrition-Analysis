# IBM Employee Attrition Analysis

A reproducible statistical analysis of attrition among 1,470 employees in the IBM HR Analytics dataset. The notebook uses logistic regression to examine associations and Gaussian mixture models (GMM) to profile employee groups.

## Project credits

- **Researcher** · Hyunjoon Kim, Kookmin University
- **Major** · Department of Commerce and Finance
- **Second major** · Department of AI, Big Data & Management
- **Faculty advisor** · Yeojin Chung, Professor, Department of AI, Big Data & Management, Kookmin University
- **Project period** · September–December 2025

## Key findings

| Result | Observed value |
| --- | --- |
| Overall attrition | 237 of 1,470 employees (16.1%) |
| Level 1 with overtime | 82 of 156 employees (52.6%) |
| Level 1 without overtime | 61 of 387 employees (15.8%) |
| Level 1 overtime odds ratio | 5.92 (95% CI 3.90–8.98) |
| Cluster 2 attrition | 103 of 299 employees (34.45%) |
| Cluster 3 attrition | 24 of 117 employees (20.51%) |
| Attrition at involvement score 4 | Cluster 2: 6 of 31 (19.4%). Cluster 3: 1 of 10 (10.0%). |
| GMM model selection | Six clusters by BIC and nine by AIC |

All employees in Clusters 2 and 3 worked overtime. These comparisons describe associations in the dataset. They cannot establish causes or validate an individual attrition score.

## Results visualizations

### Overtime and attrition by job level

![Grouped bars showing observed attrition with and without overtime at each job level. The largest gap is at Level 1.](figures/overtime-by-job-level.png)

### Attrition by GMM cluster

![Attrition rates and sample sizes for the six clusters. Clusters 2 and 3 are highlighted as the overtime groups.](figures/attrition-by-cluster.png)

### Job involvement in the two overtime clusters

![The job involvement score distributions and the observed attrition rate at each score for Clusters 2 and 3.](figures/job-involvement-by-cluster.png)

## What's included

- [Analysis notebook](employee_attrition_analysis.ipynb) — exploratory charts, logistic regression and VIF diagnostics, overtime interactions, GMM cluster profiling, job involvement analysis, and 16 numerical checks.
- [Employee Attrition.csv](Employee%20Attrition.csv) — the sole input. See the notebook for the IBM variables and inclusion criteria.
- [requirements.txt](requirements.txt) — packages used to run the notebook.

## Reproduce the analysis

Use Python 3.11–3.13 to install the pinned packages and launch JupyterLab from the repository directory.

```shell
python -m pip install -r requirements.txt
python -m jupyter lab employee_attrition_analysis.ipynb
```

Select **Kernel → Restart Kernel and Run All Cells**. The last cell compares the computed statistics with the rounded reference values. The original supplement included an external HR table absent from the IBM CSV. The notebook shows the analogous IBM job involvement and satisfaction breakdowns.
