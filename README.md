# 🛒 End-to-End Data Pipeline: Retail Sales Performance

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458?logo=pandas)
![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?logo=sqlite)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📌 Project Overview

This project demonstrates an end-to-end data pipeline built on the **Superstore Sales** dataset. The goal is to simulate a real-world data workflow: extracting raw data, cleaning and transforming it with Python, loading it into a SQL database, and generating business insights through aggregated queries and visualizations.

---

## 🎯 Objectives

- Build a simple **ETL (Extract → Transform → Load)** pipeline from scratch
- Clean and preprocess raw retail sales data using **Pandas**
- Load structured data into a **SQLite database**
- Write **SQL queries** to extract business insights (sales by region, category, time period)
- Visualize results using **Matplotlib & Seaborn**

---

## 🗂️ Repository Structure

```
retail-sales-pipeline/
│
├── data/
│   └── superstore_sales.csv         # Raw dataset (Kaggle - Superstore Sales)
│
├── notebooks/
│   └── retail_sales_pipeline.ipynb  # Main analysis notebook
│
├── output/
│   ├── sales_by_region.png
│   ├── sales_by_category.png
│   ├── monthly_sales_trend.png
│   └── top10_products.png
│
└── README.md
```

---

## 🔧 Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python 3.x | Core programming language |
| Pandas | Data extraction, cleaning, transformation |
| SQLite3 | Local SQL database for structured storage |
| SQL | Data aggregation and business queries |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis environment |

---

## ⚙️ Pipeline Workflow

```
Raw CSV Data
     │
     ▼
[EXTRACT]   Load raw data with Pandas
     │
     ▼
[TRANSFORM] Clean data: handle nulls, fix dtypes, engineer features
     │
     ▼
[LOAD]      Write clean data into SQLite database
     │
     ▼
[ANALYZE]   Run SQL queries for business insights
     │
     ▼
[VISUALIZE] Generate charts and save to /output
```

---

## 📊 Key Insights

- **West region** generated the highest total sales, while **South region** had the lowest.
- **Technology** was the top-performing category by revenue.
- Sales showed a clear **year-end spike (Q4)**, suggesting seasonal demand patterns.
- The **top 10 products** contributed disproportionately to total revenue.

---

## 📁 Dataset

- **Source:** [Superstore Sales Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Size:** ~10,000 rows, 21 columns
- **Coverage:** US retail orders (2015–2018)

---

## 🚀 How to Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/irppanpilihanrambe/retail-sales-pipeline.git
   cd retail-sales-pipeline
   ```

2. **Install dependencies**
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. **Download the dataset** from [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final), rename to `superstore_sales.csv`, place in `/data`

4. **Run the notebook**
   ```bash
   jupyter notebook notebooks/retail_sales_pipeline.ipynb
   ```

---

## 👤 Author

**Irpan Pilihan Rambe**
📧 irpanpilihann@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/irpanpilihanrambe/)
🔗 [GitHub](https://github.com/irppanpilihanrambe)

---

## 📄 License

MIT License
