# Project 1: Data Cleaning & Preparation

## Overview
This project is the foundation phase of a Data Analytics Internship. The focus is **Data Integrity** — before building any predictive model or dashboard, raw data must be scrubbed into a reliable source of truth. This milestone demonstrates the ability to identify missing values, eliminate duplicates, and correct formatting issues using pure analytical logic.

## Project Goal
Clean a raw dataset by handling missing values, duplicates, and incorrect data.

## Key Requirements
- Identify missing or null values
- Remove duplicates
- Correct data formats (dates, numbers, text)

## Key Skills Demonstrated
- Data cleaning
- Python (pandas) basics
- Data preparation and validation

## Dataset
**Input file:** `Dataset for Data Analytics.xlsx`
**Rows:** 1,200
**Columns:** 14

| Column | Description |
|---|---|
| OrderID | Unique order identifier |
| Date | Date the order was placed |
| CustomerID | Unique customer identifier |
| Product | Product purchased |
| Quantity | Number of units purchased |
| UnitPrice | Price per unit |
| ShippingAddress | Delivery address |
| PaymentMethod | Payment type |
| OrderStatus | Order status |
| TrackingNumber | Shipment tracking number |
| ItemsInCart | Number of items in cart |
| CouponCode | Discount coupon applied |
| ReferralSource | Marketing channel |
| TotalPrice | Final order amount |

## Cleaning Steps

### 1. Identify Missing Values
Used `df.isnull().sum()` to scan all columns.
- Found 309 missing values in `CouponCode`.
- All other columns were complete.

### 2. Handle Missing Values
Filled missing `CouponCode` entries with `'NONE'` to represent orders where no coupon was applied.

### 3. Remove Duplicates
- Checked for full-row duplicates with `df.duplicated()` — 0 found.
- Checked for duplicate `OrderID` values — 0 found.
- Applied `drop_duplicates()` as a safeguard regardless.

### 4. Correct Data Formats
- **Dates**: standardized to ISO 8601 format (`YYYY-MM-DD`) and validated with regex.
- **Text**: stripped leading/trailing whitespace from all string columns.
- **Numbers**: rounded `UnitPrice` and `TotalPrice` to 2 decimal places.

### 5. Data Validation
- Checked for negative values in `Quantity`, `UnitPrice`, and `TotalPrice` — none found.
- Confirmed data integrity before export.

### 6. Final Adjustments
Converted repeated categorical text columns (`Product`, `PaymentMethod`, `OrderStatus`, `ReferralSource`, `CouponCode`) to `category` dtype for memory efficiency.

## Results Summary

| Metric | Before | After |
|---|---|---|
| Total Rows | 1,200 | 1,200 |
| Missing Values (CouponCode) | 309 | 0 |
| Duplicate Rows | 0 | 0 |
| Non-compliant Date Formats | — | 0 |
| Negative Numeric Values | — | 0 |

## Repository Structure
```
├── Dataset for Data Analytics.xlsx   # Raw input dataset
├── clean_data_project1.py            # Python cleaning script
├── cleaned_data_project1.csv         # Final cleaned dataset
└── README.md                         # Project documentation
```

## How to Run
1. Install dependencies:
   ```
   pip install pandas openpyxl
   ```
2. Update the file paths inside `clean_data_project1.py` to match your local folder.
3. Run the script:
   ```
   python clean_data_project1.py
   ```
4. The cleaned dataset will be saved as `cleaned_data_project1.csv`.

## Author
Data Analytics Internship — Project 1: Data Cleaning & Preparation
