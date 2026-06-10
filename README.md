# Excel Salary Dashboard

![Salary Dashboard](/Images/1_Salary_Dashboard_Final_Dashboard.gif)

## Introduction

As someone actively pursuing data analyst roles, I built this dashboard to explore salary trends across data-related job titles — and to answer a question that matters to me personally: what should I expect to earn, and how does location affect that?

The dataset contains real-world data science job information from 2023, covering job titles, salaries, locations, and required skills. The goal was to turn that raw data into something genuinely useful for anyone navigating the data job market.

### Dashboard File
The final dashboard is in [Salary_Dashboard.xlsx](Salary_Dashboard.xlsx).

### Excel Skills Used

- **📉 Charts**
- **🧮 Formulas and Functions**
- **❎ Data Validation**

### Dataset

The dataset contains real-world data science job postings from 2023, including:

- **👨‍💼 Job titles**
- **💰 Salaries**
- **📍 Locations**
- **🛠️ Skills**

Note: The majority of job postings in this dataset are from the United States, which influences the salary distributions shown. Non-US figures are based on smaller sample sizes and should be interpreted with that in mind.

## Dashboard Build

### 📉 Charts

#### 📊 Median Salaries by Job Title — Bar Chart

<img src="Images/1_Salary_Dashboard_Chart1.png" width="850" height="550" alt="Salary Dashboard Chart1">

- 🛠️ **Excel Features:** Horizontal bar chart with formatted salary values and optimised layout.
- 🎨 **Design Choice:** Horizontal orientation makes job title labels readable without rotation or truncation.
- 📉 **Data Organisation:** Job titles sorted by descending median salary for immediate readability.
- 💡 **Insight:** Senior and engineering roles consistently command higher salaries than analyst-level positions — a useful benchmark for planning career progression.

#### 🗺️ Median Salaries by Country — Map Chart

![Country Map](/Images/1_Salary_Dashboard_Country_Map.gif)

- 🛠️ **Excel Features:** Excel's built-in map chart to visualise salary data geographically.
- 🎨 **Design Choice:** Colour-coded regions allow instant visual comparison of salary levels across countries.
- 📊 **Data Representation:** Each country is plotted with its median annual salary where data is available.
- 💡 **Insight:** Geographic salary disparities are significant — the map makes it easy to identify high and low salary regions at a glance.

### 🧮 Formulas and Functions

#### 💰 Median Salary by Job Title

```
=MEDIAN(
IF(
    (jobs[job_title_short]=A2)*
    (jobs[job_country]=country)*
    (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
    (jobs[salary_year_avg]<>0),
    jobs[salary_year_avg]
)
)
```

- 🔍 **Multi-Criteria Filtering:** Simultaneously filters by job title, country, and schedule type, while excluding blank salary entries.
- 📊 **Array Formula:** Combines `MEDIAN()` with a nested `IF()` to evaluate multiple conditions across an entire column at once.
- 🎯 **Flexibility:** A single formula powers the entire salary table — changing the country or job type inputs automatically updates all results.

🍽️ Background Table

![Background Table](/Images/1_Salary_Dashboard_Screenshot1.png)

📉 Dashboard Implementation

<img src="Images/1_Salary_Dashboard_Job_Title.png" width="400" height="500" alt="Salary Dashboard Title">

#### ⏰ Job Schedule Type Filter

```
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
```

- 🔍 **Clean List Generation:** Uses `FILTER()` to remove combined entries (those containing "and" or commas) and eliminate zero values, producing a clean list of distinct schedule types.
- 🎯 **Purpose:** Feeds the data validation dropdown, ensuring users can only select valid, meaningful schedule types.

🍽️ Background Table

![Background Table](/Images/1_Salary_Dashboard_Screenshot2.png)

📉 Dashboard Implementation

<img src="Images/1_Salary_Dashboard_Type.png" width="350" height="500" alt="Salary Dashboard Type">

### ❎ Data Validation

#### 🔍 Controlled User Input

Data validation is applied to the **Job Title**, **Country**, and **Type** dropdowns, using the filtered lists generated above. This ensures:

- 🎯 Users can only select valid, predefined options
- 🚫 Invalid or inconsistent entries are prevented entirely
- 👥 The dashboard remains clean and predictable regardless of who is using it

<img src="Images/1_Salary_Dashboard_Data_Validation.gif" width="425" height="400" alt="Salary Dashboard Data Validation">

## Conclusion

This project gave me hands-on experience turning a large real-world dataset into an interactive, decision-support tool using Excel. The combination of array formulas, dynamic filtering, map charts, and data validation reflects the kind of end-to-end analytical thinking I bring to data work — from raw data to clear, actionable insight.

The dashboard highlights that job title and location are both significant drivers of salary in the data industry, with Senior and engineering roles commanding a clear premium over analyst positions across most regions.

---

*Built by [Soroush Ariana](https://github.com/Soroush-Ariana) — Data Analyst based in Nottingham, UK*
*📧 arianasoroush@gmail.com*
