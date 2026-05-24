-- ============================================================
--        BANK SYSTEM DATABASE PROJECT
--        Covers: LAB 1 (ERD Design) | LAB 2 (DDL + Constraints)
--                LAB 5 (ALTER TABLE) | LAB 6 (DML Commands)
--        Database: SQL Server
-- ============================================================


-- ============================================================
-- STEP 1: CREATE & USE DATABASE
-- ============================================================

CREATE DATABASE BankSystem;
GO

USE BankSystem;
GO


-- ============================================================
-- STEP 2: CREATE TABLES WITH CONSTRAINTS
-- (LAB 2 - DDL, Primary Key, Foreign Key, NOT NULL, CHECK, DEFAULT, UNIQUE)
-- ============================================================

-- Branch Table (Strong Entity)
CREATE TABLE Branch
(
    Branch_ID     INT           NOT NULL,
    Branch_Name   VARCHAR(50)   NOT NULL,
    City          VARCHAR(30)   DEFAULT 'Cairo',
    Phone         VARCHAR(15)   NOT NULL,
    CONSTRAINT PK_Branch PRIMARY KEY (Branch_ID),
    CONSTRAINT UQ_Branch_Phone UNIQUE (Phone)
);

-- Customer Table (Strong Entity)
CREATE TABLE Customer
(
    Customer_ID   INT           NOT NULL,
    First_Name    VARCHAR(30)   NOT NULL,
    Last_Name     VARCHAR(30)   NOT NULL,
    DOB           DATE          NOT NULL,
    Phone         VARCHAR(15),
    Email         VARCHAR(50),
    National_ID   VARCHAR(14)   NOT NULL,
    CONSTRAINT PK_Customer PRIMARY KEY (Customer_ID),
    CONSTRAINT UQ_National_ID UNIQUE (National_ID),
    CONSTRAINT UQ_Customer_Email UNIQUE (Email)
);

-- Staff Table (Strong Entity - Recursive Relationship: one staff manages many)
-- (LAB 1 - Recursive/Unary Relationship)
CREATE TABLE Staff
(
    Staff_ID      INT           NOT NULL,
    Staff_Name    VARCHAR(50)   NOT NULL,
    Job_Title     VARCHAR(30)   NOT NULL,
    Salary        DECIMAL(10,2) NOT NULL,
    Branch_ID     INT           NOT NULL,
    Manager_ID    INT,                          -- NULL means this staff IS the top manager
    CONSTRAINT PK_Staff PRIMARY KEY (Staff_ID),
    CONSTRAINT FK_Staff_Branch FOREIGN KEY (Branch_ID) REFERENCES Branch(Branch_ID),
    CONSTRAINT FK_Staff_Manager FOREIGN KEY (Manager_ID) REFERENCES Staff(Staff_ID),
    CONSTRAINT CHK_Salary CHECK (Salary > 3000)
);

-- Account Table (Strong Entity)
CREATE TABLE Account
(
    Account_Number  VARCHAR(20)   NOT NULL,
    Account_Type    VARCHAR(20)   NOT NULL,
    Balance         DECIMAL(15,2) NOT NULL,
    Open_Date       DATE          NOT NULL,
    Status          VARCHAR(10)   DEFAULT 'Active',
    Customer_ID     INT           NOT NULL,
    Branch_ID       INT           NOT NULL,
    CONSTRAINT PK_Account PRIMARY KEY (Account_Number),
    CONSTRAINT FK_Account_Customer FOREIGN KEY (Customer_ID) REFERENCES Customer(Customer_ID),
    CONSTRAINT FK_Account_Branch FOREIGN KEY (Branch_ID) REFERENCES Branch(Branch_ID),
    CONSTRAINT CHK_Balance CHECK (Balance >= 0),
    CONSTRAINT CHK_AccountType CHECK (Account_Type IN ('Saving', 'Current', 'Fixed')),
    CONSTRAINT CHK_Status CHECK (Status IN ('Active', 'Closed', 'Frozen'))
);

