Predicting Amputation Outcomes in Diabetic Foot Disease
An Exploratory Analysis of Vascular Status and Comorbidities

DATA 698 — M.S. Data Science Capstone | CUNY School of Professional Studies
Researcher: Woodelyne Durosier | November 2026

Overview
This repository documents the Python analysis for an exploratory study of recorded lower-extremity amputation outcomes among individuals with diabetic foot disease. The research evaluates whether adding vascular, neurologic, and foot-specific characteristics improves internal classification performance compared with a model using demographic and metabolic variables.
Central takeaway: Exceptionally high cross-validation scores are not sufficient to establish clinical validity. Predictor coding, patient-level independence, measurement timing, and independent external validation must be addressed before a model could support clinical decisions.
Research only: The models in this repository are exploratory. They are not validated for diagnosis, patient triage, treatment decisions, or individual risk prediction.

Dataset
The analysis uses a publicly available dataset associated with Ghabisha et al. (2026), available through Mendeley Data (Version 2).
Dataset characteristic	Value
Rows in analyzed source spreadsheet	330
Original source columns	38
Rows with missing amputation outcome excluded	10
Outcome-complete observations analyzed	320
Recorded amputation observations	183 (57.19%)
Recorded non-amputation observations	137 (42.81%)
Distinct recorded predictor profiles	134
Candidate predictors used for profile grouping	29
The 320 observations must not be assumed to represent 320 independent patients. Repeated combinations of recorded predictor values were found, and unique patient identifiers were not available for verification.
The dataset's source variable names and category labels are retained or documented during preprocessing. CRF refers to the recorded chronic renal failure indicator, not a measured CKD stage.

Research questions
1.	What recorded clinical characteristics are associated with amputation outcomes?
2.	Does adding vascular and neurologic indicators improve internal classification performance?
3.	Do additional foot-specific variables provide further predictive information?
4.	What do renal disease, educational attainment, and repeated predictor profiles reveal about interpretation and data quality?

Analysis workflow
1.	Data preparation: Inspect source columns, encode the binary amputation outcome, and exclude records without an outcome.
2.	Data audit: Assess missingness, repeated predictor profiles, inconsistent source fields, and possible outcome-related information leakage.
3.	Exploratory analysis: Summarize age, HbA1c, diabetes duration, categorical variables, education, CRF, and recorded procedure level.
4.	Statistical comparisons: Apply Welch t-tests, Mann–Whitney U tests, chi-square/Fisher tests, Cramér's V, effect sizes, and Benjamini–Hochberg false-discovery-rate adjustment.
5.	Predictive modeling: Compare logistic regression and Random Forest across three progressively expanded predictor sets.
6.	Model evaluation: Use five-fold StratifiedGroupKFold grouped by identical recorded predictor profiles; report fold-average ROC-AUC and classification metrics plus pooled out-of-fold ROC curves/confusion matrices.
7.	Supplementary analyses: Describe CRF and education patterns by amputation level, and evaluate CRF as a separate baseline-model extension.

Model specifications
Model	Predictor group
Model 1: Baseline	Age, sex, HbA1c, diabetes duration
Model 2: Vascular/neurologic	Model 1 + neuropathy, vasculopathy, palpable pedal pulses
Model 3: Foot-specific	Model 2 + ulcer probing to bone, ulcer site, number of ulcers, foot deformity
Each predictor group was evaluated with logistic regression and Random Forest. The primary model comparison does not include CRF; a separate analysis considers baseline + CRF.

Selected results
The following are mean ROC-AUC values across the five cross-validation folds, not pooled out-of-fold AUC values.
Model	Mean cross-validation ROC-AUC	Mean accuracy
Logistic regression 1	0.9855	0.9537
Logistic regression 2	0.9960	0.9785
Logistic regression 3	1.0000	0.9815
Random Forest 1	0.9893	0.9724
Random Forest 2	1.0000	0.9815
Random Forest 3	1.0000	0.9815

Additional descriptive findings:
•	CRF was recorded in 87 of 96 major-amputation observations (90.6%); no toe-amputation observations were classified CRF-positive.
•	Among major-amputation observations, 66 of 96 were in the recorded illiterate education category.
•	Several variables displayed clinically counterintuitive outcome associations, and the dataset contained repeated predictor profiles.

These findings are sample-specific associations and do not show causation or validated future risk prediction.
Notebook and reproducibility

