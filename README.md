# Fashion Dataset – Power BI Analytics Report

A multi-page Power BI dashboard that analyses a fashion retail dataset, covering sales performance, customer return behaviour, and inventory/category efficiency.

---

## Project Files

| File | Description |
|------|-------------|
| `Fashion Dataset.pbix` | Main Power BI report file |
| `Fashion Dataset.pdf` | Exported PDF snapshot of the report |
| `Column Definitions.xlsx` | Data dictionary for every column in the dataset |
| `Colour Code.xlsx` | Brand colour palette used across the report |
| `Page 1.png` / `Page 2.png` / `Page 3.png` | Background images used as page design assets |

---

## Dataset – Column Definitions

| Column | Type | Description |
|--------|------|-------------|
| `product_id` | ID | Unique identifier assigned to each product |
| `category` | Text | Product category (e.g., Clothing, Footwear, Accessories) |
| `brand` | Text | Brand or manufacturer name |
| `season` | Text | Season the product targets (e.g., Summer, Winter, All-Season) |
| `size` | Text | Product size (e.g., S, M, L, XL, numeric) |
| `color` | Text | Colour of the product |
| `original_price` | Decimal | Listed price before any discount |
| `markdown_percentage` | Decimal | Percentage discount applied to the original price |
| `current_price` | Decimal | Final selling price after markdown |
| `purchase_date` | Date | Date the product was purchased |
| `stock_quantity` | Integer | Units available in inventory |
| `customer_rating` | Decimal | Customer rating on a 1–5 scale |
| `is_returned` | Boolean | Whether the product was returned (Yes/No) |
| `return_reason` | Text | Reason given for the return (where applicable) |

---

## What We Built

### Page 1 – Sales Performance & Revenue

Answers the question: *How is the business performing commercially?*

| Visual | Type | Details |
|--------|------|---------|
| Total Sales | KPI Card | Sum of `current_price` across all records |
| Average Order Value | KPI Card | DAX measure – average revenue per order |
| Units Sold | KPI Card | Count of `product_id` (distinct transactions) |
| Total Discount Given | KPI Card | Sum of the calculated `Discount` measure |
| Revenue by Brand | Horizontal Bar Chart | `SUM(current_price)` broken down by brand |

---

### Page 2 – Customer Behavior & Returns

Answers the question: *Why and when do customers return products?*

| Visual | Type | Details |
|--------|------|---------|
| Brand Slicer | Slicer | Filters all visuals on the page by brand |
| Returns by Reason | Bar Chart | Count of `product_id` grouped by `return_reason` |
| Returns by Season | Line Chart | Count of returns across Summer / Winter / All-Season |
| % Return by Category | Ribbon Chart | `% Return` DAX measure ranked by `category` |
| Returns by Rating Category | Pie Chart | Count of returns grouped by the `Rating Category` DAX measure |

---

### Page 3 – Inventory & Category Performance

Answers the question: *Which categories and brands hold the most stock, and where is value concentrated?*

| Visual | Type | Details |
|--------|------|---------|
| Stock by Brand & Category | Clustered Column Chart | `SUM(stock_quantity)` split by brand (axis) and category (series) |
| Units Sold by Month | Bar Chart | Count of `product_id` grouped by `purchase_date` month |
| Avg Order Value by Category | Line Chart | `Average Order Value` measure across product categories |
| Avg Order Value by Brand | Bar Chart | `Average Order Value` measure broken down by brand |

---

## DAX Measures

All custom calculations were written in DAX (Data Analysis Expressions) inside the `fashion_dataset` table.

### 1. Total Sales
```dax
Total Sales = SUM(fashion_dataset[current_price])
```
Sums the final selling price across every transaction to give overall revenue.

---

### 2. Average Order Value
```dax
Average Order Value = AVERAGE(fashion_dataset[current_price])
```
Calculates the mean revenue per order. Used on all three pages to benchmark pricing across brands and categories.

---

### 3. Discount
```dax
Discount =
fashion_dataset[original_price] - fashion_dataset[current_price]
```
Derives the absolute discount amount from the difference between the original and current price. Summed on Page 1 to show total markdown cost to the business.

---

### 4. % Return
```dax
% Return =
DIVIDE(
    COUNTROWS(FILTER(fashion_dataset, fashion_dataset[is_returned] = "Yes")),
    COUNTROWS(fashion_dataset),
    0
)
```
Calculates the return rate as a percentage of total orders. Visualised per category on the ribbon chart to highlight which product types are returned most frequently.

---

### 5. Rating Category
```dax
Rating Category =
SWITCH(
    TRUE(),
    fashion_dataset[customer_rating] >= 4, "High (4–5)",
    fashion_dataset[customer_rating] >= 3, "Medium (3–3.9)",
    "Low (1–2.9)"
)
```
Segments products into rating bands (High / Medium / Low) using a calculated column. Used in the pie chart on Page 2 to correlate return counts with satisfaction levels.

---

### 6. Units Sold
```dax
Units Sold = COUNTROWS(fashion_dataset)
```
Counts all rows, effectively giving the total number of units sold (one row = one transaction).

---

## Key Achievements

- **End-to-end retail analytics** across 14 raw columns transformed into actionable insights across 3 thematic report pages.
- **DAX-driven KPIs** – six custom measures covering revenue, discounting, return rate, and customer satisfaction that go beyond simple aggregations.
- **Return analysis** – identified which return reasons, seasons, and product categories drive the highest return rates, enabling targeted quality or logistics improvements.
- **Brand & category benchmarking** – Average Order Value broken down by both brand and category reveals which segments command premium pricing versus which are discount-driven.
- **Inventory visibility** – clustered column chart makes it immediately clear where stock is concentrated across brand–category combinations, supporting re-ordering decisions.
- **Consistent design language** – custom background images (Page 1–3 PNGs) and a defined colour palette (`#ffd1c0` base, with earth tones `#cb997e`, `#ddbea9`, `#ffe8d6`, `#b7b7a4`, `#a5a58d`, `#6b705c`) give the report a cohesive, fashion-forward aesthetic.

---

## Colour Palette

| Swatch | Hex | Role |
|--------|-----|------|
| Background | `#ffd1c0` | Page background / header colour |
| Warm tan | `#cb997e` | Primary chart accent |
| Dusty rose | `#ddbea9` | Secondary chart accent |
| Cream | `#ffe8d6` | Highlight / card background |
| Warm grey | `#b7b7a4` | Neutral / gridlines |
| Sage | `#a5a58d` | Supporting series colour |
| Olive | `#6b705c` | Dark accent / text contrast |

---

## How to Open

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Open `Fashion Dataset.pbix`.
3. The report loads with all three pages, DAX measures, and visuals pre-configured.

> The PDF export (`Fashion Dataset.pdf`) can be viewed without Power BI Desktop and shows a static snapshot of all three pages.
