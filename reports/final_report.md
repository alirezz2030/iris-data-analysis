# Iris Dataset Analysis — Final Report

## Executive Summary

This is a **statistics-skills project** on the classic Iris dataset: 150 flowers, 3 species, 4 measurements in centimetres. It is a curated teaching dataset, not a business case study.

The guiding question was practical: *how can the three species be told apart in the field from a single measurement?* **Petal length** is the most useful single measurement. A simple rule — under 2.5 cm = Setosa, 2.5–4.7 cm = Versicolor, 4.8 cm or more = Virginica — is correct for **143 of 150 flowers (95.3%)** and fails on **7 (4.7%)**. Setosa is perfectly separated; every error is in the Versicolor/Virginica overlap. A comparable petal-width rule scores 144/150 (96.0%), a one-flower difference.

The data needed **no cleaning**: there are no missing or invalid values. One known exact duplicate row (rows 102 and 143) and four IQR outlier flags were retained and documented. Welch's ANOVA finds statistically significant species differences for all four measurements after Holm correction, and all pairwise post-hoc comparisons are significant. The pooled petal length–width correlation (r = 0.963) is largely a between-species effect: within species r is 0.332 (Setosa), 0.787 (Versicolor), and 0.322 (Virginica).

## Data Source

- Fisher, R. A. (1936). "The use of multiple measurements in taxonomic problems." *Annals of Eugenics*, 7(2), 179–188.
- UCI Machine Learning Repository, Iris Data Set: <https://archive.ics.uci.edu/dataset/53/iris> (measurements collected by Edgar Anderson).
- **Known quirk:** the UCI file contains one exact duplicate record (rows 102 and 143, a Virginica flower with 5.8, 2.7, 5.1, 1.9 cm). It is a documented characteristic of the dataset, not a data-entry error introduced here. It is retained and documented because identical measurements do not prove two records are the same physical flower.
- The dataset is small, famous, and curated. Results describe these 150 flowers and are not validated out-of-sample.

## 1. Data Quality

| Item | Result |
|---|---:|
| Observations | 150 |
| Species | 3 (50 each) |
| Numerical measurements | 4 |
| Missing values | 0 |
| Invalid records | 0 |
| Exact duplicate rows | 1 (retained) |
| IQR outlier flags | 4 (retained) |
| Cleaning required | No |

Because no value is missing, invalid, or clearly erroneous, the raw file is used unchanged. There is no processed copy; the analysis notebooks read `data/raw/iris.csv` directly, and notebook 06 reads the exported reports.

## 2. Species Profiles

| Species | Sepal length | Sepal width | Petal length | Petal width |
|---|---:|---:|---:|---:|
| Setosa | 5.006 | 3.428 | 1.462 | 0.246 |
| Versicolor | 5.936 | 2.770 | 4.260 | 1.326 |
| Virginica | 6.588 | 2.974 | 5.552 | 2.026 |

Petal length has the largest difference between the highest and lowest species means (**4.090 cm**), followed by petal width (**1.780 cm**). Sepal measurements overlap much more across species.

## 3. Field Identification Rule

A two-cutoff rule uses one measurement and is the simplest useful answer to the field question.

| Feature | Rule | Correct | Errors | Accuracy |
|---|---|---:|---:|---:|
| Petal length | `<2.5 cm` Setosa; `2.5–4.7 cm` Versicolor; `≥4.8 cm` Virginica | 143/150 | 7 | 95.3% |
| Petal width | `<0.8 cm` Setosa; `0.8–1.7 cm` Versicolor; `≥1.8 cm` Virginica | 144/150 | 6 | 96.0% |

**Petal-length rule errors:** 6 Versicolor with petal length 4.8–5.1 cm are called Virginica, and 1 Virginica at 4.5 cm is called Versicolor. Setosa is perfectly separated (petal length 1.0–1.9 cm; every other species is at least 3.0 cm). Petal width is a reasonable alternative, but the one-flower difference is not meaningful. Petal length remains the cleanest single measurement overall because it has the largest effect size and the widest gap around Setosa.

The cutoffs were chosen and evaluated on the same 150 flowers. The 95.3% accuracy is an in-sample estimate and should be validated on an independent sample before operational use.

![Petal length field rule](figures/petal_length_field_rule.png)

## 4. Statistical Analysis

### Methods and rationale

- **Levene's test** checks whether species have equal variances; it determines whether Tukey HSD or Games-Howell is appropriate.
- **Welch's ANOVA** compares species means without assuming equal variances, because Levene's test rejected equal variances for three of four features.
- **Games-Howell** is used for pairwise comparisons when variances are unequal (sepal length, petal length, petal width). **Tukey HSD** is used for sepal width, where equal variances were not rejected (Levene p = 0.556).
- **Holm correction** controls family-wise error across the four overall Welch tests.
- **Benjamini-Hochberg (FDR)** controls the false discovery rate across the correlation tests.
- **Shapiro-Wilk** checks normality within each species-feature group and is reported as a limitation.
- **Cohen's d** reports standardised pairwise differences.
- **Pearson correlation** is computed pooled and within each species.

