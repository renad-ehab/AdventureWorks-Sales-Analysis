# AdventureWorks Sales Analysis Dashboard

An interactive 4-page Power BI dashboard that analyzes sales performance, customer behavior, and product performance for the AdventureWorks sample company.

## About

This project turns AdventureWorks sales data into a star-style data model and a set of interactive reports that answer practical business questions:

- How are sales, orders, and customers trending over time?
- Which territories, categories, and products drive revenue?
- How many customers come back, and how much does each one spend?

It demonstrates the full BI workflow: data preparation in Power Query, data modeling, DAX measures, and dashboard design.

## Key Insights

Based on the data in the model (orders from May 2022 to June 2025):

- **$109.8M total sales** from **31,465 orders** and **19,119 customers**, with an average order value of about **$3,491**.
- **2024 was the strongest full year** at $43.7M, up 38% from $31.6M in 2023. (2022 and 2025 are partial years, so year-over-year growth is only meaningful for 2023 vs. 2024.)
- **Three territories generate about half of revenue:** Southwest (22.0%), Canada (14.9%), and Northwest (14.6%).
- **Bikes account for 86% of sales**, followed by Components (10.7%). Clothing and Accessories together are about 3%.
- **Mountain-200 bikes dominate revenue.** The top product is Mountain-200 Black, 38 ($4.4M), while low-priced items such as the AWC Logo Cap lead in units sold (8,311).
- **About 39% of purchasing customers (7,470) ordered more than once**, which shows a solid base of repeat buyers.
- **Cargo Transport 5 handles about 73%** of sales value; the rest ships via XRQ - Truck Ground.

## Dashboard Pages

### 1. Home: Business Performance Overview
![Home Dashboard](DashBoard_screenshots/Home.png)

- KPI cards: Total Sales, Total Orders, Total Customers, Average Order Value
- Monthly sales trend
- Sales by territory
- Sales by shipping method
- Slicers: Year, Territory

### 2. Sales: Sales Analysis
![Sales Dashboard](DashBoard_screenshots/Sales.png)

- Sales Growth % (year over year)
- Total Due, Tax, Freight, and Line Total KPIs
- Sales by product category
- Quarterly sales trend
- Slicers: Year, Shipping Method

### 3. Customer: Customer Analysis
![Customer Dashboard](DashBoard_screenshots/Customer.png)

- Repeat Customers and Repeat Purchase Rate
- Sales per Customer
- Customer distribution by territory (bar chart and map)
- Top customers, ranked by sales
- Cross-filtering by selecting any visual

### 4. Product: Product Analysis
![Product Dashboard](DashBoard_screenshots/Product.png)

- Total Products, Units Sold, number of Categories and Subcategories
- Sales by product color
- Total Orders by product (top products)
- Sales by product (ranked)
- Slicers: Category, Subcategory

## Data Source
Microsoft's [AdventureWorks sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure). This project uses the Sales-related tables (orders, order details, customers, products, categories, territories, and shipping methods), prepared in Power Query before loading into the model.

## Tools & Technologies
- Microsoft Power BI Desktop
- Power Query (data cleaning and shaping)
- DAX (measures and calculated tables)
- Data modeling (fact and dimension tables)
- Interactive slicers and cross-filtering

## Project Structure

```text
AdventureWorks-Sales-Analysis/
│
├── AdventureWorks_Dashboard.pbix
├── README.md
│
└── Screenshots/
    ├── Home.png
    ├── Sales.png
    ├── Customer.png
    └── Product.png
```

## How to Use

1. Download `AdventureWorks_Dashboard.pbix`.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows only).
3. Navigate between the four pages using the buttons at the top of each page.
4. Use the slicers and click on visuals to filter and explore the data.

---

## Author

**Renad Ehab Abouzied**

Bioinformatics & Data Analysis Student
