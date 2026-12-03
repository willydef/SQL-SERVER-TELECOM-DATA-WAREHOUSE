# Telecom Data Warehouse & Business Intelligence Project
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

**End-to-end Telecom Data Warehouse and Business Intelligence solution built with SQL Server, SSIS, Power Query, DAX and Power BI.**

*Projet de Data Warehouse et de Business Intelligence Télécom réalisé avec SQL Server, SSIS, Power Query, DAX et Power BI.*

---

## 1. Project Overview | Présentation du projet

This project consists of building a Telecom Data Warehouse to integrate, transform, consolidate and analyze data from four telecom service sources:

- FO
- XDSL
- FR
- LS

The solution covers the complete BI workflow, from data staging and ETL processing to dimensional modeling and interactive reporting.

L'objectif est de centraliser les données de plusieurs services Télécom afin de faciliter leur exploitation, leur suivi et leur analyse décisionnelle.

## 2. Technologies & Tools | Technologies utilisées

| Technology | Usage |
|---|---|
| SQL Server | Database and Data Warehouse |
| SQL Server Management Studio (SSMS) | Database administration and SQL development |
| T-SQL | Data modeling, queries and loading |
| SSIS | ETL workflows and data integration |
| Power Query | Data cleaning and transformation |
| DAX | Measures and business indicators |
| Power BI | Interactive dashboards and visualization |
| Visual Studio | SSIS project development |
| GitHub | Source code and project documentation |

## 3. Data Warehouse Architecture | Architecture

The Data Warehouse follows a **Star Schema** design.
## 4.1 Data Pipeline Architecture | Architecture du flux de données

The project follows this end-to-end data integration and reporting workflow:

```text
       TELECOM DATA SOURCES
   ┌──────┬──────┬──────┬──────┐
   │  FO  │ XDSL │  FR  │  LS  │
   └──────┴──────┴──────┴──────┘
                |
                v
       SQL SERVER STAGING
   ┌──────────────────────────┐
   │ stg.FO | stg.XDSL        │
   │ stg.FR | stg.LS          │
   └──────────────────────────┘
                |
                v
           SSIS ETL
   ┌──────────────────────────┐
   │ Data Integration         │
   │ Data Transformation      │
   │ Data Loading             │
   └──────────────────────────┘
                |
                v
       DATA WAREHOUSE
   ┌──────────────────────────┐
   │       DimDate            │
   │          |               │
   │      FactTelecom         │
   │          |               │
   │      DimService          │
   └──────────────────────────┘
                |
                v
         POWER BI
   ┌──────────────────────────┐
   │ Power Query              │
   │ DAX Measures             │
   │ Interactive Dashboard    │
   └──────────────────────────┘
```

**Data flow:** Source Systems → Staging → SSIS ETL → Data Warehouse → Power BI.

### Fact Table
- `FactTelecom`

### Dimension Tables
- `DimDate`
- `DimService`

The fact table stores contract identifiers, service references, service activation date keys and line counts.

The model supports analysis by telecom service and activation date.

## 4. ETL Process | Processus ETL

The ETL workflow includes the following stages:

1. **Extract:** Integrate data from the FO, XDSL, FR and LS sources.
2. **Stage:** Load source data into staging tables.
3. **Transform:** Clean, standardize and prepare data.
4. **Load:** Populate the dimensional model and the fact table.
5. **Validate:** Check record counts, date mapping and data consistency.

SSIS orchestrates the data flows and the final loading process. The fact table loading uses a transactional full-refresh approach.

## 5. Power BI & Business Intelligence

Power Query is used for data preparation and transformation.

DAX measures are used to calculate business indicators, including:

- Total contracts
- Total lines
- Contracts with an activation date
- Contracts without an activation date
- Activation date completeness rates
  ## 6. Project Screenshots | Captures du projet

### 6.1 Power BI Dashboard

![Telecom Power BI Dashboard](Screenshots/DASHBOARD_COMPLETE%20.PNG)

### 6.2 SSIS ETL Pipeline

![SSIS ETL Pipeline](Screenshots/SSIS_ETL_PIPELINE.PNG)

### 6.3 Star Schema Data Warehouse

![Telecom Star Schema](Screenshots/mod%C3%A8le%20en%20%C3%A9toile.PNG)

### Dashboard Visualizations

The Power BI dashboard includes:

- KPI cards for key business indicators.
- Contract distribution by telecom service.
- Contracts with and without activation dates.
- Monthly and yearly contract trends.

## 6. Project Results | Résultats

The validated dataset contains **400 contracts** across four telecom services.

| Indicator | Result |
|---|---:|
| Total contracts | 400 |
| Total lines | 400 |
| FO contracts | 100 |
| XDSL contracts | 100 |
| FR contracts | 100 |
| LS contracts | 100 |
| Contracts with activation date | 393 |
| Contracts without activation date | 7 |
| Activation date completeness | 98.25% |
| Missing activation dates | 1.75% |

These results demonstrate the integration of multiple sources and the validation of date completeness in the Data Warehouse.

## 7. Repository Structure | Structure du dépôt

The repository includes the following main folders:

- `TELECOM/` – Main project files.
- `data/` – Data-related files.
- `power bi/` – Power BI resources.
- `sql/` – SQL scripts.
- `Screenshots/` – Project screenshots and visual documentation.

## 8. Skills Demonstrated | Compétences démontrées

- Relational database design and dimensional modeling.
- Star Schema implementation.
- SQL development and data validation.
- ETL development with SSIS.
- Data cleaning and transformation with Power Query.
- DAX measures and KPI development.
- Power BI dashboard design.
- Data quality analysis and reporting.

## 9. Project Status

**Completed:** Data integration, dimensional modeling, ETL loading, Power Query transformations, DAX measures and dashboard visualizations.

## 10. Author

**Telecom Data Warehouse & Business Intelligence Portfolio Project**

GitHub: [willydef](https://github.com/willydef)

---

# Version française

Ce projet présente la conception et la réalisation d'un Data Warehouse Télécom permettant d'intégrer des données provenant de quatre sources de services : FO, XDSL, FR et LS.

La solution couvre la préparation des données, leur intégration avec SSIS, leur modélisation en étoile sous SQL Server et leur analyse avec Power BI.

Les indicateurs obtenus permettent notamment de suivre les contrats par service, la complétude des dates de mise en service et leur évolution temporelle.
