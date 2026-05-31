# -AIML-Internship-Week6--SamiUrRehmanKhan
This project applies K-Means, PCA-enhanced K-Means, Hierarchical Clustering, and DBSCAN to the Wholesale Customers dataset for customer segmentation. Multiple clustering metrics, stability analysis, dimensionality reduction, and visualization techniques were used to identify meaningful customer groups and compare algorithm performance.

# Week 6 — Customer Segmentation Using Clustering Algorithms

## Overview

This project focuses on customer segmentation using unsupervised machine learning techniques on the Wholesale Customers dataset. Multiple clustering algorithms were implemented, evaluated, and compared to identify meaningful customer groups based on purchasing behavior.

The project covers the complete clustering workflow, including exploratory data analysis (EDA), feature scaling, dimensionality reduction, cluster validation, stability analysis, hyperparameter tuning, model comparison, and visualization.

---

## Dataset

**Dataset:** Wholesale Customers Dataset

**Rows:** 440

**Columns:** 8

### Features

- Channel
- Region
- Fresh
- Milk
- Grocery
- Frozen
- Detergents_Paper
- Delicassen

### Missing Values

- No missing values were present.

---

## Objectives

The main objectives of this project were:

- Understand customer purchasing behavior
- Discover natural customer segments
- Compare multiple clustering algorithms
- Evaluate cluster quality using standard metrics
- Analyze cluster stability and robustness
- Visualize customer groups effectively
- Generate actionable business insights

---

## Technologies Used

| Library | Purpose |
|----------|----------|
| Python | Core programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| Scikit-Learn | Clustering algorithms and evaluation |
| SciPy | Hierarchical clustering and statistics |
| Joblib | Model persistence |

---

## Clustering Algorithms Implemented

### 1. K-Means Clustering

- Baseline K-Means (K=5)
- Optimal K Selection
- Elbow Method
- Silhouette Analysis

### 2. PCA + K-Means

- Dimensionality Reduction
- Principal Component Analysis
- Clustering on PCA-transformed features

### 3. Hierarchical Clustering

- Ward Linkage
- Complete Linkage
- Average Linkage
- Single Linkage

### 4. DBSCAN

- Density-Based Clustering
- Noise Detection
- Parameter Optimization

---

## Evaluation Metrics

The following clustering evaluation metrics were used:

### Silhouette Score

Measures cluster cohesion and separation.

Higher values indicate better clustering.

### Davies-Bouldin Index

Measures cluster similarity.

Lower values indicate better clustering.

### Calinski-Harabasz Index

Measures cluster separation.

Higher values indicate better clustering.

---

## Key Results

### Best Clustering Quality

| Algorithm | Silhouette Score |
|------------|------------|
| DBSCAN | 0.7151 |
| Hierarchical (Average) | 0.6801 |
| K-Means | 0.6793 |
| PCA + K-Means | 0.6209 |

### Most Stable Algorithm

| Algorithm | Std. Deviation |
|------------|------------|
| K-Means | 0.0030 |
| DBSCAN | 0.0805 |

K-Means demonstrated excellent stability across repeated runs.

DBSCAN achieved the highest clustering quality but was more sensitive to data variations.

---

## Principal Component Analysis

### Explained Variance

| Component | Variance Explained |
|------------|------------|
| PC1 | 84.96% |
| PC2 | 12.71% |
| PC3 | 2.33% |

### Total Variance Retained

97.67%

---

## Customer Segments Identified

### Cluster 0 — Standard Wholesale Buyers

- Majority of customers
- Moderate purchasing behavior
- Consistent spending patterns

### Cluster 1 — High-Volume Retailers

- Extremely high spending
- Large commercial buyers
- High-value customer segment

### Cluster -1 — Outlier Customers

- Unusual purchasing behavior
- Automatically detected by DBSCAN
- Potential niche or exceptional businesses

---

## Cluster Stability Analysis

Bootstrap validation was performed using 20 repeated runs.

Results showed:

- K-Means produced highly consistent clusters
- DBSCAN produced stronger clusters but higher variance
- Stability should be considered alongside clustering quality

---

## Model Persistence

The best-performing clustering model was saved using Joblib.

Generated file:

```text
week6_best_model.pkl
