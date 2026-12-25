# Biostatistics in R — Descriptive Statistics

A hands-on Google Colab / Jupyter notebook implementing **Module 1: Descriptive Statistics** in R. Every concept is built **from scratch** (manual formulas and loops) alongside R's built-in functions and statistical packages, with biological examples such as blood group frequency and gene expression variance.

---

## Roadmap
1. **Descriptive Statistics** *(Implemented in this notebook)*
2. Inferential Statistics
3. Probability Fundamentals
4. Probability Distributions
5. Sampling Techniques
6. Statistical Tests
7. Statistical Methods
8. Advanced Statistics

---

## Topics Covered in This Notebook

### 1. Measures of Central Tendency
* **Mean:** Arithmetic, weighted, geometric, harmonic, and trimmed means, plus handling missing values (`na.rm = TRUE`).
* **Median:** Manual sorting/indexing implementation and built-in `median()`.
* **Mode:** Frequency-table approach, custom reusable `get_mode()` function, multimodal data, and categorical data (blood groups).

### 2. Measures of Dispersion
* **Min, Max & Range:** Manual loop implementation, `min()`, `max()`, `range()`, `diff(range())`, `which.min()`, `which.max()`, and `quantile(x, 0)`.
* **Variance:** Population vs. sample variance (manual and vectorized), handling `NA` values, and row-wise variance across a gene expression matrix using `apply()`.
* **Standard Deviation:** Population vs. sample SD (manual, vectorized, `sd()`, and `sqrt(var())`).

### 3. Position & Outlier Detection
* **Percentiles:** Custom linear interpolation function, `quantile()`, percentile ranks, and Z-score conversions (`qnorm()`, `pnorm()`).
* **Quartiles:** Custom quartile function, `Q1`/`Q2`/`Q3`, Interquartile Range (`IQR()`), quartile deviation, and `summary()`.
* **Outlier Detection & Visualization:** $1.5 \times \text{IQR}$ fence method with `boxplot()`.

### 4. Distribution Shape
* **Skewness:** Manual calculation via 2nd and 3rd central moments, `e1071::skewness()` (Types 1 & 2), `moments::skewness()`, side-by-side histograms (negative, symmetric, positive skew), and log-transformation (`log1p()`) for right-skewed data.
* **Kurtosis:** Manual Pearson and excess kurtosis, `moments::kurtosis()`, `e1071::kurtosis()` (Types 1 & 2), and probability density plots comparing Mesokurtic, Leptokurtic, and Platykurtic curves.

### 5. Frequency Distributions
* Absolute, relative, percentage, cumulative, and cumulative relative frequency tables compiled into a `data.frame`.
* Class-interval grouping using `cut()` and visualization with `hist()`.

---

## Requirements & Setup
* **Environment:** R kernel (Google Colab or Jupyter Notebook)
* **Packages:** Base R (`stats`, `graphics`), plus:
  ```r
  install.packages(c("e1071", "moments"))
