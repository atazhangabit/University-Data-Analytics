# University Data Analytics System

Final Practical Project №11–18: data processing, analysis and visualization of a university database with Python.

## Team

| Member | Role |
|---|---|
| Gabit Atazhan | Data Analyst: Python, Pandas, data analysis |
| Kuanyshkali Nurmuhammed | Data Visualization Specialist: charts and dashboard |
| Amanzhan Elnazar | Data Processing Specialist: ETL, machine learning, data security |

## Project stages

1. **Python and Pandas:** loading 9 tables from `University_Database.xlsx`
2. **Data analysis:** 30 students, 75 grades, average grade 81.9, comparison of 15 groups
3. **Visualization:** charts and a dashboard (Matplotlib)
4. **ETL:** cleaning and saving the data to a new Excel file and an SQLite database
5. **New data processing:** adding new grades and comparing results before and after
6. **Machine learning:** Decision Tree classifier (Scikit-learn), 81% accuracy on test data
7. **Data security:** anonymized dataset without personal information

![Dashboard](dashboard/Dashboard.png)

## Repository structure

| Folder | Files |
|---|---|
| `notebook/` | `University_Data_Analytics.ipynb`: Google Colab notebook |
| `data/` | `University_Database.xlsx` (original), `University_Processed.xlsx` (cleaned), `university_processed.db` (SQLite), `University_Anonymized.xlsx` |
| `dashboard/` | `Dashboard.png` |
| `presentation/` | `University_Data_Analytics_Presentation.pptx` |

## How to run

1. Open the notebook in [Google Colab](https://colab.research.google.com) (File → Upload notebook).
2. Upload `data/University_Database.xlsx` to the Files panel.
3. Runtime → Run all.

## Tools

Python, Pandas, Matplotlib, SQLite, Scikit-learn, Google Colab, Microsoft Excel.

All personal data in the database is fictional sample data created for the course.
