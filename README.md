# Bike Buyers Data Analysis & Dashboard

This project focuses on analyzing customer demographics to understand purchasing patterns and identifying key factors that influence whether a customer buys a bike. The repository contains the end-to-end workflow, from raw data cleaning to building an interactive Excel dashboard.

## Project Overview
By analyzing demographics such as income, age, commute distance, and education, this project uncovers insights into the profile of a typical bike buyer. These insights are visualized in a dynamic dashboard to help businesses target the right customer segments.

## Repository Structure
* **`Excel Project Dataset.xlsx`**: The raw, uncleaned dataset containing customer profile records.
* **`Excel Project.xlsx`**: The final workbook containing the cleaned data, structured pivot tables, and the interactive dashboard.

## Data Workflow & Features
1. **Data Cleaning:** Removed duplicates, standardized fields (e.g., changing "M/F" to "Married/Single"), and created age brackets using nested `IF` statements to group customers effectively.
2. **Pivot Tables & Data Analysis:** Built structured summaries to track:
   * Average income per purchase split by gender.
   * Customer commute distance variations.
   * Purchasing trends across different age groups.
3. **Interactive Dashboard:** Designed a visual interface featuring:
   * Clean, comparative charts (bar charts, line graphs).
   * **Dynamic Slicers** (Region, Education, Marital Status) that allow stakeholders to filter the entire dashboard with a single click.

## Key Insights Discovered
* **Income Factor:** Customers with a higher average income are statistically more likely to purchase a bike.
* **Commute Distance:** The sweet spot for bike buyers lies within a shorter commute distance (0–1 miles).
* **Age Demographics:** Middle-aged individuals represent the largest segment of bike buyers compared to adolescents and seniors.
