# MongoDB Online Retail Analytics

## Project Overview

This project focuses on analysing an online retail dataset using **MongoDB** to generate meaningful business insights related to product performance, market trends, and customer purchasing behaviour.

The project uses MongoDB aggregation pipelines to clean, transform, process, and analyse retail transaction data containing approximately **541,909 records**.

The objective is to demonstrate how NoSQL databases can support business intelligence and data-driven decision-making.

## Business Problems

The project addresses two major business problems:

### 1. Product and Market Performance Analysis

**Business Perspective:** Sales Manager

- Identify the top 10 products based on revenue.
- Analyse revenue contribution across different countries.
- Examine monthly revenue trends.
- Identify products with the highest sales volume.
- Understand product-level sales performance.

### 2. Customer Purchasing Behaviour Analysis

**Business Perspective:** CRM Manager

- Identify the top 10 customers based on spending.
- Analyse customer purchase frequency.
- Classify customers into repeat and one-time buyers.
- Calculate Average Order Value (AOV).
- Segment customers based on total spending.

## Dataset Description

**Dataset:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

**Original Records:** 541,909

**Time Period:** December 2010 – December 2011

The dataset contains transactional information from a UK-based online retail business.

### Important Dataset Attributes

| Attribute | Description |
|---|---|
| InvoiceNo | Unique invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of units purchased |
| InvoiceDate | Date and time of transaction |
| UnitPrice | Price per unit |
| CustomerID | Unique customer identifier |
| Country | Customer's country |

## Technologies Used

- **MongoDB Atlas** – Cloud database management.
- **MongoDB Compass** – Database exploration and collection management.
- **MongoDB Shell (mongosh)** – Query execution and data processing.
- **JavaScript** – MongoDB query and aggregation scripts.
- **Microsoft Excel** – Dataset inspection and CSV-to-Excel conversion.

## Data Cleaning and Transformation

The raw dataset was imported into MongoDB and processed using aggregation pipelines.

The cleaning process included:

- Converting invoice dates into MongoDB Date format.
- Converting quantity and unit price into numeric fields.
- Identifying missing Customer IDs.
- Identifying missing product descriptions.
- Classifying transactions into Sales, Returns, and Cancellations.
- Calculating transaction-level revenue using Quantity × Unit Price.
- Creating customer and data-quality status fields.

### Additional Fields Created

| Field | Purpose |
|---|---|
| QuantityNumeric | Numeric quantity |
| UnitPriceNumeric | Numeric unit price |
| TransactionType | Sale, Return, or Cancellation |
| LineTotal | Transaction line value |
| CustomerStatus | Identified or missing customer |
| DescriptionStatus | Available or missing description |
| DataQualityStatus | Data validation status |

The cleaned collection retains the original 541,909 records, with additional fields for analysis.

## Project Structure

```text
MongoDB-Online-Retail-Analytics/
│
├── data/
│   ├── raw/
│   │   ├── Online_Retail.xlsx
│   │   └── Online_Retail.csv
│   │
│   └── cleaned/
│       ├── Online_Retail_Cleaned.csv
│       └── Online_Retail_Cleaned.xlsx
│
├── queries/
│   ├── 01_data_exploration.js
│   ├── 02_data_validation.js
│   ├── 03_data_cleaning.js
│   ├── 04_product_market_analysis.js
│   └── 05_customer_behavior_analysis.js
│
├── documentation/
│   ├── 01_Project_Overview.md
│   ├── 02_Dataset_and_Database.md
│   ├── 03_Data_Cleaning.md
│   ├── 04_Product_Market_Analysis.md
│   ├── 05_Customer_Behaviour_Analysis.md
│   ├── 06_Performance_Optimization.md
│   ├── 07_Findings_and_Recommendations.md
│   └── Final_Project_Report.docx
│
├── screenshots/
│   ├── data_import/
│   ├── data_quality/
│   ├── product_analysis/
│   ├── customer_analysis/
│   └── optimization/
│
└── README.md
```

*Note: The folder structure represents the intended organisation. Include only files and folders that are actually present in the repository.*

## Analytical Approach

The project uses MongoDB aggregation operations such as:

- `$match` – Filtering relevant records.
- `$group` – Aggregating sales and customer data.
- `$project` – Selecting and calculating fields.
- `$sort` – Ranking products and customers.
- `$limit` – Extracting top-performing results.
- `$addFields` – Creating calculated attributes.
- `$dateToString` – Analysing monthly sales trends.
- `$out` – Storing cleaned records in a separate collection.

## Key Business Applications

The analysis can help retail management with:

1. Product assortment and inventory planning.
2. Identifying high-performing geographical markets.
3. Understanding seasonal sales patterns.
4. Improving customer retention strategies.
5. Identifying high-value customers.
6. Designing targeted marketing campaigns.

## Limitations

- Missing Customer IDs restrict complete customer-level analysis.
- The dataset covers a historical period from December 2010 to December 2011.
- Product cost information is unavailable; therefore, profit margins cannot be calculated.
- Customer spending segments use project-defined thresholds.
- Database indexing was subject to MongoDB Atlas storage limitations.

## Conclusion

This project demonstrates the practical application of MongoDB in retail data analytics.

By combining data cleaning, aggregation pipelines, and business-oriented analysis, the project converts raw transactional records into structured information that can support sales, marketing, and customer relationship management decisions.

It also provides practical experience in NoSQL database management, data transformation, query development, and business analytics.

## Author

**Ayush Bisht**

PGDM (Business Analytics)

## Acknowledgement

Dataset provided by the UCI Machine Learning Repository.

