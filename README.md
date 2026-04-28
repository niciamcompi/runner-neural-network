# Data Integration and Preprocessing with Pandas (Google Colab)

This project demonstrates how to load, clean, and merge datasets using Python and Pandas in a Google Colab environment.

---

## 📌 Overview

The project integrates data from multiple sources:

* a CSV file containing primary data
* an Excel file containing additional attributes

The datasets are merged based on a common identifier to create a unified dataset for further analysis.

---

## 📊 Data Sources

### 1. CSV File

* `lz100_ergebnisse_2023.csv`
* Loaded using a semicolon (`;`) separator

### 2. Excel File

* `lz100_ergebnisse_2023_höhe.xlsx`
* Contains additional variables (e.g. elevation or metadata)

Both datasets are stored in **Google Drive**.

---

## ⚙️ Workflow

### 1. Mount Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')
```

---

### 2. Load Data

```python
import pandas as pd

data_csv = pd.read_csv('/content/drive/MyDrive/lz100_ergebnisse_2023.csv', sep=';')
data_xlsx = pd.read_excel('/content/drive/MyDrive/lz100_ergebnisse_2023_höhe.xlsx')
```

---

### 3. Data Cleaning

To ensure consistency between datasets:

```python
data_xlsx.rename(columns={'Name': 'NAME'}, inplace=True)
```

---

### 4. Data Integration

Merge datasets using a common key:

```python
merged_data = pd.merge(data_csv, data_xlsx, on='NAME')
```

---

## 🎯 Objectives

* load structured data from different file formats
* standardise column names
* merge datasets reliably
* prepare data for downstream analysis

---

## 🧱 Technologies Used

* Python
* Pandas
* Google Colab
* Google Drive

---

## 📂 Project Structure

```id="l1u7y8"
.
├── notebook.ipynb
└── README.md
```

---

## 🚀 How to Run

1. Open the notebook in **Google Colab**
2. Mount your Google Drive
3. Adjust file paths if necessary
4. Run all cells

---

## 📈 Output

* merged dataset (`merged_data`)
* combined information from both sources
* ready for analysis or modelling

---

## ⚠️ Notes

* File paths must match your Google Drive structure
* Column names must be consistent before merging
* Missing values may need additional handling

---

## 🔍 Possible Improvements

* handle missing values explicitly
* perform data validation checks
* add exploratory data analysis (EDA)
* export cleaned dataset for reuse

---

## 🧠 Key Learnings

* working with different file formats (CSV, Excel)
* data cleaning and harmonisation
* dataset merging using keys
* using Google Colab for data science workflows
