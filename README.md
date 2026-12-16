# Global-Product-Sales-Analysis

This project is a business data analysis of global retail sales built in **Google Sheets**. The goal was to combine three raw data tables, calculate key business metrics, analyze sales across products, countries, and channels, run an ABC analysis, and build a dashboard with clear recommendations for the business.


- **Tools Used:** Google Sheets (Pivot Tables, Lookup formulas, Conditional Formatting, Charts)
- **Live Spreadsheet:** [Open Google Sheets Project](https://docs.google.com/spreadsheets/d/1snEKRr_7WrR0eCPKj6wiwl9oWgUglcCsKu6CC6oDNII/edit?usp=sharing)
- **Report Language:** English

---

## Summary & Key Metrics

The dataset covers **1,330** orders across **45** countries and **12** product categories. Overall, the company generated over **$1.7B** in revenue with a profit margin of nearly **29.5%**.

| Metric | Value |
| :--- | :--- |
| **Total Orders** | 1,330 |
| **Total Revenue** | $1,702,129,408.21 |
| **Total Cost** | $1,200,694,949.21 |
| **Total Profit** | $501,434,459.00 |
| **Profit Margin** | ~29.46% |
| **Total Units Sold** | 6,576,524 |
| **Countries Covered** | 45 |
| **Product Categories** | 12 |

---

## Workbook Structure

The spreadsheet is organized into clear analytical tabs:
- **Raw Data (`Events`, `Products`, `Countries`):** Transactional order logs (`1,330` rows), product directory (`12` categories), and country reference table (`249` countries). Orders with missing country data were marked as `Unknown` to preserve all revenue records.
- **`4. Metrics`:** Summary of main business KPIs.
- **`5. Sales analysis`:** Revenue, cost, profit, and unit volume breakdown by product category.
- **`6. Sales analysis by geography`:** Sales performance by country and region.
- **`7. Sales by Channel`:** Comparison between Online and Offline sales.
- **`8. Time interval`:** Order-to-ship processing times (average, median, min, and max days) by product category.
- **`9. Sales dynamics` & `10. Sales by days`:** Monthly, yearly, and day-of-week sales trends.
- **`11. Minidashboard`:** Visual summary of key metrics and charts.
- **`12. ABC-analysis` & `13. ABC-analysis visualization`:** Pareto (ABC) segmentation of product categories for 2017 and its visual breakdown.

---

## Main Findings

### 1. Product Categories & ABC Analysis (2017)
- **Top Profit Drivers:** **Cosmetics** brings the highest profit (**$92.7M**), followed by **Office Supplies** (**$78.0M**) and **Household** (**$73.0M**).
- **Lowest Profit Contributors:** **Beverages** (**$9.6M**) and **Personal Care** (**$14.0M**) generate the smallest profit despite high unit sales.
- **ABC Segmentation (by units sold in 2017):**
  - **Category A (top ~80% of volume):** *Beverages, Snacks, Cosmetics, Office Supplies, Vegetables, Meat, Fruits*.
  - **Category B (80%–95% of volume):** *Household, Personal Care, Clothes*.
  - **Category C (remaining ~5% of volume):** *Baby Food, Cereal*.

### 2. Sales Channels & Geography
- **Balanced Channels:** Sales are split almost 50/50 between **Offline** (**50.49%** / **$253.5M** profit) and **Online** (**49.51%** / **$248.0M** profit).
- **Diversified Geography:** Sales are well distributed across regions (such as Europe and Asia) without critical dependence on a single market.

### 3. Shipping Time & Weekly Patterns
- **Order-to-Ship Speed:** Average dispatch time ranges from **21 to 27 days** depending on the product category. **Personal Care** ships the fastest (~**21 days**), while **Office Supplies** and **Cereal** take the longest (~**27 days**).
- **Day-of-Week Trends:** Revenue peaks on **Monday** (**$275.5M**), **Friday** (**$263.8M**), and **Wednesday** (**$261.2M**). **Tuesday** and **Thursday** show the lowest revenue (~**$213M–$215M**).

---

## Business Recommendations

1. **Optimize the Product Mix:** Prioritize warehouse space and stable supply for high-margin leaders like **Cosmetics** and **Office Supplies**. For **Beverages** and **Personal Care**, review pricing or reduce unit costs to improve their low profit margins.
2. **Grow E-Commerce for High-Margin Goods:** The 50/50 split confirms a strong multi-channel model. Continue investing in the **Online** platform to push high-margin products like **Cosmetics**.
3. **Speed Up Order Fulfillment:** An average shipping interval of ~**25 days** is slow for modern retail. Reducing warehouse processing times will help increase repeat purchases and lower order cancellations.
4. **Align Marketing & Warehouse Shifts with Weekly Peaks:** Schedule promotional campaigns around **Sunday–Monday** and **Thursday–Friday**, and adjust warehouse staff schedules to handle higher order volumes on **Mondays** and **Fridays**.
