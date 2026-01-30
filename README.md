# Task 1 – Excel Data Cleaning (HR Analytics Dataset)  
**Elevates Lab | Data Analyst Internship**

## 📌 Objective
The objective of this task is to perform data cleaning and formatting on an HR Analytics dataset using Excel, identify data quality issues, and prepare a clean dataset ready for further analysis and decision-making.

---

## 📊 Dataset Used
**HR Analytics Dataset (Employee Attrition Data)**  

The dataset contains employee-related information such as:
- Age
- Gender
- Department
- Job Role
- Monthly Income
- Years at Company
- Attrition status

The dataset includes common real-world data issues such as missing values, inconsistent text formats, and mixed data types.

---

## 🛠 Tools Used
- Microsoft Excel  
(Free alternatives: Google Sheets, LibreOffice Calc)

---

## 🔧 Steps Performed

1. Opened the raw HR Analytics CSV file in Excel and saved it as `Raw_Data.xlsx`.
2. Froze the header row and applied filters to all columns for easy data exploration.
3. Identified missing values using Excel filters and highlighted them for review.
4. Created a backup sheet before checking for duplicate records.
5. Checked for duplicate employee records using key columns such as `EmployeeID`.  
   - No exact duplicate records were found.
6. Standardized text fields using Excel functions like `TRIM`, `UPPER`, and `PROPER`.
7. Validated and corrected data types:
   - Numeric fields (Age, Income, Years at Company)
   - Categorical fields (Department, Job Role, Attrition)
   - Date-related fields where applicable
8. Created a separate `Cleaned_Data` sheet to store only the cleaned and validated data.
9. Added a `Data_Quality_Notes` column to document observations such as missing values and inconsistencies.
10. Saved the final cleaned dataset in both Excel and CSV formats.

---

## 📁 Deliverables
- `Raw_Data.xlsx`
- `Cleaned_dataset.xlsx`
- `cleaned_dataset.csv`
- `README.md`

---

## 🧠 Key Learnings
- Handling missing HR data responsibly
- Importance of maintaining raw vs cleaned datasets
- Identifying and documenting data quality issues
- Preparing HR data for analytics and reporting
- Following a professional data cleaning workflow

---

## ✅ Outcome
A clean and structured HR Analytics dataset was produced, making it suitable for further analysis such as employee attrition analysis, workforce trends, and HR decision support.
