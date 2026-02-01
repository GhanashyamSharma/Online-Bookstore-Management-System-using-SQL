# Online Bookstore Database Management and Analysis using SQL

## 📌 Project Overview
This project implements an Online Bookstore Management System using SQL. It focuses on designing a relational database and performing data analysis on books, customers, and orders. The project demonstrates how SQL can be used to manage inventory, track customer purchases, and analyze sales performance.

---

## 🛠️ Tools & Technologies Used
- SQL (PostgreSQL compatible syntax)
- Relational Database Management System (RDBMS)
- CSV files for data storage and import

---

## 🗂️ Database Schema
The database consists of three main tables:

### 1️⃣ Books
Stores information about books such as title, author, genre, price, stock, and publication year.

### 2️⃣ Customers
Contains customer details including name, email, phone number, city, and country.

### 3️⃣ Orders
Tracks customer orders, including book purchased, order date, quantity, and total amount.

Relationships are established using primary and foreign keys to maintain data integrity.

---

## 📥 Data Source
The data is stored in CSV files and imported into the database using SQL `COPY` commands.  
The datasets simulate a real-world online bookstore environment and are used for learning and analysis purposes.

---

## 📊 SQL Operations Performed

### 🔹 Basic Queries
- Retrieve books by genre and publication year  
- Filter customers by country  
- View orders by date range  
- Calculate total stock and total revenue  
- Identify most expensive and least stocked books  

### 🔹 Advanced Queries
- Total books sold by genre and author  
- Average price by genre  
- Customers with multiple orders  
- Most frequently ordered book  
- High-spending customers and cities  
- Remaining stock after fulfilling all orders  

These queries demonstrate the use of:
- `JOIN`
- `GROUP BY` and `HAVING`
- Aggregate functions (`SUM`, `AVG`, `COUNT`)
- Subqueries and filtering

---

## 🎯 Purpose of the Project
- To practice relational database design  
- To strengthen SQL querying and data analysis skills  
- To simulate real-world e-commerce database operations  
- To showcase SQL proficiency for academic and portfolio use  

---

## 👤 My Contributions
- Designed the database schema  
- Created tables with appropriate constraints  
- Imported data from CSV files  
- Wrote and executed basic and advanced SQL queries  
- Analyzed sales, customer behavior, and inventory status  

---

## 🚀 Future Enhancements
- Add indexes for performance optimization  
- Include stored procedures and views  
- Expand analysis with monthly and yearly sales trends  

---

## 📎 Files Included
- SQL script for database creation and queries  
- CSV files for Books, Customers, and Orders  

---

## 📬 Contact
Feel free to connect for feedback or discussion through GitHub or LinkedIn.
