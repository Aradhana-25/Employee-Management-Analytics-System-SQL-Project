# Employee-Management-Analytics-System-SQL-Project
The **Employee Management &amp; Analytics System** is a SQL Server database project designed to manage employees, departments, projects, and their relationships. It demonstrates key SQL skills including **database design, data modeling, complex queries, views, indexes, and stored procedures**.  

# Employee Management & Analytics System

## 📌 Project Overview

The **Employee Management & Analytics System** is a SQL Server database project designed to manage employees, departments, projects, and their relationships. It demonstrates key SQL skills including **database design, data modeling, complex queries, views, indexes, and stored procedures**.  

This project is ideal for showcasing your SQL capabilities on a CV or GitHub portfolio.

---

## Database Schema

The system contains the following tables:

| Table | Description |
|-------|-------------|
| `Departments` | Stores department information (DepartmentID, DepartmentName). |
| `Employees` | Stores employee details (EmployeeID, FirstName, LastName, DepartmentID, HireDate, Salary). |
| `Projects` | Stores project information (ProjectID, ProjectName, StartDate, EndDate). |
| `EmployeeProjects` | Many-to-many mapping between employees and projects (EmployeeID, ProjectID, HoursWorked). |

**Relationships:**

- One **Department** has many **Employees**.
- Many **Employees** can work on many **Projects** via **EmployeeProjects**.

---

## Features Implemented

1. **Views**
   - `EmployeeDepartmentView`: Displays employees along with their department names and salaries.  
   - `DepartmentSalaryView`: Calculates total salary per department.

2. **Indexes**
   - Non-clustered index on `Employees.DepartmentID` for faster department queries.  
   - Non-clustered index on `EmployeeProjects.ProjectID` for efficient project queries.

3. **Stored Procedures**
   - `GetEmployeeProjects @EmployeeID`: Retrieves projects and hours for a specific employee.  
   - `GetEmployeesByDepartment @DepartmentName`: Retrieves all employees in a given department.

4. **Constraints**
   - Primary and foreign keys for referential integrity.  
   - Check constraints to ensure positive salaries and hours worked.  
   - Unique constraints on department names.

5. **Sample Data**
   - Preloaded employees, departments, projects, and assignments to demonstrate functionality.

---

## 📊 Key Insights

- Identifies department-level salary distribution  
- Analyzes employee workload across projects  
- Demonstrates salary aggregation reporting  
- Showcases structured relational database modeling  
- Applies indexing strategies for performance improvement  

---

## 🛠️ Technologies Used

- Microsoft SQL Server   
- Relational Database Design  
- Indexing & Query Optimization  

---

## 📈 What This Project Demonstrates

✔ Strong understanding of relational database concepts  
✔ Ability to design scalable schemas  
✔ Experience with performance optimization  
✔ Implementation of business logic using stored procedures  
✔ Analytical querying with joins and aggregations  

---


## 📬 Contact

If you would like to discuss this project or collaborate, feel free to connect via GitHub.
