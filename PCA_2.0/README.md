# Overview
This practical implements **Principal Component Analysis (PCA)** on the Scikit-learn Wine dataset to perform dimensionality reduction, analyse feature contributions, and visualise differences between three wine cultivars.

# Dataset
- **Samples:** 178
- **Features:** 13 chemical measurements
- **Classes:** 3 wine cultivars
- **Source:** `sklearn.datasets.load_wine()`

# Objectives
- Standardise the dataset using `StandardScaler`.
- Apply PCA with all components.
- Generate scree and cumulative explained-variance plots.
- Determine components required for 90% variance.
- Visualise samples using PC1 and PC2.
- Analyse PC1 feature loadings.

# Key Results

| Metric | Result |
|---|---:|
| PC1 variance | 36.20% |
| PC2 variance | 19.21% |
| PC1 + PC2 | 55.41% |
| Components for 90% variance | 8 |
| Variance retained | 92.02% |

**Top PC1 features:**
1. Flavanoids
2. Total Phenols

PC1 particularly helps distinguish cultivar class_0 from the other two cultivars.

# Technologies Used
Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.

# Conclusion
PCA reduced the dataset from 13 original features to 8 principal components while retaining approximately 92.02% of the total variance. The analysis demonstrated dimensionality reduction, feature contribution analysis, and visualisation of wine cultivar differences.
