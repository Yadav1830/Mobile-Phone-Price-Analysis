# Mobile-Phone-Price-Analysis
Python-based Exploratory Data Analysis of smartphone prices, brands, specifications, customer ratings and estimated revenue.
# 📱 Mobile Phone Price Analysis and Brand Comparison

## 📌 Project Overview

This project focuses on analysing smartphone prices, brands, specifications, customer ratings and estimated revenue using Python.

The main objective is to perform Exploratory Data Analysis (EDA), clean the dataset, identify patterns and generate meaningful business insights that can help retailers understand pricing trends and compare different smartphone brands.

## 🎯 Project Objectives

- Explore and understand smartphone data.
- Identify and handle missing values.
- Check and handle duplicate records.
- Perform feature engineering to create new analytical columns.
- Analyse smartphone price distribution.
- Compare average prices and customer ratings across brands.
- Understand relationships between smartphone specifications and prices.
- Analyse estimated revenue contributions across brands.
- Generate meaningful business insights.

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Project Structure

```text
Mobile-Phone-Price-Analysis/
│
├── Dataset/
│   └── mobile_phone_price_analysis_medium_dataset.csv
│
├── Mobile_Price_EDA.ipynb
│
└── README.md
```

## 📊 Dataset Information

- Total Records: 600
- Original Columns: 16
- Number of Brands: 12
- Dataset Type: Synthetic Educational Dataset

### Important Features

- Brand
- Model
- Launch Year
- Price (INR)
- RAM (GB)
- Storage (GB)
- Battery Capacity (mAh)
- Screen Size (Inches)
- Rear Camera (MP)
- Front Camera (MP)
- Processor Tier
- 5G Support
- Operating System
- Customer Rating
- Units Sold Sample

## 🧹 Data Cleaning and Preprocessing

The following data cleaning activities were performed:

- Checked dataset structure and data types using `info()`.
- Generated statistical summaries using `describe()`.
- Identified missing values using `isnull().sum()`.
- Calculated the percentage of missing values.
- Filled missing values in `Processor_Tier` using the mode.
- Filled missing values in `Customer_Rating` using the median.
- Checked duplicate records using `duplicated().sum()`.

## ⚙️ Feature Engineering

Created two additional columns to support further analysis:

**1. Price_Category**

Categorized smartphones into four price segments using `pd.cut()`:

- Budget
- Mid-Range
- Upper Mid-Range
- Premium

**2. Estimated_Revenue**

Calculated estimated revenue for each smartphone model using:

`Estimated_Revenue = Price_INR × Units_Sold_Sample`

This column was used to analyse estimated revenue contributions across different brands.

## 🔍 Exploratory Data Analysis and Business Questions

The project covers the following 13 business questions:

1. Brand Distribution Analysis
2. Smartphone Price Distribution Analysis
3. Price Category Analysis
4. Brand-wise Average Smartphone Price Analysis
5. RAM vs Smartphone Price Analysis
6. Storage Capacity vs Smartphone Price Analysis
7. Battery Capacity vs Smartphone Price Analysis
8. Processor Tier vs Smartphone Price Analysis
9. 5G Support vs Smartphone Price Analysis
10. Brand-wise Average Customer Rating Analysis
11. Best Value-for-Money Smartphone Brands
12. Smartphone Brand Revenue Contribution Analysis
13. Correlation Analysis of Smartphone Features

## 📈 Data Visualization

Used different visualization techniques to explore and present the data:

- Histogram
- Count Plot
- Bar Plot
- Scatter Plot
- Box Plot
- Pie Chart
- Heatmap

## 💡 Key Findings

- Apple has the highest average smartphone price.
- Xiaomi has the lowest average smartphone price.
- Motorola has the highest average customer rating.
- Premium smartphones have the highest representation in the dataset.
- Storage capacity has the strongest positive correlation with smartphone prices among the numerical features examined.
- Apple contributes the highest percentage of total estimated revenue.
- Motorola, Xiaomi and Realme show a relatively good balance between average price and customer rating.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Data loading and exploration using Pandas.
- Missing value treatment and duplicate checking.
- Data preprocessing and feature engineering.
- Grouping and aggregation using Pandas.
- Statistical analysis and correlation.
- Data visualization using Matplotlib and Seaborn.
- Converting analytical results into business insights.

## ▶️ How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Mobile_Price_EDA.ipynb`.
5. Run the notebook cells to explore the analysis.

## ⚠️ Dataset Disclaimer

This project uses a synthetic educational dataset created for learning and practice purposes.

The units sold values are simulated, and the estimated revenue does not represent actual company revenue or real-world smartphone market performance.

## 👨‍💻 Author

**Harsh Yadav**

Aspiring Data Analyst

Skills: Python | Pandas | NumPy | Matplotlib | Seaborn | Exploratory Data Analysis
