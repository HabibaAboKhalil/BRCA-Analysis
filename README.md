# Breast Cancer (BRCA) — Survival Analysis and Prediction

Analysis of a clinical and protein-expression breast cancer dataset: cleaning in SQL Server, exploratory analysis in Python, statistical analysis in R, and a machine-learning model that predicts patient status (Alive / Dead), served through a Dash web app.

## The dataset

Clinical records combined with protein expression levels for patients diagnosed with breast cancer. Columns include:

- **Patient**: `Patient_ID`, `Age`, `Gender`
- **Proteins**: `Protein1`–`Protein4`
- **Tumour**: `Tumour_Stage`, `Tumor_Stage_Numeric`, `Histology`
- **Receptors**: `ER status`, `PR status`, `HER2 status`
- **Treatment and follow-up**: `Surgery_type`, `Date_of_Surgery`, `Date_of_Last_Visit`, `Year_of_Surgery`
- **Outcome**: `Patient_Status` (Alive / Dead)

The dataset description and the full write-up of the findings are in the original write-up at the top of this repository: [`README .md`](README%20.md).

## Repository layout

```
Breast Cancer Project/     SQL Server cleaning script and the cleaned CSV
EDA/                       Python notebook: exploratory data analysis
R_Analysis/                R Markdown analysis (ggplot2, plotly)
Data_App/
  EDA_Dash/                EDA dashboard, survival-prediction app, insights
  Actual_Analysis/         Additional analysis dashboard
```

## Pipeline

1. **Cleaning (SQL Server)** — `Breast Cancer Project/Cleaning_Query.sql`. Blank protein values are converted to `NULL`, columns are typed, and the cleaned table is exported to `Cleaned_BRCA.csv`.
2. **EDA (Python)** — `EDA/BRCA.ipynb`. Distributions, survival by stage, surgery type, histology and receptor status.
3. **Statistical analysis (R)** — `R_Analysis/BRCA_R.Rmd`.
4. **Prediction (Python)** — `Data_App/EDA_Dash/Survival_prediction.py`. Categorical features are label-encoded, the training set is balanced with **SMOTE**, and an **XGBoost** classifier predicts patient status. The trained model is wrapped in a Dash app where you enter age, gender, protein levels and receptor status and get a prediction.
5. **Dashboard** — an interactive Tableau overview: [public.tableau.com — BRCA Overview](https://public.tableau.com/views/EDA_17292043076160/Overview)

## What the data showed

- Most patients were diagnosed at **Stage II**, which points to the value of earlier screening.
- **Lumpectomy** had the highest survival rate of the surgery types in the data; **modified radical mastectomy** the lowest.
- Around **77%** of patients survived and about **20%** died.
- Survival drops as the tumour stage at surgery rises.
- Protein pairs show linear relationships, and some histology types cluster around particular protein levels.

## Running it

```bash
pip install pandas numpy scikit-learn imbalanced-learn xgboost dash dash-bootstrap-components
```

- **Survival app**: from the repository root, `python Data_App/EDA_Dash/Survival_prediction.py`, then open `http://127.0.0.1:8050`.
- **EDA dashboard**: `cd Data_App/EDA_Dash` then `python EDA.py`.
- **Notebooks**: open `EDA/BRCA.ipynb` in Jupyter or Colab.
- **SQL**: run `Cleaning_Query.sql` in SQL Server Management Studio. The file paths inside it (`E:\Projects\...`) are from the original machine — update them to your own.

## Team

This was a five-person project:

- A'laa Amin Abdulaziz Elgezery
- Diab Saeed Fathi
- Eslam Saad Gomaa Mohammed
- Habiba Abo Khalil Hadaad
- Norhan Sameh Ali Abo sharifa
