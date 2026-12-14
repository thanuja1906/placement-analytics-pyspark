# ðŸŽ“ Placement & Recruitment Analytics using PySpark

An end-to-end data engineering and analytics project that processes student, assessment, company, and placement application data using **Apache PySpark** and presents insights through an interactive **Streamlit dashboard**.

The project demonstrates data cleaning, validation, joins, aggregations, Spark SQL, window functions, CSV reports, and partitioned Parquet storage.

> **Dataset:** Anonymized synthetic data. Student names and company details are fictional.

---

## ðŸš€ Key Features

- **Data Engineering:** End-to-end PySpark pipeline.
- **Data Cleaning:** Handles duplicates, missing values, invalid records, and inconsistent department names.
- **Data Integration:** Joins student, assessment, company, and application datasets.
- **Placement Analytics:** Overall, department-wise, and company-wise reports.
- **Student Explorer:** Search and filter student profiles and application history.
- **Company Analytics:** Top-N companies, packages, and selection rates.
- **Trend Analysis:** Monthly placement trends.
- **Data Quality:** Identifies quarantined applications and students who never applied.
- **Spark SQL Console:** Explore processed datasets using SQL.
- **Data Export:** CSV reports and department-partitioned Parquet output.
- **Unit Testing:** Automated tests for data-cleaning functions.

---

## ðŸ› ï¸ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Apache PySpark | Distributed data processing |
| Spark SQL | Analytical queries |
| Streamlit | Interactive dashboard |
| Pandas | Data handling |
| Plotly | Interactive visualizations |
| Parquet / CSV | Data storage |
| Unittest | Unit testing |

---

## ðŸ“Š Application Screenshots

### 1. Main Dashboard

Overview of placement KPIs, analytics, and visual insights.

![Placement Dashboard](placement_analytics/ui_screenshots/dashboard.png)

### 2. Department Analytics

Department-wise placement performance and comparisons.

![Department Analytics](placement_analytics/ui_screenshots/departments.png)

### 3. Company Analytics

Company-level recruitment statistics and top-N analysis.

![Company Analytics](placement_analytics/ui_screenshots/companies.png)

### 4. Student Explorer

Search student profiles, filter records, and inspect application details.

![Student Explorer](placement_analytics/ui_screenshots/student_explorer.png)

### 5. Data Quality

Explore data-quality reports and validation results.

![Data Quality](placement_analytics/ui_screenshots/data_quality.png)

### 6. Spark SQL Console

Execute SQL queries against processed datasets.

![SQL Console](placement_analytics/ui_screenshots/sql_console.png)

---

## âš™ï¸ PySpark Pipeline Implementation

### 1. Schemas and Row Counts

![Schemas and Row Counts](placement_analytics/screenshots/01_schemas_and_row_counts.png)

### 2. Data Quality and Cleaning

![Data Quality Report](placement_analytics/screenshots/02_data_quality_report.png)

### 3. Dataset Joins

![Dataset Joins](placement_analytics/screenshots/03_joins.png)

### 4. DataFrame Aggregations

![DataFrame Aggregations](placement_analytics/screenshots/04_dataframe_aggregations.png)

### 5. Spark SQL Reports

![Spark SQL Reports](placement_analytics/screenshots/05_spark_sql_reports.png)

### 6. Window Functions and Rankings

![Window Rankings](placement_analytics/screenshots/06_window_rankings.png)

### 7. Top-N and Monthly Trend Enhancements

![Enhancements](placement_analytics/screenshots/07_enhancements_topn_trend.png)

### 8. Unit Test Results

![Unit Tests](placement_analytics/screenshots/08_unit_tests.png)

---

## ðŸ“ Project Structure

