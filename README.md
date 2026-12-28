# Iris Dataset Analysis

**Statistics-skills project** on the classic Fisher Iris dataset: 150 flowers, 3 species, 4 measurements (cm). The guiding question is practical: *how can the three species be told apart in the field from a single measurement?*

This is a curated teaching dataset used to demonstrate a statistical workflow. It is a statistics portfolio piece, **not a business case study**, and it should not lead a business-focused portfolio.

## The short answer

![Petal length separates the three species with two cutoffs; 7 of 150 flowers are misclassified.](reports/figures/petal_length_field_rule.png)

**Measure petal length.** On these 150 flowers:

- **under 2.5 cm → Setosa** (perfect separation: 50/50 correct)
- **2.5–4.7 cm → Versicolor**
- **4.8 cm and above → Virginica**

The rule gets **143 of 150 flowers right (95.3%) and fails on 7 (4.7%)**. Every error is in the Versicolor/Virginica overlap: six Versicolor with petals 4.8–5.1 cm are called Virginica, and one Virginica at 4.5 cm is called Versicolor. A petal-width rule (`<0.8` / `0.8–1.7` / `≥1.8 cm`) scores 144/150 (96.0%) — a one-flower difference, so petal width is a reasonable alternative rather than a clear winner. The thresholds were chosen on this dataset and are not validated out-of-sample.

## Key findings

- **No cleaning was required.** The data has no missing or invalid values. One known exact duplicate row (rows 102 and 143) and four IQR outlier flags were retained and documented. There is no `data/processed/` copy; the analysis notebooks read `data/raw/iris.csv` directly, and notebook 06 reads the exported reports.
- **All four measurements differ significantly between species.** Welch's ANOVA is significant after Holm correction (all adjusted p < 0.001), and every pairwise post-hoc comparison is significant (Tukey HSD for sepal width, Games-Howell for the other three features).
- **Petal length has the largest separation.** The Setosa–Virginica mean difference is 4.090 cm, with Cohen's d ≈ 10. A d of 10 means the groups barely overlap; it is not a measure of practical importance.
- **The pooled correlation is mostly between-species.** Pooled petal length–width Pearson r = 0.963, but within species r = 0.332 (Setosa), 0.787 (Versicolor), and 0.322 (Virginica).
- **Setosa is easy to identify; Versicolor and Virginica are not.** Petal length below 2.5 cm (or petal width below 0.8 cm) separates Setosa perfectly. The ~4.5–5.1 cm petal-length overlap is where a single measurement fails.

## Data source

- Fisher, R. A. (1936). "The use of multiple measurements in taxonomic problems." *Annals of Eugenics*, 7(2), 179–188.
- UCI Machine Learning Repository, Iris Data Set: <https://archive.ics.uci.edu/dataset/53/iris> (measurements collected by Edgar Anderson).
- **Known quirk:** the UCI file contains one exact duplicate record (rows 102 and 143, a Virginica flower with 5.8, 2.7, 5.1, 1.9 cm). It is retained and documented rather than silently removed.
- This is a small, classic, curated dataset. The measurements are not a random sample — Edgar Anderson collected them at specific sites — so the p-values describe these 150 flowers and should not be generalized to all Iris populations.

## Methods at a glance

| Step | Method | Why it is used here |
|---|---|---|
| Assumption checks | Levene's test, Shapiro-Wilk | Levene decides Tukey vs Games-Howell. Shapiro flags non-normal petal width in two species; disclosed as a limitation, not used to drop data. |
| Overall comparison | Welch's ANOVA + Holm | Tests species mean differences without assuming equal variances; Holm controls family-wise error across the four tests. |
| Pairwise comparison | Games-Howell, Tukey HSD | Games-Howell for sepal length, petal length, petal width (unequal variances); Tukey HSD for sepal width (equal variances not rejected). |
| Effect size | Cohen's d | Standardised pairwise difference; d near 10 means near-total separation. |
| Correlations | Pearson + Benjamini-Hochberg | Pooled test across six pairs, plus within-species petal length–width correlations. BH controls the false discovery rate. |
| Field rule | Two cutoffs on one measurement | Directly answers the field question and reports how often it fails (7/150). |

Detailed rationale is in notebook `04` and `reports/final_report.md`.

## Workflow

| Notebook | Stage | Purpose |
|---|---|---|
| `01_question_and_data_understanding.ipynb` | Question & Data Understanding | Set the field-identification question, cite the source, inspect the dataset. |
| `02_data_quality_assessment.ipynb` | Data Quality Assessment | Check missing values, duplicates, invalid values, and IQR flags; document that no cleaning is needed. |
| `03_exploratory_data_analysis.ipynb` | Exploratory Data Analysis | Distributions, species comparisons, relationships, and pooled correlations. |
| `04_statistical_analysis.ipynb` | Statistical Analysis | Confidence intervals, Welch's ANOVA, post-hoc tests, effect sizes, pooled and within-species correlations. |
| `05_insights_and_findings.ipynb` | Insights & Field Rule | Evaluate the petal-length field rule, quantify its errors, and state recommendations. |
| `06_final_report.ipynb` | Final Report | Consolidated results, visuals, limitations, and links. |

## Repository structure

```text
iris-data-analysis/
├── data/
│   └── raw/
│       └── iris.csv
├── notebooks/
│   ├── 01_question_and_data_understanding.ipynb
│   ├── 02_data_quality_assessment.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_statistical_analysis.ipynb
│   ├── 05_insights_and_findings.ipynb
│   └── 06_final_report.ipynb
├── reports/
│   ├── figures/
│   │   ├── correlation_heatmap.png
│   │   ├── measurement_comparison.png
│   │   ├── pairplot.png
│   │   ├── petal_length_field_rule.png
│   │   ├── petal_relationship.png
│   │   └── species_distribution.png
│   ├── correlation_matrix.csv
│   ├── correlation_tests.csv
│   ├── data_quality_report.csv
│   ├── effect_sizes.csv
│   ├── feature_summary.csv
│   ├── field_rule_evaluation.csv
│   ├── final_report.md
│   ├── normality_tests.csv
│   ├── posthoc_results.csv
│   ├── species_confidence_intervals.csv
│   ├── species_statistics.csv
│   ├── statistical_tests.csv
│   ├── variance_tests.csv
│   └── within_species_correlations.csv
├── .gitignore
├── README.md
└── requirements.txt
```

## How to run

```bash
git clone https://github.com/alirezz2030/iris-data-analysis.git
cd iris-data-analysis
python -m pip install -r requirements.txt
cd notebooks
jupyter lab
```

Run notebooks `01` to `06` in numerical order. Notebooks use paths relative to the `notebooks/` directory. Earlier notebooks create the CSV reports used by later stages.

## Final report

- [Read the final report (Markdown)](reports/final_report.md)
- Key figure: [petal-length field rule](reports/figures/petal_length_field_rule.png)
- Key figure: [measurement comparison](reports/figures/measurement_comparison.png)

## Author

**Alirezz2030**

GitHub: [github.com/alirezz2030](https://github.com/alirezz2030)  
LinkedIn: [www.linkedin.com/in/narimannamjo](https://www.linkedin.com/in/narimannamjo)

---

## Share

If you found this project useful, share it on LinkedIn:

[![Share on LinkedIn](https://img.shields.io/badge/Share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Falirezz2030%2Firis-data-analysis)

---

## License

MIT License — see [`LICENSE`](LICENSE).
