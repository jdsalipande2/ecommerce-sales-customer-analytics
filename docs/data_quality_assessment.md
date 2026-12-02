# Data Quality Assessment

## 1. Overview

An initial data quality assessment was conducted across the nine datasets from the Brazilian E-Commerce Public Dataset by Olist. The assessment focused on dataset completeness, duplicate records, key uniqueness, data types, and potential inconsistencies.

## 2. Key Findings

### Missing Values
- Review comments contain substantial missing values, which are acceptable because customers are not required to submit written feedback.
- Missing order timestamps are generally associated with order statuses that have not reached the corresponding fulfillment stage.
- A small number of delivered orders have missing delivery timestamps and may require further investigation.
- 611 product records contain missing attributes, including one product with all eight descriptive and physical attributes missing.

### Duplicate Records
- The geolocation dataset contains 261,831 exact duplicate rows (26.18%).
- Other datasets contain no exact duplicate rows.
- The review dataset contains 789 duplicated review IDs. Each duplicated ID is associated with multiple orders, with no conflicting review scores observed.

### Key Uniqueness
- Customer, order, product, seller, and category translation identifiers passed their initial uniqueness checks.
- Order items and payments passed their composite key checks.
- The review ID field is not unique and should not be treated as a primary key.

### Data Types and Structure
- Order-related timestamps are initially stored as strings and require datetime conversion.
- ZIP code prefixes are stored as numeric values and should be converted to strings.
- The category translation dataset contains fewer categories than the product dataset, requiring investigation of unmatched categories.

## 3. Planned Data Preparation Actions

| Issue | Planned Action |
|---|---|
| Missing review comments | Retain missing values |
| Missing order timestamps | Preserve and interpret based on order status |
| Missing product attributes | Retain null values unless analysis requires a specific treatment |
| Duplicate geolocation records | Deduplicate in a derived dataset if needed |
| Repeated review IDs | Preserve records and use order-level relationships carefully |
| Timestamp data types | Convert to datetime |
| ZIP code prefixes | Convert to string |
| Unmatched product categories | Investigate before assigning categories |

## 4. Conclusion

The initial assessment indicates that the datasets are generally suitable for further analysis, with several limitations requiring careful treatment. No records will be removed or modified solely based on the initial assessment. Cleaning decisions will be applied selectively according to the analytical requirements of the project.