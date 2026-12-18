# 📊 HR Workforce Analytics Dashboard (Power BI)

An interactive **Power BI** dashboard that analyses an HR dataset of **200 employees** across four departments and four cities. It covers workforce distribution, hiring trends, salary behaviour, experience and performance ratings, to help HR teams make data-driven decisions.

---

## 🎯 Project Objective

- Understand how the workforce is distributed across **departments** and **cities**
- Track **hiring trends** over the years
- Analyse **salary** patterns using both mean and median
- Study the relationship between **experience and salary**
- Compare **performance ratings** across departments

---

## 🗂️ Dashboard Pages

### 1️⃣ HR Workforce Overview: Employee Distribution, Salary & Hiring Trends
- **KPI cards:** Total Employees (200), Average Salary (95.83K), Median Salary (68.84K), Average Experience (7.80 yrs)
- **Head count by Department:** Marketing, HR, Tech, Sales
- **Head count by City:** Chennai, Bangalore, Hyderabad, Pune
- **Employee Hiring Trend:** yearly hiring line chart (peak in 2022)
- **Slicers:** Department, City, Rating, Year

### 2️⃣ Salary & Experience
- Average vs Median Salary comparison
- Average Salary excluding the ₹50L outlier
- Average Salary by Experience band (0-3, 4-7, 8-11, 12-15 years)
- Salary vs Experience scatter plot
- **Insight:** a single ₹50L salary substantially increases the mean, while the median stays stable

### 3️⃣ Department & Performance
- Average and Median Salary by Department
- Average Rating by Department
- Summary table with salary, median and rating per department
- KPI cards: Average Rating (2.46), Average Salary, Median Salary, Employee Count

---

## 🔍 Key Insights

- **Tech** has the highest average salary (~189.75K), but its median (~85.49K) is far lower, which suggests **outliers are skewing the average**.
- The overall **average salary (95.83K)** is well above the **median (68.84K)**, so the salary distribution is **right-skewed**. The median is the better measure of a "typical" salary.
- **HR** has the highest average rating (2.56) and **Marketing** the lowest (2.29).
- Hiring **peaked in 2022**, dipped sharply afterwards, and began recovering in 2024.
- The **4-7 years** experience band has the highest average salary in the experience analysis.

---

## 🛠️ Tools & Skills Used

| Area | Details |
|------|---------|
| Tool | Microsoft Power BI Desktop |
| Language | DAX |
| Data Prep | Power Query (data cleaning & transformation) |
| Visuals | KPI cards, bar charts, line chart, scatter plot, table, slicers |
| Concepts | Mean vs Median, outlier analysis, data storytelling, interactive filtering |

---

## 📐 Sample DAX Measures

```DAX
Total Employees = COUNT(employees[emp_id])

Average Salary = AVERAGE(employees[salary])

Median Salary = MEDIAN(employees[salary])

Average Experience = AVERAGE(employees[experience])

Average Rating = AVERAGE(employees[rating])

Avg Salary Excl 50L =
CALCULATE(
    AVERAGE(employees[salary]),
    employees[salary] <> 5000000
)
```

> Table name: `employees`. Update column names if they differ in your data model.

---

## 📁 Repository Structure

```
├── HR_Workforce_Dashboard.pbix     # Power BI report file
├── HR_Workforce_Overview.pdf       # Exported dashboard (all pages)
├── data/
│   └── employees.csv               # Dataset (200 employees)
├── screenshots/
│   ├── page1_overview.png
│   ├── page2_salary_experience.png
│   └── page3_department_performance.png
└── README.md
```

---

## 🖼️ Dashboard Preview

| Overview | Salary & Experience | Department & Performance |
|---|---|---|
| ![Overview](screenshots/page1_overview.png) | ![Salary](screenshots/page2_salary_experience.png) | ![Dept](screenshots/page3_department_performance.png) |

---

## ▶️ How to Use

1. Clone this repository
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Open `HR_Workforce_Dashboard.pbix` in **Power BI Desktop**
3. Use the slicers (Department, City, Rating, Year) to explore the data

---

## 🚀 Future Improvements

- Add attrition and tenure analysis
- Add gender / diversity metrics
- Add salary band segmentation and a department-wise outlier flag
- Publish to Power BI Service with scheduled refresh

---

## 👤 Author

**Sharanya P V  **
📍 India
🔗 [LinkedIn](www.linkedin.com/in/sharanya-p-v) | 💻 [GitHub](https://github.com/SharanyaPV)

---

⭐ If you found this project useful, consider giving it a star!
