# Patient-Review-Analysis--HCAHPS-Data
Healthcare Commercial Data Transformation project demonstrating Business Analysis, SQL, Python, Power BI, healthcare domain knowledge, CRM analytics, data mapping, process transformation, and UAT documentation for pharmaceutical commercial operations.

# Healthcare Commercial Data Transformation

## 📌 Project Overview

This project simulates a real-world **Healthcare Commercial Data Transformation** initiative for a pharmaceutical organization.

The objective is to analyze commercial and customer data, identify business and data-quality challenges, define business requirements, transform raw data into meaningful analytics, and develop dashboards that support data-driven decision-making.

The project is designed from a **Business Analyst + Healthcare Data Analyst perspective**, combining healthcare domain knowledge with SQL, Python, Power BI, business requirements documentation, process mapping, data validation, and User Acceptance Testing (UAT).

---

## 🎯 Business Problem

Pharmaceutical organizations generate large volumes of data across sales, customers, healthcare professionals, products, territories, campaigns, and commercial operations.

When this information exists across different systems or contains inconsistent formats and missing values, organizations may face:

* Inconsistent customer and product information
* Difficulty tracking pharmaceutical sales performance
* Limited visibility into territory performance
* Inefficient campaign monitoring
* Data-quality issues
* Delayed management reporting
* Difficulty identifying high-performing products and customers
* Lack of a centralized view of commercial KPIs

The objective of this project is to design a data-driven solution that provides stakeholders with a reliable and centralized view of commercial performance.

---

# 🎯 Project Objectives

The major objectives are:

1. Understand the existing healthcare commercial business process.
2. Identify key stakeholders and business requirements.
3. Analyze pharmaceutical sales and customer data.
4. Perform data cleaning and validation.
5. Build a structured analytical data model.
6. Perform SQL-based business analysis.
7. Develop Power BI dashboards.
8. Identify business trends and performance gaps.
9. Define an improved future-state process.
10. Document functional and business requirements.
11. Develop UAT test cases for solution validation.
12. Provide actionable business recommendations.

---

# 🏥 Healthcare Domain Context

The project focuses on pharmaceutical commercial operations involving:

* Healthcare Professionals
* Sales Representatives
* Products
* Pharmacies
* Hospitals
* Territories
* Sales Transactions
* Customer Engagement
* Marketing Campaigns
* Product Performance

### Simplified Business Flow

```text
Pharmaceutical Company
        ↓
Sales & Marketing
        ↓
Healthcare Professionals
        ↓
Hospitals / Pharmacies
        ↓
Product Demand
        ↓
Sales Transactions
        ↓
Commercial Analytics
        ↓
Management Decision-Making
```

---

# 👥 Key Stakeholders

The simulated solution considers the requirements of multiple stakeholders:

| Stakeholder                | Key Requirement                            |
| -------------------------- | ------------------------------------------ |
| Sales Manager              | Monitor sales and territory performance    |
| Marketing Manager          | Analyze campaign effectiveness             |
| Commercial Manager         | Track overall commercial KPIs              |
| Regional Manager           | Compare regional performance               |
| Data Analyst               | Perform data analysis and reporting        |
| IT / Data Engineering Team | Manage data transformation                 |
| Business Analyst           | Gather, document and validate requirements |
| Senior Management          | Monitor business performance               |

---

# 📊 Key Business Questions

The analysis attempts to answer questions such as:

### Sales Performance

* Which products generate the highest sales?
* Which territories perform best?
* Which sales representatives achieve their targets?
* What are the monthly sales trends?
* Which products are declining?

### Customer Analysis

* Which customers contribute the highest revenue?
* Which healthcare professionals have the highest engagement?
* Which territories have the strongest customer base?
* Which customer segments require additional attention?

### Campaign Analysis

* Which campaigns generate the highest engagement?
* Which campaigns have the best conversion rate?
* Which regions respond best to campaigns?

### Product Analysis

* Which products are fast-moving?
* Which products contribute the most revenue?
* Are there products with declining demand?

---

# 🧰 Technology Stack

### Data Analysis

* Python
* Pandas
* NumPy
* Matplotlib

### Database & Querying

* SQL
* MySQL / SQL Workbench

### Business Intelligence

* Microsoft Power BI
* DAX

### Business Analysis

