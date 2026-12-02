# Video Game Sales Data Analysis

An Exploratory Data Analysis (EDA) project analyzing video game sales across different regions, countries, genres, and release years using Python. This project was built to practice end-to-end data cleaning, outlier handling, and data visualization.

## Project Overview
The goal of this analysis is to clean a raw video game sales dataset and uncover key trends in **National Sales** and **Global Sales** across geographic markets and game genres.

### Key Steps Performed
1. **Data Cleaning & Preprocessing:**
   * Removed duplicate rows and dropped records missing `Region` data.
   * Stripped `$` currency symbols from sales strings and converted columns to numeric types.
   * Imputed missing `National Sales` values using the column mean.
   * Standardized inconsistent country names (e.g., mapping `USA` to `United States` and applying title case) and renamed columns for readability.
2. **Outlier Treatment & Detection:**
   * Capped extreme values in `National Sales` at the **95th percentile** (Winsorizing) to reduce skew.
   * Identified remaining group-level outliers across `Country` and `Genre` using the **1.5 × IQR** rule.
3. **Exploratory Data Visualization:**
   * **Grouped Bar Chart:** Total National Sales broken down by Region and Country.
   * **Boxplot:** Distribution, mean, and outliers of National Sales across Countries and Genres.
   * **Pie Charts:** Side-by-side comparison of National vs. Global Sales share by Country.
   * **Line Chart:** Historical trends of National and Global Sales over the years.

## Technologies Used
* **Python 3**
* **Pandas** – Data cleaning, grouping, and quantile calculations
* **NumPy** – Conditional capping and numerical operations
* **Matplotlib & Seaborn** – Statistical plots and visual storytelling

## Project Structure
```text
├── VideoGamesSales.csv          # Dataset used for analysis
├── video_game_analysis.ipynb    # Jupyter Notebook / Python script with full code
└── README.md                    # Project documentation
```

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd video-game-sales-analysis
   ```
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Run the notebook or Python script to reproduce the analysis and charts.

