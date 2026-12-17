# 📊 Marketing Campaign Performance Analytics
### End-to-End Data Analytics Project | Python | Excel | Power BI | DAX

![Python](https://img.shields.io/badge/Python-Data%20Processing-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple?logo=pandas)
![Excel](https://img.shields.io/badge/Excel-Reporting-green?logo=microsoftexcel)
![Power BI](https://img.shields.io/badge/Power%20BI-Visualization-yellow?logo=powerbi)
![DAX](https://img.shields.io/badge/DAX-Analytics-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Project Overview

**Marketing Campaign Performance Analytics** is an end-to-end data analytics project developed to analyse digital advertising performance, evaluate campaign effectiveness, and generate meaningful business insights.

The project uses six months of marketing campaign data and combines Python-based data processing, automated Excel reporting, and Power BI dashboard development.

A reusable Python analytics engine was developed to process monthly advertising, enquiry, and qualified-lead datasets. The processed information is then used for consolidated six-month analysis in Power BI.

The project focuses on understanding how advertising expenditure, audience engagement, campaign performance, and lead generation can be evaluated through data analytics.

**Primary Objective:** Transform raw marketing data into structured information and meaningful insights that support data-driven marketing decisions.

---

## 2. Business Problem

Digital marketing campaigns generate large amounts of data across multiple advertising campaigns, ad sets, and advertisements.

Analysing these datasets manually creates several challenges:

- Repetitive monthly reporting.
- Duplicate and inconsistent enquiry records.
- Difficulty comparing campaign performance across different months.
- Challenges in identifying top-performing advertisements.
- Difficulty evaluating advertising expenditure and cost efficiency.
- Limited visibility into overall marketing performance.

### Proposed Solution

To address these challenges, I developed a structured analytics workflow that:

1. Loads monthly marketing datasets using Python.
2. Cleans and prepares the data for analysis.
3. Processes advertising, enquiry, and qualified-lead information.
4. Generates monthly Excel reports.
5. Consolidates six months of advertising data.
6. Uses DAX for KPI calculations and analytical queries.
7. Presents marketing performance through a Power BI dashboard.

---

## 3. Project Objectives

- Develop a reusable Python-based marketing analytics engine.
- Automate repetitive monthly data processing.
- Clean and prepare multiple marketing datasets.
- Analyse campaign, ad-set, and advertisement performance.
- Calculate important marketing KPIs.
- Generate structured monthly Excel reports.
- Consolidate six months of advertising data.
- Develop DAX calculations and analytical queries.
- Build a professional Power BI dashboard.
- Extract meaningful business insights from marketing data.

---

## 4. Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Data processing and automation |
| Pandas | Data cleaning and manipulation |
| Excel | Input datasets and monthly reporting |
| Power BI | Dashboard development and visualisation |
| DAX | KPI calculations and analytical queries |
| Jupyter Notebook | Python development and testing |
| Git & GitHub | Version control and project documentation |

---

## 5. Dataset Description

The project works with three major categories of marketing datasets.

### A. Advertising Campaign Dataset

Contains advertising performance information such as:

- Campaign name
- Ad set name
- Advertisement name
- Advertising expenditure
- Impressions
- Reach
- Clicks
- Link clicks
- CTR
- CPC
- Reporting information

### B. Enquiry Dataset

Contains information related to generated enquiries, including:

- Enquiry identification
- Enquiry date
- Lead source
- Campaign/source information
- Enquiry status

### C. Qualified Leads Dataset

Contains information related to lead qualification and follow-up, including:

- Lead identification
- Lead source
- Qualification status
- Follow-up status
- Application or booking status

### Why Three Datasets?

Each dataset represents a different stage of marketing performance.

- Advertising data measures campaign exposure and engagement.
- Enquiry data helps understand lead generation.
- Qualified-lead data provides information about lead quality.

Analysing these datasets separately and together provides a broader understanding of marketing performance.

---

## 6. Project Workflow

The project follows an end-to-end analytics workflow.

```text
          Raw Marketing Datasets
                    |
                    v
             Python Data Loading
                    |
                    v
           Data Cleaning & Validation
                    |
                    v
          Marketing Data Processing
                    |
                    v
          Monthly Excel Report
                    |
                    v
       Six-Month Data Consolidation
                    |
                    v
             Power BI Data Model
                    |
                    v
           DAX Calculations & Queries
                    |
                    v
          Power BI Dashboard
                    |
                    v
             Business Insights
```

### Step 1: Data Loading

The Python engine identifies the required monthly datasets using filename keywords.

The engine recognises:

- Campaign files
- Enquiry files
- Qualified-lead files

This reduces manual file selection and makes the workflow reusable across different projects.

### Step 2: Data Cleaning

The datasets are processed before analysis.

The cleaning workflow includes:

- Identifying duplicate enquiry records.
- Removing duplicate records where applicable.
- Preparing datasets for analysis.
- Checking dataset structures.
- Separating advertising, enquiry, and qualified-lead information.

### Step 3: Data Processing

The cleaned datasets are processed to prepare campaign-level, ad-set-level, and advertisement-level performance information.

The analysis includes advertising expenditure, impressions, reach, clicks, link clicks, CTR, CPC, and lead-related information.

### Step 4: Monthly Excel Reporting

The Python engine generates structured monthly Excel reports.

This reduces the need to manually prepare separate reports for every reporting period.

### Step 5: Six-Month Consolidation

The processed monthly advertising data is consolidated into a single dataset.

This dataset serves as the foundation for the overall Power BI analysis.

### Step 6: Power BI Analysis

The consolidated dataset is imported into Power BI.

DAX calculations and analytical queries are used to calculate KPIs, rank campaigns, compare performance, and retrieve important advertising information.

### Step 7: Dashboard Development

The final Power BI dashboard presents the consolidated marketing performance in a visual and business-oriented format.

---

## 7. Python Marketing Analytics Engine

One of the major components of this project is the reusable Python-based marketing analytics engine.

The objective was to develop a standardised workflow that could process monthly datasets without rewriting the complete analysis code every time.

### Key Features

**1. Automatic File Detection**

The engine identifies datasets using keywords in filenames, such as:

- campaign
- enquiry
- cleads
- qualified

**2. Monthly Data Processing**

Processes advertising, enquiry, and qualified-lead datasets together.

**3. Data Cleaning**

Identifies and handles duplicate enquiry records before analysis.

**4. Automated Excel Reporting**

Generates structured monthly marketing analytics reports.

**5. Reusable Architecture**

The same processing logic can be used for different projects, provided the input datasets follow the expected naming conventions and column structure.

### Important Python Functions

| Function | Description |
|---|---|
| `load_monthly_data()` | Loads monthly campaign, enquiry, and qualified-lead datasets |
| `clean_monthly_data()` | Cleans and prepares the datasets |
| `generate_monthly_report_auto()` | Generates a monthly analytics report |
| `run_monthly_analysis()` | Executes the monthly analysis workflow |
| `export_monthly_report()` | Exports the generated report to Excel |

---

## 8. Key Performance Indicators (KPIs)

The project focuses on important digital marketing performance indicators.

| KPI | Description |
|---|---|
| Total Advertising Spend | Total advertising expenditure |
| Impressions | Total number of advertisement displays |
| Reach | Number of unique accounts reached |
| Total Clicks | Total recorded advertising clicks |
| Link Clicks | Total clicks on advertising links |
| CTR | Click-through rate |
| CPC | Cost per click |
| CPL | Cost per lead |
| Total Leads | Total reported leads |

### KPI Formulas

**Click-Through Rate (CTR)**

CTR = (Total Clicks / Total Impressions) × 100

**Cost Per Click (CPC)**

CPC = Total Advertising Spend / Total Clicks

**Cost Per Lead (CPL)**

CPL = Total Advertising Spend / Total Leads

These KPIs help evaluate advertising engagement, cost efficiency, and lead generation.

---

## 9. Six-Month Overall Performance

The consolidated advertising dataset provides the following overall results:

| KPI | Result |
|---|---:|
| Total Advertising Spend | ₹7,92,225.65 |
| Total Impressions | 21,72,016 |
| Total Reach | 13,85,701 |
| Total Clicks | 1,62,261 |
| Total Link Clicks | 1,00,542 |
| Total Leads | 319 |

These figures represent the consolidated performance across the six-month reporting period.

They provide a foundation for analysing campaign performance, advertising expenditure, audience engagement, and lead generation.

---

## 10. DAX Analysis

DAX (Data Analysis Expressions) is used in Power BI for creating model calculations and retrieving analytical information.

The DAX implementation is organised into two categories.

### A. Model Calculations

**Folder:** `DAX_Queries/01_Model_Calculations/`

Includes:

1. Total Ads
2. Total Clicks
3. Total Impressions
4. Total Campaigns
5. Total Advertising Spend

Also includes other model-related calculations, measures, and tables.

**Purpose:** Create reusable calculations and KPIs for the Power BI data model.

### B. Data Analysis Queries

**Folder:** `DAX_Queries/02_Data_Analysis_Queries/`

Includes:

1. Campaign Performance Ranking
2. Campaign-wise CTR, CPC and CPL Analysis
3. Campaign-wise Cost Efficiency
4. Top 10 Ads
5. Top 10 Campaigns

**Purpose:** Retrieve, compare, rank, and analyse marketing performance information.

For detailed DAX documentation, refer to the [DAX Queries folder](DAX_Queries/README.md).

---

## 11. Power BI Dashboard

The final Power BI dashboard provides a consolidated view of six months of marketing campaign performance.

The dashboard is designed to help understand advertising performance through key metrics and visual analysis.

### Main Analysis Areas

- Overall advertising performance.
- Campaign-level performance comparison.
- Advertising expenditure analysis.
- Advertisement performance ranking.
- CTR, CPC, and CPL analysis.
- Top-performing campaigns and advertisements.
- Consolidated marketing KPI reporting.

### Dashboard Preview

Add your actual Power BI dashboard screenshots here.

```markdown
![Marketing Analytics Dashboard](PowerBI/Dashboard_Screenshots/dashboard.png)
```

---

## 12. Business Applications

The analysis can help answer several important business questions.

**Campaign Performance**
- Which campaigns generate the highest engagement?
- Which campaigns consume the largest advertising budget?
- How do campaigns compare based on CTR and CPC?

**Advertisement Performance**
- Which advertisements generate more clicks?
- Which advertisements have higher engagement?
- Which ads have comparatively higher advertising costs?

**Cost Efficiency**
- Which campaigns have lower CPC?
- How does the cost per lead vary across campaigns?
- Where can advertising expenditure be evaluated for optimisation?

**Lead Generation**
- How many leads are generated?
- How does lead generation vary across campaigns?
- How can lead quality be considered alongside advertising performance?

These questions demonstrate how the project can support data-driven marketing analysis.

---

## 13. Repository Structure

```text
Marketing_Campaign_Analysor/
│
├── Datasets/
│   ├── June_2026/
│   ├── July_2026/
│   ├── August_2026/
│   ├── September_2026/
│   ├── October_2026/
│   └── November_2026/
│
├── Report/
│   └── Project1/
│       ├── June_2026/
│       ├── July_2026/
│       ├── August_2026/
│       ├── September_2026/
│       ├── October_2026/
│       └── November_2026/
│
├── Python/
│   └── Marketing_Analytics_Engine.ipynb
│
├── PowerBI/
│   ├── Marketing_Analytics_Dashboard.pbix
│   └── Dashboard_Screenshots/
│
├── DAX_Queries/
│   ├── README.md
│   ├── 01_Model_Calculations/
│   └── 02_Data_Analysis_Queries/
│
└── README.md
```

*The structure is illustrative. Update the names to match the actual uploaded repository files.*

---

## 14. How to Run the Project

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Microsoft Excel
- Power BI Desktop

### Install Required Libraries

```bash
pip install pandas openpyxl matplotlib jupyter
```

### Execution Steps

1. Clone or download the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project directory.

3. Install the required Python libraries.

4. Place the monthly datasets inside their respective folders.

5. Ensure the input files follow the expected naming conventions and column structures.

6. Open the Python notebook using Jupyter Notebook.

7. Execute the data-loading and cleaning functions.

8. Run the monthly analysis and report-generation workflow.

9. Review the generated Excel reports.

10. Open the Power BI project and explore the consolidated dashboard.

---

## 15. Challenges and Solutions

| Challenge | Solution |
|---|---|
| Multiple datasets for different marketing activities | Developed a structured data-loading workflow |
| Duplicate enquiry records | Implemented duplicate identification and removal |
| Repetitive monthly reporting | Developed reusable Python functions |
| Different project names | Used keyword-based file detection |
| Analysing multiple months together | Consolidated six months of advertising data |
| Retrieving campaign insights | Developed DAX analytical queries |
| Presenting large datasets | Created a Power BI dashboard |

---

## 16. Future Improvements

Potential future enhancements include:

- Integration with advertising platform APIs.
- Automated monthly data refresh.
- Website and site-visit data integration.
- Advanced lead conversion analysis.
- Predictive marketing analytics.
- AI-powered marketing performance summaries.
- Automated report distribution.

---

## 17. Key Learnings

This project helped me gain practical experience in:

- Python-based data cleaning and processing.
- Pandas data manipulation.
- Reusable analytics engine development.
- Automated Excel reporting.
- Marketing KPI calculation.
- Multi-month data consolidation.
- Power BI data modelling.
- DAX calculations and analytical queries.
- Dashboard development.
- Business-oriented data analysis.

The project strengthened my understanding of how raw business data can be converted into structured reports and meaningful insights.

---

## 18. Power BI Dashboard – Six-Month Marketing Analysis

The interactive Power BI dashboard consolidates six months of marketing campaign data into a single analytical view.

It provides insights into advertising expenditure, impressions, reach, clicks, link clicks, and lead generation.

**Dashboard Preview**

<img width="789" height="447" alt="Six_Months_Performance_Dashboard" src="https://github.com/user-attachments/assets/1991fd9f-37b7-43de-ba70-92c36cd598db" />


## 19. Conclusion

The Marketing Campaign Performance Analytics project demonstrates an end-to-end approach to solving a practical marketing analytics problem.

By combining Python automation, Excel reporting, DAX calculations, and Power BI visualisation, I developed a reusable workflow for analysing six months of advertising performance data.

The project demonstrates practical skills in data processing, data cleaning, reporting automation, KPI analysis, and business intelligence.

It also provides a foundation for further development in marketing analytics and business intelligence.

---

## 20. Author

**Sumit Kumar Roy**

Aspiring Data Analyst | Business Analyst

Current Role: Data Analyst Apprentice at Srijan Realty

Department: Commercial Marketing

Technical Skills: Python | SQL | Excel | Power BI | DAX

Interests: Data Analytics | Business Intelligence | Marketing Analytics

**Technical Skills:** Python | SQL | Excel | Power BI | DAX | Data Analysis

**Project Focus:** Marketing Analytics | Data Automation | Business Intelligence

---

*Portfolio project developed for educational and professional demonstration. Public datasets use synthetic/anonymised information. No confidential company information or personal customer data is intended to be published.*
