<div align="center">

[![Notebook CI](https://github.com/adityadhope14/SmartCart-Clustering-System/actions/workflows/notebook-ci.yml/badge.svg)](https://github.com/adityadhope14/SmartCart-Clustering-System/actions/workflows/notebook-ci.yml)

# 🛒 SmartCart – Customer Clustering System

### Discovering Customer Behaviour Through Unsupervised Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

![Customers](https://img.shields.io/badge/Customers-2240-success)
![Features](https://img.shields.io/badge/Features-22-blue)
![Clusters](https://img.shields.io/badge/Clusters-4-orange)
![ML](https://img.shields.io/badge/Learning-Unsupervised-purple)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adityadhope14/SmartCart-Clustering-System/blob/main/SmartCart.ipynb)

[📓 Notebook](SmartCart.ipynb) • [📊 Dataset](smartcart_customers.csv) • [📈 Results](#results) • [🚀 Installation](#installation)

</div>

---

## 📌 Project Overview

SmartCart is an unsupervised machine learning project designed to segment customers based on purchasing behaviour, demographics, income and shopping preferences.

The project implements an end-to-end clustering workflow using K-Means, Agglomerative Clustering and Principal Component Analysis (PCA).

## 🎯 Project Objectives

- Identify meaningful customer segments.
- Understand customer purchasing patterns.
- Perform feature engineering and dimensionality reduction.
- Determine the optimal number of clusters.
- Compare clustering algorithms.
- Generate actionable business insights.

## 📊 Dataset

| Attribute | Details |
|---|---|
| Customer Records | 2,240 |
| Original Features | 22 |
| Learning Type | Unsupervised |
| Target Variable | None |
| PCA Components | 3 |
| Selected Clusters | 4 |

<details>
<summary><b>🔍 Explore Dataset Features</b></summary>

- Customer demographics
- Annual income
- Educational qualifications
- Marital status
- Household composition
- Product spending
- Website visits
- Purchase frequency
- Campaign response
- Customer enrollment date

</details>

---

## ⚙️ Machine Learning Workflow

```mermaid
flowchart TD
A[Customer Dataset] --> B[Data Preprocessing]
B --> C[Feature Engineering]
C --> D[One-Hot Encoding]
D --> E[Standard Scaling]
E --> F[PCA]
F --> G[Optimal Cluster Selection]
G --> H[K-Means]
G --> I[Agglomerative Clustering]
H --> J[Cluster Visualization]
I --> J
I --> K[Cluster Characterization]
K --> L[Business Insights]

style A fill:#2563eb,color:#fff
style F fill:#9333ea,color:#fff
style H fill:#ea580c,color:#fff
style I fill:#ea580c,color:#fff
style L fill:#16a34a,color:#fff
```

---

## 🛠️ Implementation

<details>
<summary><b>01 — Data Preprocessing</b></summary>

- Median imputation for missing income values.
- Datetime conversion.
- Removal of unnecessary attributes.
- Categorical data transformation.

</details>

<details>
<summary><b>02 — Feature Engineering</b></summary>

| Feature | Description |
|---|---|
| Age | Customer age |
| Total_Spending | Spending across six product categories |
| Customer_Tenure_Days | Customer enrollment duration |
| Total_Children | Children and teenagers |
| Living_With | Household living arrangement |

</details>

<details>
<summary><b>03 — Encoding and Scaling</b></summary>

- OneHotEncoder
- StandardScaler

</details>

<details>
<summary><b>04 — Principal Component Analysis</b></summary>

PCA reduces the standardized dataset to three principal components for clustering and 3D visualization.

</details>

<details>
<summary><b>05 — Optimal Cluster Selection</b></summary>

- Elbow Method
- Within-Cluster Sum of Squares
- KneeLocator
- Silhouette Score

**Detected Elbow — K = 4**

</details>

<details>
<summary><b>06 — Clustering Algorithms</b></summary>

| Parameter | K-Means | Agglomerative |
|---|---|---|
| Approach | Centroid-based | Hierarchical |
| Clusters | 4 | 4 |
| Random State | 42 | N/A |
| Linkage | N/A | Ward |

</details>

---

<a id="results"></a>

## 📈 Results & Visualizations

### Optimal Cluster Selection

| Elbow Method | Silhouette Analysis |
|:---:|:---:|
| ![](assets/elbow.png) | ![](assets/silhouette.png) |

### 3D Cluster Visualization

| K-Means | Agglomerative Clustering |
|:---:|:---:|
| ![](assets/kmeans.png) | ![](assets/agglomerative.png) |

### Customer Behaviour Analysis

| Cluster Distribution | Income vs Spending |
|:---:|:---:|
| ![](assets/cluster-distribution.png) | ![](assets/income-spending.png) |

---

## 🧠 Cluster Characterization

Actual results from the Agglomerative Clustering model.

| Cluster | Avg. Income | Avg. Spending | Response Rate |
|:---:|---:|---:|---:|
| 🔴 0 | 39,681 | 221.96 | 7.62% |
| 🔵 1 | 72,808 | 1,236.59 | 16.67% |
| 🟡 2 | 36,960 | 165.70 | 14.19% |
| 🟢 3 | 70,723 | 1,190.39 | 32.01% |

<details>
<summary>🔴 <b>Cluster 0 — Budget-Conscious Customers</b></summary>

Lower purchasing expenditure and campaign engagement.

**Suggested Strategy:** Affordable bundles and targeted discounts.

</details>

<details>
<summary>🔵 <b>Cluster 1 — High-Value Customers</b></summary>

Highest average income and spending.

**Suggested Strategy:** Premium products and loyalty rewards.

</details>

<details>
<summary>🟡 <b>Cluster 2 — Low-Spending Customers</b></summary>

Lowest average spending with relatively frequent website visits.

**Suggested Strategy:** Personalized offers and affordable recommendations.

</details>

<details>
<summary>🟢 <b>Cluster 3 — Highly Responsive Customers</b></summary>

High spending and the highest campaign response rate.

**Suggested Strategy:** Exclusive promotions and early-access offers.

</details>

---

## 💻 Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Manipulation |
| Matplotlib | Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Kneed | Elbow Detection |
| Jupyter Notebook | Development |

---

<a id="installation"></a>

## 🚀 Installation & Usage

```bash
git clone https://github.com/adityadhope14/SmartCart-Clustering-System.git
cd SmartCart-Clustering-System
python3 -m pip install -r requirements.txt
python3 -m jupyter notebook SmartCart.ipynb
```

<details>
<summary><b>☁️ Run on Google Colab</b></summary>

Open the Colab button above and execute this in a new first cell.

```python
%pip install kneed
!wget -q https://raw.githubusercontent.com/adityadhope14/SmartCart-Clustering-System/main/smartcart_customers.csv -O smartcart_customers.csv
```

Run all remaining cells sequentially.

</details>

---

## 🔮 Future Improvements

- Interactive Streamlit dashboard
- DBSCAN and Gaussian Mixture Models
- Personalized recommendation system
- Customer churn prediction
- Automated customer profiling

---

## 📚 Learning Outcomes

- Unsupervised Machine Learning
- Customer Segmentation
- Feature Engineering
- Dimensionality Reduction
- Cluster Evaluation
- Business Intelligence

---

<div align="center">

## 👨‍💻 Author

### Aditya Dhope

[![GitHub](https://img.shields.io/badge/GitHub-adityadhope14-181717?style=for-the-badge&logo=github)](https://github.com/adityadhope14)

⭐ **If you find this project useful, consider starring the repository!**

</div>


---

## Project Documentation

| Document | Description |
|---|---|
| [Dataset Documentation](docs/DATASET.md) | Dataset structure and preprocessing |
| [Model Limitations](docs/MODEL_LIMITATIONS.md) | Technical limitations and future validation |
| [Contributing](CONTRIBUTING.md) | Development and contribution guidelines |
| [Security Policy](SECURITY.md) | Security and privacy practices |

## Reproducibility

Dependencies are version-pinned in `requirements.txt`.
GitHub Actions automatically validates notebook execution.
Check the CI badge for the latest validation status.
