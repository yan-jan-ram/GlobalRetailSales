![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Built with](https://img.shields.io/badge/Built%20with-Tableau-blue)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Joins%20%26%20Blending-orange)
![Analytics](https://img.shields.io/badge/Analytics-Sales%20%26%20Profitability-purple)
![Dataset](https://img.shields.io/badge/Dataset-Global%20Retail-green)

# Global Retail Sales Profitability Analysis — Sales, Products & Customer Insights

**Short summary:**

An interactive Tableau project analysing retail sales, profitability, customer contribution, product performance and regional operations.

The project uses multiple related data sources, calculated fields, sets, parameters and data blending to create interactive dashboards and generate actionable business recommendations.

The analysis is organized into three dashboards: Sales Overview, Product & Customer Analysis, and Insights & Recommendations.

---

## Business Objective

Help retail businesses and management teams understand:

- Overall sales and profitability.
- Regional sales performance and target achievement.
- Product and sub-category performance.
- Customer sales contribution and concentration.
- Discount impact on profitability.
- Shipping efficiency across regions.
- Geographic distribution of sales.
- Sales patterns across customer segments.

The analysis supports business decisions such as:

- Identifying high-performing regions and products.
- Investigating regional sales target gaps.
- Evaluating discount strategies.
- Improving shipping and fulfilment efficiency.
- Identifying high-value customers.
- Optimizing product and inventory strategies.

---

## Tech Stack

| Component | Usage |
|---|---|
| Tableau Desktop / Public | Interactive dashboards and visualizations |
| Microsoft Excel | Source data preparation |
| Tableau Calculated Fields | KPIs and business calculations |
| Tableau Sets | Top 10 customer analysis |
| Tableau Parameters | Dynamic Top N selection |
| Tableau Data Blending | Integrating sales targets |
| Tableau Relationships & Joins | Combining multiple data tables |
| GitHub | Project documentation and hosting |

---

## Dataset Overview

The project uses a retail dataset containing four primary data sources:

- Orders
- Customers
- Products
- Sales_Targets

### Primary data tables

| Table | Purpose |
|---|---|
| Orders | Transaction-level sales, profit, quantity, discounts and shipping information |
| Customers | Customer-related attributes |
| Products | Product and category information |
| Sales_Targets | Regional sales targets |

### Key attributes

**Orders:**
- Order ID
- Order Date
- Ship Date
- Customer ID
- Product ID
- Region
- Sales
- Quantity
- Discount
- Profit

**Additional dimensions:**
- Category
- Sub-Category
- Segment
- State
- City
- Region

---

## Data Preparation & Modelling

The project uses Tableau's data modelling capabilities to integrate multiple datasets.

### 1. Joins and Relationships

The Orders table was connected with Customers and Products to support customer-level and product-level analysis.

![Data Relationships](Screenshots/Relationships.png)

![Data Joins](Screenshots/Joins.png)

### 2. Data Blending

The Sales_Targets dataset was incorporated as a secondary data source using Tableau Data Blending.

**Blending configuration:**

| Configuration | Details |
|---|---|
| Primary Data Source | Orders |
| Secondary Data Source | Sales_Targets |
| Linking Field | Region |
| Integration Method | Data Blending |
 
![Data Blending](Screenshots/DataBlend.png)

This enabled regional sales performance to be evaluated against corresponding sales targets.

### 3. Filters

The dashboards include interactive filters:

- Region
- Category
- Segment
- Year of Order Date

![Dashboard Filters](Screenshots/Filters.png)

### 4. Hierarchies

A geographical hierarchy was created using:

**State → City**

This supports hierarchical geographical exploration and drill-down analysis.

---

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales | $534,142 |
| Total Profit | $54,388 |
| Total Orders | 1,000 |
| Profit Ratio | 10.18% |
| Average Discount | 9.84% |
| Top 10 Customer Sales Share | 12.44% |
| Average Shipping Days | 3.96 |

---

## Key Insights & Findings

### 1. Regional Sales Performance

- South recorded the highest sales at **$138,574**.
- Central followed with $134,452.
- West generated $133,329.
- East recorded $127,787.

South was the leading sales contributor, although the difference between regions was relatively modest.

### 2. Regional Sales Target Gaps

All four regions fell short of their sales targets.

| Region | Sales Target Shortfall |
|---|---:|
| West | $43,156 |
| East | $30,006 |
| Central | $7,913 |
| South | $4,547 |

West recorded the largest shortfall, while South came closest to achieving its target.

### 3. Product & Sub-category Performance

The leading sub-categories by sales were:

| Sub-category | Sales |
|---|---:|
| Tables | $69,607 |
| Paper | $67,446 |
| Accessories | $66,944 |

These categories were among the strongest sales contributors in the analysis.

However, higher sales do not necessarily indicate higher profitability.

### 4. Customer Sales Contribution

- The top 10 customers collectively contributed approximately **12.44% of total sales**.
- Their combined sales amounted to approximately $66,458.
- The remaining customers contributed approximately 87.56% of total sales.

This indicates that revenue is distributed beyond the top 10 customers.

### 5. Regional Shipping Efficiency

| Region | Average Shipping Days |
|---|---:|
| South | 4.04 |
| West | 3.99 |
| Central | 3.95 |
| East | 3.86 |

South recorded the longest average shipping time, while East recorded the shortest.

### 6. Discount & Profitability Analysis

The Discount vs Profit Analysis explores the relationship between average discounts and profit.

This helps evaluate discount patterns and identify opportunities to improve profitability without unnecessarily compromising sales.

---

## Business Recommendations

### 1. Improve Regional Sales Performance

Investigate the West region's sales performance by product, customer segment and monthly trends to identify opportunities to close the target gap.

### 2. Evaluate Product Profitability

Review the profitability and sales trends of leading sub-categories before making inventory or promotional decisions.

### 3. Optimize Discount Strategies

Evaluate the relationship between discounts and profit to identify opportunities for more effective pricing and promotional strategies.

### 4. Improve Shipping Efficiency

Investigate factors contributing to longer delivery times in the South region and identify opportunities to improve fulfilment efficiency.

### 5. Strengthen Customer Relationships

Maintain strong relationships with high-value customers while identifying opportunities to increase repeat purchases and sales among other customer groups.

---

## Tableau Calculated Fields

The project uses calculated fields, table calculations and sets to develop business KPIs and analytical visualizations.

### 1. Sales & Profitability Measures

**Total Sales CF**

```tableau
SUM([Sales])
```

**Total Profit CF**

```tableau
SUM([Profit])
```

**Profit Ratio CF**

```tableau
SUM([Profit])/SUM([Sales])
```

**Total Orders CF**

```tableau
COUNTD([Order ID])
```

These calculations form the foundation of the sales and profitability KPIs.

### 2. Shipping Analysis

**Shipping Days CF**

```tableau
DATEDIFF('day', [Order Date], [Ship Date])
```

Calculates the number of days between order placement and shipment.

**Longest Shipping Time**

```tableau
IF AVG([Shipping Days CF]) = WINDOW_MAX(AVG([Shipping Days CF]))
THEN "Longest Shipping Time"
ELSE "Other Regions"
END
```

Uses `WINDOW_MAX()` to identify the region with the longest average shipping time.

### 3. Dynamic Performance Identification

**Highest Profit CF**

```tableau
IF SUM([Profit]) = WINDOW_MAX(SUM([Profit]))
THEN "Highest Profit"
ELSE "Rest of the Profit"
END
```

**Highest Sales CF**

```tableau
IF SUM([Sales]) = WINDOW_MAX(SUM([Sales]))
THEN "Highest Sales"
ELSE "Rest of the Sales"
END
```

These calculations use table calculations to highlight the highest sales and profit values within the relevant visualization.

### 4. Top 10 Customer Analysis

A Tableau Set was created to identify the top 10 customers based on total sales.

**Set Configuration:**

| Property | Configuration |
|---|---|
| Set Name | Top 10 Customers Set |
| Selection | Top |
| Number | 10 |
| By Field | Total Sales CF |
| Aggregation | Custom |

![Top 10 Customers Set](Screenshots/Top 10 Customers Set.png)

**Top 10 Customer Sales CF**

```tableau
IF [Top 10 Customers Set] THEN [Sales] END
```

**Top 10 Customer Sales Share CF**

```tableau
SUM([Top 10 Customer Sales CF]) / SUM([Sales])
```

This calculates the percentage contribution of the top 10 customers to overall sales.

### 5. Dynamic Top N Parameter

A parameter named `Top N Parameter` was created to provide dynamic selection between:

- Top 3
- Top 4
- Top 5
- All

![Top N Parameter](Screenshots/TopNParameter.png)

This enables interactive Top N analysis rather than restricting the dashboard to a fixed number of products or customers.

---

## Key Dashboards / Screenshots

The Tableau workbook contains three main dashboards.

### 1. Sales Overview

![Sales Overview](Screenshots/OverviewDashboard.png)

#### Shows overall sales and profitability:

- Total Sales
- Total Profit
- Total Orders
- Profit Ratio
- Monthly Sales Trend
- Category-wise Sales
- Region-wise Sales
- Distribution of Order Sales
- Region-wise Profit

### 2. Product & Customer Analysis

![Product & Customer Analysis](Screenshots/ProductCustomerAnalysis.png)

#### Focus areas:

- Top 10 Customer Sales Share
- Average Discount
- Top-Selling Sub-category
- Average Shipping Days
- Top Performing Products
- Top 10 Customers by Total Sales
- Sales by Customer Segment
- Regional Shipping Efficiency
- Discount vs Profit Analysis
- Geographical Distribution of Sales

### 3. Insights & Recommendations

![Insights & Recommendations](Screenshots/InsightsRecommendations.png)

#### Highlights:

- Regional Sales Performance
- Regional Sales Target Gaps
- Product & Sub-category Performance
- Regional Shipping Efficiency
- Customer Sales Contribution
- Business Implications
- Actionable Recommendations

---

## Project Structure

```text
Global-Retail-Sales-Profitability-Analysis
│
├── README.md
│
├── data
│   └── tableau_project_dataset.xlsx
│
├── tableau
│   └── Global_Retail_Sales_Profitability_Analysis.twbx
│
├── screenshots
│   ├── SalesOverview.png
│   ├── ProductCustomerAnalysis.png
│   ├── InsightsRecommendations.png
│   ├── Relationships.png
│   ├── Joins.png
│   ├── DataBlend.png
│   ├── Filters.png
│   ├── Top10CustomersSet.png
│   └── TopNParameter.png
│
└── docs
    └── project_notes.md
```

---

## Future Improvements

#### Possible extensions:

- Develop regional sales forecasting.
- Implement customer segmentation and RFM analysis.
- Analyse customer retention and repeat purchasing behaviour.
- Develop deeper discount impact and profit margin analysis.
- Introduce dynamic sales target comparisons.
- Build additional drill-down dashboards for regional performance.
- Explore product-level profitability and inventory optimization.

---

#### Author

Janakiram Yandapalli

#### LinkedIn

www.linkedin.com/in/janaki-ram-yandapalli

#### GitHub

https://github.com/yan-jan-ram

