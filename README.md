# MySQL Data Cleaning Project – Tech Layoffs Dataset

## Project Overview
This project focuses on cleaning and preparing a real-world global layoffs dataset using SQL.
The raw data contained duplicate records, inconsistent text formatting, invalid date types, and missing values.
The goal of this project was to transform the dataset into a clean, reliable, and analysis-ready table suitable for exploratory data analysis and visualization.

📄 The full SQL cleaning script is available in:
- `data_analyst_bootcamp.sql`

## Tools & Technologies
- SQL (MySQL-compatible)
- Window Functions
- Staging Tables
- Data Validation Queries

## Dataset
- Source: Public layoffs dataset
- Raw Table: layoffs
- Final Clean Table: layoffs_staging2

## Data Cleaning Workflow

### 1. Create Staging Tables
To protect raw data integrity, staging tables were created before applying any transformations.

### 2. Identify & Remove Duplicate Records
Duplicates were detected using a ROW_NUMBER() window function and removed safely.

### 3. Standardize Text Fields
Inconsistent text formatting was cleaned to ensure reliable grouping and filtering.
- Trimmed leading/trailing whitespace
- Normalized industry names (e.g., Crypto)
- Removed punctuation inconsistencies in country names

### 4. Convert Date Column to Proper Format
The date field was converted from string format to a proper SQL DATE type to enable time-based analysis.

### 5. Handle Missing & Blank Values
- Blank industry values were converted to NULL, and missing industries were inferred using existing company data.
- A validation check confirmed that no rows contained completely unusable metrics.

### 6. Remove Helper Columns
Temporary helper columns used during cleaning were removed from the final dataset.

## Final Outcome
- Duplicate records removed
- Text fields standardized
- Dates converted to correct data types
- Missing values handled logically
- Dataset validated and ready for analysis

The final table (layoffs_staging2) is clean, structured, and optimized for exploratory data analysis and visualization.

## Tools
- MySQL
- MySQL Workbench