-- Transaction Table (Weak Entity - depends on Account)
-- (LAB 1 - Weak Entity: no PK without Account_Number)
CREATE TABLE Transactions
(
    Trans_ID        INT           NOT NULL IDENTITY(1,1),   -- AUTO_INCREMENT (LAB 2)
    Trans_Date      DATETIME      NOT NULL,
    Trans_Type      VARCHAR(15)   NOT NULL,
    Amount          DECIMAL(15,2) NOT NULL,
    Description     VARCHAR(100),
    Account_Number  VARCHAR(20)   NOT NULL,
    Staff_ID        INT,
    CONSTRAINT PK_Transaction PRIMARY KEY (Trans_ID),
    CONSTRAINT FK_Trans_Account FOREIGN KEY (Account_Number) REFERENCES Account(Account_Number),
    CONSTRAINT FK_Trans_Staff FOREIGN KEY (Staff_ID) REFERENCES Staff(Staff_ID),
    CONSTRAINT CHK_Amount CHECK (Amount > 0),
    CONSTRAINT CHK_TransType CHECK (Trans_Type IN ('Deposit', 'Withdrawal', 'Transfer', 'Payment'))
);

-- Loan Table (Strong Entity)
CREATE TABLE Loan
(
    Loan_ID         INT           NOT NULL IDENTITY(1,1),
    Loan_Type       VARCHAR(20)   NOT NULL,
    Loan_Amount     DECIMAL(15,2) NOT NULL,
    Interest_Rate   DECIMAL(5,2)  NOT NULL,
    Start_Date      DATE          NOT NULL,
    End_Date        DATE          NOT NULL,
    Customer_ID     INT           NOT NULL,
    Branch_ID       INT           NOT NULL,
    CONSTRAINT PK_Loan PRIMARY KEY (Loan_ID),
    CONSTRAINT FK_Loan_Customer FOREIGN KEY (Customer_ID) REFERENCES Customer(Customer_ID),
    CONSTRAINT FK_Loan_Branch FOREIGN KEY (Branch_ID) REFERENCES Branch(Branch_ID),
    CONSTRAINT CHK_LoanAmount CHECK (Loan_Amount > 0),
    CONSTRAINT CHK_Interest CHECK (Interest_Rate > 0 AND Interest_Rate <= 30)
);

-- Card Table (Strong Entity - 1:1 with Account)
CREATE TABLE Card
(
    Card_ID         INT           NOT NULL IDENTITY(1,1),
    Card_Number     VARCHAR(16)   NOT NULL,
    Card_Type       VARCHAR(10)   NOT NULL,
    Expiry_Date     DATE          NOT NULL,
    Account_Number  VARCHAR(20)   NOT NULL,
    CONSTRAINT PK_Card PRIMARY KEY (Card_ID),
    CONSTRAINT UQ_Card_Number UNIQUE (Card_Number),
    CONSTRAINT FK_Card_Account FOREIGN KEY (Account_Number) REFERENCES Account(Account_Number),
    CONSTRAINT CHK_CardType CHECK (Card_Type IN ('Debit', 'Credit'))
);


-- ============================================================
-- STEP 3: ALTER TABLE OPERATIONS
-- (LAB 5 - ALTER: Add, Drop, Rename columns, Add/Drop constraints)
-- ============================================================

-- Add a new column to Customer
ALTER TABLE Customer
ADD Address VARCHAR(100);

-- Add composite address columns to Branch
ALTER TABLE Branch
ADD Street VARCHAR(50);

ALTER TABLE Branch
ADD Country VARCHAR(30) DEFAULT 'Egypt';

-- Modify column data type
ALTER TABLE Customer
ALTER COLUMN Phone VARCHAR(20);

-- Add CHECK constraint after table creation
ALTER TABLE Account
ADD CONSTRAINT CHK_OpenDate CHECK (Open_Date <= GETDATE());

-- Add DEFAULT constraint after table creation
ALTER TABLE Transactions
ADD CONSTRAINT DF_TransDate DEFAULT GETDATE() FOR Trans_Date;

-- Add NOT NULL to an existing column
ALTER TABLE Customer
ALTER COLUMN Last_Name VARCHAR(30) NOT NULL;

-- Rename a column using sp_rename
EXEC sp_rename 'Customer.Address', 'Full_Address', 'COLUMN';

