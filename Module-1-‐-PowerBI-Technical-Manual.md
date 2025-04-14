**Power BI Technical Manual** – Module 1

**Prepared by**: Michael Orosz

**Course:** BIDD 330 – University of Washington

**Assignment:** Module 1 – Introduction to Power BI

**Date:** 4/13/2025

**Introduction**
This technical manual outlines the steps taken to complete Module 1 of BIDD 330, which introduced students to Power BI and basic business intelligence development workflows. The purpose of the assignment was to connect to a Microsoft Azure-hosted SQL Server database, import COVID-19 and unemployment-related data, create a relational model, build calculated DAX measures, and design a fully functional and interactive Power BI dashboard.
By completing this assignment, I gained hands-on experience with data modeling, DAX, slicers, filters, and visual layout in Power BI. I also learned to troubleshoot issues related to relationships, field mismatches, and visual clutter — which are common in real-world BI projects.

**Data Source and Connection**
The dataset used for this project was hosted on the following SQL Server:

•	**Server:** uwc-studentsql.continuum.uw.edu\uwcbiddsql

•	**Database:** Black_Unemployment

•	**Authentication:** None of Your Business!!!!!

The following tables and views were imported:

•	vw_Fact_Covid_2023

•	FactUnemployment

•	DimState

•	DimCountry

•	DimDate

**Data Model and Relationships**
A star schema was created to connect fact tables (vw_Fact_Covid_2023 and FactUnemployment) to dimension tables (DimDate, DimState, and DimCountry). Key relationships were created on fields such as Updated and Filed week ended for date alignment, and State/Country for geography alignment.
 (Model View showing relationships between tables)
 
**Measures and DAX Logic**
The following DAX measures were created to support the dashboard:
•	Total Row Counts for Fact and Dimension Tables
•	Distinct Country Count
•	Month Count (based on COVID update dates)
•	Aggregated Dashboard Row Count
•	Rank by Confirmed Cases (for filtering)
All measures used best practices, including variables (VAR) and RETURN logic to handle blanks.

**Visualizations**
The report included a series of KPI cards, charts, and slicers to allow users to interact with the data:
•	Donut Chart: U.S. States by Confirmed Deaths
•	Slicers: Reporting Date (range), Country (dropdown), State(dropdown)
The layout was finalized with a branded background, text box for course and author info, and a University of Washington logo.
(Report View showing final visuals and slicers)

**Conclusion**
This assignment provided foundational hands-on experience with Power BI’s capabilities in data modeling, DAX, and visualization. I learned how to:
•	Connect to cloud-based databases
•	Build data models using real-world schema
•	Write robust, clean DAX measures
•	Create flexible, interactive dashboards for users
Through troubleshooting and design iteration, I gained insight into how Business Intelligence Developers prepare data for executive consumption and how thoughtful modeling impacts usability.

