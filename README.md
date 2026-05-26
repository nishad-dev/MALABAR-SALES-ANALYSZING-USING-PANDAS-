# MALABAR-SALES-ANALYSZING-USING-PANDAS
# 📊 Sales Data Analysis Using Python & Pandas

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Pandas-Data%20Processing-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Google%20Colab-Project-orange?style=for-the-badge">
</p>

---

# 📌 Project Overview

This project focuses on performing **Sales Data Analysis** using Python and Pandas in Google Colab.  

The project includes:

- Data loading and preprocessing
- Data cleaning
- Exploratory Data Analysis (EDA)
- Grouping and aggregation
- Pivot table analysis
- Date-time transformation
- Business insights generation
- Exporting cleaned datasets

The main goal is to analyze sales performance and extract meaningful insights from the dataset.

---

# 🎯 Project Objectives

✅ Import and preprocess sales data  
✅ Perform data cleaning and transformation  
✅ Analyze sales trends and business performance  
✅ Generate customer and product insights  
✅ Perform grouping and aggregation analysis  
✅ Create pivot tables for reporting  
✅ Export cleaned data for future use  

---

# 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data Analysis |
| Pandas | Data Processing |
| Google Colab | Development Environment |
| CSV Dataset | Data Source |

---

# 📂 Dataset Features

The dataset contains:

- Order Date
- Customer Name
- Product
- Category
- City
- Discount
- Total Amount
- Profit

---

# 🧹 Data Cleaning & Preprocessing

The following preprocessing steps were performed:

- Converted date columns into datetime format
- Extracted order month from order date
- Checked missing values
- Checked duplicate records
- Analyzed data structure and column types
- Generated descriptive statistics

---

# 📊 Exploratory Data Analysis (EDA)

Performed analysis on:

✨ City-wise Sales  
✨ Product-wise Sales  
✨ Monthly Sales Trends  
✨ Category Performance  
✨ Customer Purchase Analysis  
✨ Discount Impact Analysis  

---

# 📈 Key Operations Performed

## Data Inspection

```python
data.head()
data.tail()
data.info()
data.describe()
```

---

# 🔍 Null & Duplicate Analysis

```python
data.isnull().sum()
data.duplicated().sum()
```

---

# 📅 Date Transformation

```python
data["Order_Date"]=pd.to_datetime(data["Order_Date"])
data["Order_Month"]=data["Order_Date"].dt.month_name()
```

---

# 📊 GroupBy Analysis

```python
data.groupby("City")["Total_Amount"].sum()
```

```python
data.groupby("Product")["Total_Amount"].sum()
```

```python
data.groupby("Order_Month")["Total_Amount"].sum()
```

---

# 📌 Pivot Table Analysis

```python
pd.pivot_table(
    data,
    values="Total_Amount",
    index="City",
    columns="Product",
    aggfunc="sum"
)
```

---

# 💡 Business Insights Generated

📌 Identified top-performing cities  
📌 Analyzed highest-selling products  
📌 Evaluated monthly sales performance  
📌 Tracked customer purchasing trends  
📌 Measured category-wise sales contribution  

---

# 📁 Exporting Cleaned Dataset

```python
data.to_csv("cleaned_sales_data.csv", index=False)
```

---

# 🚀 Project Workflow

```mermaid
graph LR
A[Dataset Import] --> B[Data Cleaning]
B --> C[Date Transformation]
C --> D[EDA & GroupBy Analysis]
D --> E[Pivot Table Analysis]
E --> F[Business Insights]
F --> G[Export Cleaned Data]
```

---

# 📁 Project Structure

```bash
Sales-Data-Analysis/
│
├── Dataset/
├── Sales_Analysis.ipynb
├── cleaned_sales_data.csv
├── README.md
└── requirements.txt
```

---

# 💡 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Transformation
- GroupBy Analysis
- Pivot Table Analysis
- Business Reporting
- Data Exporting
- Python Programming

---

# 🔥 Future Improvements

- Add interactive visualizations
- Build Power BI dashboard
- Integrate Machine Learning forecasting
- Deploy as a web application

---

# 👨‍💻 Author

## Muhammed Nishad PM

💼 Aspiring Data Analyst  
📊 Python | SQL | Power BI | Excel  

---

# ⭐ Support

If you found this project useful, give it a ⭐ on GitHub!

---
