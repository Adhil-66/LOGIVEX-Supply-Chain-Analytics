# LOGIVEX – Supply Chain & Logistics Analytics

A professional, multi-page **Power BI dashboard** designed to analyse supply chain operations, logistics performance, inventory management, and supplier efficiency using interactive visualisations and DAX measures.

## Project Overview

LOGIVEX transforms supply chain data into actionable business insights. It helps decision-makers monitor operational performance, identify delivery delays, track inventory levels, evaluate suppliers, and make data-driven decisions.

> **Note:** This project uses a simulated dataset created for learning and portfolio demonstration purposes. It does not represent actual company transactions.

## Dashboard Pages

### 1. Executive Overview
- Net Sales and Total Orders
- Units Ordered
- On-Time Delivery %
- Total Shipping Cost
- Average Order Value
- Overall business performance

### 2. Logistics & Delivery Performance
- Total Shipments
- On-Time Delivery %
- Late Shipments
- Average Transit Days
- Carrier performance analysis
- Delivery trends

### 3. Inventory & Warehouse Management
- Total Stock Quantity
- Inventory Value
- Low Stock Products
- Warehouse performance
- Inventory trends and stock monitoring

### 4. Procurement & Supplier Performance
- Total Procurement Spend
- Total Purchase Orders
- Units Purchased
- Total Suppliers
- Supplier delivery performance
- Procurement analysis

### 5. Business Insights & Recommendations
- Key operational findings
- Logistics improvement opportunities
- Inventory management recommendations
- Supplier performance insights
- Data-driven business recommendations

## Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualisation
- **Power Query** – Data cleaning and transformation
- **DAX** – Measures, KPIs, calculations and time intelligence
- **CSV / Excel** – Dataset management
- **Data Modelling** – Relationships and analytical data structure

## DAX Functions Used

The project uses the following DAX functions:

| Function | Purpose |
|---|---|
| `CALCULATE()` | Modifies filter context |
| `SUM()` | Calculates total values |
| `SUMX()` | Performs row-by-row calculations |
| `DISTINCTCOUNT()` | Counts unique values |
| `DIVIDE()` | Calculates ratios and percentages safely |
| `AVERAGEX()` | Calculates averages over a table |
| `FILTER()` | Applies conditional filtering |
| `DATEDIFF()` | Calculates delivery and lead-time durations |
| `MAX()` | Finds the maximum or latest date |
| `COUNTROWS()` | Counts rows in a table |
| `SAMEPERIODLASTYEAR()` | Supports year-over-year analysis |
| `ISBLANK()` | Checks for blank values |
| `NOT()` | Applies logical negation |
| `VAR` / `RETURN` | Creates reusable variables and returns results |

## Dataset

The project includes these datasets:

- Orders
- Shipments
- Inventory Snapshots
- Procurement Lines
- Products
- Suppliers
- Warehouses
- Customers
- Date Dimension

The dataset covers multiple years of simulated supply chain activity.

## Repository Structure

```text
LOGIVEX-Supply-Chain-Analytics/
│
├── Dataset/
│   ├── orders.csv
│   ├── shipments.csv
│   ├── inventory_snapshots.csv
│   ├── procurement_lines.csv
│   ├── dim_products.csv
│   ├── dim_suppliers.csv
│   ├── dim_warehouses.csv
│   ├── dim_customers.csv
│   ├── dim_date.csv
│   └── data_dictionary.csv
│
├── Dashboard/
│   └── LOGIVEX.pbix
│
├── Documentation/
│   └── DAX_Measures.txt
│
├── Screenshots/
│
└── README.md
```

## Key Learning Outcomes

- Building a multi-page Power BI dashboard
- Data cleaning and transformation using Power Query
- Creating analytical data models
- Writing DAX measures and calculated KPIs
- Applying time-intelligence calculations
- Analysing logistics, inventory and procurement performance
- Converting business data into actionable insights

## Project Objective

To demonstrate how business intelligence and data analytics can improve supply chain visibility, operational efficiency, inventory control, and supplier management.

## Author

**Mohammed Adil K Y**

Aspiring Data Analyst | Power BI | DAX | SQL | Data Visualisation

- GitHub: https://github.com/Adhil-66

---

*If you find this project useful, feel free to explore the repository.*
