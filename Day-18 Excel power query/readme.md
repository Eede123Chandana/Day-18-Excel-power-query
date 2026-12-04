# 📊 Advanced Excel | Power Query

## Clean, Transform & Prepare Data for Better Analysis

### 📌 Overview

**Power Query** is Microsoft's data connection and transformation tool available in Excel and Power BI.

It helps import, clean, reshape, combine, and prepare datasets before analysis.

Power Query is particularly useful when working with inconsistent data, multiple files, duplicate cleaning tasks, and large business datasets.

### Key Benefits

- Automates repetitive data cleaning
- Connects to multiple data sources
- Improves data consistency
- Reduces manual processing
- Supports repeatable transformations
- Prepares datasets for reporting and dashboards

---

## 1. What is Power Query?

Power Query is a data preparation tool that helps transform raw data into structured, analysis-ready information.

### Common Data Sources

- Excel workbooks
- CSV files
- Text files
- Databases
- Folders containing multiple files
- Supported online sources

### Access Power Query in Excel

`Data → Get Data`

For existing worksheet tables:

`Data → From Table/Range`

---

## 2. Why Use Power Query?

Business datasets frequently contain:

- Inconsistent text formatting
- Extra spaces
- Incorrect data types
- Unnecessary columns
- Missing information
- Repetitive records
- Data spread across multiple files

Power Query helps handle these issues through repeatable transformation steps.

### Advantages

✅ Faster data preparation

✅ Reduced manual errors

✅ Consistent formatting

✅ Easier dataset consolidation

✅ Refreshable transformation workflows

---

## 3. Power Query Workflow

### Step 1: Import Data

Connect to an Excel workbook, CSV file, database, or another supported source.

### Step 2: Clean Data

Remove unnecessary spaces, rows, columns, and inconsistencies.

### Step 3: Transform Data

Apply text operations, data type conversions, and structural changes.

### Step 4: Load Data

Load transformed data into Excel worksheets, the Data Model, or another supported destination.

### Step 5: Analyze Data

Use formulas, Pivot Tables, charts, and dashboards.

### Workflow

**Import → Clean → Transform → Load → Analyze**

---

## 4. Merge Columns

### Purpose

Combine multiple text columns into one.

### Example

| First Name | Last Name |
|---|---|
| Rahul | Sharma |
| Priya | Reddy |

### Output

| Full Name |
|---|
| Rahul Sharma |
| Priya Reddy |

### Steps

1. Select the required columns.
2. Navigate to Transform.
3. Click Merge Columns.
4. Choose a separator.
5. Enter the new column name.

**Business Use:** Creating full names and combined identifiers.

---

## 5. Split & Trim Text

### Split Column

Separates text using a delimiter.

**Input:**

`Sales-East`

**Output:**

| Department | Region |
|---|---|
| Sales | East |

**Navigation:**

`Transform → Split Column → By Delimiter`

### Trim

Removes leading and trailing spaces.

**Input:** `"  Laptop  "`

**Output:** `"Laptop"`

**Navigation:**

`Transform → Format → Trim`

**Business Use:** Standardizing customer and product records.

---

## 6. Change Text Case

Power Query supports multiple text case transformations.

| Function | Input | Output |
|---|---|---|
| UPPERCASE | laptop | LAPTOP |
| lowercase | LAPTOP | laptop |
| Capitalize Each Word | laptop stand | Laptop Stand |

### Navigation

`Transform → Format`

### Applications

- Product name standardization
- Customer name formatting
- Department name consistency

---

## 7. Add Prefix & Suffix

### Prefix

Adds text to the beginning of a value.

**Input:** `101`

**Output:** `EMP101`

### Suffix

Adds text to the end of a value.

**Input:** `INV100`

**Output:** `INV100-2026`

### Power Query M Examples

```powerquery
"EMP" & Text.From([EmployeeID])
```

```powerquery
Text.From([InvoiceID]) & "-2026"
```

### Business Use

Creating standardized employee codes and invoice identifiers.

---

## 8. Extract Text

Power Query supports extracting text from different positions.

### LEFT

Returns characters from the beginning.

**Input:** `ABC123`

**Output:** `ABC`

```powerquery
Text.Start([Code], 3)
```

### RIGHT

Returns characters from the end.

**Output:** `123`

