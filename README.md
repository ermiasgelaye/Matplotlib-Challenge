# Pymaceuticals: Drug Regimen Analysis

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Last commit](https://img.shields.io/github/last-commit/ermiasgelaye/Matplotlib-Challenge)

Statistical analysis of a preclinical animal study comparing **10 drug regimens** for squamous cell carcinoma (SCC), a common skin cancer, in 249 mice.

📓 **[View the notebook](https://nbviewer.org/github/ermiasgelaye/Matplotlib-Challenge/blob/master/Pymaceuticals/pymaceuticals_starter.ipynb)**

![Laboratory](Images/Laboratory.jpg)

## Key findings

- **Capomulin and Ramicane were the most effective treatments.** Mice on them had the lowest mean tumor volume over the study (≈40 mm³, vs. 52–55 mm³ for every other regimen, including placebo) and the smallest final tumors (≈36 mm³, vs. ≈58 mm³ for Infubinol and Ceftamin).
- **Tumor volume rises with mouse weight.** For Capomulin, the correlation between weight and average tumor volume is **r = 0.84**.
- **Weight explains most of the variation.** A linear regression gives **R² ≈ 0.71**: weight accounts for about 70% of the variation in average tumor volume.
- **The sample is balanced.** After removing one mouse with duplicate time points, 248 mice remain: 125 male and 123 female. Capomulin had the most observations (230) and Propriva the fewest (148).

## Data

| File | Contents |
|---|---|
| [`Mouse_metadata.csv`](Pymaceuticals/data/Mouse_metadata.csv) | Mouse ID, drug regimen, sex, age (months), weight (g) |
| [`Study_results.csv`](Pymaceuticals/data/Study_results.csv) | Mouse ID, timepoint, tumor volume (mm³), metastatic sites |

## Analysis

### Summary statistics: tumor volume (mm³) by regimen

| Regimen | Mean | Median | Variance | Std dev | SEM |
|---|---:|---:|---:|---:|---:|
| **Capomulin** | 40.68 | 41.56 | 24.95 | 4.99 | 0.33 |
| Ceftamin | 52.59 | 51.78 | 39.29 | 6.27 | 0.47 |
| Infubinol | 52.88 | 51.82 | 43.13 | 6.57 | 0.49 |
| Ketapril | 55.24 | 53.70 | 68.55 | 8.28 | 0.60 |
| Naftisol | 54.33 | 52.51 | 66.17 | 8.13 | 0.60 |
| Placebo | 54.03 | 52.29 | 61.17 | 7.82 | 0.58 |
| Propriva | 52.32 | 50.45 | 43.85 | 6.62 | 0.54 |
| **Ramicane** | 40.22 | 40.67 | 23.49 | 4.85 | 0.32 |
| Stelasyn | 54.23 | 52.43 | 59.45 | 7.71 | 0.57 |
| Zoniferol | 53.24 | 51.82 | 48.53 | 6.97 | 0.52 |

### Observations per regimen, and sex distribution

Each chart was built twice, once with the Pandas `DataFrame.plot()` API and once with Matplotlib's `pyplot` API.

| Pandas | Matplotlib |
|---|---|
| ![Mice per treatment – Pandas](Images/Pan_mice_per_treat.png) | ![Mice per treatment – Matplotlib](Images/mat_mice_per_treat.png) |
| ![Sex distribution – Pandas](Images/pi_pandas.png) | ![Sex distribution – Matplotlib](Images/pi_plot.png) |

### Final tumor volume, quartiles and outliers

The four most promising regimens (Capomulin, Ramicane, Infubinol and Ceftamin) were compared on final tumor volume. Potential outliers were flagged with the 1.5 × IQR rule. Only **Infubinol** has one: a mouse with an unusually small tumor.

![Box plot of final tumor volume](Images/box_plot.png)

<details>
<summary>Quartile and outlier output for each regimen</summary>

| Regimen | Quartiles and IQR | Outlier bounds |
|---|---|---|
| Capomulin | ![](Images/Capomulin_quartiles_and_IQR.png) | ![](Images/cap_outliers_upper_and_lower_bounds.png) |
| Ramicane | ![](Images/Ramicane_quartiles_and_IQR.png) | ![](Images/Ramicane_outliers_upper_and_lower_bounds.png) |
| Infubinol | ![](Images/Infubinol_quartiles_and_IQR.png) | ![](Images/Infubinol_outliers_upper_and_lower_bounds.png) |
| Ceftamin | ![](Images/Ceftamin_quartiles_and_IQR.png) | ![](Images/Ceftamin_outliers_upper_and_lower_bounds.png) |

</details>

### Capomulin: tumor volume over time (mouse b742)

![Line plot](Images/line_graph.png)

### Capomulin: weight vs. average tumor volume

| Scatter plot | With regression line |
|---|---|
| ![Scatter plot](Images/scatterplot.png) | ![Linear regression](Images/linear_regression.png) |

```python
corr = st.pearsonr(avg_capm_vol["Weight (g)"], avg_capm_vol["Tumor Volume (mm3)"])[0]   # 0.84
slope, intercept, rvalue, pvalue, stderr = linregress(x_values, y_values)               # R² ≈ 0.71
```

## Getting started

```bash
git clone https://github.com/ermiasgelaye/Matplotlib-Challenge.git
cd Matplotlib-Challenge/Pymaceuticals
pip install pandas matplotlib scipy jupyter
jupyter notebook pymaceuticals_starter.ipynb
```

## Project structure

```
Matplotlib-Challenge/
├── Pymaceuticals/
│   ├── pymaceuticals_starter.ipynb   # full analysis
│   └── data/                         # mouse metadata and study results
└── Images/                           # charts used in this README
```

## Author

**Ermias Gelaye** · [Portfolio](https://ermiasgelaye.github.io) · [GitHub](https://github.com/ermiasgelaye)
