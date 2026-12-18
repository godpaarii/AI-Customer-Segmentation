# AI-Powered Customer Segmentation & Retail Intelligence

### An End-to-End Machine Learning and Business Intelligence Project

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

---

## 01. Project Overview

This project presents an end-to-end customer segmentation and retail intelligence solution that combines data analytics, unsupervised machine learning, and business intelligence.

Using historical retail transaction data, the project identifies customer behavior patterns, evaluates customer value, and translates analytical findings into actionable marketing recommendations through an interactive Power BI dashboard.

## 02. Business Objectives

- Understand customer purchasing behavior.
- Identify high-value and inactive customers.
- Discover sales trends and revenue patterns.
- Evaluate product and market performance.
- Develop customer-specific marketing strategies.
- Support data-driven business decision-making.

## 03. Key Business Metrics

| Metric | Value |
|---|---:|
| Original Transactions | 541,909 |
| Cleaned Transaction Records | 389,162 |
| Total Customers | 4,324 |
| Total Orders | 18,339 |
| Recorded Sales Revenue | £8,386,468.76 |
| Average Order Value | £457.30 |
| Unique Product Codes | 3,647 |
| Markets | 37 |
| Repeat Purchase Rate | 65.31% |
| Customer Segments | 4 |

## 04. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Feature Engineering | RFM Analysis |
| Clustering | K-Means |
| Dimensionality Reduction | PCA |
| Business Intelligence | Microsoft Power BI |
| Data Modeling | Star Schema |
| Business Calculations | DAX |
| Development Environment | Google Colab, Jupyter Notebook |
| Version Control | Git, GitHub |

## 05. Project Workflow

1. Business Understanding
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. RFM Feature Engineering
6. Data Preprocessing
7. K-Means Clustering
8. Model Evaluation
9. Customer Profiling
10. Power BI Dashboard Development
11. Project Documentation

## 06. Dataset Overview

The project uses the Online Retail dataset, containing historical transactions from December 2010 to December 2011.

The dataset includes customer identifiers, invoice numbers, product codes, quantities, unit prices, transaction dates, and countries.

