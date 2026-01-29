# Power BI Project -- README

## Project Overview

This project is created using **Power BI**. The main objective of this
project is to clean, transform, and analyze data using **Power Query**,
then build a proper data model and reports.

The project is developed as a beginner-level project and follows
step-by-step Power BI practices.

------------------------------------------------------------------------

## Files Included

-   **PB-Project-1.pbix** -- Power BI project file with all Power Query
    transformations applied
-   **README.md** -- Project documentation

------------------------------------------------------------------------

## Data Sources Used

-   Data loaded from **multiple files using the Folder source option**
    in Power BI.
-   All files inside the folder were combined into a single dataset
    using Power Query.

------------------------------------------------------------------------

## Power Query Transformations Applied

The following transformations were applied: - Removed unnecessary
columns - Renamed columns for clarity - Cleaned data (removed blank rows
and errors) - Changed data types (Text, Number, Date, Date/Time) -
Combined multiple files from a folder into one table - Applied and
loaded final cleaned data into the data model

------------------------------------------------------------------------

## Challenges Faced & Solutions

### 1. Folder Load Error (Binary File Issue)

**Problem:**\
While loading data from a folder, an error occurred due to the binary
file step.

**Solution:**\
The binary file column was removed and replaced correctly during the
combine process. After this step, all files loaded successfully.

### 2. Date Column Data Type Error

**Problem:**\
An error occurred while assigning a data type to a date column.

**Solution:**\
The column data type was first changed to **Date/Time** and then
adjusted properly, which resolved the error.

------------------------------------------------------------------------

## Tools Used

-   Power BI Desktop
-   Power Query Editor

------------------------------------------------------------------------

## Conclusion

This project demonstrates basic to intermediate Power BI skills,
including data loading, transformation, error handling, and preparation
for reporting.

------------------------------------------------------------------------

**Author:** Sujeet Sarvaiya\
**Project Type:** Beginner Power BI Project