The actual analysis file in this repository is [DATA_698_Research.ipynb](DATA_698_Research.ipynb), a Google Colab/Jupyter notebook containing 29 code cells. It is an ordered workflow: later cells reuse variables, pipelines, cross-validation folds, and results created in earlier cells.

Required input
The first notebook cell loads DATA698_Original_Dataset_Audit.xlsx, specifically the worksheet Outcome Complete Data:
file_path = "DATA698_Original_Dataset_Audit.xlsx"
df = pd.read_excel(file_path, sheet_name="Outcome Complete Data")
Important: This is the prepared audit workbook, not the raw downloadable Mendeley spreadsheet. The raw source alone is not a drop-in replacement for the notebook input. Prepare the equivalent outcome-complete worksheet from the cited source, or use the separately prepared audit workbook if its sharing terms permit. Do not publish patient-identifiable data; review the dataset license before redistributing either workbook.

Run in Google Colab
1.	Open DATA_698_Research.ipynb in Google Colab.
2.	Make the prepared DATA698_Original_Dataset_Audit.xlsx available in the Colab working directory, or change the file_path in the first cell to its actual location.
3.	Install any missing dependencies, then select Runtime → Run all. The notebook assumes cells run top to bottom in the same Python session.
4.	Verify the printed analytical sample is 320 observations, with 183 amputation and 137 no-amputation labels, and confirm the reported distinct-profile count before interpreting outputs.
5.	Inspect exported tables and figures. Some image/CSV exports use paths under /content/, which is Colab-specific; adjust these paths for a local Jupyter installation.

Install the packages directly imported by the notebook:
python -m pip install pandas numpy scipy statsmodels scikit-learn matplotlib openpyxl
xlrd may additionally be useful for reading legacy .xls files during preparation of the source workbook, but the notebook itself loads an .xlsx file. Package versions have not been pinned or independently tested here.
What the notebook contains

Notebook order	Analysis
Cells 1–4	Data loading/encoding, descriptive statistics, outcome bar chart, continuous-variable boxplots
Cells 5–8	Welch and Mann–Whitney tests, distinct-profile sensitivity table, categorical tests with FDR adjustment
Cells 9–12	Contingency tables, outcome-order audit, repeated-profile audit, group-aware fold creation
Cells 13–18	Education and severity, logistic regression Models 1–3, coefficient inspection, Random Forest comparison
Cells 19–23	CRF associations, baseline-plus-CRF model, CRF severity, education–CRF cross-tabulations
Cells 24–29	Final outcome, education, CRF, and model-comparison charts, including stacked bar charts
Cell numbers above are one-based, following their order in the notebook.
The notebook uses dataset spellings such as Outcomef values amputaion / no amputaion, and procedure column manegment. These are source labels, not recommended clinical terminology. They are preserved in code to match the input workbook.

Execution status: This README was aligned against the notebook's source code. It does not assert that a fresh, clean-kernel run was successfully completed against the input workbook.
Repository organization
Recommended minimal GitHub repository structure:
.
├── README.md
└── DATA_698_Research.ipynb
The prepared input workbook is required to execute the notebook but need not be hosted publicly. Optional figures or paper files may be added in separate folders. No standalone .py script is implied by the uploaded notebook.
Data sharing: Do not commit any identifiable patient information. Review the dataset's redistribution terms before adding the original or cleaned spreadsheet to GitHub. Linking to the source DOI may be preferable to republishing the data.

Limitations
•	The 320 outcome-complete observations contain only 134 distinct predictor profiles, so patient-level independence is unverified.
•	Some variables show unexpectedly strong or clinically counterintuitive relationships with outcomes, raising coding and dataset-provenance concerns.
•	Predictor measurement times relative to the amputation outcome were not established; outcome-related leakage cannot be excluded.
•	Grouped cross-validation prevents exact-profile overlap between training and validation folds, but does not resolve all dependence or data-validity concerns.
•	There was no independent external validation or calibration assessment. Model comparisons are descriptive rather than formal paired-significance tests.

Citation
Ghabisha, S., Ahmed, F., Alyhari, Q., & Al-Wageeh, S. (2026). Development and validation of a machine learning-based risk prediction model for limb amputation in patients with diabetic foot complications: A retrospective cohort study (Version 2) [Data set]. Mendeley Data. https://doi.org/10.17632/mpw7prdhpr.2

Acknowledgment
Developed as part of the DATA 698 final capstone research project at CUNY School of Professional Studies. AI assistance was used for coding support, editing, and documentation; the researcher remains responsible for verifying analyses, interpretation, and source attribution.

