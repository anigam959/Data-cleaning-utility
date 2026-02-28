# 🧹 Data Cleaning Utility

## 📌 Project Overview

The **Data Cleaning Utility** project focuses on preparing raw datasets
for analysis by detecting and correcting common data quality issues. The
utility automates essential preprocessing steps such as handling missing
values, fixing incorrect data types, removing duplicates, and
standardizing column names to produce a clean and analysis-ready
dataset.

------------------------------------------------------------------------

## 🎯 Objectives

-   Detect and handle missing values using appropriate techniques (drop,
    fill, or imputation)
-   Correct inconsistent or incorrect data types (numeric, categorical,
    datetime)
-   Parse and standardize date formats
-   Remove duplicate records
-   Standardize column names for consistency
-   Generate a cleaned dataset along with a cleaning summary log

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   **Python**
-   **Pandas**
-   **NumPy**
-   **Jupyter Notebook / VS Code**
-   **Excel (Dataset Source)**

------------------------------------------------------------------------

## 📂 Project Workflow

### 1️⃣ Data Loading

-   Imported raw dataset from Excel/Web source using Pandas.

### 2️⃣ Missing Value Handling

-   Identified missing and blank values.
-   Applied suitable strategies:
    -   Dropping rows/columns
    -   Mean/Median/Mode imputation
    -   Forward/Backward filling

### 3️⃣ Data Type Correction

-   Converted columns into appropriate formats:
    -   Numeric values
    -   Datetime fields
    -   Categorical variables

### 4️⃣ Data Standardization

-   Renamed columns into consistent format: lowercase_with_underscores

### 5️⃣ Duplicate Removal

-   Detected and removed duplicate records to ensure data integrity.

### 6️⃣ Output Generation

-   Exported cleaned dataset.
-   Created a brief cleaning log summarizing transformations.

------------------------------------------------------------------------

## 📊 Output

✅ Cleaned Dataset\
✅ Standardized Columns\
✅ Correct Data Types\
✅ Duplicate-Free Records\
✅ Cleaning Summary Report

------------------------------------------------------------------------

## 🚀 How to Run the Project

``` bash
# Clone repository
git clone <repository-link>

# Install dependencies
pip install pandas numpy

# Run notebook/script
python data_cleaning.py
```

------------------------------------------------------------------------

## 📁 Project Structure

    Data-Cleaning-Utility/
    │
    ├── data/
    │   ├── raw_dataset.xlsx
    │   └── cleaned_dataset.csv
    │
    ├── notebook/
    │   └── data_cleaning.ipynb
    │
    ├── cleaning_log.txt
    └── README.md

------------------------------------------------------------------------

## ✅ Key Learning Outcomes

-   Practical data preprocessing techniques
-   Handling real-world dirty datasets
-   Data quality improvement workflows
-   Preparing datasets for machine learning and analytics

------------------------------------------------------------------------

## 📌 Future Improvements

-   Automated data validation checks
-   GUI-based cleaning interface
-   Integration with multiple data sources
-   Data quality scoring system

------------------------------------------------------------------------

## 👨‍💻 Author

**Aryan**\
Aspiring Data Analyst \| Python & Data Science Enthusiast
