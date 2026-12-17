# Adventure Works Cycles executive dashboard (Power BI)

![Adventure Works Cycles Mockup](assets/cover-adventure-works.png)

An interactive 2-page **Power BI** sales, profitability, returns, and customer analytics report built on the **Adventure Works Cycles** dataset (January 2016 – June 2017).

---

## Dashboard preview

### 1. Executive Overview
![Adventure Works Cycles Overview](assets/adventure-works-overview.png)

### 2. Customer Detail
![Adventure Works Cycles Customer Detail](assets/adventure-works-customer-detail.jpg)

---

## Key metrics tracked
- **Monthly Revenue:** \$1.83M vs. \$1.77M goal (+3.31%)
- **Monthly Orders:** 2,146 vs. 2,165 goal (-0.88%)
- **Monthly Returns:** 166 vs. 169 previous month (+1.78%)
- **Top Product by Profit:** Mountain-200 Black, 46
- **Top Subcategories by Orders:** Tires and Tubes (9.1K), Helmets (6.0K), Road Bikes (5.1K), Bottles and Cages (4.5K), Mountain Bikes (4.1K)

---

## Report pages and visualizations

| Page | Visualizations used | Business questions answered |
| :--- | :--- | :--- |
| **1. OverView** | 3 KPI cards with trend sparklines, 3 target gauges (Orders vs. Target, Revenue vs. Target, Returns vs. Prev Month), Category Treemap, Weekly Profit Line Chart with forecast cone, Weekly Returns Area Chart, Subcategory Bar Chart, Top Product Card, Date & Day Name slicers, `Next Page` navigation button | How are revenue, orders, and returns tracking against monthly targets? What is the weekly profit forecast? Which product categories and subcategories drive order volume? |
| **2. Customer Detail** | Customer Pivot Matrix, 3 Demographic Donut Charts (Gender, Income Level, Occupation), Line and Clustered Column Combo Chart, Continent Treemap, Customer KPI Cards, Return Rate metrics | Which customer demographics and territories generate the most revenue and orders, and which segments have the highest return rates? |

---

## Data model (star schema)

Built with an 8-table star/snowflake schema separating Sales and Returns fact tables from Calendar, Product hierarchy, Customer, and Territory lookup tables.

```mermaid
erDiagram
    AW_Calendar_Lookup ||--o{ AW_Sales : "Date"
    AW_Calendar_Lookup ||--o{ AW_Returns : "Date"
    AW_Product_Lookup ||--o{ AW_Sales : "ProductKey"
    AW_Product_Lookup ||--o{ AW_Returns : "ProductKey"
    AW_Product_Subcategory_Lookup ||--o{ AW_Product_Lookup : "SubcategoryKey"
    AW_Product_Category_Lookup ||--o{ AW_Product_Subcategory_Lookup : "CategoryKey"
    AW_Customer_Lookup ||--o{ AW_Sales : "CustomerKey"
    AW_Territories_Lookup ||--o{ AW_Sales : "TerritoryKey"
    AW_Territories_Lookup ||--o{ AW_Returns : "TerritoryKey"
```

---

## Tools and Power BI features used
- **Power BI Desktop** (`Adventure_Works_Final.pbix`)
- **Power Query:** Multi-table ingestion, date dimension setup, and column transformations
- **DAX:** Target comparisons (`Order Target`, `Revenue Target`, `Prev Month Orders`, `Prev Month Revenue`, `Prev Month Returns`), `Total Profit`, `Return Rate`, and dynamic Top Product ranking
- **Analytics & UX:** Built-in Power BI time-series forecasting on Weekly Profit, custom dark-teal canvas backgrounds, KPI goal indicators, and `Next Page` / `Back` page navigation buttons

---

## Dataset source
Microsoft **Adventure Works Cycles** sample retail dataset (Maven Analytics Power BI Desktop curriculum).

---

## How to open locally
1. Download `Adventure_Works_Final.pbix` from this repository.
2. Open it directly in **Power BI Desktop** (Windows, free).
