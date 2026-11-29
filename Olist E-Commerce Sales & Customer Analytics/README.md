# Olist E-Commerce Sales and Customer Analytics

> An end-to-end analysis of the Brazilian Olist marketplace using Excel Power Query, Power Pivot and DAX.

## Overview

An analysis of the Olist e-commerce dataset: data inspection and cleaning in Power Query, a data model over 9 related tables in Power Pivot, KPIs written in DAX, and a 3-page dashboard. The folder holds the written data-understanding report (in Arabic) and the presentation (in Arabic).

## Goal

Answer how sales change over time, how customers behave and where they are, how products, sellers and payments perform, and how delivery and reviews look, then give business recommendations.

## Data

Olist public dataset: 99,441 orders, 112,650 order items, 96,096 unique customers, 3,095 sellers and 32,951 products, across 9 related tables (customers, orders, order items, payments, reviews, products, sellers, geolocation, category translation).

## Approach

- Profile every table with Power Query column profiling on the entire dataset, and record nulls, duplicates and odd values (for example negative prices and zero payments) before cleaning.
- Build a data model with relationships between the 9 tables.
- Define KPIs: total sales, total orders, average order value, quantity, customers, orders per customer, payment value, installments and delivery/review measures.
- Build 3 dashboard pages: Sales and Customers, Products and Payments, and a third page for delivery and reviews, with slicers.
- Present findings, causes and recommendations.

## Results

- About 13.59 million in sales across 99,441 orders, with an average order value of 136.67.
- Sales grew from 2016 to 2018; the state of SP alone accounts for about 38% of sales.
- Customers order only 1.03 times on average, so repeat purchase is very low.
- Delivery time varies widely by state: about 8.7 days in SP versus more than 29 days in RR.
- Recommendations: a loyalty or follow-up program after the first purchase, better logistics for northern states, and state-specific delivery estimates.

## Tech stack

Excel, Power Query, Power Pivot, DAX

## Files

- `Olist Data Understanding.docx`
- `Olist Presentation.pptx`

## How to view

Open the Word report for the data inspection and the PowerPoint file for the full story. The Olist dataset itself is public on Kaggle and is not stored in this repo.

---

Part of [Data-Analysis-Projects](https://github.com/ahmedashraf792002/Data-Analysis-Projects) by Ahmed Ashraf.
