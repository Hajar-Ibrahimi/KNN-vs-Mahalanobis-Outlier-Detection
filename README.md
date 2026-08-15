# 🩺 Outlier Detection: KNN vs. Mahalanobis

*Comparing distance-based methods for multivariate anomaly detection in the diabetes dataset.*

# ⚡ At a Glance  

| **Category** | **Details** |
|---|---|
| **Task** | Multivariate outlier detection and method comparison |
| **Dataset** | scikit-learn Diabetes dataset |
| **Observations** | 442 patients |
| **Features** | 10 baseline variables |
| **Methods** | KNN & Average-KNN × Euclidean, Manhattan, Mahalanobis |
| **Primary k** | k = 10 |
| **Outlier rule** | Top 5% per method · 22 observations per method |
| **Consensus analysis** | Majority rule (≥4 of 6) and unanimous agreement |
| **Platform** | Kaggle Notebooks |
| **Compute** | CPU sufficient · GPU not required |
| **Runtime** | ~36 seconds on CPU |

# 🎯 What This Notebook Does

- Loads and inspects the built-in diabetes dataset.

- Standardizes all 10 predictors to Z-scores.

- Computes KNN and Average-KNN outlier scores under Euclidean, Manhattan, and Mahalanobis distance.

- Converts continuous scores into top-5% binary outlier labels.

- Compares rankings, pairwise label overlap, and cross-method consensus.

- Examines Mahalanobis-only and geometric KNN-only disagreement cases.

- Tests sensitivity to neighborhood size (k = 5, 10, 20) and feature selection.

- Uses patient-level profiles and visualizations to interpret why methods disagree.

# 📂 Dataset 

| **Category** | **Details** |
|---|---|
| **Dataset** | Diabetes dataset (`sklearn.datasets.load_diabetes`) |
| **Instances** | 442 |
| **Predictors** | 10 baseline variables |
| **Target** | Quantitative disease-progression measure one year after baseline |
| **Demographic variables** | age · sex |
| **Physical variables** | bmi · bp |
| **Serum variables** | s1 · s2 · s3 · s4 · s5 · s6 |
| **Missing values** | None in the loaded predictor matrix |
| **Notebook source** | Built directly into scikit-learn |

The predictor set combines demographic, physical, and blood-serum measurements. The notebook focuses on the 10 baseline predictors for unsupervised outlier detection rather than using the progression target to define anomalies.

# 🔬 Analysis Design  

## Why compare multiple distance metrics?

- Euclidean distance measures straight-line geometric separation in standardized feature space.

- Manhattan distance sums absolute coordinate differences and provides a closely related geometric view.

- Mahalanobis distance adjusts for covariance, so correlated features are evaluated jointly rather than independently.

- Comparing all three reveals whether an observation is unusual because it is spatially isolated, covariance-sensitive, or both.

## Scoring framework

- Standard KNN score: distance to the k-th nearest neighbor.

- Average-KNN score: average distance across the k-neighbor set.

- Primary comparison uses k = 10.

- For each of the six score variants, the top 5% of observations are labeled as outliers (22 patients).

# 📊 Key Results {#key-results}

| **Metric** | **Result** |
|---|---|
| **Patients analyzed**                         | 442         |
| **Features analyzed**                         | 10          |
| **Methods compared**                          | 6           |
| **Outliers per method**                       | 22 (top 5%) |
| **Majority-rule outliers (≥4/6)**             | 19 patients |
| **Detected by all 6 methods**                 | 11 patients |
| **Top KNN-Euclidean outlier**                 | Patient 123 |
| **Mahalanobis-only vs Avg-KNN Euclidean**     | 8 patients  |
| **KNN-Euclidean-only vs Avg-KNN Mahalanobis** | 8 patients  |
| **KNN stable across k**                       | 15 patients |
| **Average-KNN stable across k**               | 17 patients |

## Cross-method agreement

- Euclidean- and Manhattan-based score rankings are very strongly correlated (Spearman ρ ≈ 0.96–0.98).

- Mahalanobis-based rankings correlate less strongly with the geometric methods (approximately ρ = 0.89—0.93).

- The two Mahalanobis variants correlate strongly with each other (ρ ≈ 0.978).

- Pairwise binary overlap ranges from 11/22 to 21/22, showing both a robust shared core and meaningful method-specific disagreement.

## Consensus cases