-- Drop a column
ALTER TABLE Branch
DROP COLUMN Street;

-- Drop a constraint
ALTER TABLE Account
DROP CONSTRAINT CHK_OpenDate;


-- ============================================================
-- STEP 4: INSERT DATA
-- (LAB 6 - DML: INSERT)
-- ============================================================

-- Insert into Branch
INSERT INTO Branch (Branch_ID, Branch_Name, City, Phone)
VALUES (1, 'Cairo Main Branch', 'Cairo', '0222345678');

INSERT INTO Branch (Branch_ID, Branch_Name, City, Phone)
VALUES (2, 'Alexandria Branch', 'Alexandria', '0322987654');

INSERT INTO Branch (Branch_ID, Branch_Name, City, Phone)
VALUES
    (3, 'Mansoura Branch', 'Mansoura', '0502123456'),
    (4, 'Giza Branch', 'Giza', '0233456789');

-- Insert into Customer
INSERT INTO Customer (Customer_ID, First_Name, Last_Name, DOB, Phone, Email, National_ID)
VALUES (101, 'Ahmed', 'Hassan', '1995-03-01', '01011112222', 'ahmed@mail.com', '29503011234567');

INSERT INTO Customer (Customer_ID, First_Name, Last_Name, DOB, Phone, Email, National_ID)
VALUES (102, 'Sara', 'Ibrahim', '2001-09-05', '01122223333', 'sara@mail.com', '30109051234568');

INSERT INTO Customer (Customer_ID, First_Name, Last_Name, DOB, Phone, Email, National_ID)
VALUES
    (103, 'Ali',   'Mostafa',  '1998-07-15', '01234445555', 'ali@mail.com',   '29807151234569'),
    (104, 'Mona',  'Khalid',   '2000-11-20', '01566667777', 'mona@mail.com',  '30011201234570'),
    (105, 'Omar',  'Saad',     '1990-01-30', '01688889999', 'omar@mail.com',  '29001301234571');

-- Insert into Staff (Manager_ID NULL = top manager)
INSERT INTO Staff (Staff_ID, Staff_Name, Job_Title, Salary, Branch_ID, Manager_ID)
VALUES (1, 'Khaled Nour',  'Branch Manager', 15000.00, 1, NULL);

INSERT INTO Staff (Staff_ID, Staff_Name, Job_Title, Salary, Branch_ID, Manager_ID)
VALUES
    (2, 'Aya Samy',    'Accountant',     8000.00,  1, 1),
    (3, 'Mohamed Adel','Cashier',        5500.00,  1, 1),
    (4, 'Nada Wael',   'Branch Manager', 14000.00, 2, NULL),
    (5, 'Hossam Fathy','Cashier',        5000.00,  2, 4);

-- Insert into Account
INSERT INTO Account (Account_Number, Account_Type, Balance, Open_Date, Customer_ID, Branch_ID)
VALUES ('ACC-0001', 'Saving',  25000.00, '2022-01-10', 101, 1);

INSERT INTO Account (Account_Number, Account_Type, Balance, Open_Date, Customer_ID, Branch_ID)
VALUES
    ('ACC-0002', 'Current', 8000.00,  '2022-05-15', 102, 1),
    ('ACC-0003', 'Saving',  50000.00, '2021-03-20', 103, 2),
    ('ACC-0004', 'Fixed',   100000.00,'2020-07-01', 104, 2),
    ('ACC-0005', 'Current', 3000.00,  '2023-02-28', 105, 1);

-- Insert into Transactions
INSERT INTO Transactions (Trans_Date, Trans_Type, Amount, Description, Account_Number, Staff_ID)
VALUES ('2024-01-05', 'Deposit',    5000.00, 'Cash deposit',        'ACC-0001', 3);

INSERT INTO Transactions (Trans_Date, Trans_Type, Amount, Description, Account_Number, Staff_ID)
VALUES
    ('2024-01-10', 'Withdrawal', 2000.00, 'ATM withdrawal',       'ACC-0001', NULL),
    ('2024-02-01', 'Deposit',    10000.00,'Salary deposit',        'ACC-0002', 2),
    ('2024-02-14', 'Transfer',   3000.00, 'Transfer to ACC-0005', 'ACC-0003', 5),
    ('2024-03-01', 'Payment',    500.00,  'Utility bill payment', 'ACC-0005', 3);

