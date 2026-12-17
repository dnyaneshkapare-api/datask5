# Task 5: Exploratory Data Analysis (EDA)

## 1. Project Overview

Exploratory Data Analysis (EDA) is the process of examining and analyzing datasets to understand their structure, identify patterns, discover relationships, detect anomalies, and extract meaningful insights.

This project performs EDA on the `train.csv` dataset using Python and its popular data analysis and visualization libraries.

The analysis is performed using **Google Colab**, an online Python notebook environment.

## 2. Objective

The main objectives of this project are:

- Understand the structure and characteristics of the dataset.
- Perform statistical analysis using Pandas.
- Identify and handle missing values.
- Detect duplicate records and potential outliers.
- Visualize data distributions using histograms and boxplots.
- Analyze relationships between variables.
- Identify correlations using heatmaps and pairplots.
- Extract meaningful insights and summarize findings.

## 3. Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Online notebook environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

## 4. Dataset Description

**Dataset Name:** `train.csv`

The dataset is loaded into a Pandas DataFrame using:

```python
df = pd.read_csv('train.csv')
```

The dataset is explored to understand:
- Number of rows and columns.
- Column names and data types.
- Numerical and categorical variables.
- Missing values.
- Duplicate records.
- Statistical distributions.

The actual attributes and observations depend on the contents of the supplied CSV file.

## 5. Project Workflow

The project follows these steps:

### Step 1: Import Libraries
Import Pandas, NumPy, Matplotlib and Seaborn.

### Step 2: Upload and Load Dataset
Upload `train.csv` to Google Colab and load it using Pandas.

### Step 3: Data Exploration
Use the following functions:
- `head()` – Displays the first five rows.
- `tail()` – Displays the last five rows.
- `shape` – Returns dataset dimensions.
- `info()` – Displays column information.
- `describe()` – Generates statistical summaries.
- `value_counts()` – Analyzes categorical values.

### Step 4: Data Cleaning
- Identify missing values.
- Calculate missing-value percentages.
- Handle missing numerical values using median.
- Handle missing categorical values using mode.
- Check duplicate records.

### Step 5: Data Visualization

The following visualizations are created:

1. **Histograms:** Understand the distribution of numerical variables.
2. **Boxplots:** Identify potential outliers and data spread.
3. **Countplots:** Analyze categorical variable frequencies.
4. **Scatterplots:** Understand relationships between numerical variables.
5. **Correlation Heatmap:** Identify positive and negative correlations.
6. **Pairplot:** Examine pairwise relationships between numerical variables.

### Step 6: Relationship and Trend Analysis
Analyze relationships between variables using correlation coefficients and graphical visualizations.

### Step 7: Final Summary
Summarize the important patterns, trends, missing values, correlations and anomalies discovered during the analysis.

## 6. How to Run the Project

Follow these instructions to execute the project:

1. Open Google Colab: https://colab.research.google.com/
2. Create a new notebook.
3. Rename it to `Task_5_Titanic_EDA.ipynb`.
4. Upload the `train.csv` dataset.
5. Execute the notebook cells sequentially.
6. Review the statistical outputs and generated visualizations.
7. Write observations based on the results.
8. Export the completed notebook and PDF report.

## 7. Important Python Functions Used

| Function | Description |
|---|---|
| `pd.read_csv()` | Loads CSV dataset |
| `df.head()` | Displays first five records |
| `df.info()` | Shows dataset information |
| `df.describe()` | Generates statistical summary |
| `df.value_counts()` | Counts categorical values |
| `df.isnull().sum()` | Checks missing values |
| `df.duplicated()` | Identifies duplicate records |
| `sns.histplot()` | Creates histograms |
| `sns.boxplot()` | Creates boxplots |
| `sns.scatterplot()` | Creates scatterplots |
| `sns.heatmap()` | Creates correlation heatmaps |
| `sns.pairplot()` | Creates pairwise visualizations |

## 8. Expected Outcomes

After completing this project, the following outcomes are expected:

- Better understanding of the dataset.
- Identification of missing and duplicate records.
- Understanding of numerical and categorical distributions.
- Detection of potential outliers.
- Identification of relationships and correlations.
- Ability to extract insights through statistical and visual analysis.

## 9. Project Deliverables

The final submission includes:

1. **Google Colab Notebook:** Contains Python code, statistical analysis and visualizations.
2. **PDF Report:** Contains the project overview, graphs, observations and final conclusions.
3. **Dataset:** Original `train.csv` file used for analysis.

## 10. Conclusion

This project demonstrates how Exploratory Data Analysis helps understand datasets through statistical methods and visualization techniques.

By using Python libraries such as Pandas, NumPy, Matplotlib and Seaborn, the project identifies patterns, trends, relationships and potential anomalies within the dataset.

The analysis provides a foundation for further data analysis and machine learning tasks.

---

**Project:** Task 5 – Exploratory Data Analysis (EDA)  
**Environment:** Google Colab  
**Programming Language:** Python  
**Dataset:** train.csv
