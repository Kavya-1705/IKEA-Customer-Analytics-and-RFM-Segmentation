# IKEA Gifting | Customer Analytics & RFM Segmentation

### An End-to-End Retail Data Analytics Project using SQL, Python & Power BI

---

##  Disclaimer

IKEA Gifting is a fictional business created for this educational analytics project. It has no affiliation with or endorsement from the real IKEA corporation. All analysis and business metrics are derived from the publicly available **Online Retail II dataset**. Any IKEA-inspired visual elements are used solely for dashboard design and educational storytelling.

---

##  Project Overview

This project simulates a real-world business analytics assignment for a UK-based online gifting and home décor retailer, **IKEA Gifting**.

The project focuses on transforming raw retail transaction data into meaningful customer insights through:

- Data cleaning and preparation
- Customer segmentation
- RFM analysis
- Churn identification
- Interactive business intelligence reporting

Using **SQL Server, Python, and Power BI**, the analysis aims to identify valuable customer groups, understand purchasing patterns, evaluate customer inactivity, and provide actionable recommendations to improve customer retention.

Rather than beginning directly with data analysis, the project follows a **business-first approach**, starting with a Business Requirements Document (BRD) to establish objectives, define KPIs, and identify key business questions.

---

##  Project Approach

The project follows a structured analytics workflow:

1. **Business Understanding:** Define the business problem, objectives, scope, and expected outcomes through a BRD.
2. **Data Preparation:** Extract, clean, validate, and transform raw transaction data using SQL.
3. **Customer Analysis:** Calculate RFM metrics and assign customer segments using Python.
4. **Business Intelligence:** Develop an interactive Power BI dashboard to communicate findings.
5. **Recommendations:** Translate analytical results into practical customer retention and marketing strategies.

> The focus is not just on calculating metrics but understanding how those metrics support business decisions.

---

##  Business Problem

The business wants to identify its most valuable customers and reduce churn among customers who are at risk of leaving.

Leadership currently has no structured view of customer value, so retention efforts are reactive instead of targeted.

### Key Business Questions

- Who are our most valuable customers, and how much revenue do they actually contribute?
- Which customers have gone quiet and are at risk of churning?
- How does customer value and retention trend across time, by month, quarter, and year?
- How does customer value and churn differ across geographic markets?
- What specific, concrete actions should the business take for each customer segment?

---

##  Tools & Technologies

| Technology | Application |
|---|---|
| SQL Server & SSMS | Data extraction, cleaning, transformation, and validation |
| Python | Customer analytics and RFM segmentation |
| Pandas | Data manipulation, aggregation, and metric calculation |
| NumPy | Numerical operations |
| Jupyter Notebook | Python analysis environment |
| Power BI Desktop | Interactive dashboard development |
| DAX | Business metrics and dashboard calculations |
| GitHub | Project documentation and version control |

---



##  Key Findings

The analysis highlights several important patterns in customer behavior:

- **Revenue Concentration:** Champions represent approximately 22% of the customer base while contributing nearly 68% of total revenue.
- **Customer Churn:** The overall churn rate is approximately 50.86% using the 90-day inactivity definition.
- **Customer Value:** Revenue contribution and average customer value vary considerably across customer segments.
- **Seasonality:** Revenue demonstrates noticeable Q4 peaks, reflecting potential seasonal purchasing patterns in the gifting category.

These findings highlight the importance of prioritizing high-value customers while developing targeted strategies for inactive customers.


##  Project Workflow

### Step 1: Business Requirements & Planning

- Created a Business Requirements Document.
- Defined project objectives and scope.
- Identified business questions and key metrics.
- Established customer segmentation and churn definitions.

### Step 2: SQL Data Preparation

- Imported the two-year transaction dataset into SQL Server.
- Combined the individual dataset sheets.
- Cleaned inconsistent date formats and data types.
- Identified and removed duplicate records.
- Validated the cleaned dataset for further analysis.

### Step 3: Python Customer Analytics

- Loaded the cleaned transaction data into Pandas.
- Calculated Recency, Frequency, and Monetary metrics.
- Assigned RFM scores using quintile-based scoring.
- Classified customers into six segments.
- Created customer-level churn flags using the 90-day threshold.

