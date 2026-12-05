# 📊 Retail Sales & Profitability Analysis

A comprehensive retail sales analysis project using Python to uncover business insights, evaluate product performance, and understand regional profitability.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)

---

## 📌 Project Overview

This project analyzes retail sales data from 2014 to 2017 using Python. The analysis explores monthly sales trends, product category performance, regional profitability, and top revenue-generating products.

The objective is to transform raw retail data into meaningful business insights through data analysis and professional visualizations.

## 🎯 Project Objectives

- Analyze monthly sales trends and patterns.
- Identify the highest-performing product categories.
- Evaluate regional profitability.
- Identify the top 10 revenue-generating products.
- Generate actionable business recommendations.

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📈 Data Visualizations

### 1. Monthly Sales Performance

![Monthly Sales](charts/01_monthly_sales.png)

Analyzes monthly sales performance from January 2014 to December 2017 and identifies sales fluctuations and peak periods.

**Key Finding:** Monthly sales reached a peak of approximately $118,448.

### 2. Sales Performance by Category

![Sales by Category](charts/02_sales_by_category.png)

Compares revenue contribution across Technology, Furniture, and Office Supplies.

**Key Findings:**
- Technology: $836,154 (36.4%)
- Furniture: $742,000 (32.3%)
- Office Supplies: $719,047 (31.3%)

**Business Insight:** Technology generated the highest revenue among the three product categories.

### 3. Profit Performance by Region

![Profit by Region](charts/03_profit_by_region.png)

Evaluates regional contributions to overall retail profitability.

**Key Findings:**
- West: $108,418 (37.9%)
- East: $91,523 (32.0%)
- South: $46,749 (16.3%)
- Central: $39,706 (13.9%)

**Business Insight:** West recorded the highest profit, while Central recorded the lowest.

### 4. Top 10 Products by Sales

![Top Products](charts/04_top_products_by_sales.png)

Identifies the ten products generating the highest sales revenue.

**Key Findings:**
- Canon imageCLASS 2200 Advanced Copier ranked first.
- It generated $61,600 in sales.
- The second-ranked product generated $27,453.

**Business Insight:** The leading product generated more than twice the sales of the second-ranked product.

---

## 💡 Key Business Recommendations

1. Maintain strong inventory availability for high-performing Technology products.
2. Investigate opportunities to improve profitability in the Central and South regions.
3. Analyze pricing, discounts, and operating costs across regions.
4. Monitor top-selling products to maintain stock availability.
5. Explore growth opportunities in lower-performing product segments.

## 📂 Project Structure

```text
retail-sales-analysis/
│
├── Notebook/
│   └── Retail_Sales_Analysis.ipynb
│
├── charts/
│   ├── 01_monthly_sales.png
│   ├── 02_sales_by_category.png
│   ├── 03_profit_by_region.png
│   └── 04_top_products_by_sales.png
│
├── dataset/
│   └── Sample - Superstore.csv
│
├── README.md
└── requirements.txt
```

## ⚙️ How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/shanissameer/retail-sales-analysis.git
```

**2. Navigate to the project directory**

```bash
cd retail-sales-analysis
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Open the Jupyter Notebook**

```bash
jupyter notebook
```

Open `Retail_Sales_Analysis.ipynb` and run the notebook cells.

---

## 👨‍💻 Author

**Shanis Sameer**

Python | Data Analysis | Data Visualization

GitHub: [@shanissameer](https://github.com/shanissameer)

---

*This project demonstrates practical data cleaning, exploratory data analysis, business insights, and professional data visualization using Python.*