-- Insert into Loan
INSERT INTO Loan (Loan_Type, Loan_Amount, Interest_Rate, Start_Date, End_Date, Customer_ID, Branch_ID)
VALUES ('Personal', 50000.00, 12.5, '2023-06-01', '2026-06-01', 101, 1);

INSERT INTO Loan (Loan_Type, Loan_Amount, Interest_Rate, Start_Date, End_Date, Customer_ID, Branch_ID)
VALUES
    ('Mortgage',  500000.00, 8.0, '2022-01-01', '2042-01-01', 103, 2),
    ('Car',       80000.00,  10.0,'2024-01-01', '2029-01-01', 104, 2);

-- Insert into Card
INSERT INTO Card (Card_Number, Card_Type, Expiry_Date, Account_Number)
VALUES ('4111111111110001', 'Debit',  '2027-12-31', 'ACC-0001');

INSERT INTO Card (Card_Number, Card_Type, Expiry_Date, Account_Number)
VALUES
    ('4111111111110002', 'Credit', '2026-06-30', 'ACC-0002'),
    ('4111111111110003', 'Debit',  '2028-03-31', 'ACC-0003');


-- ============================================================
-- STEP 5: UPDATE DATA
-- (LAB 6 - DML: UPDATE)
-- ============================================================

-- Update a single record
UPDATE Account
SET Balance = 27000.00
WHERE Account_Number = 'ACC-0001';

-- Update multiple records (all Cairo branches get a new country value)
UPDATE Branch
SET Country = 'Egypt'
WHERE City = 'Cairo';

-- Update staff salary with condition
UPDATE Staff
SET Salary = Salary * 1.10          -- 10% raise
WHERE Job_Title = 'Cashier';

-- Update customer email
UPDATE Customer
SET Email = 'ahmed.hassan@newmail.com'
WHERE Customer_ID = 101;


-- ============================================================
-- STEP 6: DELETE DATA
-- (LAB 6 - DML: DELETE)
-- ============================================================

-- Delete a specific record
DELETE FROM Card
WHERE Card_Number = '4111111111110002';

-- Delete with condition
DELETE FROM Transactions
WHERE Trans_Type = 'Payment' AND Amount < 100.00;

-- (Example only - DO NOT RUN unless intended)
-- DELETE FROM Account;          -- deletes ALL accounts
-- TRUNCATE TABLE Transactions;  -- deletes all transactions, keeps structure (LAB 5)


-- ============================================================
-- STEP 7: BASIC SELECT QUERIES
-- (DQL - for testing your data)
-- ============================================================

SELECT * FROM Branch;
SELECT * FROM Customer;
SELECT * FROM Staff;
SELECT * FROM Account;
SELECT * FROM Transactions;
SELECT * FROM Loan;
SELECT * FROM Card;

-- View all customers with their accounts
SELECT
    C.Customer_ID,
    C.First_Name + ' ' + C.Last_Name AS Full_Name,
    A.Account_Number,
    A.Account_Type,
    A.Balance,
    A.Status
FROM Customer C
JOIN Account A ON C.Customer_ID = A.Customer_ID;

-- View all transactions with account owner name
SELECT
    T.Trans_ID,
    C.First_Name + ' ' + C.Last_Name AS Customer_Name,
    A.Account_Number,
    T.Trans_Type,
    T.Amount,
    T.Trans_Date
FROM Transactions T
JOIN Account A ON T.Account_Number = A.Account_Number
JOIN Customer C ON A.Customer_ID = C.Customer_ID;

-- View staff hierarchy (Recursive relationship - LAB 1)
SELECT
    E.Staff_ID,
    E.Staff_Name,
    E.Job_Title,
    M.Staff_Name AS Manager_Name
FROM Staff E
LEFT JOIN Staff M ON E.Manager_ID = M.Staff_ID;

-- ============================================================
-- END OF PROJECT
-- ============================================================
