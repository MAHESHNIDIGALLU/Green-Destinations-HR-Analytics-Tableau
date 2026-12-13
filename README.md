# Green Destinations — HR Attrition Analytics Dashboard (Tableau)

![Dashboard Preview](HR_Analytics_Dashboard.png)

## 🔗 Quick Links
* **Live Interactive Tableau Dashboard:** [View on Tableau Public](https://public.tableau.com/views/Green_Destinations_HR_Analytics_17971375933480/HRAnalyticsDashboard?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
* **Project Summary Report (PDF):** [Green_Destinations_HR_Analytics_Report.pdf](Green_Destinations_HR_Analytics_Report.pdf)

---

## 📌 Project Overview & Business Objective
**Green Destinations**, a travel agency experiencing rising employee turnover, conducted an internal workforce survey across **1,470 employees** and **35 attributes** to uncover attrition trends and retention drivers. 

This interactive Tableau dashboard answers four core executive questions for the HR Director:
1. **What is the overall attrition rate?** (% of employees who left the organization)
2. **Does Age play a role in employee attrition?**
3. **Do Years at the Company (Tenure) impact turnover?**
4. **Does Monthly Income influence whether employees stay or leave?**

---

## 📊 Key Metrics & Executive KPIs
* **Total Employees:** `1,470`
* **Active Employees:** `1,233`
* **Attrition Count:** `237`
* **Overall Attrition Rate:** `16.12%`
* **Average Employee Age:** `37 Years` (`36.9`)
* **Attrition by Gender:** `150 Male` | `87 Female`

---

## 🛠️ Data Preparation & Tableau Features
* **Data Quality & Null Handling:** Retained all `1,470` employee records for company-wide headcount and overall attrition KPIs while isolating `121` missing `MonthlyIncome` records (`107` active, `14` attrited) into a `"Not Reported"` tier so income-level analysis remains accurate without distorting top-line totals.
* **Custom Calculated Fields:**
  * `Attrition Count`: `IF [Attrition] = "Yes" THEN 1 ELSE 0 END`
  * `Attrition Rate`: `SUM([Attrition Count]) / SUM([EmployeeCount])`
  * `Active Employees`: `SUM([EmployeeCount]) - SUM([Attrition Count])`
  * `Age Band`: Custom demographic grouping (`Under 25`, `25-34`, `35-44`, `45-54`, `Over 55`)
  * `Income Bracket`: Salary tier segmentation (`< $3K`, `$3K – $6K`, `$6K – $10K`, `$10K+`, `Not Reported`)
* **Dynamic Parameters & Cross-Filtering:**
  * Integrated an adjustable **Bin Size** parameter slider (`2` to `10` years) on the employee age distribution histogram.
  * Enabled interactive dashboard filter actions across **Department**, **Gender**, **Education Field**, **Job Satisfaction**, and **Age Band** visuals.

---

## 🔍 Key Analytical Insights
1. **Early-Career & Young Talent Are Highest Risk:** Employees **Under 25** experience a **35.77%** attrition rate (more than double the **16.12%** company average), and the **25–34** bracket represents the largest total volume of departures. Attrition stabilizes significantly among employees aged **35–54** (~9%–11.5%).
2. **First Two Years Are Critical for Retention:** Employees with **0–2 years** of tenure leave at a **29.82%** rate, whereas attrition drops to **8.13%** for staff who stay **10+ years**.
3. **Monthly Income Is Not the Primary Differentiator:** Median monthly income is nearly identical between leavers (**$5,220**) and retained staff (**$5,048.50**), with attrition rates staying relatively flat (**15.2%–18.1%**) across salary tiers.
4. **Departmental Concentration:** **Research & Development** accounts for **56.12%** (`133`) of all departures, followed by **Sales** at **38.82%** (`92`), and **HR** at **5.06%** (`12`).

---

## 💡 Strategic Recommendations for HR
* **Strengthen First-2-Year Onboarding & Mentorship:** Implement structured 90-day, 6-month, and 1-year check-ins along with peer mentorship programs targeted at new hires and employees under age 35.
* **Conduct Targeted Stay Interviews in R&D and Sales:** Focus retention interventions on high-headcount roles—specifically **Laboratory Technicians**, **Research Scientists**, and **Sales Executives**—to address workload and overtime pressures.
* **Prioritize Career Pathing Over Broad Base-Pay Increases:** Because turnover does not vary sharply across salary bands, invest in transparent promotion roadmaps, skill-development stipends, and manager feedback loops.

---

## 📁 Repository Contents
* `HR_Analytics_Dashboard.twbx` — Packaged Tableau workbook with embedded dataset and styling
* `greendestination (1).csv` — Source HR survey dataset (`1,470` records, `35` columns)
* `Green_Destinations_HR_Analytics_Report.pdf` — Executive summary & analytical findings report
* `HR_Analytics_Dashboard.png` — High-resolution dashboard preview image
