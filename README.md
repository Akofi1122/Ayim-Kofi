
# Rural-Urban Migration and Its Effects on Household Livelihoods in Ghana

This repository contains the full analysis pipeline for the paper titled:

"Rural-Urban Migration and Its Effects on Household Livelihoods in Ghana: A Macroeconomic Analysis"
Author: Ayim Kofi Opoku

The project includes Python code for data cleaning, exploratory data analysis, correlation analysis, visualization, and OLS regression. All figures and tables are exported automatically for use in reports or LaTeX documents.

## Repository Layout

README.md - this file
analysis.py - Python script containing the entire analysis pipeline
requirements.txt - list of all Python dependencies
data/ - place your input CSV files here
outputs/ - exported summary statistics, correlation tables, regression results
figures/ - exported PNG figures created by the script

## Data (place in data/ folder)

The script expects a CSV file stored inside the data folder.
The CSV must contain at least these columns:

year
aid_value
fdi_value
net_migration
gdp_per_capita

Place your dataset inside:

C:\Users\PC\OneDrive\Desktop\New folder (2)\data\

## How to Run

1. Save all repository files to:
   C:\Users\PC\OneDrive\Desktop\New folder (2)

2. Open a terminal inside the folder.

3. Create and activate a virtual environment:

python -m venv venv
venv\Scripts\activate

4. Install dependencies:

pip install -r requirements.txt

5. Run the analysis:

python analysis.py

Outputs appear in the outputs folder and plots in the figures folder.

## What the Script Does

- Loads and cleans data
- Computes summary statistics
- Computes correlation matrix
- Generates Aid, FDI, GDP per capita, and Net Migration trend plots
- Generates a correlation heatmap
- Runs OLS regression:
  net_migration ~ aid_value + fdi_value + gdp_per_capita
- Saves tables and figures to disk

## License

MIT License
