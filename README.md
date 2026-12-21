# 📊 Sales Profitability & Discount Effectiveness Analysis Dashboard

## 📌 Project Overview

The **Sales Profitability & Discount Effectiveness Analysis Dashboard** is an interactive business intelligence project developed using Microsoft Power BI.

The project analyses retail sales data to understand business profitability, discount effectiveness, campaign performance, customer behaviour, product returns, and operational costs.

The main objective is to transform raw sales data into meaningful business insights that support better decision-making.

## 🎯 Project Objectives

- Analyse overall sales and profitability.
- Evaluate discount effectiveness across different discount bands.
- Identify profitable and loss-making products.
- Understand campaign performance.
- Compare customer segment performance.
- Analyse product return rates.
- Examine operational costs across sales channels.
- Identify opportunities to improve business profitability.

## 📁 Dataset Description

The dataset contains approximately **9,276 populated rows across 6 Excel sheets**.

It includes information related to:

- Sales transactions
- Product details
- Campaign information
- Geographical locations
- Date and seasonal information
- Data definitions and business rules

### Important Dataset Attributes

| Category | Fields |
|---|---|
| Sales | OrderID, SaleDate, UnitsSold |
| Products | ProductKey, ProductName, Category |
| Campaigns | CampaignKey, CampaignType |
| Customers | CustomerSegment |
| Geography | Country, State, City |
| Discounts | DiscountRate, DiscountBand |
| Revenue | GrossSalesEUR, NetSalesEUR |
| Profitability | GrossProfitEUR, ContributionProfitEUR |
| Returns | ReturnedUnits, RefundsEUR |
| Costs | FulfilmentCostEUR, PaymentFeesEUR |

## 📊 Dashboard Pages

### Page 1: Executive Profitability Overview

Provides a high-level overview of sales performance and business profitability.

**Key Features:**
- Net Sales
- Contribution Profit
- Contribution Margin
- Weighted Discount
- Return Rate
- Product Revenue vs Contribution Margin
- Sales and Contribution Profit Trend
- Net Sales by Customer Segment
- Key Business Insights

<img width="1546" height="857" alt="page 1" src="https://github.com/user-attachments/assets/9447189c-787c-4791-aa7f-b87fa667235a" />


### Page 2: Discount & Operational Analysis

Focuses on understanding discount patterns, campaign profitability, returns, and operational expenses.

**Key Features:**
- Contribution Profit by Discount Band
- Discount Rate vs Contribution Profit
- Contribution Profit by Campaign Type
- Return Rate by Product Category
- Operational Cost Analysis by Sales Channel
- Country Performance Map

<img width="1532" height="860" alt="page 2" src="https://github.com/user-attachments/assets/25ede88f-fc99-4e54-9ad7-be75d3f35165" />


## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and KPI development |
| Excel | Dataset storage and preparation |
| Data Modelling | Establishing relationships between tables |
| ZoomCharts | Interactive drill-down visualizations |

## 📈 Key Performance Indicators

The dashboard includes the following KPIs:

- Net Sales
- Contribution Profit
- Contribution Margin %
- Weighted Discount %
- Return Rate %
- Total Operating Cost
- Average Order Value

## 💡 Key Business Insights

1. Electronics generates the highest net sales but has a relatively low contribution margin.
2. Beauty records the highest contribution margin among product categories.
3. Discount bands above 20% are associated with negative contribution profit.
4. Black Friday records negative contribution profit.
5. Apparel has a comparatively high product return rate.
6. In-store sales demonstrate a higher contribution margin than online sales.

These findings describe patterns in the available dataset and do not establish causal relationships.

## ⚙️ Project Development Process

The project was developed through the following stages:

1. **Data Collection:** Imported the retail dataset from Excel.
2. **Data Cleaning:** Used Power Query to inspect and prepare the data.
3. **Data Modelling:** Established relationships between fact and dimension tables.
4. **DAX Development:** Created calculated measures for sales, profitability, discounts, returns, and costs.
5. **Data Analysis:** Examined trends and performance across different business dimensions.
6. **Dashboard Development:** Created interactive visuals, KPI cards, and slicers.
7. **Insight Generation:** Identified business patterns and opportunities for improvement.

## 🚀 How to Use This Project

1. Clone or download this repository.
2. Open the `Dashboard` folder.
3. Download and open the `.pbix` file using Microsoft Power BI Desktop.
4. If required, update the dataset file path in Power Query.
5. Refresh the dataset.
6. Explore the dashboard using the available slicers and interactive visuals.

The PDF version is available for users who want to view the dashboard without opening Power BI Desktop.

## 📂 Repository Contents

- **Dashboard:** Power BI report and PDF export.
- **Dataset:** Original Excel dataset used for analysis.
- **Screenshots:** Images of the completed dashboard pages.
- **README.md:** Project documentation.

## 🎓 Skills Demonstrated

- Data Cleaning and Transformation
- Power Query
- Data Modelling
- DAX Calculations
- KPI Development
- Business Intelligence
- Data Visualization
- Exploratory Data Analysis
- Business Insights and Reporting

## 👨‍💻 Author

**Sreeram Ganesh S**

B.Tech Information Technology

Interested in Data Analytics, Business Intelligence, and Data Science.

---

⭐ If you find this project useful, consider giving the repository a star!
