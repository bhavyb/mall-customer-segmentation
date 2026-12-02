<h1 align="center">🛍️ Mall Customer Segmentation</h1>
<p align="center"><b>Unsupervised Learning (PR1): K-Means · Hierarchical · DBSCAN</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Clusters-5-CC0000" alt="Clusters">
  <img src="https://img.shields.io/badge/Best%20Silhouette-0.555-CC0000" alt="Silhouette">
</p>

<p align="center">
  Segmenting 200 mall customers into meaningful groups using three clustering algorithms, then turning the segments into business actions.
</p>

---

## 📑 Table of Contents

- [Project Overview](#overview)
- [Dataset](#dataset)
- [Project Workflow](#workflow)
- [1. Exploratory Data Analysis (EDA)](#eda)
- [2. Feature Scaling & Selection](#scaling)
- [3. K-Means Clustering](#kmeans)
- [4. Agglomerative Hierarchical Clustering](#hierarchical)
- [5. DBSCAN](#dbscan)
- [6. Algorithm Comparison](#comparison)
- [Business Insights](#insights)
- [Video Explanation](#video)
- [Repository Structure](#structure)
- [How to Run](#howto)
- [Tools Used](#tools)

---

<a id="overview"></a>

## 🎯 Project Overview

A shopping mall wants to understand **who its customers are** so it can run smarter marketing campaigns. This project groups customers by **Annual Income** and **Spending Score** using three unsupervised learning algorithms:

| Algorithm | Type | Idea |
|---|---|---|
| **K-Means** | Centroid-based | Assign each customer to the nearest cluster centre |
| **Agglomerative (Ward)** | Hierarchical | Merge the most similar customers step by step |
| **DBSCAN** | Density-based | Find dense regions; mark isolated customers as noise |

> **Key result:** K-Means with **k = 5** gives the best and most interpretable segmentation (Silhouette = **0.555**).

---

<a id="dataset"></a>

## 📊 Dataset

| Detail | Value |
|---|---|
| **Name** | Mall Customer Segmentation Data |
| **Source** | [Kaggle](https://www.kaggle.com/datasets/arnikaer/mall-customerscsv) |
| **File** | `Mall_Customers.csv` |
| **Size** | 200 rows × 5 columns, no missing values, no duplicates |
| **License** | CC0: Public Domain |

| Column | Description |
|---|---|
| `CustomerID` | Unique ID (dropped before modelling) |
| `Gender` | Male / Female (encoded 0/1) |
| `Age` | Age in years (18 to 70) |
| `Annual_Income` | Income in thousand USD (15 to 137) |
| `Spending_Score` | Mall-assigned score, 1 (low) to 100 (high) |

---

<a id="workflow"></a>

## 🔄 Project Workflow

```
Load Data → Clean & Encode → EDA → Scale (StandardScaler) → Select 2 Features
      → K-Means → Hierarchical → DBSCAN → Compare (3 metrics) → Business Insights
```

---

<a id="eda"></a>

## 🔍 1. Exploratory Data Analysis (EDA)

### Feature distributions
Most customers are in their 20s to 40s, earn about 40 to 90 k$, and have a spending score centred around 50.

<p align="center">
  <img src="Screenshots/Distribution_of_Age_Annual_Income_Spending_Score.png" width="900" alt="Feature distributions">
  <br><em>Figure 1: Histograms with KDE for Age, Annual Income and Spending Score</em>
</p>

### Pairplot
In the **Annual Income vs Spending Score** panel, about **5 natural groups** are visible.

<p align="center">
  <img src="Screenshots/Pairplot_of_Features.png" width="700" alt="Pairplot">
  <br><em>Figure 2: Pairplot of all features</em>
</p>

### Correlation heatmap
- `Age` and `Spending_Score` have a weak negative correlation (**-0.33**).
- `Annual_Income` and `Spending_Score` are almost uncorrelated (**0.01**), which is why clustering is needed.

<p align="center">
  <img src="Screenshots/Correlation_Heatmap.png" width="550" alt="Correlation heatmap">
  <br><em>Figure 3: Correlation heatmap</em>
</p>

---

<a id="scaling"></a>

## ⚖️ 2. Feature Scaling & Selection

- **StandardScaler** is applied to `Age`, `Annual_Income` and `Spending_Score` (mean = 0, std = 1).
- **Why?** K-Means, Hierarchical and DBSCAN are distance-based. Without scaling, `Annual_Income` (range 15 to 137) would dominate `Spending_Score` (range 1 to 100).
- **`df_2f`** (`Annual_Income` + `Spending_Score`) is used for all clustering, because it gives clearly separable clusters and allows direct 2D visualisation.

---

<a id="kmeans"></a>

## 🎯 3. K-Means Clustering

### Choosing k
Both the **Elbow method** and the **Silhouette score** point to **k = 5**.

<table>
  <tr>
    <td align="center"><img src="Screenshots/Elbow_Method_for_Optimal_k.png" width="430" alt="Elbow"><br><em>Figure 4: Elbow method (bend at k = 5)</em></td>
    <td align="center"><img src="Screenshots/Silhouette_Score_for_Different_k.png" width="430" alt="Silhouette"><br><em>Figure 5: Silhouette score (peak at k = 5, 0.555)</em></td>
  </tr>
</table>

### Final clusters
<p align="center">
  <img src="Screenshots/KMeans_Clustering_Annual_Income_vs_Spending_Score.png" width="650" alt="K-Means clusters">
  <br><em>Figure 6: K-Means clusters with centroids (black X)</em>
</p>

### Cluster profiles

| Cluster | Avg Age | Avg Income (k$) | Avg Spending | Segment |
|:-:|:-:|:-:|:-:|---|
| 1 | 32.7 | 86.5 | 82.1 | 💎 **Premium Spenders** |
| 3 | 41.1 | 88.2 | 17.1 | 🧐 **Careful Rich** |
| 2 | 25.3 | 25.7 | 79.4 | 🛍️ **Trendy Shoppers** |
| 4 | 45.2 | 26.3 | 20.9 | 💰 **Budget Savers** |
| 0 | 42.7 | 55.3 | 49.5 | 🙂 **Average Shoppers** |

---

<a id="hierarchical"></a>

## 🌳 4. Agglomerative Hierarchical Clustering

**Ward linkage** merges clusters so that the increase in within-cluster variance is as small as possible. The cut line crosses **5 vertical lines**, so the dendrogram also suggests **5 clusters**.

<p align="center">
  <img src="Screenshots/Dendrogram_Agglomerative_Clustering_Ward_linkage.png" width="900" alt="Dendrogram">
  <br><em>Figure 7: Dendrogram with the cut line for 5 clusters</em>
</p>

<p align="center">
  <img src="Screenshots/Agglomerative_Hierarchical_Clustering_Annual_Income_vs_Spending_Score.png" width="650" alt="Hierarchical clusters">
  <br><em>Figure 8: Hierarchical clusters</em>
</p>

### K-Means vs Hierarchical
The two algorithms agree on almost every customer (only **4 of 200** are assigned differently), and the cluster averages are nearly identical.

<p align="center">
  <img src="Screenshots/Comparison_KMeans_vs_Hierarchical_Clustering.png" width="900" alt="K-Means vs Hierarchical">
  <br><em>Figure 9: K-Means (left) vs Hierarchical (right)</em>
</p>

---

<a id="dbscan"></a>

## 🌌 5. DBSCAN

### Estimating `eps`
The 4-NN distance curve rises sharply after about **0.4 to 0.5**, which is the knee used to choose `eps`.

<p align="center">
  <img src="Screenshots/4-NN_Distance_Plot_Estimating_DBSCAN_eps.png" width="600" alt="4-NN distance plot">
  <br><em>Figure 10: 4-NN distance plot</em>
</p>

### Grid search result
A grid over `eps` ∈ {0.2 … 0.6} and `min_samples` ∈ {3 … 6} was tested. The final choice is **`eps = 0.4`, `min_samples = 5`**, which gives **4 clusters + 15 noise points (7.5%)**.

| Parameter | Meaning |
|---|---|
| `eps` | Neighbourhood radius around a point |
| `min_samples` | Minimum points needed to form a dense region |
| **Noise (-1)** | Points far from any dense region |

<p align="center">
  <img src="Screenshots/DBSCAN_Clustering_Annual_Income_vs_Spending_Score.png" width="650" alt="DBSCAN clusters">
  <br><em>Figure 11: DBSCAN clusters (noise shown as black x)</em>
</p>

> DBSCAN merges *Average Shoppers* and *Trendy Shoppers* into one cluster because the points between them are density-connected.

---

<a id="comparison"></a>

## ⚔️ 6. Algorithm Comparison

<p align="center">
  <img src="Screenshots/Comparison_Clustering_Algorithms.png" width="950" alt="Three-panel comparison">
  <br><em>Figure 12: K-Means vs Hierarchical vs DBSCAN</em>
</p>

| Algorithm | Clusters | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
|---|:-:|:-:|:-:|:-:|
| 🏆 **K-Means** | 5 | **0.555** | **0.572** | **248.649** |
| Hierarchical (Ward) | 5 | 0.554 | 0.578 | 244.410 |
| DBSCAN | 4 | 0.478 | 0.591 | 146.888 |

*DBSCAN's scores exclude its 15 noise points.*

| Feature | K-Means | Hierarchical | DBSCAN |
|---|---|---|---|
| Needs k in advance | ✅ Yes | ✅ Yes (cut) | ❌ No |
| Cluster shape | Spherical | Flexible | Arbitrary |
| Handles noise | ❌ No | ❌ No | ✅ Yes |
| Every point assigned | ✅ | ✅ | ❌ (noise = -1) |
| Best for | Interpretable segments | Showing hierarchy | Unknown shapes / outliers |

---

<a id="insights"></a>

## 💡 Business Insights

| Segment | Marketing action |
|---|---|
| 💎 **Premium Spenders** (high income, high spend) | Loyalty programme and VIP membership |
| 🧐 **Careful Rich** (high income, low spend) | Personalised luxury offers |
| 🛍️ **Trendy Shoppers** (low income, high spend) | EMI plans and discount deals |
| 💰 **Budget Savers** (low income, low spend) | Budget promotions and value combos |
| 🙂 **Average Shoppers** (mid income, mid spend) | Seasonal offers and loyalty points |

**Biggest opportunity:** *Careful Rich* customers earn as much as *Premium Spenders* but spend far less. Converting them is the fastest way to grow revenue.

**Recommended algorithm: K-Means (k = 5).** It has the best scores on all three metrics, is the easiest to explain, assigns every customer a segment, and can score new customers by nearest centroid.

---

<a id="video"></a>

## 🎥 Video Explanation

📺 **Watch here:** https://drive.google.com/drive/folders/1_NnocJU12rccsH-GfCtGB6DBVhhqFo2g

The video covers: why scaling is needed, choosing k with Elbow and Silhouette, reading the dendrogram, what `eps` and `min_samples` control, how the three algorithms differ, and the business insights.

---

<a id="structure"></a>

## 📁 Repository Structure

```
mall-customer-segmentation/
├── Mall_Customers.ipynb  # Complete Jupyter notebook (all 7 tasks)
├── UL_PR1.html           # HTML export of the notebook
├── Mall_Customers.csv    # Dataset
├── requirements.txt      # Python dependencies
├── README.md             # Project documentation
└── Screenshots/          # All key plots
```

---

<a id="howto"></a>

## ⚙️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/bhavyb/mall-customer-segmentation.git


# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook Mall_Customers.ipynb
```
Then choose **Kernel → Restart & Run All**.

---

<a id="tools"></a>

## 🧰 Tools Used

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `scikit-learn` · `SciPy` · `Jupyter Notebook`

