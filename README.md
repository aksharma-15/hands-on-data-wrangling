# hands-on-data-wrangling
Comprehensive step-by-step guide on data wrangling using pandas for beginners

# Data Wrangling Techniques

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![MIT](https://img.shields.io/badge/MIT-green?style=for-the-badge)


This repository and its accompanying Jupyter playbook are designed to teach the foundations of data cleaning, preprocessing, and munging. 

Whether you are a fresher learning data basics or a mid-level professional automating pipelines, data wrangling is the foundation of all analytics and machine learning work.
It is to be noted that this guide should not to be considered the one-stop guide for learning and understanding data wrangling. As entry level freshers and individuals with experience of a few years can learn quite a lot from this guide, one should always go through the official documentation of the packages and libraries used in any repository (reading and going throught the documentations is a good practice!). Anyways here's the documentation for pandas: ![Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html#user-guide)

---

## 📖 Overview

Real-world data is almost never "ready to use". It usually contains missing values, wrong formats, duplicates, inconsistent categories, and garbage text. Poorly cleaned data leads to bad insights and wrong ML predictions, whereas good data wrangling leads to trustworthy dashboards and strong models.

Using relatable datasets, the provided Jupyter playbook demystifies the process of transforming raw, messy, imperfect data into clean, structured, usable formats.

---

## 🎯 Key Scenarios Explored

The notebook contextualizes data cleaning concepts using practical datasets and scenarios:

*   **McKinsey Client Analysis:** Analyzing a dataset containing country, population size, life expectancy, and GDP per capita to draw meaningful inferences.
*   **Pfizer Medical Data:** Identifying null values within clinical datasets and applying data imputation techniques to estimate and fill missing temperature readings.
*   **IMDB Movies & Directors:** Merging separate CSV files for movies and directors to analyze trends, calculate total budgets and revenues, and track a director's first and last movie.

---

## 🧠 Core Concepts Covered

By following along with the provided Jupyter playbook, you will learn standard techniques for handling and transforming data:

### 1. Pandas Foundations
*   **DataFrames vs. Series:** Understanding that a DataFrame is a table-like counterpart to a 2D matrix, while a Series represents a single column of data. Pandas is used over NumPy because it can efficiently handle heterogeneous datatypes (e.g., mixing strings and integers).
*   **Inspection & Modification:** Using methods like `.info()`, `.head()`, and `.tail()` to view data, and `.rename()` or `.drop()` to manipulate column structures.

### 2. Handling Missing Data
*   **`None` vs `NaN`:** Recognizing that `None` is often preserved in non-numeric columns, while Pandas automatically converts `None` to `NaN` (Not a Number) in numeric columns.
*   **Detection & Removal:** Utilizing `.isna()` and `.isnull()` to find missing values, and `.dropna()` to remove rows or columns containing them.
*   **Data Imputation:** Replacing missing values using `.fillna(0)` or filling them with statistical estimates like a column's `.mean()` to prevent the loss of valuable data.

### 3. Merges & Joins
*   **Combining Datasets:** Using the `.merge()` function to join DataFrames on shared columns (e.g., linking `director_id` to `id`).
*   **Join Logic:** Applying the rule of thumb that "all, each, every" typically calls for a left join, while other scenarios use inner, equi, or natural joins.

### 4. Advanced Data Transformation
*   **The `.apply()` Method:** Applying custom functions (like encoding gender strings into numerical values or calculating profit margins) along an axis of the DataFrame or at a Series level.
*   **Grouping & Aggregation:** Utilizing `.groupby()` to filter data in a specific order, paired with `.aggregate()` to run multiple operations—such as finding the minimum and maximum release years for directors like James Cameron.

---

## 🚀 Getting Started

1.  **Clone the repository:** Download the files to your local machine (ensure you have the datasets downloaded as outlined in the notebook).
2.  **Launch Jupyter:** Open your terminal and run `jupyter notebook`, or open the file directly in Google Colab.
3.  **Open the Notebook:** Locate and open `data_wrangling.ipynb`.
4.  **Run the Cells:** Read through the markdown explanations and execute the Python code blocks sequentially to see the wrangling techniques in action (don't forget to add the `datasets` folder to the runtime when using Google Colab).

---

## 🛠️ Prerequisites

*   Python 3.x installed
*   Jupyter Notebook or JupyterLab
*   `pandas` and `numpy` libraries installed (`!pip install pandas numpy`)

---

## 🤝 Contributing

Contributions to improve the examples, add new data wrangling tricks, or fix typos are always welcome. Please feel free to open an issue or submit a pull request!

## Connect with me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhay-kumar-sharma-a22a94171)
