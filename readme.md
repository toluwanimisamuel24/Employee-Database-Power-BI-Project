# 📊 HR Analytics & Workforce Insights (Power BI Project)

## 📌 Project Overview
This project analyzes an employee database to generate **actionable HR and workforce insights** using **SQL and Power BI**.  
The dataset contains historical and current employee records, including departments, salaries, job titles, and employment contracts.

The objective of this project is to transform raw HR data into **executive-ready dashboards** that support:
- Workforce planning
- Employee status tracking
- Department-level analysis
- HR operational reporting

---

## 🗂 Dataset Description
The database consists of the following tables:

- **employees** – Employee demographics and hire information  
- **departments** – Department details  
- **dept_emp** – Employee department history  
- **dept_manager** – Department managers history  
- **salaries** – Employee salary history  
- **titles** – Employee job title history  

Historical records are preserved using effective date ranges (`from_date`, `to_date`), where:
- `to_date = '9999-01-01'` indicates an **active/current record**

---

## 🧠 Data Modeling & Business Logic
Key modeling decisions implemented in this project:

- Separation of **current vs former employees** using contract end dates
- Snapshot logic to retrieve:
  - Current salary/title for active employees
  - Last known salary/title for former employees
- Employee-level calculated columns for stable attributes
- DAX measures for KPIs and trends
- Star-schema design for performance optimization

---

## 📊 Power BI Dashboard Pages

### 1️⃣ Executive Summary
A high-level overview designed for leadership and decision-makers.

**Insights include:**
- Total headcount (current vs former)
- Average salary
- Workforce gender distribution
- Department headcount overview
- High-level KPIs

## 📷 *Screenshot:* 
![](./Dashboard%20Screenshot/Executive%20Summary.png)

### 2️⃣ Employee Status
Focuses on employment lifecycle and workforce composition.

**Insights include:**
- Current vs former employee breakdown
- Contract status validation
- Employee tenure analysis
- Identification of inactive employees

## 📷 *Screenshot:*
![](./Dashboard%20Screenshot/Employee%20Status%20(Current%20vs%20Former).png)

### 3️⃣ Department Analytics
Provides department-level insights for workforce planning and cost analysis.

**Insights include:**
- Headcount by department
- Salary distribution per department
- Department manager overview
- Workforce allocation comparison

## 📷 *Screenshot:*
![](./Dashboard%20Screenshot/Department%20Analytics.png)

### 4️⃣ Employee Information
A detailed, employee-level view for HR operations and auditing.

**Insights include:**

- Individual employee profiles
- Current or last known salary and title
- Employment status
- Hire date and tenure calculations
- Department assignment history

## 📷 *Screenshot:*
![](./Dashboard%20Screenshot/Employee%20Information.png)

### 🧮 Key DAX Techniques Used
- Calculated columns for employee snapshot attributes
- Measures for KPIs and aggregations
- Explicit employee-level filtering to avoid ambiguity
- Proper handling of historical vs active records

### 🛠 Tools & Technologies
- Power BI – Data modeling, DAX, dashboards
- MySQL – Data preparation and business logic
- GitHub – Version control and documentation

### 🎯 Key Takeaways
- Demonstrates end-to-end HR analytics workflow
- Shows real-world handling of historical employee data
- Emphasizes accurate employee status classification
- Provides actionable insights for HR and leadership teams

### 🚀 Future Enhancements
- Attrition rate and trend analysis
- Salary growth and promotion tracking
- Time-based headcount forecasting
- Advanced drill-through interactions

