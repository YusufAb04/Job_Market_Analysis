# Australian Job Market Analysis

An exploratory data analysis of ~318,000 job advertisements scraped from Seek.com, covering postings from October 2018 to March 2019. The project covers data cleaning, missing-data investigation and visual analysis of the Australian job market.

## Dataset

The dataset (`data.csv`) contains 318,477 job postings with the following attributes: `Id`, `Title`, `Company`, `Date`, `Location`, `Area`, `Classification`, `SubClassification`, `Requirement`, `FullDescription`, `LowestSalary`, `HighestSalary`, `JobType`.

Due to its size, the raw data file isn't tracked in git directly. You can download it by clicking [v1.0_data release](https://github.com/YusufAb04/Job_Market_Analysis/releases/download/v1.0_data/data.csv) and place it in the project root before running the notebook.

## What's in the notebook

`Big_Data_Analysis.ipynb` is structured in two parts:

**1. Data description and cleaning**
- Initial dataset profiling (row/column counts, unique value counts per attribute)
- Removal of the non-analytical `Id` column
- Date parsing and type conversion
- Duplicate detection and removal (8,607 exact duplicates removed)
- Missing-data investigation

**2. Exploratory analysis**
- Salary distribution across the job market
- Job type breakdown (Full Time, Part Time, Contract/Temp, Casual/Vacation)
- Market size and market share by city
- Salary distribution across top cities
- Job market share and demand by industry classification
- Top sub-sectors within each industry classification
- Salary range comparison across sectors

## Key findings

- **Information & Communication Technology** is the most in-demand sector, accounting for ~11.6% of all postings, followed by Trades & Services, Healthcare & Medical and Hospitality & Tourism.
- **CEO & General Management** and **ICT** roles command the highest average salaries, despite ICT having far more postings suggesting strong earning potential alongside high demand.
- Salaries in the dataset were originally published as fixed bands (11 distinct values) rather than exact figures, which limits fine-grained salary comparisons across cities, this is called out directly in the notebook where relevant.
- Roughly a third of all postings are concentrated in Sydney and Melbourne alone.

## Tech stack

- Python, pandas, NumPy
- Matplotlib, Seaborn for visualization
- Jupyter Notebook

## Running this project

1. Open `Big_Data_Analysis.ipynb` in Jupyter or Google Colab.
2. Ensure `data.csv` is present in the same directory.
3. Run all cells top to bottom.