```text
placement_analytics/
â”‚
â”œâ”€â”€ .streamlit/
â”‚   â””â”€â”€ config.toml
â”‚
â”œâ”€â”€ data/
â”‚   â”œâ”€â”€ students.csv
â”‚   â”œâ”€â”€ assessments.csv
â”‚   â”œâ”€â”€ companies.csv
â”‚   â””â”€â”€ applications.csv
â”‚
â”œâ”€â”€ output/
â”‚   â”œâ”€â”€ csv/
â”‚   â”‚   â”œâ”€â”€ applications_enriched/
â”‚   â”‚   â”œâ”€â”€ company_summary/
â”‚   â”‚   â”œâ”€â”€ data_quality_report/
â”‚   â”‚   â”œâ”€â”€ department_summary/
â”‚   â”‚   â”œâ”€â”€ monthly_trend/
â”‚   â”‚   â”œâ”€â”€ overall_summary/
â”‚   â”‚   â”œâ”€â”€ quarantined_applications/
â”‚   â”‚   â”œâ”€â”€ students_not_applied/
â”‚   â”‚   â”œâ”€â”€ student_profile/
â”‚   â”‚   â”œâ”€â”€ top_n_companies/
â”‚   â”‚   â””â”€â”€ top_students_by_dept/
â”‚   â”‚
â”‚   â””â”€â”€ parquet/
â”‚       â””â”€â”€ applications_enriched/
â”‚           â””â”€â”€ department=...
â”‚
â”œâ”€â”€ screenshots/
â”‚   â”œâ”€â”€ 01_schemas_and_row_counts.png
â”‚   â”œâ”€â”€ 02_data_quality_report.png
â”‚   â”œâ”€â”€ 03_joins.png
â”‚   â”œâ”€â”€ 04_dataframe_aggregations.png
â”‚   â”œâ”€â”€ 05_spark_sql_reports.png
â”‚   â”œâ”€â”€ 06_window_rankings.png
â”‚   â”œâ”€â”€ 07_enhancements_topn_trend.png
â”‚   â””â”€â”€ 08_unit_tests.png
â”‚
â”œâ”€â”€ ui_screenshots/
â”‚   â”œâ”€â”€ dashboard.png
â”‚   â”œâ”€â”€ departments.png
â”‚   â”œâ”€â”€ companies.png
â”‚   â”œâ”€â”€ student_explorer.png
â”‚   â”œâ”€â”€ data_quality.png
â”‚   â””â”€â”€ sql_console.png
â”‚
â”œâ”€â”€ app.py
â”œâ”€â”€ streamlit_app.py
â”œâ”€â”€ generate_data.py
â”œâ”€â”€ cleaning.py
â”œâ”€â”€ placement_pipeline.py
â”œâ”€â”€ test_cleaning.py
â”œâ”€â”€ requirements.txt
â”œâ”€â”€ VALIDATION_NOTES.md
â”œâ”€â”€ VIVA_QA.md
â”œâ”€â”€ test_results.txt
â””â”€â”€ README.md
```

---

## â–¶ï¸ Getting Started

### Prerequisites

- Python 3.10 or later
- Java 11, 17, or 21
- pip

### 1. Clone the repository

```bash
git clone https://github.com/thanuja1906/placement-analytics-pyspark.git
cd placement-analytics-pyspark
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Generate synthetic datasets

```bash
python generate_data.py
```

### 4. Run the PySpark pipeline

```bash
python placement_pipeline.py
```

### 5. Launch the Streamlit dashboard

```bash
streamlit run streamlit_app.py
```

Open the local URL displayed in the terminal, usually:

`http://localhost:8501`

### Alternative: Command-line application

```bash
python app.py
```

---

## ðŸ§¹ Data Cleaning and Validation

The pipeline applies the following rules:

1. Trims strings and removes students without a valid student ID.
2. Normalizes department names and assigns `UNKNOWN` to blank departments.
3. Resolves duplicate student IDs by retaining the record with the highest CGPA.
4. Retains students with missing CGPA but flags them as ineligible.
5. Deduplicates assessment records and computes averages from available scores.
6. Identifies duplicate and orphan application records.
7. Separates invalid applications into a quarantine report.

---

## ðŸ“ˆ Analytics and Business Rules

| Metric | Definition |
|---|---|
| Eligible Student | CGPA â‰¥ 6.0 and backlogs â‰¤ 1 |
| Placed Student | Student with at least one Selected application |
| Placement Rate | Placed students / total students |
| Company Selection Rate | Selected applications / total applications |

The pipeline also produces department rankings, top-N company reports, monthly trends, student profiles, and data-quality summaries.

---

## ðŸ§ª Run Unit Tests

```bash
python -m unittest test_cleaning -v
```

The test suite validates reusable data-cleaning functions.

---

## ðŸ“‚ Generated Outputs

- **CSV reports:** `output/csv/`
- **Enriched Parquet dataset:** `output/parquet/applications_enriched/`
- **Partitioning:** Department-wise Parquet partitions.
- **Validation notes:** `VALIDATION_NOTES.md`
- **Viva preparation:** `VIVA_QA.md`

---

## ðŸŽ¯ Learning Outcomes

- Building an end-to-end data engineering pipeline.
- Processing structured datasets using Apache Spark.
- Applying distributed joins, aggregations, and window functions.
- Writing analytical queries using Spark SQL.
- Designing interactive analytics dashboards.
- Validating data quality and testing transformation logic.
- Storing analytics outputs in CSV and partitioned Parquet formats.

---

## ðŸ‘©â€ðŸ’» Author

**Thanuja Apuri**

- GitHub: [thanuja1906](https://github.com/thanuja1906)
- LinkedIn: [thanuja-apuri](https://www.linkedin.com/in/thanuja-apuri/)

---

*Placement & Recruitment Analytics â€” PySpark Data Engineering Project*
'@ | Set-Content -Path README.md -Encoding UTF8

