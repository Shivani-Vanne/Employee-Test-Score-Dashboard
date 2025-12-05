# 📊 Employee Test Score Dashboard – Excel Project

This project analyzes employee performance across multiple tests using Excel.  
The goal is to measure skills, identify low-performing employees, and determine whether an employee should be flagged for review or termination.

---

## 🛠️ Tools Used
- Microsoft Excel  
- Conditional Formatting  
- Charts & Visualization  
- Logical Functions (IF)  
- Summary Statistics (MAX, MIN, AVERAGE)

---

## 📁 Project Overview

The dataset contains employee information with:

- First Name  
- Last Name  
- Safety Test Score  
- Company Philosophy Test Score  
- Financial Skills Test Score  
- Drug Test Result  
- Final Decision (Fire Employee? TRUE/FALSE)

A performance dashboard was created to compare scores and highlight weak areas.

---

## 🧮 Calculations & Logic

### ✔ Score Calculations  
Percentage scores were generated for each test based on total points.

### ✔ Conditional Formatting  
Color indicators were used to highlight:  
- High performers  
- Low scores  
- Failed drug test (automatically flagged)

### ✔ Fire Employee Logic  
A final decision column was generated using an IF rule:  
- If Drug Test = 0 → Employee flagged  
- If any score is extremely low → Employee flagged  
- Otherwise → SAFE

---

## 📊 Dashboard Visuals

The project includes three bar-chart dashboards:

- Safety Test Performance  
- Company Philosophy Test  
- Financial Skill Test  

These charts help quickly compare performance across all employees.

---

## 📈 Summary Metrics

Summary stats were added at the bottom of the sheet:

- **Max Score**  
- **Min Score**  
- **Average Score**

These help understand overall test difficulty and employee distribution.

---

## ✔ Results & Insights

- Employees with low safety scores or failed drug tests were flagged.  
- Financial skills varied widely among the group.  
- Performance trends indicate training gaps in safety and company policy areas.

---

## 📂 Files Included
- `Employee_Test_Score_Dashboard.xlsx`  

---
