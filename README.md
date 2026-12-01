

# Savita Kitchen – E-commerce Sales Analysis

This project combines and analyzes Amazon sales report files (January 2022 – May 2026) to uncover meaningful business insights, identify sales trends, and understand customer purchasing behaviour.

## Project Overview

The project focuses on consolidating raw sales data, cleaning and preprocessing records, and performing exploratory data analysis to evaluate business performance.

## Key Features

1. **Data Consolidation:** Combines multiple monthly CSV sales reports into a single dataset.
2. **Data Cleaning:** Removes unnecessary columns, handles missing values, and checks for duplicate records.
3. **Order Segmentation:** Separates transactions into `Shipment`, `Cancel`, and `Refund` categories.
4. **Location Standardization:** Uses Indian PIN code data to correct inconsistent and duplicate city names.
5. **Business Analysis:**
   - Monthly sales trends
   - Top-performing cities and states by order volume
   - Best-selling products and SKUs
   - Monthly performance trends of top products
   - Frequently purchased product combinations
   - Peak ordering hours and customer purchase patterns

## Dataset & Files Used

| File | Purpose |
|---|---|
| Monthly Sales CSV Files | Raw monthly order data |
| `all_india_pincode_directory_2025.csv` | Standardization of city names using PIN codes |
| `Sales-data-sorted.csv` | Consolidated and sorted sales dataset |

## Technologies Used

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly
- **Environment:** Jupyter Notebook, Google Colab

## Project Workflow

1. Import and combine monthly sales CSV files.
2. Clean and preprocess the consolidated dataset.
3. Identify and handle missing values and duplicate records.
4. Categorize orders into shipment, cancellation, and refund records.
5. Standardize city names using PIN code reference data.
6. Perform exploratory data analysis to identify business trends.
7. Generate visualizations to communicate key findings.

## Key Business Insights

The analysis helps answer important business questions:

- Which cities and states generate the highest order volumes?
- Which products and SKUs perform best?
- How do sales trends change across different months?
- During which hours are customers most likely to place orders?
- Which products are frequently purchased together?
- How do product sales patterns change over time?

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone <repository-url>
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly jupyter
   ```

3. Place all monthly sales CSV files and the PIN code reference dataset in the appropriate project directory.

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Run the notebook cells sequentially to combine, clean, analyse, and visualize the sales data.

## Data Notes

- The dataset contains minor missing values (approximately 1–2%), primarily associated with missing or incorrect PIN codes.
- City names are standardized using an Indian PIN code reference dataset.
- Records with unavailable or invalid PIN codes are handled during preprocessing.

## Project Outcome

This project demonstrates practical applications of data cleaning, exploratory data analysis, geographical analysis, sales performance monitoring, and customer purchasing behaviour analysis to support data-driven business decisions.
