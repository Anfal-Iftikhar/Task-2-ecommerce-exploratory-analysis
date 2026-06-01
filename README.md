# Task-2-ecommerce-exploratory-analysis
Exploratory Data Analysis on 1,200 e-commerce orders  distributions, correlations, and categorical breakdowns using pandas &amp; seaborn
# 🔍 ecommerce-exploratory-analysis

> **DecodeLabs Industrial Training Kit — Project 2**  
> Batch 2026 | Data Analytics Track

## 📌 Project Overview

With a clean dataset in hand, this project dives into **Exploratory Data Analysis (EDA)** — the process of understanding the data's structure, spotting patterns, uncovering anomalies, and forming hypotheses before any formal modelling begins.

Using the cleaned e-commerce orders dataset, this project answers critical business questions through statistical summaries, distribution analysis, and correlation studies using Python.
## 🎯 Objectives

- Compute descriptive statistics (mean, median, std, skewness, kurtosis)
- Analyze distributions of numerical columns (Revenue, Quantity, UnitPrice)
- Explore categorical breakdowns (Product, OrderStatus, PaymentMethod, ReferralSource)
- Detect correlations between numerical variables
- Identify top-performing products and customer segments
- Summarize findings into a structured analytical report
## 🗂️ Dataset

| Property | Detail |
|---|---|
| File | `Project1_Cleaned_Dataset.xlsx` |
| Records | 1,200 orders |
| Columns | 15 |
| Date Range | January 2023 – June 2025 |
## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.x | Core language |
| pandas | Data manipulation |
| numpy | Statistical computation |
| matplotlib | Basic plotting |
| seaborn | Statistical visualizations |
| scipy | Skewness, kurtosis, correlation tests |
## 📁 Project Structure

ecommerce-exploratory-analysis/
│
├── data/
│   └── Project1_Cleaned_Dataset.xlsx   # Input dataset
│
├── plots/                               # Auto-generated EDA charts
│   ├── revenue_distribution.png
│   ├── product_order_counts.png
│   ├── payment_method_breakdown.png
│   ├── correlation_heatmap.png
│   └── orderstatus_counts.png
│
├── Project2_EDA.py                      # Main Python script
├── requirements.txt
└── README.md

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/your-username/ecommerce-exploratory-analysis.git
cd ecommerce-exploratory-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the EDA script
python Project2_EDA.py
## 🔑 Key Analyses Performed

### 1. Descriptive Statistics
- Mean, median, standard deviation, min/max for Revenue, Quantity, UnitPrice, ItemsInCart
- Skewness and kurtosis to understand distribution shape
### 2. Distribution Analysis
- Histograms and KDE plots for Revenue and UnitPrice
- Identified right-skewed revenue distribution driven by high-value orders
### 3. Categorical Analysis
- Order count and revenue breakdown by Product, PaymentMethod, OrderStatus, ReferralSource, CouponCode
- Identified most and least popular products and channels
### 4. Correlation Study
- Pearson correlation matrix across numerical columns
- Key finding: strong positive correlation between Quantity and TotalRevenue
### 5. Outlier Profiling
- Box plots revealing outliers in UnitPrice and TotalPrice
- High-value orders flagged as top 5% revenue contributors
## 📊 Key Findings
| Insight | Detail |
| Highest revenue product | Laptop |
| Most common payment method | Credit Card |
| Top referral source by order count | Google |
| Avg order value | ~$1,054 |
| Delivered order rate | ~20% |
| Price mismatch rate | ~12% |
.

