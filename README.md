📊 HR Employee Attrition Analysis

-------------------------
Project Overview
-------------------------
-> This project analyzes employee attrition patterns using HR data to identify key drivers of workforce turnover.
-> The goal is to provide data-driven insights that help HR teams improve retention strategies and workforce planning.
-> The analysis was performed using SQL Server for data preparation and querying and Python (Pandas, Matplotlib) for analytical insights and visualizations.

-------------------------
>> Business Objectives
-------------------------
The key objectives of this project are:

--> To calculate the overall employee attrition rate
--> To identify departments with higher attrition
--> To analyze attrition based on tenure, age, gender, and location
--> To understand the primary reasons for employee termination
--> To analyze attrition trends over time

-----------------------
>> Dataset Description
-----------------------
The dataset contains HR records with the following key attributes:

* Employee ID
* Department
* Age and Length of Service
* Employee Status (Active / Terminated)
* Termination Date and Reason
* Yearly employee snapshots

--> Since the data contains multiple yearly records per employee, only the latest record per employee was used for accurate attrition analysis.

-----------------------
>> Tools & Technologies
-----------------------
* SQL Server – Data cleaning, transformation, and analysis
* Python – Pandas, Matplotlib

>> Data cleaning & preparation(SQL)
Clean View Creation
----------------------
Create View vw_employee_attrition_clean as 
Select
  EmployeeID,
  TRY_CONVERT(DATETIME2, recorddate_key) as record_date,
  TRY_CONVERT(DATE, birthdate_key) as birth_date,
  TRY_CONVERT(DATE, orighiredate_key) as hire_date,
  CASE
    WHEN TRY_CONVERT(DATE, terminationdate_key) ='1900-01-01' THEN NULL
    Else TRY_CONVERT(DATE, terminationdate_key)
    END as termination_date,
  age,
  length_of_service,
  city_name,
  department_name,
  job_title,
  store_name,
  gender_short,
  gender_full,
  termreason_desc,
  termtype_desc,
  STATUS_YEAR,
  STATUS,
  BUSINESS_UNIT
  FROM employee_attrition;
---------------------------
Latest employee snapshot view
---------------------------
CREATE VIEW vw_employee_latest AS
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY EmployeeID
               ORDER BY record_date DESC
           ) AS rn
    FROM vw_employee_attrition_clean
) t
WHERE rn = 1;
>> Ensures one row per employee and avoid double counting
---------------------------
>> Key Analysis & Queries
>> SQL queries
--------------------------
Q1. Overall Attrition Rate
---------------------------
>> SELECT
    COUNT(*) AS total_employees,
    SUM(CASE WHEN Status = 'Terminated' then 1 else 0 End) as terminated_employees,
    ROUND(
        SUM(CASE WHEN STATUS = 'TERMINATED' THEN 1 ELSE 0 END) * 100.0
        / COUNT(*),
    2) AS attrition_rate_percentage
FROM vw_employee_latest;
----------------------------
Q2. Department-wise Attrition
----------------------------
SELECT
    department_name,
    COUNT(*) AS total_employees,
    SUM(CASE WHEN STATUS = 'TERMINATED' THEN 1 ELSE 0 END) AS terminated_employees,
    ROUND(
        SUM(CASE WHEN STATUS = 'TERMINATED' THEN 1 ELSE 0 END) * 100.0
        / COUNT(*),
    2) AS attrition_rate_percentage
FROM vw_employee_latest
GROUP BY department_name
HAVING COUNT(*) >= 30
ORDER BY attrition_rate_percentage DESC;
------------------------------
--> Python Analysis
Q3. Attrition by tenure
-----------------------------
import pandas as pd
import matplotlib.pyplot as plt
df = pd.read_csv("vw_employee_latest.csv")
bins = [0, 1, 3, 5, 10, 50]
labels = ['0-1 yrs', '1-3 yrs', '3-5 yrs', '5-10 yrs', '10+ yrs']
df['tenure_group'] = pd.cut(df['length_of_service'], bins=bins, labels=labels)
tenure_attrition = (
    df.groupby('tenure_group')
      .apply(lambda x: (x['status'] == 'TERMINATED').mean() * 100)
      .reset_index(name='attrition_rate_percentage')
)
plt.bar(tenure_attrition['tenure_group'],
        tenure_attrition['attrition_rate_percentage'])
plt.title("Attrition Rate by Employee Tenure")
plt.xlabel("Tenure Group")
plt.ylabel("Attrition Rate (%)")
plt.show()
-------------------------------
Q4. Attrition by age & Gender
-------------------------------
age_bins = [18, 25, 35, 45, 55, 65, 100]
age_labels = ['18-25', '26-35', '36-45', '46-55', '56-65', '65+']
df['age_group'] = pd.cut(df['age'], bins=age_bins, labels=age_labels)
age_attrition = (
    df.groupby('age_group')
      .apply(lambda x: (x['status'] == 'TERMINATED').mean() * 100)
      .reset_index(name='attrition_rate_percentage')
)
---------------------------------
Q5. Termination Reasons
---------------------------------
terminated_df = df[df['status'] == 'TERMINATED']
reason_counts = (
    terminated_df['termreason_desc']
    .value_counts()
    .reset_index()
)
reason_counts.columns = ['termination_reason', 'count']
-----------------------------------
Q6. Attrition Trend Overtime
-------------------------------
yearly_attrition = (
    df[df['status'] == 'TERMINATED']
    .groupby('status_year')
    .size()
    .reset_index(name='terminated_employees')
)
plt.plot(yearly_attrition['status_year'],
         yearly_attrition['terminated_employees'],
         marker='o')
plt.title("Employee Attrition Over Time")
plt.xlabel("Year")
plt.ylabel("Number of Terminated Employees")
plt.grid(True)
plt.show()
-----------------------------  
>> Key Insights
-----------------------------
* Overall attrition rate is 23.55%
* Early-tenure employees are at the highest risk of attrition
* Certain operational departments experience higher turnover
* Attrition is primarily voluntary, indicating retention challenges
* Attrition trends vary over time due to organizational or external factors
----------------------------
--> Recommendations
----------------------------
* Strengthen onboarding and early employee engagement
* Focus retention strategies on high-attrition departments
* Conduct structured exit interviews
* Monitor attrition trends periodically
