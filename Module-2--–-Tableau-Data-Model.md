# Module 2 – Tableau Data Model & Calculation Counts

## 1. Purpose
The purpose of this assignment was to connect to a SQL Server database, build a relational data model in Tableau Desktop, and generate basic calculation sheets. This lays the foundation for deeper analysis in future assignments.

## 2. Data Model Overview
I connected and joined the following tables in Tableau:

- `vw_Fact_Covid_2023`
- `Dim_Country`
- `Dim_Date`
- `Dim_State`
- `Fact_Unemployment_Last_Week`

**Join Logic:**
- `vw_Fact_Covid_2023.Country_Region` → `Dim_Country.Country`
- `vw_Fact_Covid_2023.Date` → `Dim_Date.Date`
- `vw_Fact_Covid_2023.Admin1` → `Dim_State.Admin1`
- `Fact_Unemployment_Last_Week.Date` → `Dim_Date.Date`

All joins were verified to be working correctly and no errors appeared in the data model.

## 3. Calculation Sheets
Two calculation sheets were created:

1. **COVID Fact Table Count by State**  
2. **Unemployment Fact Table Count by State**  

These were created to validate data volumes and prepare for future metric development.

## 4. Export
The completed Tableau workbook was saved as a **Packaged Workbook (.twbx)** and submitted along with a screenshot of the data model in a properly structured folder.
