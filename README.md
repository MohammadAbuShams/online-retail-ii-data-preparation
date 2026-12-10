# Online Retail II — Data Cleaning & Data Preparation

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Sparse%20Matrices-8CAAE6?logo=scipy&logoColor=white)

## 📌 Project Overview

An end-to-end data preprocessing project using the **Online Retail II** dataset.

The project explores, cleans, transforms, and prepares real-world retail transaction data for frequent pattern mining and market basket analysis.

Each preprocessing step includes Python implementation, statistical interpretation, and methodological justification.

### Academic Information

- **Author:** Mohammad Abu Shams
- **Course:** ASDS7391 – Data Mining
- **Program:** Master's in Applied Statistics and Data Science
- **University:** Birzeit University

---

## 📊 Dataset Description

The Online Retail II dataset contains **1,067,371 transaction records** from a UK-based online retailer between December 2009 and December 2011.

The retailer mainly sells gift items to individuals and wholesalers.

| Worksheet | Records |
|---|---:|
| Year 2009–2010 | 525,461 |
| Year 2010–2011 | 541,910 |
| **Total** | **1,067,371** |

### Dataset Attributes

| Attribute | Description |
|---|---|
| Invoice | Transaction identifier |
| StockCode | Product identifier |
| Description | Product name or description |
| Quantity | Number of units recorded |
| InvoiceDate | Transaction date and time |
| Price | Unit price in British pounds (£) |
| Customer ID | Customer identifier |
| Country | Customer's country |