### Welch's ANOVA (Holm-adjusted)

| Feature | Welch F | df (within) | p-value | Holm-adjusted p |
|---|---:|---:|---:|---:|
| Sepal length | 138.91 | 92.21 | < 0.001 | < 0.001 |
| Sepal width | 45.01 | 97.40 | < 0.001 | < 0.001 |
| Petal length | 1828.09 | 78.07 | < 0.001 | < 0.001 |
| Petal width | 1276.88 | 84.95 | < 0.001 | < 0.001 |

All four overall tests are significant after Holm correction. Every pairwise post-hoc comparison is also significant: all 12 comparisons in `posthoc_results.csv` have `reject = True` (Tukey HSD for sepal width, Games-Howell for the other three features).

### Assumption checks

- Levene's test did not support equal variances for sepal length (p = 0.0023), petal length (p = 3.1e-8), or petal width (p = 2.3e-8). It did not reject equal variances for sepal width (p = 0.556).
- Shapiro-Wilk rejected normality for petal width in Setosa (p = 8.7e-7) and Versicolor (p = 0.027). With 50 flowers per species, Welch's ANOVA and Games-Howell remain reasonable, but the departure is disclosed as a limitation.

### Effect sizes

The largest absolute Cohen's d is for petal length between Setosa and Virginica (|d| = 9.997), followed by petal width for the same pair (|d| = 8.557). A d near 10 means the two groups barely overlap; it is a statement about separation, not practical or biological importance. The field-rule error rate is the more useful translation.

### Correlations

| Pair | Pooled Pearson r | BH-adjusted p |
|---|---:|---:|
| Petal length vs petal width | 0.963 | < 0.001 |
| Sepal length vs petal length | 0.872 | < 0.001 |
| Sepal length vs petal width | 0.818 | < 0.001 |
| Sepal width vs petal length | -0.428 | < 0.001 |
| Sepal width vs petal width | -0.366 | < 0.001 |
| Sepal length vs sepal width | -0.118 | 0.152 (not significant) |

**Petal length vs petal width within each species:**

| Species | n | Pearson r | BH-adjusted p |
|---|---:|---:|---:|
| Setosa | 50 | 0.332 | 0.023 |
| Versicolor | 50 | 0.787 | < 0.001 |
| Virginica | 50 | 0.322 | 0.023 |

The pooled r = 0.963 is much stronger than any within-species value. It is largely a between-species effect: species differ in average petal size, so pooling three clusters creates a strong linear trend that is weak inside Setosa and Virginica. All three within-species correlations are positive and significant after BH correction, but their magnitudes vary substantially.

## 5. Recommendations

1. **In the field, measure petal length first.** Use the 2.5 cm and 4.75 cm cutoffs: under 2.5 cm = Setosa; 2.5–4.7 cm = Versicolor; 4.8 cm and above = Virginica. Expect about 1 error in 21 flowers on this dataset (7/150).
2. **Treat the 4.5–5.1 cm overlap zone as uncertain.** Record petal width and sepal measurements, or refer to a botanist, instead of forcing a single-measurement identification.
3. **Use petal width as an acceptable fallback.** Its rule is 144/150 (96.0%); the one-flower difference from petal length is not meaningful.
4. **Validate before real-world use.** These cutoffs are in-sample estimates; collect an independent sample before operational deployment.
5. **Report uncertainty and effect sizes, but interpret them correctly.** Near-complete separation (d ≈ 10) is not practical importance.
6. **Do not read the pooled correlation as a within-species law.** Within Setosa and Virginica, the petal length–width association is much weaker than the pooled r = 0.963 suggests.

## 6. Limitations

- Only 150 observations and three species are included. The measurements are not a random sample — Edgar Anderson collected them at specific sites — so the p-values describe these 150 flowers, not Iris populations in general.
- Only four numerical measurements are available; there are no environmental, geographic, or sampling-context variables.
- The field-rule thresholds were chosen and evaluated on the same data, so accuracy is likely optimistic.
- Shapiro-Wilk rejects normality for petal width in Setosa and Versicolor.
- Statistical significance does not establish causation or practical importance.
- Pooled correlations mix between-species and within-species variation.
- This is a statistics demonstration on a famous teaching dataset, not a business or botanical discovery.

## 7. Conclusion

Petal length is the most useful single measurement for separating these three species in the field. A simple two-cutoff rule identifies 143 of 150 flowers correctly and fails mainly where Versicolor and Virginica overlap. Statistical tests confirm real differences in this dataset, while the within-species correlations show why the pooled correlation should not be over-interpreted. The project demonstrates a complete, honest statistics workflow — quality assessment, exploratory analysis, assumption checks, Welch's ANOVA, post-hoc tests, effect sizes, and a clearly reported field rule — on a classic dataset.