### Step 4: Power BI Dashboard Development

- Integrated customer segmentation results with transaction-level data.
- Created business measures using DAX.
- Developed interactive visualizations and KPI cards.
- Implemented filters, navigation, and bookmark-based toggles.
- Designed dashboard pages for business overview and customer segmentation.

---

##  Power BI Dashboard

The dashboard is structured into three main pages:

### Page 1 – Home & Navigation

- Project introduction.
- Dashboard navigation.
- Key terminology and metric definitions.

### Page 2 – Business Overview

- Total customers.
- Total revenue.
- Customer churn percentage.
- Average customer value.
- Revenue and customer trends.
- Segment-wise customer distribution.
- Geographic analysis.

### Page 3 – RFM Analysis

- Customer count by segment.
- Revenue contribution by segment.
- Average Recency, Frequency, and Monetary scores.
- Average customer value by segment.
- Customer churn trends.

**Dashboard Screenshots:**

_Add your Power BI dashboard screenshots here._

---

##  Sample Code

### SQL – Handling Multiple Date Formats

```sql
SELECT
    Invoice,
    StockCode,
    Description,
    Quantity,
    COALESCE(
        TRY_CONVERT(datetime2, InvoiceDate, 120),
        TRY_CONVERT(datetime2, InvoiceDate, 105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10,2), Price) AS Price,
    Customer_ID,
    Country
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010];
```

### Python – RFM Scoring

**Recency Score**

```python
rfm['R_Score'] = pd.qcut(
    rfm['Recency'],
    5,
    labels=[5, 4, 3, 2, 1]
).astype(int)
```

**Frequency Score**

```python
rfm['F_Score'] = pd.qcut(
    rfm['Frequency'].rank(method='first'),
    5,
    labels=[1, 2, 3, 4, 5]
).astype(int)
```

**Monetary Score**

```python
rfm['M_Score'] = pd.qcut(
    rfm['Monetary'],
    5,
    labels=[1, 2, 3, 4, 5]
).astype(int)
```

---

##  Business Recommendations

Based on the customer segmentation approach, the following strategies can support better business decisions:

| Customer Segment | Recommended Strategy |
|---|---|
| **Champions** | Focus on customer loyalty, exclusive benefits, and personalized experiences. |
| **Loyal** | Encourage repeat purchases through rewards and relevant product promotions. |
| **At Risk** | Prioritize retention campaigns and personalized re-engagement. |
| **New** | Improve onboarding and encourage a second purchase. |
| **Needs Attention** | Use targeted offers to increase purchase frequency. |
| **Lost** | Evaluate reactivation opportunities through selective campaigns. |

The overall objective is to allocate marketing resources according to customer value and engagement rather than applying the same strategy to every customer.

---

##  Project Deliverables

- Business Requirements Document (BRD).
- Cleaned and analysis-ready retail dataset.
- SQL scripts for data preparation and exploration.
- Python notebook for RFM analysis and customer segmentation.
- Customer-level RFM scores and churn flags.
- Interactive three-page Power BI dashboard.
- Business insights and segment-wise recommendations.

---

##  Scope & Limitations

### Included in the Project

- SQL-based data preparation.
- RFM-based customer segmentation.
- Rule-based churn identification.
- Historical customer and revenue analysis.
- Interactive Power BI reporting.

### Outside the Project Scope

- Predictive churn modelling.
- Automated customer scoring.
- Real-time analytics.
- Individual product recommendation systems.
- Execution of marketing campaigns.

The analysis is based on historical transaction records and does not independently account for external factors such as promotional calendars or seasonality drivers.

---

##  Key Learnings

Through this project, I developed practical experience in:

- Understanding business requirements before starting technical analysis.
- Cleaning and transforming large datasets using SQL.
- Performing customer-level aggregations using Python and Pandas.
- Applying RFM methodology for customer segmentation.
- Defining and calculating business KPIs.
- Developing interactive Power BI dashboards.
- Converting analytical findings into business recommendations.

---

**If you find this project useful, feel free to explore the repository!**
