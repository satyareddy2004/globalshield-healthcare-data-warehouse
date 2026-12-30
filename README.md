
# GlobalShield – Healthcare Data Warehouse & Disease Surveillance Analytics

## Project Overview

GlobalShield is an end-to-end healthcare data management and analytics system designed to support travel-associated infectious disease surveillance, outbreak monitoring, and healthcare decision-making.

The project integrates a relational database, dimensional data warehouse, SQL-based ETL processes, and an interactive Power BI dashboard to transform transactional healthcare records into meaningful analytical insights.

## Project Objectives

- Design and implement a normalized relational healthcare database.
- Develop a dimensional data warehouse using Kimball methodology.
- Implement SQL-based ETL processes for data transformation and integration.
- Ensure data integrity through database constraints and validation.
- Analyze disease trends, international travel patterns, and healthcare expenditure.
- Develop an interactive Power BI dashboard for analytical reporting.

## Project Highlights

| Metric | Value |
|---|---:|
| Operational Tables | 12 |
| Synthetic Operational Records | 10,440 |
| Dimension Tables | 7 |
| Fact Tables | 6 |
| Warehouse Fact Records | 8,800 |
| ETL Reconciliation Checks Passed | 11/11 |

## System Architecture

```text
Synthetic Healthcare Data
          |
          v
PostgreSQL Operational Database (OLTP)
          |
          v
SQL-Based ETL / ELT
          |
          v
Dimensional Data Warehouse (OLAP)
          |
          v
Power BI Dashboard & SQL Analytics
```

## Database Design

### Operational Database (OLTP)

- Normalized relational database design.
- Primary and foreign key relationships.
- UNIQUE and CHECK constraints.
- Data integrity and business rule validation.
- Entity Relationship Diagrams (ERDs).

### Dimensional Data Warehouse (OLAP)

Implemented a Kimball-based fact constellation architecture with six fact tables and seven conformed dimensions.

**Fact Tables**

- Disease Case
- Diagnostic Test
- Vaccination
- Treatment
- Travel
- Outbreak

**Dimension Tables**

- Date
- Patient
- Disease
- Country
- Healthcare Facility
- Vaccine
- Outbreak

Separate fact tables maintain distinct levels of granularity, reducing duplicate counting and supporting accurate multidimensional analysis.

## ETL / ELT Implementation

- Extracted data from operational tables.
- Consolidated descriptive attributes into dimensions.
- Generated surrogate keys and mapped source identifiers.
- Calculated derived measures, including recovery duration, diagnostic turnaround time, and treatment duration.
- Loaded dimensional and fact tables.
- Performed reconciliation and data quality checks.

All 11 ETL reconciliation checks passed with zero differences.

## Power BI Dashboard

Developed an interactive dashboard to visualize disease surveillance and healthcare indicators.

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Disease Cases | 1,800 |
| Travel-Associated Cases | 1,000 |
| Hospitalized Cases | 740 |
| Total Treatment Expenditure | $2,467,072.37 |

### Dashboard Features

- Annual disease case trends.
- Geographical distribution of travel-associated cases.
- Disease case outcomes.
- Treatment expenditure by disease.
- Interactive filters for year, destination country, and disease.

## Key Analytical Findings

- 55.56% of recorded disease cases were associated with international travel.
- 41.11% of disease cases resulted in hospitalization.
- The highest annual case count was recorded in 2024, with 489 cases.
- Indonesia recorded the highest number of travel-associated cases, with 43 cases.
- Total recorded treatment expenditure was approximately $2.47 million.

All findings are derived from synthetic data and are intended solely for educational demonstration.

## Tools & Technologies

- PostgreSQL
- SQL
- pgAdmin 4
- DbSchema
- Microsoft Power BI
- Kimball Dimensional Modeling
- ETL / ELT

## Repository Contents

| File | Description |
|---|---|
| [globalshield.sql](globalshield.sql) | SQL implementation, database schemas, data transformations, validation, and analytical queries |
| [GlobalShield_Final_Report.pdf](GlobalShield_Final_Report.pdf) | Complete project documentation, database diagrams, methodology, implementation, and analytical findings |
| [GlobalShield_Dashboard.pbix](GlobalShield_Dashboard.pbix) | Interactive Power BI healthcare analytics dashboard |

## Future Enhancements

- Integration with real-world disease surveillance datasets.
- Automated data ingestion and processing.
- MongoDB integration for semi-structured data.
- AWS Lambda Architecture for scalable data processing.
- Snowflake-based cloud data warehousing.
- Advanced outbreak detection and predictive analytics.

MongoDB, AWS, and Snowflake are proposed architectural enhancements rather than deployed components of the current implementation.

## Skills Demonstrated

- Relational Database Design
- Advanced SQL
- Data Engineering
- Data Warehousing
- Dimensional Modeling
- ETL / ELT Development
- Data Quality and Validation
- Business Intelligence
- Data Visualization
- Healthcare Analytics

## Disclaimer

This project was developed for academic and educational purposes using synthetic healthcare data. It does not contain actual patient records or represent real-world disease surveillance statistics.
