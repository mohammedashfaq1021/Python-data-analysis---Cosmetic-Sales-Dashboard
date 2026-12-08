# Cosmetic Store Data Analysis

A Python-based exploratory data analysis (EDA) project that examines
cosmetic store sales data. The notebook cleans the dataset, derives
date-based features, calculates sales metrics, and visualises
performance by country, product, salesperson, and month.

## Project Overview

The analysis uses a sales dataset loaded from `cosmetics.csv`. It
focuses on understanding overall sales activity and comparing
performance across several business dimensions.

### Objectives

-   Inspect the dataset's structure, summary statistics, missing values,
    and duplicate records.
-   Clean the data by removing rows with missing values and duplicate
    records.
-   Convert transaction dates to Python datetime values and derive year,
    month, and day-of-week fields.
-   Calculate total revenue and total boxes shipped.
-   Compare revenue across countries, products, and salespeople.
-   Examine monthly sales patterns.
-   Produce grouped summary tables for country and salesperson
    performance.

## Tools and Libraries

-   Python
-   pandas
-   NumPy
-   Matplotlib
-   Seaborn

The notebook imports all four libraries. The visible analysis primarily
uses pandas and Matplotlib.

## Dataset

The notebook expects a CSV file named `cosmetics.csv`.

The following fields are referenced in the analysis:

  -----------------------------------------------------------------------
  Column                              Use
  ----------------------------------- -----------------------------------
  `Date`                              Transaction date; converted to
                                      datetime and used to derive `Year`,
                                      `Month`, and `Day`

  `Amount ($)`                        Sales amount used for revenue
                                      calculations

  `Boxes Shipped`                     Number of boxes shipped

  `Country`                           Country-level sales analysis

  `Product`                           Product-level sales analysis

  `Sales Person`                      Salesperson performance analysis
  -----------------------------------------------------------------------

Place the CSV file in the location configured in the notebook, or update
the file path before running it. The original notebook uses the Google
Colab path `/content/cosmetics.csv`.

> **Data note:** The notebook does not include the dataset itself or
> report fixed numerical results. Results are calculated when the
> notebook is run against the supplied CSV file.

## Analysis Workflow

### 1. Data inspection

The notebook: - Displays the first five records. - Reviews column types
and non-null counts with `DataFrame.info()`. - Generates descriptive
statistics with `DataFrame.describe()`. - Counts missing values and
duplicate rows.

### 2. Data cleaning

-   Removes rows containing missing values using `dropna()`.
-   Removes duplicate rows using `drop_duplicates()`.
-   Converts `Date` to a datetime data type.

### 3. Feature engineering

Creates three additional date features: - `Year`: calendar year of the
transaction. - `Month`: month name of the transaction. - `Day`:
day-of-week name of the transaction.

### 4. Exploratory data analysis

The notebook calculates and/or visualises:

-   **Overall performance:** total sales revenue and total boxes
    shipped.
-   **Geographic performance:** number of unique countries, revenue by
    country, and a country-level summary.
-   **Product performance:** revenue by product.
-   **Salesperson performance:** revenue by salesperson and a
    salesperson-level summary.
-   **Monthly performance:** sales grouped by month.

The country and salesperson summary tables include total sales, total
boxes, transaction count, and average sale.

## Visualisations

The notebook creates the following charts:

1.  Total sales by country (bar chart).
2.  Product sales (horizontal bar chart).
3.  Sales performance by salesperson (bar chart).
4.  Monthly sales trend (line chart).

## Getting Started

### Prerequisites

-   Python 3.8 or later
-   The `cosmetics.csv` dataset

### Installation

Install the required libraries:

``` bash
pip install pandas numpy matplotlib seaborn
```

### Run the notebook

1.  Clone or download this project.
2.  Add `cosmetics.csv` to your working environment.
3.  Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab.
4.  Update the CSV path in the data-loading cell if necessary.
5.  Run the notebook cells from top to bottom.

The data-loading statement in the original notebook is:

``` python
df = pd.read_csv("/content/cosmetics.csv")
```

For a local project folder, this can be changed to:

``` python
df = pd.read_csv("cosmetics.csv")
```

## Outputs

When run successfully, the notebook displays: - Dataset inspection and
cleaning checks. - Overall sales and boxes-shipped totals. - Revenue
breakdowns by country, product, and salesperson. - Monthly sales
totals. - Country and salesperson summary tables. - Four exploratory
charts.

The notebook displays these results interactively; it does not currently
save charts or analysis tables to separate output files.

## Notes and Limitations

-   The dataset is an external input and is not included in the provided
    Python file.
-   Rows with any missing value are removed. This may exclude otherwise
    usable records.
-   The notebook does not define validation rules for dates, negative
    sales amounts, or unusual box counts.
-   The product chart is titled "Top 10 Products by Sales", but the
    current code sorts sales in ascending order and selects the first
    ten products. This selects the **10 lowest-sales products**, not the
    top ten. To show the top ten, use
    `product_sales.sort_values(ascending=False).head(10)`.
-   The monthly aggregation groups by month name. Since month names are
    strings, the displayed order may be alphabetical rather than
    calendar order. A chronological month order should be specified if
    that is required.
-   The notebook creates a `Year` feature but does not use it in the
    monthly sales aggregation. As written, transactions from different
    years are combined into the same month.

## Project Structure

A suggested project layout is:

``` text
project/
├── README.md
├── report.ipynb
└── cosmetics.csv
```

Your actual filenames and folder structure may differ.
