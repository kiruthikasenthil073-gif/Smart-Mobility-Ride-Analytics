# Smart-Mobility-Ride-Analytics

**Methodology**

**1. Data Preparation & Cleaning**

Handled missing values (median for numeric, mode for categorical)

Removed duplicates, negative / zero fares & distances

Created new features: is_peak, peak_label

Standardized column names for consistency

**2. Linear Algebra**

Covariance Matrix using X^T * X / (n-1)

Determinant to check multicollinearity

Eigenvalues & Eigenvectors (PCA) to find main business driver

**3. Probability**

Basic Probability: P(Ride Category)

Conditional Probability: P(Peak | Premium)

Bayes' Theorem: P(Premium | Surge > 1.5)

**4. Descriptive Statistics**

Mean, Median, Mode, Variance, Standard Deviation, Skewness, Kurtosis

**5. Outlier Detection**

Quartiles (Q1, Q3)

IQR Method: Q3 + 1.5 * IQR

Z-Score: |z| > 3

Percentiles: P1 & P99

**6. Correlation Analysis**

Pearson Correlation (Linear)

Spearman Correlation (Rank / Monotonic)

Covariance

**7. Inferential Statistics**

Central Limit Theorem (CLT)

Point & Interval Estimation (95% Confidence Interval)

Bootstrapping (1000 resamples)

**8. Hypothesis Testing**

Z-Test (Peak vs Non-Peak)

T-Test (Premium vs Economy)

Chi-Square Test (Category vs Peak)

F-Test (Variance Comparison)

ANOVA (Across all Ride Categories)

A/B Testing (Pricing Experiment Simulation)

**Project Overview**

Ride-hailing platforms face constant trade-offs between **pricing, demand, driver supply, and customer satisfaction**.

This project answers 8 key business questions using statistical evidence:

1. Does trip distance significantly affect fare?

2. Are premium rides statistically more expensive than economy rides?

3. Is there a relationship between surge pricing and customer ratings?

4. Do peak-hour rides differ in revenue vs non-peak rides?

5. Are there unusual fare values indicating anomalies / pricing errors?

6. Can ride demand probabilities be estimated for different categories?

7. Which operational factors most strongly drive business performance?

8. Can statistical evidence support pricing or service improvements?

**Dataset:** `Trip_Analysis` Dataset

**Tech Stack**

| Category | Tools Used |
| :--- | :--- |
| **Language** | Python 3.10+ |
| **Data Manipulation** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Statistics** | SciPy, StatsModels |
| **Math Concepts** | Linear Algebra, Probability, Descriptive & Inferential Statistics |
| **Environment** | Jupyter Notebook / VS Code |

**Project Structure**

Smart-Mobility-Ride-Analytics/
│
├── data/
│   └── Trip_Analysis.csv          
│
├── notebooks/
│   └── Smart_Mobility_Analysis.ipynb  
│
├── src/
│   └── analysis.py             
├── outputs/
│   ├── correlation_heatmap.png
│   ├── fare_outliers_boxplot.png
│   └── bootstrap_distribution.png
│
├── README.md
└── requirements.txt
