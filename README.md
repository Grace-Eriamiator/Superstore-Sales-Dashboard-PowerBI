#  Superstore Sales Dashboard

## Overview
This dashboard explores retail sales performance at a Superstore, focusing on the most profitable categories, top-performing cities, and regional sales trends. It visually presents insights on revenue, product volume, and profit, while also highlighting shipping preferences, sales team performance, and month-by-month trends.

---

##  Dashboard Pages

###  Dashboard
- **KPI Cards:** Total Sales, Total Products Sold, Total Profit
- **Line Chart:** Monthly sales trend over time
- **Column Chart:** Total sales by product category
- **Filled Map:** Sales distribution across states (geographic heatmap)
- **Bar Charts:** Top cities by sales revenue & Sales Team performance comparison
- **Donut Chart:** Sales breakdown by shipping mode
- **Slicer:** Year filter for dynamic time-based analysis

---

##  Tools & Technologies
- **Power BI Desktop**
- **DAX** (Data Analysis Expressions)
- **Power Query**

---

##  Data Model

| Field | Description |
|---|---|
| `Total_sales` | Total revenue generated |
| `Total_Profit` | Total profit earned |
| `Total_Productsold` | Total number of products sold |
| `Sales` | Raw sales value per transaction |
| `Category` | Product category |
| `State` | Customer/order state |
| `City` | Customer/order city |
| `Ship Mode` | Shipping method selected |
| `Sales Team` | Sales team responsible for the order |
| `Order Date` | Date the order was placed |

---

##  Key Features
- Geographic sales heatmap across US states
- Month-by-month revenue trend line chart
- Category-level and city-level sales comparisons
- Shipping mode preference breakdown
- Sales team performance ranking
- Year slicer for flexible time filtering

---

##  File
`SUPERSTORE_POWER_BI_DASHBOARD.pbix`

---

##  How to Use
1. Download the `.pbix` file
2. Open with [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
3. Use the **Year slicer** to filter data by time period
4. Hover over the map and charts for detailed tooltips and drill-through insights
