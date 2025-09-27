# Week1-_StudentPerformance_EDA.
# Week 1 - COVID-19 Data Analysis and Visualization

## Project Overview
This project involves basic exploratory data analysis (EDA) and visualization of the COVID-19 dataset from Our World in Data (OWID). The goal is to understand global and country-specific trends related to confirmed cases, deaths, and recovery rates during the pandemic.

## Dataset Description
- Dataset Source: Our World in Data COVID-19 dataset (owid-covid-data.csv)
- Key columns used: date, location (country), total_cases, new_cases, total_deaths, new_deaths
- Notes: The dataset does not provide reliable 'total_recoveries' data; hence recovery analysis is limited.

## Environment Setup
- Python 3.x
- Libraries: pandas, matplotlib, seaborn
- This project was developed and tested using Google Colab.

## Methodology
1. Import dataset and libraries
2. Clean data by checking and handling missing values and duplicates
3. Perform basic EDA:
   - Display top 5 rows
   - Compute summary statistics
   - Count number of countries included
   - Identify most affected countries by total confirmed cases
4. Visualize data:
   - Line chart for global confirmed cases over time
   - Bar chart of top 10 countries with highest COVID-19 deaths
   - Pie chart showing global confirmed cases vs deaths
5. Interpret insights and observations from visualizations

## Results and Interpretations
- COVID-19 cases have shown an upward trend globally over time.
- The countries with largest populations or healthcare challenges exhibit higher death tolls.
- The proportion of deaths relative to total confirmed cases highlights the severity in certain regions.

## Future Work
- Incorporate reliable recovery data when available for recovery rate analysis.
- Extend analysis to vaccination trends and effects.
- Perform regional analysis for deeper local insights.

## File Structure
- `owid-covid-data.csv` - Raw dataset used in analysis
- `Week1-COVID19-EDA.ipynb` - Jupyter notebook with analysis code and outputs
- `README.md` - Project documentation

## References
- Our World in Data COVID-19 Dataset: https://ourworldindata.org/coronavirus
- pandas documentation: https://pandas.pydata.org/
- matplotlib documentation: https://matplotlib.org/
- seaborn documentation: https://seaborn.pydata.org/

## Author Information
- Name: [Your Name]
- Contact: [Your Email or LinkedIn URL]