* BRD
* FRD
* User Stories
* Acceptance Criteria
* Process Mapping
* Data Mapping
* Data Dictionary
* UAT Test Cases

### Documentation

* Microsoft Word
* Excel
* Draw.io

---

# 🏗️ Project Architecture

```text
Raw Healthcare Data
        ↓
Data Profiling
        ↓
Data Cleaning
        ↓
Data Validation
        ↓
Data Transformation
        ↓
SQL Database
        ↓
Business Analysis
        ↓
Power BI Data Model
        ↓
Interactive Dashboard
        ↓
Business Insights
        ↓
Management Recommendations
```

---

# 📁 Repository Structure

```text
healthcare-commercial-data-transformation/
│
├── README.md
│
├── data/
│   ├── raw/
│   └── processed/
│
├── sql/
│   ├── database_creation.sql
│   ├── data_cleaning.sql
│   └── business_analysis.sql
│
├── python/
│   ├── data_cleaning.ipynb
│   └── exploratory_analysis.ipynb
│
├── powerbi/
│   └── healthcare_commercial_dashboard.pbix
│
├── business_analysis/
│   ├── BRD.docx
│   ├── FRD.docx
│   ├── User_Stories.docx
│   ├── Acceptance_Criteria.docx
│   ├── Data_Dictionary.xlsx
│   ├── Data_Mapping.xlsx
│   └── UAT_Test_Cases.xlsx
│
├── process_mapping/
│   ├── As_Is_Process.png
│   └── To_Be_Process.png
│
├── dashboard/
│   └── screenshots/
│
└── documentation/
    └── project_report.pdf
```

---

# 📋 Business Analysis Deliverables

This project follows a Business Analyst-oriented approach.

## 1. Business Requirement Document (BRD)

The BRD defines:

* Business problem
* Business objectives
* Project scope
* Stakeholders
* Current-state process
* Business requirements
* Assumptions
* Constraints
* Success criteria

---

## 2. Functional Requirement Document (FRD)

The FRD translates business requirements into functional specifications.

It includes:

* Functional requirements
* Dashboard requirements
* Data requirements
* Business rules
* Filters
* KPIs
* Reporting requirements
* Validation requirements

---

## 3. User Stories

Example:

> **As a Sales Manager, I want to monitor monthly sales performance by territory so that I can identify underperforming regions and take corrective action.**

### Acceptance Criteria

* User can select a territory.
* Dashboard updates based on the selected territory.
* Monthly sales are displayed.
* Target vs actual performance is available.
* Results can be exported for further analysis.

---

# 🔄 As-Is vs To-Be Process

## As-Is

```text
Multiple Data Sources
        ↓
Manual Data Collection
        ↓
Excel-Based Consolidation
        ↓
Manual Validation
        ↓
Delayed Reporting
        ↓
Management Decisions
```

## To-Be

```text
Multiple Data Sources
        ↓
Centralized Data Repository
        ↓
Automated Data Transformation
        ↓
Data Quality Validation
        ↓
SQL Analytical Layer
        ↓
Power BI Dashboard
        ↓
Real-Time / Scheduled Reporting
        ↓
Data-Driven Decisions
```

---

# 📊 Power BI Dashboard

The proposed dashboard contains the following sections:

### Executive Overview

* Total Sales
* Total Customers
* Total Products
* Sales Growth
* Target Achievement

### Sales Analysis

* Monthly Sales Trend
* Product Performance
* Territory Performance
* Sales Representative Performance

### Customer Analysis

* Customer Distribution
* Top Customers
* Customer Engagement
* Regional Customer Performance

### Campaign Analysis

* Campaign Reach
* Engagement
* Conversion
* Campaign Performance by Region

---

# 📈 Key KPIs

The project uses business KPIs such as:

### Revenue

```text
Total Revenue = SUM(Sales Amount)
```

### Average Order Value

```text
AOV = Total Revenue / Number of Orders
```

### Target Achievement

```text
Target Achievement % =
Actual Sales / Sales Target × 100
```

### Growth Rate

```text
Growth % =
(Current Period Sales - Previous Period Sales)
 / Previous Period Sales × 100
```

### Customer Contribution

```text
Customer Contribution % =
Customer Revenue / Total Revenue × 100
```

---

# 🔍 SQL Analysis

SQL is used to answer business questions including:

* Top-selling products
* Sales by territory
* Sales by month
* Customer contribution
* Sales representative performance
* Product growth
* Campaign performance
* Revenue trends

