# Mortgage 360 – Enterprise US Mortgage Risk & Controls Analytics Platform

## Project Overview

Mortgage 360 is an end-to-end analytics engineering portfolio project based on a fictional US mortgage servicing business.

The project demonstrates enterprise data engineering, dimensional modelling, analytics, governance, security, and version control using Microsoft Fabric and the Microsoft data ecosystem.

## Architecture

- **Data Sources:** Freddie Mac sample mortgage origination, LendingClub sample loan data, and synthetic payment events.
- **Source Systems:** PostgreSQL, CSV files, and local Azure Blob Storage emulator (Floci).
- **Data Ingestion:** Microsoft Fabric Data Factory.
- **Data Lakehouse:** OneLake with Bronze, Silver, and Gold layers.
- **Data Transformation:** PySpark and Spark SQL.
- **Data Warehouse:** Microsoft Fabric Warehouse.
- **Analytics:** Direct Lake semantic model and Power BI.
- **Governance:** Data dictionary, table inventory, and proposed data classifications.
- **Security:** Workspace roles and item-level permission design.
- **Version Control:** Git and GitHub.

## Technology Stack

| Area | Technology |
|---|---|
| Data Engineering | Microsoft Fabric |
| Lakehouse | OneLake, Delta Lake |
| Transformation | PySpark, Spark SQL |
| Warehouse | Fabric Warehouse |
| Database | PostgreSQL |
| Reporting | Power BI |
| Semantic Model | Direct Lake |
| Programming | Python, SQL |
| Version Control | Git, GitHub |
| Local Cloud Practice | Floci, Docker |

## Medallion Architecture

1. **Bronze:** Raw source data ingestion.
2. **Silver:** Data cleansing, validation, and data type conversion.
3. **Gold:** Fact and dimension tables for analytics.

## Gold Data Model

- fact_mortgage_origination
- dim_geography
- dim_property
- dim_loan_product
- dim_borrower_profile
- gold_data_quality_audit

## Governance and Security

The project includes metadata documentation, data classification, workspace access management, and item-level permission design.

## Data Disclaimer

This project uses sample and synthetic datasets for learning and demonstration. The Freddie Mac, LendingClub, and synthetic payment datasets represent separate data domains. No unrelated loan identifiers are assumed to match.

## Project Status

- Lakehouse Bronze, Silver, and Gold layers created.
- Gold dimensional model created.
- Fabric Warehouse populated and validated.
- Direct Lake semantic model created.
- Preliminary Power BI summary generated.
- Governance register created.
- Security design explored.
- GitHub source-code versioning in progress.

## Author

Created as a hands-on portfolio project demonstrating Microsoft Fabric, Power BI, and enterprise data engineering capabilities.

## Mortgage 360 – Dashboard Showcase

### Dashboard Concept

<img width="940" height="534" alt="image" src="https://github.com/user-attachments/assets/29dd5390-abbc-491a-ae37-02bfc8a16b3e" />

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/7f5de982-73e8-4e46-9ad2-d8423b69cf9a" />



