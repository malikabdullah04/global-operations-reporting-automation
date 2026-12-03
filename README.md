# Global Operations Reporting & Automation System

An end-to-end operational reporting portfolio project demonstrating multi-region data consolidation, KPI standardisation, data validation, exception monitoring, and interactive Power BI reporting.

> **Data disclaimer:** All operational records are simulated and were created for demonstration purposes. They do not represent actual company or client data.

## Project Overview

This project simulates a recurring global operations reporting process across five geographical regions. It uses standardised weekly Excel workbooks to consolidate operational data into a central dataset and provide management-level visibility into operational performance.

The reporting model covers **780 weekly operational records across five regions**, enabling analysis of throughput, SLA compliance, backlog, processing efficiency, and operational exceptions.

### Reporting Architecture

**Regional Excel Inputs → Power Query Consolidation → Validation & KPI Layer → Power BI Dashboard**

## Data Model

The project uses five regional Excel input workbooks:

- Europe (EU)
- North America (NA)
- Asia Pacific (APAC)
- Latin America (LATAM)
- Middle East (ME)

The consolidated dataset contains:

- 780 operational records
- 5 geographical regions
- 4 operational teams per region per reporting week
- 39 weeks of simulated operational data

### Key Operational Metrics

- Tasks received
- Tasks completed
- Backlog
- SLA-met count
- Error count
- Average completion hours
- Completion rate
- SLA compliance rate
- Error rate

## Excel & Power Query

The five regional Excel workbooks were connected individually through Power Query and appended into a consolidated global operations dataset.

The transformation and reporting workflow includes:

- Data type standardisation
- Text cleaning and consistency checks
- Regional data consolidation
- Source-file traceability
- Operational volume validation
- Completion and SLA validation
- Calculated completion, SLA and error rates
- Backlog and SLA performance flags
- Overall data-quality monitoring

A separate Excel validation summary supports reconciliation of regional operational volumes, completed work, backlog, average completion hours, data-quality flags and weekly reporting trends.

**Refresh note:** The Power Query source connections currently use local file paths from the original development environment. Users downloading the project must update these source paths to their own regional input workbook locations before refreshing the queries.

## Power BI Dashboard

The project includes a three-page interactive Power BI report.

[Download the Power BI report (.pbix)](powerbi/Global%20Operations%20Performance%20Dashboard.pbix)

### 1. Global Overview
Executive-level operational KPIs, including total tasks, completion rate, SLA compliance, error rate, backlog, weekly work-volume trends and regional comparisons.

### 2. Regional Performance
Comparison of operational performance across geographical regions, including SLA compliance, error rates, backlog and completion efficiency.

### 3. Trends & Exceptions
Weekly operational trends and exception monitoring, supporting identification of performance fluctuations and areas requiring management attention.

## Repository Structure

```text
global-operations-reporting-automation/
│
├── README.md
│
├── data/
│   ├── Operations_Global_Consolidation.xlsx
│   │
│   └── regional-inputs/
│       ├── 02_Input_EU_Weekly_Operations.xlsx
│       ├── 02_Input_NA_Weekly_Operations.xlsx
│       ├── 02_Input_APAC_Weekly_Operations.xlsx
│       ├── 02_Input_LATAM_Weekly_Operations.xlsx
│       └── 02_Input_ME_Weekly_Operations.xlsx
│
├── powerbi/
│   └── Global Operations Performance Dashboard.pbix
│
└── screenshots/
    ├── power_query.png
    ├── Operations_consolidated_sc.png
    ├── Operations_Consolidated_2_sc.png
    ├── Validation_Summary_1.png
    └── Validation_Summary_2.png
```

## Screenshots

### Power Query Consolidation

![Power Query consolidation](screenshots/power_query.png)

### Consolidated Operational Dataset

![Consolidated operational dataset](screenshots/Operations_consolidated_sc.png)

### Validation Summary

![Operational validation summary](screenshots/Validation_Summary_1.png)

## Technologies

- Microsoft Excel
- Power Query
- Power BI
- DAX

## Skills Demonstrated

- Multi-region operational reporting
- Data consolidation and transformation
- KPI development and standardisation
- Data validation and quality monitoring
- SLA and backlog analysis
- Operational performance reporting
- Power BI dashboard development
- Management reporting and exception analysis

## Disclaimer

This is an independent simulated portfolio project developed for educational and demonstration purposes. All operational records are synthetic.
