# Data Mining Project — Diabetes Prediction

A concise overview of the analysis and how to run it.

Contents
- `phase1.ipynb` — the single notebook for this project (EDA, cleaning, modeling, evaluation)
- `Dataset of Diabetes .csv` — raw dataset used by the notebook
- `refs/` — folder for short references, notes, and citations

Project structure
```
data_mining_project/
├─ phase1.ipynb
├─ Dataset of Diabetes .csv
├─ refs/
	└─ README.md   # short references and notes
```

Setup
- Python 3.8+ recommended.
- Install dependencies from the workspace root:

```powershell
pip install -r requirements.txt
```

How to run
1. Open this folder in VS Code or Jupyter Lab/Notebook.
2. Start Jupyter and open `phase1.ipynb`.
3. Run cells top-to-bottom. Ensure `Dataset of Diabetes .csv` is present in this folder.

## Dataset feature definitions

| Feature       | Type                         | Meaning / Medical Definition                                                                 | Why it matters for diabetes                                                                 |
|---------------|------------------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| ID            | Identifier                   | Row / patient index                                                                          | Not useful for ML — drop before training                                                      |
| No_Pation     | Identifier                   | Patient number (misspelled “No. Patient”)                                                   | Same as ID — drop or rename before training                                                  |
| Gender        | Categorical (Male/Female)    | Biological sex                                                                               | Males and females have different metabolic risks                                             |
| AGE           | Numerical (years)            | Age of patient                                                                               | Diabetes risk increases with age                                                              |
| Urea          | Numerical (mg/dL)            | Blood urea level — kidney function marker                                                    | Diabetes can damage kidneys — elevated levels are common                                      |
| Cr (Creatinine) | Numerical (mg/dL)          | Creatinine in blood — kidney function marker                                                 | High values indicate kidney impairment, common in diabetics                                   |
| HbA1c         | Numerical (%)                | Glycated hemoglobin — 3-month average blood sugar                                            | Gold-standard diagnostic marker (>=6.5% typically indicates diabetes)                         |
| Chol          | Numerical (mg/dL)            | Total cholesterol level                                                                      | Diabetics often have high cholesterol — increases cardiovascular risk                          |
| TG (Triglycerides) | Numerical (mg/dL)       | Blood triglyceride level                                                                     | High TG is strongly linked to metabolic syndrome and type-2 diabetes                          |
| HDL           | Numerical (mg/dL)            | "Good" cholesterol                                                                         | Low HDL increases diabetes and heart disease risk                                             |
| LDL           | Numerical (mg/dL)            | "Bad" cholesterol                                                                          | High LDL is associated with insulin resistance and cardiovascular risk                        |
| VLDL          | Numerical (mg/dL)            | Very-low-density lipoprotein                                                                 | A type of lipoprotein that increases in metabolic disorders                                   |
| BMI           | Numerical (kg/m²)            | Body Mass Index (weight status)                                                              | Overweight/obesity is a strong predictor of diabetes                                          |
| CLASS         | Target label                 | Diabetes status (Y = Diabetic, N = Non-Diabetic, P = Pre-Diabetic)                           | Target variable to predict (classify diabetes status)                                        |
