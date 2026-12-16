# Global Sales Data Analysis in Google Sheets

## About the Project

This project covers cleaning, connecting, and analyzing retail sales records from **2010 to 2017** in **Google Sheets**.

I worked with three related tables—orders, products, and countries—to fix data issues, calculate key business metrics, build pivot tables, run an ABC (Pareto) analysis, and put together a clear visual summary.

The goal was to see what drives sales and profit across categories, regions, and channels, check shipping times and weekly patterns, and turn those observations into practical steps for the business.

- **Live Spreadsheet:** [Open Google Sheets Project](https://docs.google.com/spreadsheets/d/1snEKRr_7WrR0eCPKj6wiwl9oWgUglcCsKu6CC6oDNII/edit?usp=sharing)
  
- **Report Language:** English

---

## Input Tables

The dataset consists of three connected sheets:

- **Events** — individual orders with order/ship dates, priority, sales channel, units sold, unit price, and unit cost.
- **Products** — product list with `12` categories and matching product IDs.
- **Countries** — reference table of countries with codes, regions, and sub-regions.

---

## What I Did Step by Step

1. **Checked & Cleaned Raw Data**  
   Looked for missing values, duplicate entries, and messy formatting across the tables, and labeled orders without a country as `Unknown` so important sales data wasn't dropped.
2. **Prepared Dates & Calculated Fields**  
   Fixed date and text formats, pulled out year, month, and day of week, and calculated shipping intervals along with core financial metrics.
3. **Joined Reference Data**  
   Used `VLOOKUP` to bring product categories and geographic details into the main orders table.
4. **Built Pivot Tables**  
   Grouped and compared sales, profit, and volume by product category, country, region, sales channel, shipping time, period, and weekday.
5. **Ran ABC (Pareto) Analysis**  
   Sorted product categories into **A**, **B**, and **C** groups based on how much they add to total volume and revenue.
6. **Made Charts & a Mini-Dashboard**  
   Put together visual charts and summary blocks to make patterns easy to spot at a glance.

---

## Skills & Tools

- Google Sheets
- Pivot Tables
- Formulas (`VLOOKUP`, `SUMIFS`, date & logic functions)
- Data Cleaning & Formatting
- ABC (Pareto) Analysis
- Charts & Dashboarding

---

## Main Takeaways

- **Cosmetics**, **Office Supplies**, and **Household** stand out as key profit contributors, while high-volume categories like **Beverages** and **Personal Care** bring lower profit relative to units sold.
- **Online** and **Offline** channels perform very evenly in terms of overall profit share.
- Average shipping time differs across product categories (roughly from 21 to 27 days).
- Revenue is stronger on **Monday**, **Wednesday**, and **Friday**, and softer on **Tuesday** and **Thursday**.
- ABC grouping helps show which product lines carry the biggest share of volume and need closer attention.

---

## Project Highlights

- Processed **1,330 orders** and over **6.5 million units** across **45 countries** and **12 categories**
- Compared **Online** vs. **Offline** results and checked shipping intervals by category
- Created pivot summaries, ABC groupings, charts, and a mini-dashboard
- Formulated practical business recommendations from the analysis

---

## Wrap-Up

This project shows how **Google Sheets** can turn messy multi-table sales data into clear, structured business insights. Combining data cleanup, formulas, pivot tables, ABC analysis, and charts makes it easier to track performance and support everyday decisions.
