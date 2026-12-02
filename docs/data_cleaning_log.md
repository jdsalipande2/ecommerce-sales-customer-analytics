# Data Cleaning and Preparation Log

## 1. Overview

This phase focused on preparing the Brazilian E-Commerce Public Dataset by Olist for analysis.

The cleaning process covered nine datasets and included column standardization, data type conversion, missing-value assessment, duplicate removal, identifier validation, referential integrity checks, and exporting processed datasets.

The original raw CSV files were preserved, while cleaned versions were saved separately in `data/processed/`.

## 2. Column Standardization

- Standardized column names to lowercase.
- Removed leading and trailing whitespace.
- Replaced spaces with underscores.
- Corrected two misspelled product columns:
  - `product_name_lenght` → `product_name_length`
  - `product_description_lenght` → `product_description_length`

## 3. Data Type Conversion

- Converted order-related timestamps, shipping dates, and review dates into datetime types.
- Converted customer, seller, and geolocation ZIP-code prefixes into string types.
- Applied zero-padding to maintain consistent five-character ZIP-code prefixes.

## 4. Missing Value Treatment

Missing values were assessed across all nine datasets.

| Dataset | Missing Values | Treatment |
|---|---:|---|
| Customers | 0 | No action required |
| Geolocation | 0 | No action required |
| Order Items | 0 | No action required |
| Order Payments | 0 | No action required |
| Order Reviews | 145,903 | Retained missing comments and titles |
| Orders | 4,908 | Retained missing timestamps |
| Products | 2,448 | Retained missing descriptive attributes and measurements |
| Sellers | 0 | No action required |
| Category Translation | 0 | No action required |

### Orders

Missing timestamps were retained because most were associated with orders that had not reached the corresponding fulfillment stage.

A small number of delivered orders also had missing carrier handoff or customer delivery timestamps. These records were retained and will be excluded only from calculations requiring those timestamps.

### Reviews

Missing review titles and comments were retained because customers can submit numerical ratings without written feedback.

An additional comparison showed:

- Average score without written comments: 4.38
- Average score with written comments: 3.67

This observation will be revisited during customer satisfaction analysis.

A derived `has_comment` column was also created to identify whether a review contains written feedback.

### Products

A total of 610 products had missing category information, product name length, description length, and photo quantity.

These records were retained because their product IDs remained available and some physical measurements were still present.

Missing values were not imputed with assumptions.

## 5. Duplicate Removal

Exact duplicate rows were checked across all nine datasets.

The geolocation dataset contained 261,831 exact duplicate rows.

| Metric | Records |
|---|---:|
| Original rows | 1,000,163 |
| Rows after deduplication | 738,332 |
| Duplicates removed | 261,831 |

Only completely identical rows were removed. Different coordinates associated with the same ZIP-code prefix were preserved.

The remaining eight datasets contained no exact duplicate rows.

## 6. Identifier Validation

Identifier uniqueness was assessed across the datasets.

Most identifiers passed their uniqueness checks, including:

- `customer_id`
- `order_id`
- `product_id`
- `seller_id`
- (`order_id`, `order_item_id`)
- (`order_id`, `payment_sequential`)
- `product_category_name`

Two datasets required special consideration:

**Geolocation**

ZIP-code prefixes were not unique because multiple geographical coordinates could correspond to the same prefix. These records were retained.

**Reviews**

A total of 789 distinct review IDs appeared in multiple records. All were associated with different orders, and no conflicting review scores were found.

These records were retained rather than arbitrarily deleted. The review ID was not treated as a unique primary key.

## 7. Referential Integrity Validation

Relationships between datasets were checked to identify unmatched references.

| Relationship | Unmatched Records |
|---|---:|
| Order Items → Orders | 0 |
| Order Items → Products | 0 |
| Order Items → Sellers | 0 |
| Payments → Orders | 0 |
| Reviews → Orders | 0 |
| Orders → Customers | 0 |
| Products → Category Translation | 13 initially |

The 13 unmatched product records belonged to two valid product categories missing from the original translation table:

- `portateis_cozinha_e_preparadores_de_alimentos`
- `pc_gamer`

Two additional English analytical labels were added to the cleaned translation table. The original Portuguese category names were preserved.

After the update, all product categories had corresponding translation entries.

The final translation table contained 73 unique category mappings.

## 8. Final Processed Dataset Summary

| Dataset | Final Rows | Columns |
|---|---:|---:|
| Customers | 99,441 | 5 |
| Geolocation | 738,332 | 5 |
| Order Items | 112,650 | 7 |
| Order Payments | 103,886 | 5 |
| Order Reviews | 99,224 | 8 |
| Orders | 99,441 | 8 |
| Products | 32,951 | 9 |
| Sellers | 3,095 | 4 |
| Category Translation | 73 | 2 |
| **Total** | **1,289,093** | |

All nine processed datasets were successfully exported and reloaded. Their row and column counts matched the final validation results.

## 9. Output

The cleaned datasets are stored in:

`data/processed/`

Raw and processed CSV files remain excluded from version control to avoid committing large datasets to GitHub.

## 10. Conclusion

The data cleaning and preparation phase established a consistent and validated foundation for subsequent analysis.

The datasets were standardized, inspected for quality issues, and checked for valid relationships. Missing values and non-unique identifiers were handled according to their underlying data context rather than being removed indiscriminately.

The resulting processed datasets are ready for exploratory data analysis and business performance investigation.