Eleven patients are flagged by all six methods: **32, 35, 58, 123, 141, 230, 261, 321, 322, 353, 441**. Their repeated detection across different metrics and scoring variants provides the strongest cross-method evidence of outlier behavior in this analysis, without implying clinical ground truth.

## Disagreement case studies

- Patient 76 is predominantly geometric: extremely low s1 and s2 values make the patient spatially isolated, while their correlated movement reduces prominence under Mahalanobis distance.

- Patient 23 is covariance-sensitive: s5 and s6 are both nearly 3 SD above the mean, with elevated BMI and s4, producing a multivariate profile that becomes particularly prominent under Mahalanobis-based scoring.

- Patient 123 is a consensus case and is detected under both geometric and covariance-aware definitions of distance.

# ⚙️ Method & Reproducibility 

| **Category** | **Details** |
|---|---|
| **Scaling** | StandardScaler · Z-score standardization |
| **Neighborhood** | k = 10 for primary comparison |
| **Sensitivity k values** | 5 · 10 · 20 |
| **Geometric metrics** | Euclidean · Manhattan |
| **Covariance-aware metric** | Mahalanobis |
| **Scoring variants** | k-th-neighbor KNN · Average-KNN |
| **Outlier threshold** | Top 5% of scores per method |
| **Agreement tools** | Binary labels · pairwise overlap · consensus counts |
| **Similarity measure** | Spearman rank correlation |
| **Main libraries** | NumPy · pandas · scikit-learn · Matplotlib · Seaborn |

# 🖥️ Technical Environment  

- Platform: Kaggle Notebooks

- Runtime: approximately 36 seconds on CPU

- GPU: not required

- Workload: lightweight tabular statistics, nearest-neighbor search, matrix operations, and visualization

- Compute recommendation: CPU is fully sufficient

# ⚠️ Statistical & Interpretive Considerations 

- The top-5% rule is a ranking-based analytical choice, not a clinical threshold.

- Outlier status depends on the distance metric and neighborhood definition; disagreement between methods is therefore informative rather than inherently erroneous.

- Mahalanobis distance depends on the estimated covariance structure and can behave differently from purely geometric metrics.

- The `sex` predictor is binary even though it appears numerically standardized in the dataset.

- Sensitivity to k and feature selection should be checked before treating a detection as robust.

- Cross-method consensus reflects methodological agreement, not a diagnosis or validated clinical abnormality.

# 📚 References & Further Reading 

| **Reference** | **Description** |
|---|---|
| **scikit-learn — Diabetes dataset** | Dataset description, feature definitions, and loader documentation |
| **Efron et al. (2004) — Least Angle Regression** | Original publication associated with the diabetes data used by scikit-learn |
| **K-Nearest Neighbors literature** | Foundation for local distance-based scoring |
| **Mahalanobis distance literature** | Foundation for covariance-aware multivariate distance |

**Primary dataset source**

- scikit-learn — Diabetes dataset  
  https://scikit-learn.org/stable/datasets/toy_dataset.html#diabetes-dataset

**Original study context**

- Efron, Hastie, Johnstone & Tibshirani (2004). *Least Angle Regression.*

# 🏁 Final Takeaway  

- Geometric and covariance-aware methods capture complementary forms of multivariate anomaly.

- A robust core of patients remains detectable across multiple metrics and scoring variants.

- Method-specific cases such as Patients 76 and 23 show why disagreement can be analytically useful.

- Average-KNN retained 17 patients across k = 5, 10, and 20, compared with 15 for standard KNN.

- Outlier flags describe unusual data patterns and should not be interpreted as clinical diagnoses.

**Skills:** outlier detection · K-Nearest Neighbors · Average-KNN · Euclidean distance · Manhattan distance · Mahalanobis distance · covariance-aware analysis · feature standardization · sensitivity analysis · Spearman rank correlation · method agreement analysis · multivariate interpretation

# 👩‍💻 Author 

**Hajar Ibrahimi**

CBBDA Master's Student · FMPR, Mohammed V University, Morocco

GitHub: [Hajar Ibrahimi](https://github.com/Hajar-Ibrahimi)

Kaggle: [ibhajar](https://www.kaggle.com/ibhajar)

**🎯 Final Perspective:** No single outlier-detection method provides a universal definition of abnormality. Geometric methods reveal observations that are isolated from their neighbors, while covariance-aware methods reveal unusual multivariate relationships. Using both perspectives together makes method agreement meaningful and method disagreement informative.

*Made through learning, refined through understanding, and shared in the spirit of beneficial knowledge — learned, carried, and passed forward.*