```powerquery
Text.End([Code], 3)
```

### MID

Extracts characters from a specified position.

```powerquery
Text.Middle([Code], 3, 2)
```

**Output:** `12`

### Business Applications

- Product code extraction
- Invoice processing
- Customer ID formatting

---

## 9. Extract Text Using Delimiters

### Example

**Input:** `Sales-East-2026`

Extract the region.

**Output:** `East`

### Power Query M Formula

```powerquery
Text.BetweenDelimiters([Details], "-", "-")
```

### Applications

- Extracting regions
- Processing identifiers
- Separating category information
- Cleaning transaction descriptions

---

## 10. Keep & Remove Rows

### Purpose

Filter datasets by retaining or removing specific records.

### Common Operations

- Keep Top Rows
- Keep Bottom Rows
- Remove Top Rows
- Remove Bottom Rows
- Remove Blank Rows
- Remove Duplicates
- Apply conditional filters

### Example

Remove rows containing blank customer IDs.

**Business Use:** Improving dataset quality before analysis.

---

## 11. Keep & Remove Columns

### Purpose

Retain only relevant fields required for reporting.

### Example Dataset

| Product | Sales | Region | Comments |
|---|---:|---|---|
| Laptop | 50000 | East | Sample |
| Monitor | 30000 | West | Sample |

### Required Columns

- Product
- Sales
- Region

Remove the Comments column.

### Navigation

`Home → Remove Columns`

Or use:

`Home → Choose Columns`

### Business Benefit

Creates focused datasets and simplifies reporting.

---

## 12. Change Data Types & Formats

### Purpose

Ensure columns contain the correct data types.

### Common Types

| Data Type | Example |
|---|---|
| Text | Laptop |
| Whole Number | 150 |
| Decimal Number | 1250.75 |
| Date | 01/12/2026 |
| Date/Time | 01/12/2026 10:30 |
| Percentage | 15% |

### Steps

1. Select the column.
2. Click the Data Type icon.
3. Choose the appropriate type.
4. Review conversion errors.

### Important

Correct data types are essential for sorting, calculations, relationships, and visualizations.

Display formatting may require additional settings after loading data into Excel.

---

## 13. Real-World Business Applications

| Business Area | Power Query Application |
|---|---|
| Sales | Transaction cleaning |
| Customers | Data standardization |
| Finance | Financial reporting |
| HR | Employee data preparation |
| Operations | Monthly file consolidation |
| Analytics | Dashboard-ready datasets |

---

## 14. Power Query in Excel vs Power BI

Both Excel and Power BI use Power Query for data preparation.

| Feature | Excel | Power BI |
|---|---|---|
| Data Import | Supported | Supported |
| Data Cleaning | Supported | Supported |
| Data Transformation | Supported | Supported |
| Power Query M | Supported | Supported |
| Main Destination | Worksheet / Data Model | Power BI Data Model |
| Main Purpose | Spreadsheet analysis | Business intelligence reporting |

### Key Difference

Power Query in Excel prepares data for spreadsheet analysis, while Power Query in Power BI prepares data for analytical models and interactive BI reports.

---

## 15. Best Practices

✅ Verify source data quality.

✅ Remove unnecessary columns early.

✅ Use meaningful column names.

✅ Apply correct data types.

✅ Check for conversion errors.

✅ Keep transformation steps understandable.

✅ Validate transformed outputs.

✅ Refresh queries when source data changes.

✅ Avoid removing important records without verification.

---

## 🎯 Key Takeaways

1. Power Query simplifies data preparation.
2. Merge combines text columns.
3. Split and Trim clean text.
4. Text transformations improve consistency.
5. Prefix and Suffix standardize identifiers.
6. Text extraction retrieves relevant information.
7. Row and column operations reduce unnecessary data.
8. Data type conversions improve analytical accuracy.
9. Refreshable transformations support recurring reports.

### 💡 Final Thought

> Power Query transforms raw, messy data into clean, structured, analysis-ready datasets, saving time and improving reporting accuracy.

**Import → Clean → Transform → Load → Analyze**

---

### 🏷️ Topics

`Power Query` `Advanced Excel` `Data Cleaning` `Data Transformation` `Microsoft Excel` `ETL` `Data Analytics` `Business Analytics` `Power BI`
