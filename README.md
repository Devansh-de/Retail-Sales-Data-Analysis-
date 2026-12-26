# Retail Sales Data Analysis

## Project Overview
An exploratory data analysis project using Python, Pandas, SQL, and data visualization to analyze retail sales performance. The project examines product categories, regional performance, profitability, and the relationship between discounts and profit.

## Tools & Technologies
- **Python:** Data analysis and cleaning
- **Pandas & NumPy:** Data manipulation
- **Matplotlib & Seaborn:** Data visualization
- **SQL (SQLite):** Business queries and analysis
- **Jupyter Notebook:** Analysis environment

## Dataset
Sample Superstore retail sales dataset containing 9,994 records and 13 columns.

Key fields include:
- Ship Mode, Segment, City, State, Region
- Category and Sub-Category
- Sales, Quantity, Discount and Profit

## Data Cleaning
- Inspected dataset structure and data types.
- Checked for missing values.
- Identified and removed 17 exact duplicate rows.
- Converted Quantity from float to integer.
- Saved the cleaned dataset containing 9,977 records.

## Exploratory Data Analysis
Performed analysis to identify:
- Overall sales, profit and quantity sold.
- Sales and profit by product category.
- Regional sales and profit performance.
- Most and least profitable sub-categories.
- Relationship between discount levels and average profit.

## Key Business Insights

1. **Overall Sales:** Total sales were $2,296,195.81, with a total profit of $286,242.20.

2. **Top Product Category:** Technology generated the highest sales of $836,154.10.

3. **Regional Performance:** The West region recorded the highest sales ($725,255.74) and profit ($108,330.15).

4. **Most Profitable Sub-Category:** Copiers generated the highest profit of $55,617.90.

5. **Loss-Making Products:** Tables recorded the largest sub-category loss of $17,725.59.

6. **Discount Analysis:** Records with discounts of 30% or higher generally showed negative average profit in this dataset. This indicates a potential relationship between higher discounts and lower profitability.

## Visualizations

The project includes:
- Sales by Product Category
- Profit by Region
- Sales vs Profit by Category
- Average Profit by Discount Level

Charts are available in the `outputs/charts/` folder.

## SQL Analysis
Used SQLite to perform:
- Sales and profit aggregation by category.
- Regional performance comparison.
- Top five profitable sub-categories.
- Identification of loss-making sub-categories.

SQL queries are available in `sql/analysis_queries.sql`.

## Project Structure

```text
Retail-Sales-Analysis/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── retail_sales_analysis.ipynb
├── outputs/
│   └── charts/
├── sql/
│   └── analysis_queries.sql
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `notebooks/retail_sales_analysis.ipynb`.
5. Run the notebook cells sequentially.

**Note:** Place the original dataset in `data/raw/` before running the notebook.

## Future Improvements
- Add an interactive Power BI dashboard.
- Perform more detailed customer segment analysis.
- Explore additional datasets containing order dates for time-series analysis.

---
**Project Type:** Data Analytics | Portfolio Project