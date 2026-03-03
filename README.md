# 📊 Data Analytics Project

## 1. Overview

This project demonstrates an end-to-end Data Analytics workflow — from raw data ingestion to interactive business insights.

The workflow includes:

* Loading and preprocessing datasets using Python
* Performing Exploratory Data Analysis (EDA)
* Cleaning and transforming data
* Running analytical SQL queries on PostgreSQL
* Building an interactive Power BI dashboard
* Creating a structured analytical report
* Preparing a presentation using Gamma

The objective of this project is to extract actionable insights and present them in a clear, business-focused manner.

---

## 2. Dataset

The dataset used in this project contains structured data relevant to business analysis (e.g., sales/customer/behavioral data).

Typical dataset characteristics:

* Multiple categorical and numerical features
* Missing values handled during preprocessing
* Data transformed for analytical and visualization purposes

Data was imported into:

* Python (for EDA and preprocessing)
* PostgreSQL (for relational querying and structured analysis)

---

## 3. Tools & Technologies Used

| Tool                                           | Purpose                           |
| ---------------------------------------------- | --------------------------------- |
| **Python (Pandas, NumPy, Matplotlib/Seaborn)** | Data cleaning & EDA               |
| **PostgreSQL**                                 | Running structured SQL queries    |
| **Power BI**                                   | Interactive dashboard development |
| **Gamma**                                      | Presentation creation             |
| **Jupyter Notebook / VS Code**                 | Development environment           |

---

## 4. Project Workflow / Steps

### Step 1: Data Loading

* Imported dataset using Pandas
* Verified structure, datatypes, and null values

### Step 2: Exploratory Data Analysis (EDA)

* Summary statistics
* Distribution analysis
* Correlation analysis
* Trend and pattern identification

### Step 3: Data Cleaning

* Handling missing values
* Removing duplicates
* Data type conversions
* Feature engineering (if applicable)

### Step 4: PostgreSQL Analysis

* Loaded cleaned dataset into PostgreSQL
* Executed analytical SQL queries:

  * Aggregations (SUM, AVG, COUNT)
  * Group By analysis
  * Filtering and joins
  * Business KPI calculations

### Step 5: Power BI Dashboard

* Connected Power BI to PostgreSQL / cleaned dataset
* Built interactive dashboards
* Designed KPI cards, charts, filters, and slicers
* Ensured business-friendly layout

### Step 6: Reporting & Presentation

* Documented findings in structured analytical report
* Created presentation slides using Gamma
* Highlighted key insights, trends, and recommendations

---

## 5. Dashboard Features

The Power BI dashboard includes:

* 📌 KPI Summary Cards
* 📈 Trend Analysis
* 📊 Category/Segment Analysis
* 🔍 Filters & Slicers for dynamic exploration
* 📉 Comparative visual insights

The dashboard enables business stakeholders to:

* Monitor performance
* Identify patterns
* Make data-driven decisions

---

## 6. Key Outcomes

* Clean and structured dataset ready for analysis
* SQL-based analytical insights
* Interactive business dashboard
* Professional analytical report
* Presentation-ready summary for stakeholders

---

## 7. How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone <repository-link>
cd <project-folder>
```

### 2️⃣ Setup Python Environment

```bash
pip install -r requirements.txt
```

### 3️⃣ Run EDA Notebook

* Open Jupyter Notebook
* Execute the notebook step-by-step

### 4️⃣ Setup PostgreSQL

* Create a new database
* Import cleaned dataset
* Run provided SQL queries

### 5️⃣ Open Power BI

* Connect to PostgreSQL database
* Load the provided `.pbix` file
* Refresh data

---

## 8. Project Structure

```
├── data/
├── notebooks/
├── sql_queries/
├── powerbi_dashboard/
├── report/
├── presentation/
└── README.md
```

---

## 9. Author

**Aditya Jaiswal**
Data Analytics | SQL | Python | Power BI

---

## Final Note

This project showcases practical skills in data cleaning, SQL querying, visualization, and business reporting — reflecting real-world data analytics workflows from raw data to decision-ready insights.

