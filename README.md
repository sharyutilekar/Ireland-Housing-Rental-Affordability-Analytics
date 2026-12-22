
# Ireland Housing & Rental Affordability Analytics

## Project Overview

An end-to-end data analytics project exploring rental trends,
income patterns and housing affordability across the 26 counties
of the Republic of Ireland.

## Project Objectives

- Analyse historical rental price trends.
- Compare disposable income across counties.
- Identify regional differences in rental affordability.
- Forecast future rental prices using machine learning.
- Build an interactive Power BI dashboard.
- Develop a personal rental affordability calculator.

## Data Sources

| Dataset | Source | Period |
|---|---|---|
| Rental Data (RIQ02) | RTB | 2007 Q4 - 2025 Q4 |
| County Income (RAA02) | CSO | 2000 - 2024 |

Additional 2026 rental data will be investigated during
the data integration phase.

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- PostgreSQL
- Power BI
- Scikit-learn
- Git and GitHub

## Project Structure

    Ireland_Housing_Analytics/
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── notebooks/
    ├── sql/
    ├── dashboard/
    ├── images/
    ├── reports/
    ├── src/
    ├── README.md
    ├── requirements.txt
    └── .gitignore



##  Data Understanding

- Collected rental and income datasets.
- Examined dataset structure and data types.
- Identified missing values and duplicate records.
- Selected Disposable Income per Person as the income indicator.
- Filtered rental data to include 26 counties.
- Reduced rental data from 32,558 to 1,898 records.
- Reduced income data from 12,150 to 675 records.
- Confirmed zero missing values in the filtered rental dataset
  and selected income values.

## Methodology Note

Disposable income per person will be used as a regional
affordability proxy, not as a direct measure of household
rental burden.

## Author

Sharyu Tilekar


