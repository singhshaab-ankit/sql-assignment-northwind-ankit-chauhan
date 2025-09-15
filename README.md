# SQL Assignment — Northwind Database

**Student:** Ankit Chauhan  
**Batch:** CPDA B5  
**Submission Date:** 2025-09-15  

---

## 📌 Overview
This repository contains my SQL assignment submission based on the **Northwind database**, a classic dataset that simulates the operations of a trading company.  

The assignment includes **15 SQL problems**, covering a progression from simple `SELECT` statements to complex joins, aggregations, subqueries, and ranking queries.  

---

## 📂 Repository Structure
- `Problem_Statement_NorthWind_v1.2.pdf` — Official assignment brief with 15 SQL problems.  
- `northwind_schema.sql` — Database schema and sample data for the Northwind database (tables: Customers, Orders, Products, Employees, Categories, Suppliers, Shippers, OrderDetails).  
- `Ankit_Chauhan_CPDA_B5.sql` — My solutions to all 15 SQL queries.    
- `reports/Ankit_Chauhan_Report.docx` — (Optional) written report containing explanations and results.  

---

## 🚀 How to Run
1. **Set up database**
   - Install MySQL or MariaDB.
   - Create and use the Northwind database by running:
     ```sql
     source northwind_schema.sql;
     ```

2. **Run assignment solutions**
   - Execute the queries in:
     ```sql
     source Ankit_Chauhan_CPDA_B5.sql;
     ```

3. **Verify results**
   - Compare outputs against the problem statement requirements.

---

## ✅ Learning Objectives
- Retrieve and filter data using `SELECT`, `WHERE`, and date functions.  
- Perform aggregations with `COUNT`, `SUM`, `AVG`, and `HAVING`.  
- Join multiple tables using `INNER JOIN` and `LEFT JOIN`.  
- Write subqueries for advanced filtering and ranking.  
- Apply ordering, grouping, and window functions for business insights.  

---

## 📊 Assignment Questions Solved
1. List all customer names.  
2. Products priced below $15.  
3. Employee first & last names.  
4. Orders placed in 1997.  
5. Products priced above $50.  
6. Customers and employees who handled their orders.  
7. Number of customers per country.  
8. Average product price grouped by category.  
9. Number of orders handled per employee.  
10. Products supplied by *Exotic Liquids*.  
11. Top 3 most ordered products by quantity.  
12. Customers with orders totaling more than $10,000.  
13. Orders exceeding $2,000 in value.  
14. Customers who placed the largest single order (by value).  
15. Products never ordered.  

---

## 📌 Notes
- All queries follow the **column order and aliasing rules** mentioned in the assignment guidelines.  
- The `northwind_schema.sql` file contains both schema creation and sample inserts.  
- Results can be reproduced by executing the schema and solution scripts in order.  

---

## 📄 License
This repository is for academic submission purposes only.  
