# maven-market-powerbi-dashboard
Maven Market Retail Analytics — 7-Page Power BI Dashboard


Project Overview

An end-to-end Business Intelligence and retail analytics solution built in Microsoft Power BI using the Maven Market dataset. This 7-page interactive report tracks sales performance, order volume, product profitability, return risks, customer demographics, and store-level efficiency across 24 stores, 1,560 products, and 3 countries (Canada, Mexico, and the USA).

Key Analytical Focus Areas

• Executive & Brand Performance: Evaluates cross-brand transaction volume, profit margins, and return rates to identify high-performing suppliers and margin-draining product lines.
• Sales & Order Demand: Separates order frequency from basket size (Average Order Value) across regions and months to pinpoint seasonal demand spikes and top-performing cities.
• Return Risk & Leakage Control: Tracks return rates and revenue at risk across individual stores, brands, and SKUs to flag quality control or shelf-life bottlenecks.
• Customer & Store Segmentation: Analyzes demographic spending patterns across 8,060 customers (by occupation, education, age group, and loyalty tier) and benchmarks 24 store locations across multiple store formats.

Dashboard Architecture (7 Interactive Views)

1. Market Overview: Executive KPI cards, brand-level performance matrix, and dynamic country/year slicers for rapid health checks.
2. Sales Analysis: Monthly revenue trajectories, regional sales distribution, and top revenue-generating product brands.
3. Orders Overview: Year-over-year order volume growth, average order value (AOV) tracking, and city-level order density.
4. Returned Orders: Return rate monitoring, revenue at risk analysis, and store-by-store return bottlenecks.
5. Product Analysis: Catalog-wide profitability breakdown across 1,560 products, highlighting top margin drivers and lowest-profit items.
6. Customer Analysis: Audience segmentation by occupation, education level, age group AOV, and loyalty membership tiers.
7. Stores Outlook: Store-level efficiency across 24 locations, comparing store formats (Supermarkets, Deluxe, Gourmet) and district profitability.

Tools & Techniques Used

• Power Query (ETL): Data cleaning, data type standardization, and merging multi-year transaction tables.
• Data Modeling: Built a normalized Star Schema connecting fact tables (Transactions, Returns) with dimension tables (Products, Customers, Stores, Regions, Calendar).
• DAX: Engineered custom calculated measures for YoY Sales Growth, Profit Margin %, Return Rate %, Revenue at Risk, and Average Order Value (AOV).
• UI/UX Design: Custom page-navigation buttons, dark-mode executive theme, and dynamic cross-filtering across all views.
