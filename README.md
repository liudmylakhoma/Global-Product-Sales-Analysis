# Global-Product-Sales-Analysis

This project is a business data analysis of global retail sales built in **Google Sheets**. The goal was to combine three raw data tables, calculate key business metrics, analyze sales across products, countries, and channels, run an ABC analysis, and build a dashboard with clear recommendations for the business.


- **Tools Used:**
- Google Sheets (Pivot Tables, VLOOKUP & Logical Formulas, Data Cleaning & Validation, Conditional Formatting, Charts, ABC (Pareto) Analysis)

- **Live Spreadsheet:**
- [Open Google Sheets Project](https://docs.google.com/spreadsheets/d/1snEKRr_7WrR0eCPKj6wiwl9oWgUglcCsKu6CC6oDNII/edit?usp=sharing)
  
- **Report Language:** English

---

## Dataset Structure

The workbook combines three connected sheets covering **1,330 orders** across **45 countries** and **12 product categories**:

| Sheet | Description |
| :--- | :--- |
| **`Events`** | Main transaction log with order/ship dates, priority levels, sales channels, units sold, unit price, unit cost, and calculated metrics. |
| **`Products`** | Product catalog mapping `Product ID` to `12` product categories (`item_type`). |
| **`Countries`** | Geographic lookup table mapping `249` countries (`alpha-3` codes) to regions and sub-regions. |

---

## Project Workflow

- **Data Cleaning & Validation:** Checked for missing values, duplicate records, and formatting inconsistencies; handled orders with missing country data by tagging them as `Unknown` so no revenue records were lost.
- **Data Enrichment:** Used lookup formulas (`VLOOKUP`) to pull product categories and geographic details (country names, regions, sub-regions) into the main `Events` table.
- **Feature Engineering & KPIs:** Extracted calendar attributes (`Month`, `Month №`, `Year`, `Day of Week`) and calculated `Shipping Interval`, `Total Revenue`, `Total Cost`, and `Total Profit`.
- **Pivot Table Segmentation:** Built multi-dimensional pivot tables (`Sheets 4–10`) to evaluate performance by category, country, sales channel, shipping time, year, month, and day of the week.
- **ABC (Pareto) Analysis:** Classified product categories into groups **A**, **B**, and **C** based on their cumulative contribution to unit sales and revenue (`Sheets 12–13`).
- **Dashboard & Visualization:** Designed a `Minidashboard` and Pareto charts to highlight top-performing segments and trends.

---

## Key Metrics & Results

- **Total Orders:** `1,330` transactions
- **Total Units Sold:** `6,576,524` units
- **Total Revenue:** `$1,702,129,408.21`
- **Total Cost:** `$1,200,694,949.21`
- **Total Profit:** `$501,434,459.00` (~`29.46%` profit margin)
- **Coverage:** `45` countries across `12` product categories

---

## Main Analytical Findings

- **Top Profit Drivers:** **Cosmetics** generates the highest profit (`$92.7M`), followed by **Office Supplies** (`$78.0M`) and **Household** (`$73.0M`). In contrast, **Beverages** (`$9.6M`) and **Personal Care** (`$14.0M`) bring the lowest total profit despite high sales volumes.
- **ABC Analysis (2017 Unit Volume):**
  - **Group A (up to ~80% of volume):** *Beverages, Snacks, Cosmetics, Office Supplies, Vegetables, Meat, Fruits*
  - **Group B (80%–95% of volume):** *Household, Personal Care, Clothes*
  - **Group C (remaining ~5%):** *Baby Food, Cereal*
- **Balanced Sales Channels:** Offline (`50.49%` of profit, `$253.5M`) and Online (`49.51%`, `$248.0M`) contribute almost equally to the company's bottom line.
- **Shipping Time:** Average order-to-ship interval ranges from **21 to 27 days** across categories—fastest for **Personal Care** (~`21 days`) and slowest for **Office Supplies** and **Cereal** (~`27 days`).
- **Weekday Revenue Patterns:** Revenue peaks on **Monday** (`$275.5M`), **Friday** (`$263.8M`), and **Wednesday** (`$261.2M`), while **Tuesday** and **Thursday** show the lowest totals (~`$213M–$215M`).

---

## Business Recommendations

1. **Prioritize High-Margin Categories:** Ensure steady inventory and warehouse capacity for top profit drivers like **Cosmetics** and **Office Supplies**, while reviewing pricing or unit costs for high-volume, low-margin lines (**Beverages**, **Personal Care**).
2. **Invest in E-Commerce Growth:** With Online and Offline performing nearly 50/50, expanding digital promotion for high-margin goods (especially **Cosmetics**) can further boost overall profitability.
3. **Speed Up Order Fulfillment:** Reduce the `~21–27 day` shipping interval to improve customer retention and lower order cancellation risks.
4. **Align Marketing & Warehouse Shifts with Weekly Peaks:** Schedule promotional campaigns around **Sunday–Monday** and **Thursday–Friday**, and adjust warehouse staffing to handle higher order volumes on peak weekdays.
