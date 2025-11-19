# 📊 Sales, Profit & Operational Analytics Report — Power BI

This repository contains a complete **Sales, Profit, and Operational Analytics Report** built using Power BI based on the Superstore dataset.  
The report presents detailed insights into **sales trends, profitability, discount impact, customer performance, category-level comparisons, regional analysis, and operational KPIs**.

---

## 🗂️ Project Files

| File Name | Description |
|----------|-------------|
| **Sales_Profit_and_Operational_Analytics_Report.pbix** | Power BI analytics report |
| **Sample - Superstore.xls** | Dataset used for the report |
| **Requirements.pdf** | Project requirements including DAX & visual tasks |
| **Sales, Profit, and Operational Analytics Dashboard.png** | Main dashboard snapshot |
| **Sales.jpg** | Extra cover/banner image |

---

## 🎯 Objective

To build an end-to-end analytical report covering:

- Sales performance  
- Profitability insights  
- Customer contribution  
- Category/Sub-category analysis  
- Discount behavior  
- Shipping performance  
- Regional and operational metrics  

This dashboard helps stakeholders understand **revenue drivers, loss contributors, customer patterns, and operational effectiveness**.

---

## ⭐ Key Metrics Displayed

- **Total Sales**  
- **Total Profit**  
- **Average Sales**  
- **Profit Margin %**  
- **Total Quantity Sold**  

---

## 📌 Slicers Used

- **Region**
- **Year / Month**
- **Category**
- **Sub-Category**
- **Discount Flag (Discount > 20%)**
- **Order Date Range**

---

## 🧮 DAX Measures Implemented (as per Requirements.pdf)

- Profit Margin %  
- Profit Ratio by Region (excluding Furniture)
- Average Discount per Category  
- % Sales Contribution by Region  
- Total Sales excluding discounts > 30%  
- Total Quantity  
- Total Profit  
- Sales KPIs  

---

## 🧱 DAX Calculated Columns Created

- Profit Status → **Profit / Loss / Break-Even**  
- Region Flag → **East / Others**  
- Customer Order Quantity Category → **Bulk / Medium / Small Order**  
- Combined Category + Sub-Category  
- Shipping Delay (Days) → Order Date vs Ship Date  
- Total Cost  
- Discount > 20% Flag  

---

## 📊 Visuals Included

- **KPI Cards** → Sales, Profit, Margin%, Quantity  
- **Sales Trend by Month** (Line Chart)  
- **Sales vs Profit by Category** (Clustered Column)  
- **Top 10 Customers by Profit** (Bar Chart)  
- **Sales by Category & Region** (Stacked Column)  
- **Segment Sales Contribution %** (Donut Chart)  
- **Profit Distribution by Ship Mode** (Pie Chart)  
- **Category/Sub-Category Profit Table (Matrix)**  
- **Sales by Region & Year** (Clustered Bar)  
- **Sales-Discount-Profit Breakdown** (Waterfall Chart)  
- **Decomposition Tree** → Sales → Region → Category → Sub-Category  
- **Profit Margin Gauge Chart** → Target 15%  
- **Cumulative Sales by Month** (Area Chart)  
- **Funnel Chart** → Category → Sub-Category → Product → Profit  

---

## 🖼️ Dashboard Preview

### Main Dashboard Snapshot
![Sales Dashboard](Sales, Profit, and Operational Analytics Dashboard.png)

### Additional Cover Image  
![Sales Banner](Sales.jpg)

---

## 🛠️ Tools & Techniques Used

### **Power Query**
- Data cleaning & transformation  
- Formatting, merging, filtering  

### **DAX**
- Advanced KPIs  
- Ratio calculations  
- Profit margin measures  
- Discount logic  
- Custom grouping fields  

### **Power BI Visuals**
- KPI Cards  
- Line/Bar/Column Charts  
- Pie & Donut Charts  
- Waterfall Chart  
- Gauge Chart  
- Decomposition Tree  
- Matrix  
- Funnel & Area Charts  

---

## ▶️ How to Open

1. Download:
2. Ensure dataset file:
is in the same folder (or reconnect via Power Query).
3. Open using **Power BI Desktop**.

---

## 📌 Notes

- Dataset used is the standard **Superstore** dataset.  
- All calculations and visuals follow the requirements described in **Requirements.pdf**.  
- This report is purely for educational and portfolio purposes.

---

## 👤 Author

**Nalgar Ahmed Faheen**  
📧 Email: **ahmedfaheen546@gmail.com**  
🔗 LinkedIn: **https://www.linkedin.com/in/nalgar-ahmed-faheen-2a28b022a**

