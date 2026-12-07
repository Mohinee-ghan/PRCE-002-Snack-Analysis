# PRCE-002: Snack Analysis

## Project Overview

This project analyzes nutritional information from Starbucks and McDonald's menu datasets using Python and PySpark.

The objective is to compare selected nutritional indicators across food and drink items, identify menu items with high and low nutritional values, and present the findings through summary tables and visualizations.

## Business Objectives

- Load menu datasets into PySpark.
- Perform data quality checks and handle invalid values.
- Prepare standardized food and drink datasets.
- Compare calories, fat, carbohydrates, fiber, sugar, and protein where data is available.
- Identify high- and low-value menu items.
- Create visualizations and analytical reports.

## Technologies Used

- Python
- PySpark 3.5.1
- Pandas
- Matplotlib
- Google Colab
- Excel

## Datasets

| Dataset | Source Records |
|---|---:|
| McDonald's menu | 260 |
| Starbucks drinks | 242 |
| Starbucks food | 113 |
| **Total** | **615** |

The final food analysis contains 223 records, and the final drink analysis contains 392 records.

## Project Workflow

1. Download and extract the source datasets.
2. Read Excel workbooks using Pandas.
3. Create Spark DataFrames with explicit schemas.
4. Perform data quality checks.
5. Clean invalid numeric values.
6. Separate food and drink categories.
7. Standardize and combine datasets.
8. Perform nutritional analysis using PySpark.
9. Generate visualizations.
10. Export processed datasets and reports.

## Key Findings

### Food Analysis

| Brand | Items | Avg Calories | Avg Fat (g) | Avg Protein (g) |
|---|---:|---:|---:|---:|
| McDonald's | 110 | 462.09 | 22.94 | 20.78 |
| Starbucks | 113 | 356.64 | 16.35 | 11.47 |

### Drinks Analysis

| Brand | Items | Avg Calories | Avg Fat (g) | Avg Sugar (g) |
|---|---:|---:|---:|---:|
| McDonald's | 150 | 299.47 | 7.73 | 44.64 |
| Starbucks | 242 | 193.87 | 2.90 | 32.96 |

These results describe the available menu records and reported serving portions. They do not establish that one brand is universally healthier.

## Visualizations

Ten comparison charts are available in `reports/charts/`.

They cover:
- Average food calories, fat, carbohydrates, fiber, and protein.
- Average drink calories, fat, fiber, sugar, and protein.

## Project Deliverables

- Cleaned food dataset.
- Cleaned drinks dataset.
- Nutritional summary CSV files.
- Ten PNG comparison charts.
- Main Snack Analysis Report (Word and PDF).
- Challenges Faced Report (Word and PDF).
- PySpark notebook.

## Data Limitations

- Menu categories and serving sizes differ between brands.
- Starbucks food data in the selected workbook does not contain sugar values.
- The Starbucks drinks source contains inconsistent carbohydrate values in 13 records. These values were retained without unsupported correction, and drink carbohydrates were excluded from the brand-level comparison.
- Missing or unavailable nutritional values were retained as NULL rather than treated as zero.

## How to Run

1. Open the project notebook in Google Colab.
2. Upload or make available the source ZIP datasets.
3. Install the required PySpark version.
4. Execute the notebook cells in order.
5. Review the generated processed datasets, charts, and reports.

## Author

Data Engineering Project | PRCE-002
