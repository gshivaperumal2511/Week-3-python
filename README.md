# 📊 Data Analysis & Visualization Project

## 📌 Project Overview

This project focuses on **data analysis, cleaning, and visualization** using a housing dataset. The goal is to extract insights, understand patterns, and present them visually using Python libraries.

Although titled as weather-related, the current implementation uses the **California Housing Dataset** to demonstrate core data analysis techniques.

---

## 🧰 Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **Matplotlib** – Data visualization

---

## 📂 Dataset

The dataset used:

* `california_housing_train.csv`

It contains information such as:

* Median income
* Median house value
* Total rooms
* Population
* Geographic coordinates (latitude & longitude)
* Housing median age

---

## ⚙️ Project Workflow

### 1. 📥 Data Loading

* Imported dataset using Pandas
* Displayed initial rows for preview

### 2. 🧹 Data Cleaning

* Checked for missing values
* Removed duplicate entries
* Filled missing numerical values with mean
* Filled categorical values with mode

### 3. 📊 Exploratory Data Analysis (EDA)

* Generated dataset summary statistics
* Calculated averages of key features:

  * Median income
  * House value
  * Total rooms
  * Population
* Grouped data by housing median age

### 4. 📈 Data Visualization

#### 🌍 Geographic Scatter Plot

* Longitude vs Latitude
* Color represents house value
* Size represents population

#### 📊 Bar Chart

* Average house value by housing age

#### 📉 Histogram

* Distribution of median income

#### 🔗 Scatter Plot

* Relationship between total rooms and total bedrooms

#### 🥧 Pie Chart

* Distribution of housing median age

---

## 🚀 How to Run

1. Clone the repository or download the notebook
2. Open in:

   * Jupyter Notebook / Google Colab
3. Ensure dataset path is correct:

   ```python
   pd.read_csv("path_to_dataset.csv")
   ```
4. Run all cells sequentially

---

## 📌 Key Insights

* Housing prices vary significantly with location
* Median income strongly influences house value
* Distribution patterns help identify data skewness
* Relationships between features reveal structural trends

---

## ⚠️ Notes

* The project currently uses a housing dataset instead of weather data
* Update dataset if your goal is weather analysis

---

## 📌 Future Improvements

* Use real weather dataset
* Add seasonal trend analysis
* Include advanced visualizations (Seaborn / Plotly)
* Build predictive models

---

## 👨‍💻 Author

Created as part of a data analysis learning project.

---
