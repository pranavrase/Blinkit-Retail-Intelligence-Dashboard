# 🛒 Blinkit Retail Intelligence Dashboard

## 📈 Project Overview

This Power BI dashboard project is based on Blinkit grocery sales data.
The dashboard helps analyze sales performance, outlet details, customer ratings, and product categories using interactive visuals and KPIs.

The main purpose of this project was to practice data cleaning, data modeling, DAX calculations, and dashboard design in Power BI while generating useful business insights from retail data.

---


# ⚙️ Tools & Technologies Used

* Power BI - Dashboard Development & Visualization
* Power Query - Data Cleaning & Transformation
* DAX - KPI Calculations & Data Analysis
* Excel Dataset - Data Source
* Data Modeling - Relationship Management

---

# 📊 Dashboard Details

## 1. Business Problems

Retail businesses generate a large amount of sales data every day. Without proper analysis, it becomes difficult to:

* Track total sales performance
* Compare outlet performance
* Identify top-selling product categories
* Understand customer preferences
* Monitor ratings and item visibility
* Analyze sales based on outlet size and location

This dashboard solves these problems by presenting the data in a simple and interactive way.

---

## 2. Goal of Dashboard

The goal of this dashboard is to:

* Monitor important KPIs
* Analyze sales trends
* Compare outlet performance
* Identify high-performing products
* Understand customer buying patterns
* Support better business decisions

---

## 3. Dashboard Walkthrough

### 🔹 KPI Cards

The dashboard includes KPI cards for:

* Total Sales
* Average Sales
* Number of Items
* Average Rating

These KPIs provide a quick summary of overall business performance.

---

### 🔹 Outlet Establishment Trend

A line chart is used to show sales trends based on outlet establishment year.

This helps understand business growth over time.

---

### 🔹 Fat Content Analysis

A donut chart compares sales between:

* Low Fat products
* Regular products

This visual helps analyze customer product preferences.

---

### 🔹 Item Type Analysis

A bar chart is used to compare sales across different product categories such as:

* Fruits & Vegetables
* Snack Foods
* Household
* Dairy
* Frozen Foods

---

### 🔹 Outlet Location Analysis

Sales performance is compared across:

* Tier 1
* Tier 2
* Tier 3 locations

---

### 🔹 Outlet Size Analysis

A donut chart shows sales contribution based on outlet size:

* Small
* Medium
* High

---

### 🔹 Outlet Type Analysis

A matrix table compares:

* Total Sales
* Average Sales
* Number of Items
* Ratings
* Item Visibility

for different outlet types.

---

## 4. Business Insights

* Tier 3 outlets generated higher sales compared to other locations.
* Medium-sized outlets contributed the highest sales.
* Supermarket Type 1 performed better than other outlet types.
* Fruits & Vegetables and Snack Foods were among the top-selling categories.
* Customer ratings were mostly consistent across outlets.

---

# 🧮 DAX Measures Used

## Total Sales

```DAX id="vd9y8t"
Total Sales = SUM('BlinkIT Data'[Sales])
```

## Average Sales

```DAX id="lcgk44"
Average Sales = AVERAGE('BlinkIT Data'[Sales])
```

## Number of Items

```DAX id="spj2xf"
No of Items = COUNT('BlinkIT Data'[Item Identifier])
```

## Average Rating

```DAX id="k8tx6c"
Average Rating = AVERAGE('BlinkIT Data'[Rating])
```

---

# 🔹 Field Parameter Used

A field parameter was used to switch between different KPI measures dynamically inside visuals.

Using this parameter, users can select:

* Total Sales
* Average Sales
* Number of Items
* Average Rating

without creating separate charts for each KPI.

### Formula

```DAX id="01c4g5"
Metrics = {
    ("Total Sales", NAMEOF('BlinkIT Grocery Data'[Total Sales]), 0),
    ("Average Sales", NAMEOF('BlinkIT Grocery Data'[Average Sales]), 1),
    ("No. of Items", NAMEOF('BlinkIT Grocery Data'[No. of Items]), 2),
    ("Average Rating", NAMEOF('BlinkIT Grocery Data'[Average Rating]), 3)
}
```

---

# ⭐ Dashboard Features

* Interactive Filters & Slicers
* KPI Monitoring
* Sales Trend Analysis
* Outlet Performance Comparison
* Product Category Analysis
* Customer Rating Insights
* Clean Dashboard Design

---

# 📷 Dashboard Preview

<img width="1307" height="733" alt="dashboard" src="https://github.com/user-attachments/assets/93676c71-2470-49c9-bfc7-70543065950d" />

---

# 💡 Learnings from the Project

This project helped me improve my Power BI skills, especially in data visualization, DAX calculations, and dashboard designing. It also helped me understand how retail business data can be analyzed to generate meaningful insights and support decision-making.
