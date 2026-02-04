# K-Means Customer Segmentation on Marketing Dataset

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

Unsupervised learning project that segments marketing data using **K-Means clustering**. The analysis identifies optimal customer groups based on Age, Income, and Spending, with meaningful segment names derived from the visualizations.

---

## 📋 Overview

This project addresses the following tasks:

1. **Find the optimal number of clusters** for K-Means using the Elbow method and Silhouette score
2. **Cluster the marketing data** with the optimal K
3. **Visualize** Income vs Spending and Income vs Age for all clusters
4. **Assign meaningful names** to each customer segment based on the visualizations

---

## 📊 Dataset

| Column    | Description                    |
|-----------|--------------------------------|
| Age       | Customer age                   |
| Income    | Customer income level          |
| Spending  | Customer spending level        |

---

## 🔬 Methodology

- **Standardization**: Features (Age, Income, Spending) are scaled using `StandardScaler` for K-Means
- **Optimal K**: Evaluated for k = 2 to 10; chosen by maximum Silhouette score
- **Clustering**: K-Means with the optimal number of clusters
- **Segment naming**: Rules based on centroid comparisons to dataset medians

---

## 📈 Results

### Optimal Number of Clusters

Both the Elbow method and Silhouette score support **k = 6** as the optimal number of clusters:

![Optimal K](images/optimal_k.png)

### Income vs Spending by Segment

This scatter plot shows how spending relates to income across customer segments. High-income, high-spending customers form a distinct "High Value" group, while low-income, high-spending customers represent "Big Spenders."

![Income vs Spending](images/income_vs_spending.png)

### Income vs Age by Segment

Age and income relationships reveal additional segment characteristics—for example, younger big spenders vs. older frugal customers.

![Income vs Age](images/income_vs_age.png)

---

## 🏷️ Customer Segment Names

| Segment | Description |
|---------|-------------|
| **High Value** | High income, high spending |
| **Savvy Savers** | High income, low spending |
| **Big Spenders** | High spending, lower income |
| **Budget / Frugal (Older)** | Low income, low spending, older customers |
| **Budget / Frugal (Younger)** | Low income, low spending, younger customers |
| **Budget** | Low income, low spending, mid-age |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
git clone https://github.com/Amankhan2370/kmeans-customer-segments.git
cd kmeans-customer-segments
pip install -r requirements.txt
```

### Run the Analysis

Open the Jupyter notebook and run all cells:

```bash
jupyter notebook kmeans_marketing_assignment.ipynb
```

Or execute from the command line:

```bash
jupyter nbconvert --to notebook --execute kmeans_marketing_assignment.ipynb
```

---

## 📁 Project Structure

```
kmeans-customer-segments/
├── kmeans_marketing_assignment.ipynb   # Main analysis notebook
├── market_ds.csv                       # Marketing dataset
├── requirements.txt                    # Python dependencies
├── images/                             # Generated visualizations
│   ├── optimal_k.png
│   ├── income_vs_spending.png
│   └── income_vs_age.png
└── README.md
```

---

## 📦 Dependencies

- pandas
- numpy
- matplotlib
- scikit-learn

---

## 👤 Author

**Aman Khan**  
GitHub: [@Amankhan2370](https://github.com/Amankhan2370)

---

## 📄 License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