**Dataset Source:** [UCI Machine Learning Repository – Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

---

## 🎯 Project Objectives

- Understand and explore real-world transactional data.
- Identify and address data quality issues.
- Apply appropriate statistical and data mining techniques.
- Perform data integration, reduction, and transformation.
- Apply feature engineering.
- Prepare transactions for frequent pattern mining.
- Validate the final prepared dataset.

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[Original Dataset] --> B[Data Integration]
    B --> C[Random Sampling - 50%]
    C --> D[Exploratory Data Analysis]
    D --> E[Data Quality Assessment]
    E --> F[Data Cleaning]
    F --> G[Non-product Filtering]
    G --> H[Data Reduction]
    H --> I[Data Transformation]
    I --> J[Feature Engineering]
    J --> K[Sparse Boolean Matrix]
    K --> L[Final Validation]
    L --> M[Ready for Frequent Pattern Mining]
```

---

## 1️⃣ Random Sampling

The two Excel worksheets were combined into a single dataset.

A random sample of 50% was selected without replacement using a fixed random seed to ensure reproducibility.

All subsequent analysis, cleaning, and preparation steps were performed exclusively on the sampled dataset.

| Dataset | Records | Attributes |
|---|---:|---:|
| Original Dataset | 1,067,371 | 8 |
| Sampled Dataset | 533,686 | 8 |

---

## 2️⃣ Part A — Data Understanding and Exploration

Exploratory data analysis was performed to understand the dataset structure, distributions, relationships, and potential data quality issues.

### Techniques Applied

- Dataset exploration.
- Attribute type identification.
- Descriptive statistics.
- Frequency distributions.
- Histograms and bar charts.
- Data quality assessment.
- Pearson correlation analysis.
- Correlation heatmap.
- Z-score normalization.
- Euclidean distance.
- Jaccard similarity.

### Key Findings

| Measure | Result |
|---|---:|
| Sample Size | 533,686 |
| Missing Customer IDs | 121,710 |
| Missing Descriptions | 2,247 |
| Duplicate Records | 8,707 |
| Pearson Correlation | -0.0010 |
| Jaccard Similarity (Selected Invoice Pair) | 0.0357 |

The Pearson correlation result indicates almost no linear relationship between quantity and unit price in the uncleaned sample.

Z-score normalization was applied before calculating Euclidean distances because the numerical attributes have different scales.

---

## 3️⃣ Part B — Data Cleaning

Several data cleaning techniques were applied to improve data quality while preserving information relevant to the analysis.

| Data Quality Issue | Treatment |
|---|---|
| Duplicate Records | Removed exact duplicate records |
| Missing Customer IDs | Attempted recovery using invoice identifiers |
| Missing Descriptions | Recovered descriptions using stock codes |
| Incorrect Data Types | Converted attributes to appropriate data types |
| Inconsistent Values | Standardized text formatting |
| Cancelled Invoices | Excluded cancellation records |
| Negative Quantities | Excluded non-positive quantities |
| Invalid Prices | Excluded non-positive prices |
| Potential Outliers | Investigated using boxplots and IQR |

### Outlier Investigation

The Interquartile Range (IQR) method was used to identify potential outliers.

| Attribute | Potential Outliers | Percentage |
|---|---:|---:|
| Quantity | 27,097 | 5.29% |
| Price | 39,809 | 7.77% |
| Combined | 66,590 | 13.00% |

Potential outliers were not automatically removed because extreme values may represent legitimate transactions, including wholesale purchases.

### Cleaning Results

| Measure | Before Cleaning | After Cleaning |
|---|---:|---:|
| Records | 533,686 | 512,106 |
| Missing Customer IDs | 121,710 | 116,209 |
| Missing Descriptions | 2,247 | 0 |
| Duplicate Records | 8,707 | 0 |
| Cancelled Invoice Records | 9,840 | 0 |
| Non-positive Quantities | 11,583 | 0 |
| Non-positive Prices | 3,185 | 0 |

### Cleaning Performance

- **21,580** records removed.
- **4.04%** of sampled records excluded.
- **95.96%** of sampled records retained.
- **1,648** missing descriptions recovered.

Missing Customer IDs were retained because customer identification is not required for invoice-based frequent pattern mining.

---

## 4️⃣ Part C — Data Preparation

The cleaned dataset was transformed into a suitable representation for market basket analysis.

### Data Integration

The two Excel worksheets were integrated into a unified dataset before random sampling.

### Non-product Filtering

Non-standard stock codes were investigated based on their descriptions.

Records representing the following categories were excluded:

- Postage and delivery charges.
- Financial adjustments.
- Bank charges.
- Discounts.
- Unidentified manual entries.
- Amazon fees.
- Test records.
- Gift vouchers.

Valid products with non-standard stock codes were retained.

A total of **2,290 non-product records** were excluded to focus the analysis on identifiable physical products.

### Data Reduction

Only the attributes required for frequent pattern mining were selected:

- `Invoice`
- `StockCode`

Repeated invoice-product pairs were reduced to unique pairs because the analysis focuses on product presence rather than quantity.

| Measure | Result |
|---|---:|
| Original Attributes | 8 |
| Selected Attributes | 2 |
| Attribute Reduction | 75% |
| Repeated Invoice-Product Pairs Removed | 3,075 |
| Unique Invoice-Product Pairs | 506,741 |

### Data Transformation

Individual product records were grouped by invoice to create transaction-level data.

Example:

| Invoice | Items |
|---|---|
| T100 | Product A, Product B, Product E |
| T200 | Product B, Product D |
| T300 | Product A, Product C |

### Feature Engineering

A new feature called `Basket Size` was created to represent the number of distinct observed products in each invoice.

| Statistic | Basket Size |
|---|---:|
| Mean | 13.63 |
| Median | 8 |
| Minimum | 1 |
| Maximum | 563 |

Normalization and discretization were not required for the final transaction representation because frequent pattern mining focuses on product presence rather than numerical magnitudes.

---

## 🧺 Transaction Preparation for Frequent Pattern Mining

The transaction dataset was converted into a **Sparse Boolean Transaction Matrix**.

- Each row represents an invoice.
- Each column represents a distinct product.
- `True` indicates that the product is observed in the sampled transaction.
- `False` indicates that the product is not observed in the sampled transaction.

### Example

| Invoice | Product A | Product B | Product C | Product D | Product E |
|---|---|---|---|---|---|
| T100 | True | True | False | False | True |
| T200 | False | True | False | True | False |
| T300 | True | False | True | False | False |

### Final Matrix Statistics

| Metric | Result |
|---|---:|
| Transactions | 37,181 |
| Distinct Products | 4,636 |
| Total Matrix Cells | 172,371,116 |
| Present Product Entries | 506,741 |
| Matrix Density | 0.2940% |
| Matrix Sparsity | 99.7060% |
| Validation Checks Passed | 9/9 |

Sparse matrix representation was selected to reduce memory consumption while preserving product presence information.

---

## 📈 Final Results

| Processing Stage | Rows | Columns |
|---|---:|---:|
| Original Dataset | 1,067,371 | 8 |
| Sampled Dataset | 533,686 | 8 |
| Cleaned Dataset | 512,106 | 8 |
| Product Records | 509,816 | 8 |
| Unique Invoice-Product Pairs | 506,741 | 2 |
| Transaction Dataset | 37,181 | 3 |
| **Sparse Boolean Matrix** | **37,181** | **4,636** |

### Key Achievements

- Reproducible random sampling.
- Comprehensive exploratory data analysis.
- Improved data quality.
- 95.96% data retention after cleaning.
- 75% attribute reduction.
- Memory-efficient transaction representation.
- All nine implemented validation checks passed.

---

## 🛠️ Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Sparse matrix construction |
| Jupyter Notebook | Interactive data analysis |
| Google Colab | Development environment |
| Openpyxl | Excel data import |

---

## 📂 Repository Structure

```text
online-retail-ii-data-preparation/
│
├── README.md
└── ASDS7391_Assignment_1(3).ipynb
```

The Jupyter Notebook contains all Python code, visualizations, outputs, explanations, interpretations, and methodological justifications.

---

## 🚀 How to Run

### 1. Download the Dataset

Download the Online Retail II dataset from:

https://archive.ics.uci.edu/dataset/502/online+retail+ii

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy openpyxl notebook
```

### 3. Run the Notebook

Place `online_retail_II.xlsx` in the same directory as the notebook, or upload it to Google Colab.

Open the notebook and execute all cells in order.

Keep the random seed unchanged to reproduce the sampled dataset.

---

## ⚠️ Limitations

- Random sampling was performed at the record level. Therefore, some invoices may not contain all their original products.
- Cancellation records were excluded without reconciling them with their corresponding purchases.
- The cleaned dataset represents positive purchase records rather than net completed sales.
- Non-product filtering was based on the identified stock codes and their descriptions.

---

## 🔮 Future Work

The prepared transaction dataset can be used for:

- Apriori Algorithm.
- FP-Growth Algorithm.
- Frequent Itemset Mining.
- Association Rule Mining.
- Market Basket Analysis.
- Product Recommendation Systems.

These methods represent potential extensions and were not implemented in this project.

---

## 📝 Conclusion

This project demonstrates a reproducible data preprocessing workflow using real-world retail transaction data.

Data understanding, cleaning, integration, reduction, transformation, and feature engineering techniques were applied to prepare the dataset for frequent pattern mining.

The final result is a validated, memory-efficient sparse Boolean transaction matrix containing **37,181 transactions and 4,636 distinct products**.

---

## 📚 Reference

Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository.

https://doi.org/10.24432/C5CG6D


---

*Developed as an academic project for the ASDS7391 Data Mining course at Birzeit University.*
