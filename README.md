# Pharmaceutical Sales Data Analysis

An exploratory and statistical data analysis project examining daily pharmaceutical sales data (`salesdaily.csv`) classified by ATC (Anatomical Therapeutic Chemical) codes using Python, Pandas, and Matplotlib.

## Project Overview
This project transforms raw, wide-format daily sales records into a structured analytical pipeline to uncover sales trends, top-performing drug categories, daily averages, and seasonal demand patterns.

## Key Note on the Dataset
- **Source:** `salesdaily.csv` (pharmaceutical sales dataset).
- **Important Distinction:** Column names represent **ATC therapeutic group codes** (e.g., `N`, `M`, `R` and subcategories like `R03`), rather than commercial brand names.

## Analytical Workflow
1. **Data Reshaping:** Converted the dataset from wide format to long format using `melt()` to enable clean grouping and visualization.
2. **Feature Extraction:** Extracted primary ATC group letters (`str[0]`) and time components (Year, Month) from the date column.
3. **Grouping & Aggregation:** Applied `groupby()` alongside accurate aggregation metrics (`sum` for totals and `mean` for daily averages).
4. **Trend & Seasonality Analysis:** Analyzed monthly sales trends across categories to identify seasonal peaks.

## Key Insights
- **Top Categories:** Identified the leading ATC therapeutic groups (`N`, `M`, `R`) by total sales volume and average daily demand.
- **Peak Drug Performance:** Highlighted the highest-selling category in 2017.
- **Seasonality (`R03`):** Observed clear seasonal fluctuations in `R03` (respiratory system drugs), with noticeable demand spikes during the colder months (October–February) and a sharp drop during summer (July–August).
- ![R03 Monthly Seasonality](r03_seasonality.png)

## Tools & Technologies
- **Python**
- **Pandas** (Data wrangling, `melt`, `groupby`, aggregation)
- **Matplotlib** (Time-series and trend visualization)
- **Google Colab** (Interactive development environment)

## How to View
Open `pharmaceutical_sales_analysis.ipynb.` directly in this repository to explore the full code, outputs, and visualizations.