**Data Source:** [UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

The data cleaning process includes:

- Missing customer identifier handling
- Duplicate removal
- Cancellation and return analysis
- Invalid quantity and price filtering
- Non-product transaction removal
- Data quality validation

## 07. RFM Feature Engineering

Customers are evaluated using three behavioral features:

| Feature | Description |
|---|---|
| Recency | Days since the customer's most recent purchase |
| Frequency | Number of distinct purchase invoices |
| Monetary | Total recorded customer purchase value |

Logarithmic transformation and standardization are applied to reduce skewness and prepare the features for clustering.

## 08. Machine Learning Model

**Algorithm:** K-Means Clustering

**Learning Type:** Unsupervised Learning

**Number of Clusters:** 4

**Random State:** 42

Multiple cluster configurations were evaluated using internal clustering metrics and business interpretability.

Although the two-cluster solution achieved a higher silhouette score, the four-cluster solution was selected because it provides more actionable customer profiles.

PCA was used to visualize customer segments in two-dimensional space.

## 09. Model Evaluation

| Evaluation Metric | Result |
|---|---:|
| Silhouette Score | 0.3367 |
| Davies-Bouldin Index | 1.0135 |
| Calinski-Harabasz Index | 3354.99 |
| PCA Explained Variance | 93.95% |
| Random Seed Stability — Mean ARI | 0.9457 |
| Subsampling Stability — Mean ARI | 0.9260 |

The model demonstrates strong clustering stability across the tested random seeds and subsampling experiments, although some overlap between customer segments remains.

## 10. Customer Segmentation Results

| Segment | Customers | Customer Share | Revenue Share |
|---|---:|---:|---:|
| Champions | 725 | 16.77% | 65.21% |
| Regular Customers | 1,186 | 27.43% | 23.40% |
| Potential Loyalists | 863 | 19.96% | 5.23% |
| Inactive Customers | 1,550 | 35.85% | 6.16% |

### Champions

High-value and highly engaged customers.

**Recommended Strategy:** Retain and Reward

### Regular Customers

Consistent customers with opportunities for increased spending.

**Recommended Strategy:** Grow Customer Value

### Potential Loyalists

Recently active customers with opportunities for stronger engagement.

**Recommended Strategy:** Build Loyalty

### Inactive Customers

Customers with low purchase frequency and long periods of inactivity.

**Recommended Strategy:** Reactivate

## 11. Key Business Insights

- Champions represent approximately 17% of customers but contribute over 65% of recorded sales revenue.
- Approximately 27% of customers generate 80% of recorded sales revenue.
- The overall repeat purchase rate is 65.31%.
- The United Kingdom contributes approximately 82.30% of recorded sales revenue.
- November 2011 was the strongest complete month in terms of recorded sales.
- Inactive customers represent the largest customer segment, creating a potential opportunity for targeted reactivation campaigns.

## 12. Power BI Dashboard

The Retail Intelligence dashboard consists of five interactive analytical pages.

### Executive Overview

![Executive Overview](Images/Screenshot%202026-12-18%20174051.png)

### Customer Segmentation

![Customer Segmentation](Images/Screenshot%202026-12-18%20174100.png)

### Product Intelligence

![Product Intelligence](Images/Screenshot%202026-12-18%20174110.png)

### Market Intelligence

![Market Intelligence](Images/Screenshot%202026-12-18%20174119.png)

### Marketing Strategy

![Marketing Strategy](Images/Screenshot%202026-12-18%20174126.png)

## 13. Repository Structure

```text
AI-Customer-Segmentation/
│
├── Notebooks/
│   ├── Data_Understanding.ipynb
│   ├── Data_Cleaning.ipynb
│   ├── EDA.ipynb
│   ├── RFM_Analysis.ipynb
│   ├── Data_Preprocessing.ipynb
│   ├── KMeans_Model.ipynb
│   ├── Model_Evaluation.ipynb
│   ├── Customer_Profiling.ipynb
│   └── Project_Documentation.ipynb
│
├── Models/
│   ├── kmeans_model.pkl
│   ├── rfm_preprocessor.pkl
│   └── segment_names.pkl
│
├── Dashboard/
│   └── AI_Customer_Segmentation.pbix
│
├── Images/
├── requirements.txt
├── .gitignore
└── README.md
```

## 14. Getting Started

Clone the repository:

```bash
git clone https://github.com/godpaarii/AI-Customer-Segmentation.git
cd AI-Customer-Segmentation
```

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Download the Online Retail dataset from the UCI Machine Learning Repository and place it in the appropriate data directory.

Update the Google Drive paths in the notebooks to match your local or Colab environment.

Run the notebooks in the order shown in the repository structure to reproduce the analytical workflow.

Open the PBIX file using Microsoft Power BI Desktop to explore the dashboard. Data source paths may need to be updated before refreshing the report.

## 15. Project Limitations

- Customer segmentation is based on historical purchasing behavior.
- The model does not include demographic or marketing campaign data.
- Recorded sales revenue is not equivalent to accounting net revenue or profit.
- The final month of the dataset is incomplete.
- Clustering stability does not establish performance on independent future customer data.
- Marketing recommendations are proposed strategies and have not been experimentally validated.

## 16. Future Improvements

- Customer Lifetime Value prediction
- Customer churn prediction
- Advanced clustering algorithms
- Automated customer segmentation pipelines
- Marketing campaign performance evaluation
- Integration with real-time retail data

## 17. Author

**Parsa Yazdanpanah**

Data Analytics | Business Intelligence | Machine Learning

[GitHub Profile](https://github.com/godpaarii)

---

*Transforming retail data into actionable business intelligence.*
