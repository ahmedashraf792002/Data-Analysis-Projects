# OULAD: Open University Learning Analytics

> From raw CSV files to a SQL star-schema warehouse and a Power BI report.

## Overview

This project analyses the Open University Learning Analytics Dataset (OULAD): students, courses, assessments and their activity in the virtual learning environment (VLE). The data is modeled as a star schema in MySQL (database `oulad_dw`), queried with a set of analysis queries, and then rebuilt as a Power BI report.

## Goal

Understand what drives student results (pass, fail, distinction, withdrawal): demographics, assessment scores, VLE clicks and submission timing.

## Data

OULAD tables: `studentInfo`, `courses`, `assessments`, `vle`, `studentRegistration`, `studentAssessment` and `studentVle` (CSV files, not stored in this repo).

## Approach

- Dimensions: student, course, assessment, VLE site and date (`02_Dimensions.sql`).
- Three fact tables: registration, assessment and student VLE interactions, each a star around the dimensions.
- Load scripts that fill the dimensions and facts from the CSV files.
- `10_Analysis_Queries.sql`: more than 25 numbered analysis queries, for example students by gender, region and final result, average score by course, education level and gender, top students, VLE clicks by course, withdrawals, and early versus late submission.
- `POWERBI_TRANSFORMATION_GUIDE.md`: how to load the 7 CSVs into Power BI, the relationship model, DAX measures, 20 analysis sections and a suggested dashboard page layout.
- `OULAD .pbix`: the Power BI report, with icons in `Icons/`.

## Tech stack

MySQL, SQL, Power BI, DAX, Power Query

## Files

- `OULAD_DataWarehouse/01_Create_Database.sql ... 10_Analysis_Queries.sql`
- `POWERBI_TRANSFORMATION_GUIDE.md`
- `OULAD .pbix`
- `Icons/`

## How to run

1. Download OULAD from the Open University and place the CSV files where the load scripts expect them.
2. Run the SQL files in `OULAD_DataWarehouse/` in numeric order (01 to 10) in MySQL.
3. Open `OULAD .pbix` in Power BI Desktop, or follow `POWERBI_TRANSFORMATION_GUIDE.md` to rebuild the model.

---

Part of [Data-Analysis-Projects](https://github.com/ahmedashraf792002/Data-Analysis-Projects) by Ahmed Ashraf.
