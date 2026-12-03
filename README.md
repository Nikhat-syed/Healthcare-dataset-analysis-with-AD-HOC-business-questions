# Healthcare-dataset-analysis-with-AD-HOC-business-questions
# 🏥 Healthcare Data Analytics Project

## 📌 Project Overview

The **Healthcare Data Analytics Project** focuses on analyzing patient healthcare records to identify meaningful patterns and insights related to medical conditions, patient demographics, hospital admissions, treatment costs, insurance providers, and healthcare services.

The project uses Python and data analysis libraries to clean, transform, explore, and visualize healthcare data. It aims to convert raw healthcare records into meaningful insights that can help understand patient trends, treatment costs, and hospital resource utilization.

This project demonstrates practical skills in **Data Cleaning, Exploratory Data Analysis (EDA), Data Visualization, Python Programming, and Business Data Analysis**.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Analyze patient demographics, including age and gender distribution.
- Identify the most common medical conditions among patients.
- Understand monthly trends in average treatment billing.
- Explore the relationship between patient age and healthcare expenses.
- Identify insurance providers covering the highest number of patients.
- Analyze emergency admissions to understand potential resource requirements.
- Identify patients with unusually high billing amounts.
- Examine emergency admissions with abnormal test results.

---

## 📂 Dataset Information

The project uses a healthcare dataset containing **55,500 patient records** and 15 original columns.

### Dataset Attributes

| Column Name | Description |
|---|---|
| Name | Patient's name |
| Age | Patient's age |
| Gender | Patient's gender |
| Blood Type | Patient's blood group |
| Medical Condition | Medical condition diagnosed |
| Date of Admission | Patient admission date |
| Doctor | Name of the treating doctor |
| Hospital | Hospital where the patient was admitted |
| Insurance Provider | Patient's insurance provider |
| Billing Amount | Total treatment billing amount |
| Room Number | Assigned hospital room number |
| Admission Type | Type of admission (Emergency, Urgent, or Elective) |
| Discharge Date | Patient discharge date |
| Medication | Medication prescribed |
| Test Results | Medical test result status |

**Original dataset size:** 55,500 rows × 15 columns.

**Cleaned dataset size:** 54,966 rows × 16 columns.

---

## 🛠️ Technologies and Libraries Used

### Programming Language
- Python

### Libraries

- **Pandas:** Data manipulation, cleaning, and analysis.
- **NumPy:** Numerical operations and calculations.
- **Matplotlib:** Data visualization and graphical representation.

### Development Environment
- Jupyter Notebook

---

## 🧹 Data Cleaning and Preprocessing

Before performing the analysis, the dataset was cleaned and prepared to improve data quality and consistency.

The following operations were performed:

1. **Duplicate Removal:** Identified and removed 534 duplicate records.
2. **Name Standardization:** Removed unnecessary spaces and converted patient names into title case.
3. **Missing Value Analysis:** Checked the dataset for missing values.
4. **Billing Amount Correction:** Identified negative billing amounts and replaced them with the mean billing amount.
5. **Date Conversion:** Converted admission and discharge dates into appropriate datetime formats.
6. **Feature Engineering:** Created a new column called `Length_of_stay` to calculate the duration of each patient's hospital stay.
7. **Month Extraction:** Created an `Admission_month` column to support monthly trend analysis.

After preprocessing, the cleaned dataset contained **54,966 records and 16 columns**.

---

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the structure, distribution, and patterns within the healthcare dataset.

The analysis included:
- Statistical summaries of numerical columns.
- Patient age distribution.
- Medical condition frequency analysis.
- Insurance provider distribution.
- Monthly treatment billing analysis.
- Relationship between age and billing amount.
- Emergency admission analysis.

---

## 🔍 Business Questions and Key Findings

### 1. Which medical condition is most prevalent among patients?

The frequency of each medical condition was analyzed to identify the most common health conditions.

| Medical Condition | Patient Count |
|---|---:|
| Arthritis | 9,218 |
| Diabetes | 9,216 |
| Hypertension | 9,151 |
| Obesity | 9,146 |
| Cancer | 9,140 |
| Asthma | 9,095 |

**Finding:** Arthritis is the most frequently recorded medical condition, with 9,218 patients.

### 2. What is the age distribution of patients?

Patient ages were analyzed to understand the demographic distribution.

**Key Findings:**
- Average patient age: approximately 51.54 years.
- Minimum patient age: 13 years.
- Maximum patient age: 89 years.

**Finding:** The dataset includes patients across a wide age range, with an average age of approximately 51.54 years.

### 3. What is the monthly trend in average treatment billing?

Admission dates and billing amounts were analyzed to understand how average treatment costs vary over time.

**Key Findings:**
- The dataset covers admissions from May 2019 to May 2024.
- Monthly average billing was calculated across 61 monthly periods.

