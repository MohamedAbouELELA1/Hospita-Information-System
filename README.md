# Hospital Information System (HIS)

## Project Overview
A data analysis and machine learning project focused on analyzing hospital operations, extracting insights, and supporting data-driven decisions.

## Project Components

### 1. Data Analysis
Exploratory Data Analysis (EDA) across:
- Patient Analysis
- Doctor Analysis
- Department Analysis
- Appointment Analysis
- Overall Hospital Analysis

### 2. Power BI Dashboard
An interactive dashboard for visualizing hospital data and monitoring key performance indicators (KPIs).

### 3. Machine Learning
Developed predictive models to forecast:
- Number of Patients in the Next Period.
- Number of Appointments in the Next Period.

## Tools & Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Jupyter Notebook, and Power BI.

## Project Structure

```text
HIS/
├── notebooks/
│   ├── appointment_analysis.ipynb
│   ├── department_analysis.ipynb
│   ├── doctor_analysis.ipynb
│   ├── patient_analysis.ipynb
│   ├── hospital_overall_analysis.ipynb
│   └── machine_learning.ipynb
│
├── Power_bi/
│   └── Hospital_dashboard.pbix
│
├── hospital_model.pkl
├── model_columns.pkl
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

1. Clone the repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebooks using Jupyter Notebook or VS Code.
4. Open the Power BI dashboard using Power BI Desktop.

## Note
This project uses sample/demo data and does not contain real patient records.