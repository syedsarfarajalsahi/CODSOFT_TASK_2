# CODSOFT_TASK_2 - Exploratory Data Analysis

## Overview
This project focuses on performing Exploratory Data Analysis (EDA) on a previously cleaned customer dataset to identify trends, distributions, and outliers. The dataset analyzed in this project is sourced from the earlier data processing task (`CODSOFT_TASK_1`).

## Technologies Used
* Python 3.13.12
* Pandas 3.0.2
* NumPy 2.4.4
* Matplotlib 3.10.9
* Seaborn 0.13.2
* Jupyter Notebook

## Directory Structure
* `.venv/`: The virtual environment containing project-specific dependencies.
* `REPORT.txt`: A text file documenting the summary and key findings of the EDA.
* `CODSOFT_TASK_2.ipynb` (or similar): The primary Jupyter Notebook containing the data analysis code, workflow, and visualizations.
* `../CODSOFT_TASK_1/cleaned_customer_data.csv`: The cleaned dataset being analyzed, accessed via a relative path.

## Workflow
The analytical steps followed in this project are outlined below:
* **Initial Setup:** Establishing the remote Git repository and configuring the virtual environment.
* **Data Ingestion:** Importing the dataset and properly parsing date columns (`Signup Date` and `Last Purchase Date`).
* **Descriptive Statistics:** Generating statistical summaries for:
  * Numeric data (`Age`, `Purchase Amount`, `Feedback Score`)
  * Categorical data (`Gender`, `City`, `Country`)
* **Visualizations:** Creating multiple plots to understand the data:
  * Histograms to view variable distributions.
  * Count plots for categorical breakdowns.
  * A correlation heatmap to analyze relationships between numeric features.
  * Scatter plots specifically comparing `Age` versus `Purchase Amount`.
* **Time-Series Analysis:** Plotting a monthly time-series trend of new customer signups.
* **Outlier Detection:** Identifying outliers and hidden patterns using naive Interquartile Range (IQR) methods and robust 1st/99th percentile boundaries.

## Installation & Setup
Follow these steps to set up and run the project locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/syedsarfarajalsahi/CODSOFT_TASK_2
   cd CODSOFT_TASK_2
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv .venv
   ```

3. **Activate the virtual environment:**
   * **Windows:**
     ```cmd
     .venv\Scripts\activate
     ```
   * **macOS/Linux:**
     ```bash
     source .venv/bin/activate
     ```

4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