**Finding:** Monthly billing analysis helps identify variations in healthcare expenses over time.

### 4. What is the relationship between patient age and treatment cost?

Patient age and billing amounts were analyzed to explore differences in treatment expenses across age groups.

**Key Findings:**
- Average billing amount across patients: approximately 25,594.54.
- Average billing amount for senior patients (age 60 and above): approximately 25,563.59.

**Finding:** The average billing amount for senior patients is slightly lower than the overall average in this dataset.

### 5. Which insurance provider covers the highest number of patients?

The number of patients associated with each insurance provider was calculated.

| Insurance Provider | Patient Count |
|---|---:|
| Cigna | 11,139 |
| Medicare | 11,039 |
| UnitedHealthcare | 11,014 |
| Blue Cross | 10,952 |
| Aetna | 10,822 |

**Finding:** Cigna covers the highest number of patients, with 11,139 records.

---

## 📈 Additional Analysis

In addition to the main business questions, three additional analyses were performed.

### 1. Emergency Admissions by Month

Emergency admission records were grouped by month to understand monthly admission patterns.

| Month | Emergency Admissions |
|---|---:|
| January | 1,547 |
| February | 1,452 |
| March | 1,528 |
| April | 1,473 |
| May | 1,533 |
| June | 1,483 |
| July | 1,573 |
| August | 1,533 |
| September | 1,500 |
| October | 1,490 |
| November | 1,462 |
| December | 1,528 |

**Finding:** July recorded the highest number of emergency admissions, with 1,573 records. February recorded the lowest, with 1,452 records.

*Note: These figures combine records across all years by calendar month.*

### 2. High Billing Patients

Patients with billing amounts greater than the 90th percentile were identified.

**Finding:** 5,497 patients were included in the high-billing group.

This analysis helps identify unusually high treatment expenses for further investigation.

### 3. Emergency Admissions with Abnormal Test Results

Patients whose admission type was Emergency and whose test results were Abnormal were identified.

**Finding:** 6,038 records matched both conditions.

This analysis highlights cases that may require closer clinical review.

---

## 💡 Key Insights and Business Value

The analysis provides the following insights:

- Arthritis is the most frequently recorded medical condition.
- The average patient age is approximately 51.54 years.
- Average billing across the dataset is approximately 25,594.54.
- Cigna has the highest patient count among the listed insurance providers.
- July has the highest emergency admission count in the month-of-year analysis.
- A high-billing group of 5,497 patients was identified.
- 6,038 records involved both emergency admission and abnormal test results.

### Potential Business Applications

These insights can support:

- Healthcare cost monitoring.
- Hospital resource and capacity planning.
- Patient demographic analysis.
- Insurance coverage analysis.
- Identification of unusual billing patterns.
- Further investigation of emergency cases.

---

## 📁 Project Structure

```text
Healthcare-Data-Analytics/
│
├── healthcare_dataset.csv
│
├── healthcare_analysis.ipynb
│
├── README.md
│
└── outputs/
    └── charts and analysis results
```

*Update the notebook and folder names in this structure to match your actual GitHub repository.*

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Healthcare-Data-Analytics.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Healthcare-Data-Analytics
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Open the healthcare analysis notebook and execute the cells sequentially to reproduce the analysis.

Make sure the CSV dataset is available in the correct directory.

---

## 📌 Future Enhancements

The project can be extended with the following improvements:

- Develop an interactive healthcare dashboard using Power BI or Tableau.
- Perform advanced statistical analysis on healthcare costs.
- Build machine learning models to predict patient billing amounts.
- Analyze patient admission trends using time-series techniques.
- Develop patient risk classification models.
- Integrate SQL databases for efficient healthcare data management.
- Create an interactive web application using Streamlit.

---

## ⚠️ Limitations

- The analysis is based on the available dataset and its recorded attributes.
- Replacing negative billing values with the mean may affect the distribution of billing amounts.
- The dataset does not establish causal relationships between patient characteristics and treatment costs.
- Emergency admission patterns should not be interpreted as clinical risk predictions.
- The results are exploratory and should not be used as a substitute for professional medical judgment.

---

## 🏁 Conclusion

The Healthcare Data Analytics project demonstrates how Python-based data analysis can be used to extract useful insights from healthcare records.

Through data cleaning, preprocessing, exploratory data analysis, and visualization, the project identifies patterns in medical conditions, patient demographics, treatment costs, insurance coverage, and emergency admissions.

The project provides practical experience in working with real-world structured datasets and demonstrates the importance of data-driven analysis in understanding healthcare operations.

---

## 👩‍💻 Author

**SAMEENA NIKHAT**

Data Analytics | Python | Exploratory Data Analysis | Data Visualization

GitHub: https://github.com/Nikhat-syed

⭐ If you find this project useful, feel free to star the repository!
