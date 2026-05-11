# 🛒 RetailSense — Superstore Sales EDA

## 📌 Project Overview
Exploratory Data Analysis on the popular Superstore Sales dataset 
(9,994 rows, 21 columns) to uncover actionable business insights 
using Python.

## 🎯 Objectives
- Analyze sales and profit trends across categories and regions
- Identify impact of discounts on profitability
- Discover seasonal patterns in sales data
- Provide data-driven business recommendations

## 🛠️ Tech Stack
- Python 3.x
- Pandas & NumPy — Data manipulation
- Matplotlib & Seaborn — Data visualization
- Jupyter Notebook

## 📊 Key Insights
1. 📈 Sales show consistent upward growth from 2014 to 2017
2. 💻 Technology is the highest revenue & profit category
3. 🪑 Furniture has high sales but very low profit — over-discounting issue
4. 📉 Discount has negative correlation with profit (-0.22)
5. 🗺️ West region leads in both sales and profit
6. ⚠️ Central region shows poor profit margins despite moderate sales
7. 🎄 Strong seasonality — sales peak every Oct-Nov-Dec

## 📁 Project Structure
RetailSense-EDA/
│
├── data/
│   └── superstore.csv
├── notebooks/
│   └── RetailSense_EDA.ipynb
├── images/
│   ├── sales_distribution.png
│   ├── monthly_trend.png
│   └── ...
├── requirements.txt
└── README.md

## 🚀 How to Run
1. Clone the repo
2. pip install -r requirements.txt
3. Open notebooks/RetailSense_EDA.ipynb
4. Run all cells

## 📌 Dataset
- Source: Kaggle Superstore Dataset
- Rows: 9,994 | Columns: 21
- Period: 2014 - 2017