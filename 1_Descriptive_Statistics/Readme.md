# Biostatistics in Python & R

A structured, hands-on repository covering foundational to advanced biostatistics concepts, implemented side-by-side in **Python** and **R**. Every topic is built **from scratch** (manual formulas and loops) alongside standard statistical libraries, with practical biological examples such as gene expression variance and blood group frequencies.

---

## Repository Structure

* `Biostatistics_Descriptive_Statistics_in_Python.ipynb` — Module 1 implemented in Python
* `Biostatistics_Descriptive_Statistics_in_R.ipynb` — Module 1 implemented in R

---

## Roadmap

1. **Descriptive Statistics** *(Completed in Python & R)*
2. Inferential Statistics
3. Probability Fundamentals
4. Probability Distributions
5. Sampling Techniques
6. Statistical Tests
7. Statistical Methods
8. Advanced Statistics

---

## Module 1: Descriptive Statistics — What's Inside

### 1. Measures of Central Tendency
* **Mean:** Arithmetic, weighted, geometric, harmonic, and trimmed means, plus handling missing values (`np.nanmean()` in Python; `na.rm = TRUE` in R).
* **Median:** Manual sorting/indexing implementation alongside `np.median()`, `pd.Series.median()`, and `median()`.
* **Mode:** Single and multimodal implementations using `statistics`, `scipy.stats`, `pandas`, and `numpy` in Python; `table()`, a custom reusable `get_mode()` function, and categorical blood group analysis in R.

### 2. Measures of Dispersion
* **Min, Max & Range:** Manual loops and built-in functions (`min`/`max`, `np.argmin()`, `np.ptp()` in Python; `range()`, `diff(range())`, `which.min()`, `which.max()`, `quantile(x, 0)` in R).
* **Variance:** Population vs. sample variance (manual, vectorized, and `NA`-safe), plus row-wise variance across a **gene expression matrix** (`Gene_A`, `Gene_B`, `Gene_C`) using `pandas.DataFrame.var(axis=1)` and `apply(genes, 1, var)`.
* **Standard Deviation:** Population vs. sample SD implemented manually and via `numpy`/`pandas`/`statistics` in Python and `sd()`/`sqrt(var())` in R.

### 3. Position & Outlier Detection
* **Percentiles:** Custom linear interpolation function, `np.percentile()`/`quantile()`, percentile ranks (`percentileofscore()`), and Z-score conversions (`norm.ppf`/`norm.cdf` and `qnorm()`/`pnorm()`).
* **Quartiles:** Custom quartile function, `Q1`/`Q2`/`Q3`, Interquartile Range (`IQR`), quartile deviation, and five-number summaries (`describe()` / `summary()`).
* **Outlier Detection & Visualization:** $1.5 \times \text{IQR}$ fence method visualized with box plots (`matplotlib` / `boxplot()`).

### 4. Distribution Shape
* **Skewness:** Manual central moments, standardized moments, `scipy.stats.skew()`, `pandas.Series.skew()`, `e1071::skewness()` (Types 1 & 2), and `moments::skewness()`. Includes side-by-side histograms (negative, symmetric, positive skew) and `log1p()` transformation for right-skewed data.
* **Kurtosis:** Manual Pearson and excess kurtosis alongside `scipy.stats.kurtosis()`, `pandas.Series.kurt()`, `moments::kurtosis()`, and `e1071::kurtosis()`. Includes probability density plots comparing **Mesokurtic**, **Leptokurtic**, and **Platykurtic** distributions.

### 5. Frequency Distributions
* Absolute, relative, percentage, cumulative, and cumulative relative frequency tables built with dictionaries, `numpy`, and `pandas.DataFrame` in Python, and `table()`, `prop.table()`, `cumsum()`, `data.frame()`, and `cut()` (class-interval binning) in R.
* Visualized using histograms (`plt.hist()` / `hist()`).

---

## Requirements & Setup

### Python
```bash
pip install numpy scipy pandas matplotlib
```
### R
```bash
install.packages(c("e1071", "moments"))
