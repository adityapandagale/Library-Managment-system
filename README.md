# Library Management System (SQL Project)

A relational database project modeling a multi-branch library system — tracking books, customers, employees, branches, and the full lifecycle of book issuance and returns. Built in MySQL to practice schema design, foreign key relationships, and analytical querying.

## Overview

The system manages:
- **Books** — catalog with title, category, rental price, availability status, author, and publisher
- **Customers** — member records with registration dates and issuance history
- **Employees** — staff records with position, salary, and branch assignment
- **Branches** — library locations with manager and contact info
- **Issue/Return tracking** — full record of which customer issued which book, and when it was returned

## Schema

Six tables, with foreign keys enforcing referential integrity between them:

```
Branch ──< Employee (branch_no)
Customer ──< IssueStatus >── Books
                Books >── ReturnStatus
```

- `Branch` and `Books` and `Customer` are independent (no foreign keys)
- `Employee.branch_no` → `Branch.branch_no`
- `IssueStatus.Issued_cust` → `Customer.Customer_id`, `IssueStatus.Isbn_book` → `Books.ISBN`
- `ReturnStatus.isbn_book2` → `Books.ISBN`

All child-table foreign keys use `ON DELETE CASCADE`, so removing a customer or book automatically cleans up its associated issue/return records.

## Setup

1. Install MySQL Server and MySQL Workbench (or any MySQL client)
2. Run the script top to bottom:
   ```bash
   mysql -u root -p < LibraryManagementSystem.sql
   ```
   or open `LibraryManagementSystem.sql` in Workbench and execute sequentially
3. The script creates the `library` database, all 6 tables, sample data, and runs the analysis queries below

## Queries & Analysis

The project includes 10 analytical queries demonstrating filtering, joins, aggregation, and subqueries:

1. Retrieve the book title, category, and rental price of all available books
2. List employee names and salaries in descending order of salary
3. Retrieve book titles and the corresponding customers who issued them (JOIN)
4. Display the total count of books in each category (GROUP BY)
5. Retrieve employee names and positions for salaries above Rs. 50,000
6. List customers registered before 2022-01-01 who have not issued any books (subquery)
7. Display branch numbers and total employee count per branch
8. Display customers who issued books in June 2023 (JOIN + date range)
9. Retrieve book titles in the "history" category
10. Retrieve branch numbers with more than 5 employees (GROUP BY + HAVING)

## Tech

- **Database:** MySQL 8.0
- **Tool:** MySQL Workbench

## Files

- `LibraryManagementSystem.sql` — full schema, sample data, and queries
