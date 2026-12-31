# Task 3 – Data Cleaning

## 1. Project Overview

This project focuses on cleaning and improving the quality of a job postings dataset obtained from Monster.com.

The objective was to identify and handle missing values, remove duplicate records, standardize inconsistent data, detect potential outliers, review data types, and produce a cleaned dataset suitable for further analysis.

This project was completed as part of the **Oasis Infobyte Data Analytics Internship – Level 1**.

## 2. Dataset

The dataset used is `monster_com-job_sample.csv`.

It contains job posting information, including:

- Job titles
- Job descriptions
- Organizations
- Locations
- Employment types
- Salary information
- Industry sectors
- Job URLs

**Initial dataset:**
- Rows: 22,000
- Columns: 14

## 3. Tools and Libraries

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Visual Studio Code

## 4. Data Cleaning Process

### 4.1 Data Quality Report

An initial assessment was performed to identify data quality issues.

The following problems were identified:

- Missing values in five columns.
- Inconsistent formatting in employment types and locations.
- Suspicious values in job titles.
- Different salary formats.
- Data types requiring review.

No duplicate rows were found.

### 4.2 Missing Data Handling

Different strategies were applied depending on the nature and proportion of missing values.

| Column | Cleaning Strategy |
|---|---|
| `date_added` | Removed because approximately 99.45% of values were missing. |
| `organization` | Replaced missing values with `Unknown`. |
| `sector` | Replaced missing values with `Unknown`. |
| `job_type` | Replaced missing values with `Unknown`. |
| `salary` | Missing values retained to avoid introducing misleading information. |

### 4.3 Duplicate Removal

Duplicate records were checked using Pandas' `duplicated()` method.

- Duplicate rows before cleaning: 0
- Duplicate rows removed: 0

No duplicate records were found.

### 4.4 Data Standardization

Several columns were standardized to improve consistency.

**Job Type**
- Removed unnecessary spaces and invisible characters.
- Standardized Full Time, Part Time, and Per Diem variations.
- Corrected inconsistent employment type labels.
- Reduced the number of unique categories from 21 to 13.

**Location**
- Standardized location formats.
- Extracted city and state information from available records.
- Removed ZIP codes.
- Replaced unclear or unrecoverable descriptions with `Unknown`.
- Preserved multiple-location records as `Multiple locations`.

**Job Title**
- Investigated suspicious `Monster` values using job descriptions.
- Recovered job titles from available information.
- Replaced unrecoverable titles with `Unknown`.
- Removed irrelevant location suffixes and unnecessary text.
- Removed extra spaces and invisible characters.

**Job Description**
- Removed unnecessary spaces.
- Replaced non-breaking spaces.
- Standardized whitespace formatting.

**Salary**
- Standardized spaces and invisible characters.
- Examined hourly and yearly salary formats.
- Preserved salary ranges and descriptive values without making unsupported assumptions.

**Page URL**
- Checked URL formatting and consistency.
- Confirmed that all 22,000 URLs used the HTTP protocol.
- No modifications were necessary.

### 4.5 Outlier Detection

The Interquartile Range (IQR) method was used to identify potential salary outliers.

Yearly and hourly salaries were analyzed separately to avoid mixing different units.

| Salary Type | Outliers in Minimum Salary | Outliers in Maximum Salary |
|---|---:|---:|
| Yearly | 27 | 48 |
| Hourly | 85 | 77 |

Key observations:

- Most identified outliers represented unusually high but potentially legitimate salary ranges.
- Three hourly salary records contained extremely large values and were flagged for further review.
- No reversed salary ranges were found.
- Genuine high salary values were retained.
- No salary values were removed or capped.

### 4.6 Data Type Correction

All remaining columns were reviewed to ensure their data types were appropriate.

- Text and categorical columns were retained as strings.
- `uniq_id` was retained as a string because it represents a unique identifier.
- `salary` was retained as a string because it contains mixed formats.
- `date_added` had already been removed due to its high percentage of missing values.

No additional type conversion was required.

### 4.7 Before and After Cleaning Summary

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Number of rows | 22,000 | 22,000 |
| Total missing values | 54,047 | 18,554 |
| Duplicate rows | 0 | 0 |
| Number of columns | 14 | 13 |

**Key improvements:**

- Reduced missing values by 35,493.
- Removed one column with approximately 99.45% missing values.
- Standardized inconsistent employment categories and locations.
- Improved job title consistency.
- Reviewed all remaining data types.
- Preserved the original number of records.

## 5. Final Output

The cleaned dataset was exported as:

`cleaned_job_sample.csv`

Output location:

`Data/cleaned/cleaned_job_sample.csv`

The final dataset contains:

- 22,000 rows
- 13 columns
- 18,554 missing values
- 0 duplicate rows

## 6. Conclusion

This project demonstrated the importance of data cleaning in preparing real-world datasets for reliable analysis.

The cleaning process improved the consistency and quality of the Monster.com job postings dataset while preserving useful information.

Different strategies were applied to missing values, inconsistent formatting, salary information, and potential outliers.

The final cleaned dataset is better organized and ready for further exploratory data analysis.