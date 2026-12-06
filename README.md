# DA-AN-B23-Final-Project-Healthcare-Data-Analysis

# Project Title

Healthcare Data Analysis: Patient Admission Trends, Disease Patterns and Treatment Cost Analysis Using Python

## Description

This project focuses on analyzing healthcare patient admission records using Python. The main objective is to understand patient demographics, hospital admission patterns, disease trends and treatment cost variations through Exploratory Data Analysis (EDA).

The project uses a healthcare dataset containing patient details, medical conditions, admission and discharge dates, hospital information, insurance providers and billing amounts.

Using Python libraries such as Pandas, NumPy, Matplotlib, Seaborn and Plotly, the project performs data cleaning, preprocessing, statistical analysis and data visualization to identify meaningful patterns and generate useful insights.

The analysis is divided into three major areas:

1. Hospital Patient Records Analysis
2. Disease Trends Analysis
3. Treatment Cost Analysis

## Getting Started

### Dependencies

The following tools and libraries are required to run this project:

- Python 3.x
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

### Installing

1. Open Google Colab: https://colab.research.google.com/
2. Create a new Python notebook.
3. Download the healthcare dataset from the following GitHub repository:

   https://github.com/anagharithunMS/Python-Analysis-on-Healthcare-dataset

4. Download the `healthcare_dataset.csv` file.
5. Upload the CSV file into your Google Colab notebook.

Install the required libraries using:

```python
!pip install pandas numpy matplotlib seaborn scipy
```

### Executing Program

Follow these steps to execute the project:

1. Open the Google Colab notebook.
2. Import the required Python libraries.
3. Upload and load the healthcare CSV dataset.
4. Perform initial data exploration.
5. Clean missing values and duplicate records.
6. Perform data preprocessing and feature engineering.
7. Conduct Exploratory Data Analysis (EDA).
8. Perform statistical analysis.
9. Create visualizations using Matplotlib, Seaborn and Plotly.
10. Generate key insights and prepare the final conclusion.

Example code to load the dataset:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Load healthcare dataset
df = pd.read_csv('healthcare_dataset.csv')

# Display first five records
df.head()
```

## Help

For common issues and troubleshooting:

- Ensure the CSV file is uploaded correctly.
- Verify the dataset file name and file path.
- Check that all required libraries are installed.
- Convert date columns into datetime format before performing time-based analysis.
- Check missing values and duplicate records before analysis.
- Restart the Google Colab runtime if library import errors occur.

For additional help, refer to the official documentation:

- Pandas: https://pandas.pydata.org/docs/
- NumPy: https://numpy.org/doc/
- Matplotlib: https://matplotlib.org/stable/
- Seaborn: https://seaborn.pydata.org/

## Authors

**Gopal V**

Data Analytics Final Project

GitHub: https://github.com/GopalV24

## Version History

- 0.1
  - Initial project setup.
  - Healthcare dataset selection.
  - Project objectives and problem definition.
  - Initial data exploration.

- 0.2
  - Data cleaning and preprocessing.
  - Exploratory Data Analysis.
  - Statistical analysis and visualizations.
  - Insight generation and final reporting.

## License

This project is intended for educational and learning purposes.

The healthcare dataset is sourced from a public GitHub repository. Refer to the original repository for dataset attribution and licensing information.

## Acknowledgments

- Dataset Source: https://github.com/anagharithunMS/Python-Analysis-on-Healthcare-dataset
- Kaggle: https://www.kaggle.com/
- Google Colab: https://colab.research.google.com/
- Pandas Documentation
- NumPy Documentation
- Matplotlib Documentation
- Seaborn Documentation
