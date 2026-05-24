# 🏦 Bank System Database

A fully designed relational database for a banking system built with SQL Server.
Covers ERD design, DDL, DML, constraints, ALTER operations, and advanced queries.

## 🛠️ Technologies Used
- SQL Server
- T-SQL (DDL + DML + DQL)

## 🗄️ Database Schema — 7 Tables

| Table | Description |
|---|---|
| `Branch` | Bank branches across cities |
| `Customer` | Customer personal data with unique National ID |
| `Staff` | Employees with recursive Manager relationship |
| `Account` | Saving / Current / Fixed accounts |
| `Transactions` | Deposit, Withdrawal, Transfer, Payment |
| `Loan` | Personal, Mortgage, Car loans |
| `Card` | Debit & Credit cards linked to accounts |

## ⚙️ What's Covered

**DDL — Table Design:**
- Primary Keys, Foreign Keys, UNIQUE, NOT NULL
- CHECK constraints (Balance ≥ 0, Salary > 3000, Account types)
- DEFAULT values (Status = 'Active', City = 'Cairo')
- IDENTITY (Auto-increment for Trans_ID, Loan_ID, Card_ID)
- Weak Entity: Transactions depends on Account
- Recursive Relationship: Staff manages Staff (Manager_ID)

**ALTER TABLE Operations:**
- Add / Drop columns and constraints
- Modify column data types
- Rename columns using `sp_rename`

**DML — Data Manipulation:**
- INSERT: single and bulk inserts across all tables
- UPDATE: conditional updates (salary raise, balance update)
- DELETE: specific and conditional deletes

**Advanced SELECT Queries:**
- JOIN: Customers with their Accounts
- Multi-table JOIN: Transactions with Customer names
- Recursive JOIN: Staff hierarchy (Employee → Manager)

## 🚀 How to Run
1. Open SQL Server Management Studio (SSMS)
2. Run the script step by step
3. Each section is labeled (CREATE, ALTER, INSERT, UPDATE, DELETE, SELECT)