Example:

```sql
SELECT
    Territory,
    SUM(Sales_Amount) AS Total_Sales
FROM sales
GROUP BY Territory
ORDER BY Total_Sales DESC;
```

---

# 🐍 Python Analysis

Python is used for:

* Data profiling
* Missing-value analysis
* Duplicate detection
* Data cleaning
* Exploratory Data Analysis
* Outlier identification
* Business trend analysis
* Visualization

Primary libraries:

```python
pandas
numpy
matplotlib
```

---

# 🧪 Data Quality & Validation

Data quality checks include:

* Missing values
* Duplicate records
* Invalid dates
* Incorrect data types
* Invalid product codes
* Invalid customer records
* Negative sales values
* Inconsistent territory names
* Referential integrity

The cleaned dataset is validated before being used for reporting.

---

# 🧪 UAT Testing

User Acceptance Testing is performed to ensure that the final solution satisfies business requirements.

Example:

| Test Case                | Expected Result             |
| ------------------------ | --------------------------- |
| Select a territory       | Dashboard updates correctly |
| Select a month           | Monthly KPIs update         |
| Select a product         | Product metrics update      |
| Compare actual vs target | Correct variance displayed  |
| Export report            | Data exports successfully   |

---

# 💡 Business Insights

The final analysis will identify:

* High-performing products
* Underperforming territories
* High-value customers
* Sales trends
* Campaign performance
* Growth opportunities
* Data-quality issues
* Potential process improvements

---

# 🚀 Business Recommendations

Based on the analysis, recommendations may include:

1. Focus sales efforts on high-potential territories.
2. Improve engagement with high-value healthcare professionals.
3. Investigate declining product categories.
4. Optimize underperforming marketing campaigns.
5. Improve master-data quality.
6. Reduce manual reporting processes.
7. Establish centralized commercial reporting.
8. Introduce standardized data-validation rules.

---

# 🎓 Business Analyst Skills Demonstrated

This project demonstrates practical knowledge of:

* Requirement Gathering
* Stakeholder Analysis
* Business Process Analysis
* As-Is / To-Be Process Mapping
* Gap Analysis
* BRD
* FRD
* User Stories
* Acceptance Criteria
* Data Mapping
* Data Validation
* UAT
* SQL
* Power BI
* Python
* Healthcare Analytics
* Commercial Analytics
* Data Transformation

---

# 💼 Relevance to Healthcare Data Transformation

This project is designed to simulate the responsibilities of a **Healthcare Business Analyst / Healthcare Data Transformation Analyst** working with commercial and healthcare data.

It demonstrates the ability to:

* Understand healthcare business processes
* Translate business requirements into technical requirements
* Work with data and analytics teams
* Validate transformed data
* Define reporting requirements
* Support UAT
* Identify process improvements
* Communicate business insights to stakeholders

---

# 👩‍💻 About the Author

**Aditi Vashisht**

Healthcare Domain Professional | Aspiring Healthcare Business Analyst | Data Analytics & Data Science

With a background in pharmacy and healthcare operations, this project represents a transition toward **Healthcare Business Analysis, Data Analytics, and Digital Transformation**.

### Technical Skills

* Python
* SQL
* Power BI
* Excel
* Machine Learning
* Data Analysis
* Business Analysis
* Healthcare Analytics

---

# 📌 Future Enhancements

Future versions of the project may include:

* SAP ERP integration simulation
* Salesforce CRM data integration
* Automated ETL pipelines
* Advanced customer segmentation
* Sales forecasting
* Machine Learning-based demand prediction
* Automated Power BI refresh
* Data-quality monitoring framework

---

# ⭐ Project Objective

The ultimate objective is to demonstrate how **healthcare domain expertise + business analysis + data analytics + technology** can be combined to solve real-world healthcare commercial problems.

---

## Keywords

`Healthcare Analytics` `Business Analyst` `Healthcare Business Analyst` `Data Transformation` `Pharmaceutical Analytics` `Commercial Analytics` `SQL` `Python` `Power BI` `Business Intelligence` `CRM Analytics` `SAP` `Salesforce` `BRD` `FRD` `UAT` `Data Mapping` `Healthcare Data` `Digital Transformation`

---

⭐ If you find this project useful, feel free to explore the repository and connect with me on LinkedIn.
