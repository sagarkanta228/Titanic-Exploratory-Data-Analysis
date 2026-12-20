# Titanic Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset as part of Task 5 of the Data Analyst Internship.

The objective is to extract meaningful insights through statistical analysis and visualization, identify patterns and trends, and detect anomalies in the dataset.

## Objectives

- Understand the dataset structure and characteristics.
- Identify and handle missing values.
- Perform descriptive statistical analysis.
- Explore passenger survival patterns.
- Analyze relationships between numerical and categorical variables.
- Detect potential outliers.
- Visualize findings using statistical plots.

## Dataset

The dataset contains 891 passenger records and 12 original features, including:

- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

A new feature, CabinAvailable, was created during preprocessing.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Analysis Performed

### Data Inspection
- Dataset dimensions
- Data types
- Descriptive statistics
- Missing value analysis
- Duplicate record analysis

### Data Preprocessing
- Median imputation for Age
- Mode imputation for Embarked
- Cabin availability feature engineering

### Exploratory Data Analysis
- Univariate analysis
- Bivariate analysis
- Multivariate analysis
- Survival rate analysis
- Correlation heatmap
- Pairplot visualization
- Histogram and boxplot analysis

### Outlier Detection
- Boxplots
- Interquartile Range (IQR) method

## Key Findings

The project explores passenger survival patterns based on gender, age, passenger class, fare, and embarkation port.

Detailed statistical results and visualizations are available in the Jupyter Notebook and PDF report.

## Deliverables

- Jupyter Notebook containing code and analysis
- Dataset used for analysis
- PDF report of findings

## Conclusion

This project demonstrates the practical application of exploratory data analysis using Python. It helps identify meaningful patterns, relationships, and anomalies while preparing data for further analysis and predictive modeling.
