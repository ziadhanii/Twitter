# SQL Server Lab Solutions

## Part 1: Database Creation with File Groups

### A. Create Database with File Groups

```sql
-- Create database SD with multiple file groups
CREATE DATABASE SD
ON PRIMARY
(
    NAME = 'SD_Data',
    FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL\DATA\SD_Data.mdf',
    SIZE = 25MB,
    MAXSIZE = 400MB,
    FILEGROWTH = 10%
),
FILEGROUP SecondaryFG
(
    NAME = 'SD_Secondary1',
    FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL\DATA\SD_Secondary1.ndf',
    SIZE = 10MB,
    MAXSIZE = 200MB,
    FILEGROWTH = 5%
),
(
    NAME = 'SD_Secondary2',
    FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL\DATA\SD_Secondary2.ndf',
    SIZE = 10MB,
    MAXSIZE = 200MB,
    FILEGROWTH = 5%
),
FILEGROUP ThirdFG
(
    NAME = 'SD_Third1',
    FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL\DATA\SD_Third1.ndf',
    SIZE = 10MB,
    MAXSIZE = 200MB,
    FILEGROWTH = 5%
),
(
    NAME = 'SD_Third2',
    FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL\DATA\SD_Third2.ndf',
    SIZE = 10MB,
    MAXSIZE = 200MB,
    FILEGROWTH = 5%
)
LOG ON
(
    NAME = 'SD_Log',
    FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL\DATA\SD_Log.ldf',
    SIZE = 15MB,
    MAXSIZE = 400MB,
    FILEGROWTH = 20%
);
GO

USE SD;
GO
```

---

## 1. Create Tables with Constraints and Load Data

### Department Table

```sql
-- Create user-defined data type for location
CREATE TYPE loc FROM nchar(2) NOT NULL;
GO

-- Create default for location
CREATE DEFAULT loc_default AS 'NY';
GO

-- Bind default to the data type
sp_bindefault 'loc_default', 'loc';
GO

-- Create rule for location values
CREATE RULE loc_rule AS @value IN ('NY', 'DS', 'KW');
GO

-- Bind rule to the data type
sp_bindrule 'loc_rule', 'loc';
GO

-- Create Department table
CREATE TABLE Department
(
    DeptNo nchar(2) PRIMARY KEY,
    DeptName nvarchar(50) NOT NULL,
    Location loc
);
GO

-- Insert data into Department table
INSERT INTO Department (DeptNo, DeptName, Location) VALUES ('d1', 'Research', 'NY');
INSERT INTO Department (DeptNo, DeptName, Location) VALUES ('d2', 'Accounting', 'DS');
INSERT INTO Department (DeptNo, DeptName, Location) VALUES ('d3', 'Marketing', 'KW');
GO
```

### Employee Table

```sql
-- Create rule for Salary
CREATE RULE salary_rule AS @salary < 6000;
GO

-- Create Employee table
CREATE TABLE Employee
(
    EmpNo int PRIMARY KEY,
    EmpFname nvarchar(50) NOT NULL,
    EmpLname nvarchar(50) NOT NULL,
    DeptNo nchar(2) FOREIGN KEY REFERENCES Department(DeptNo),
    Salary decimal(10,2) UNIQUE
);
GO

-- Bind salary rule to Salary column
sp_bindrule 'salary_rule', 'Employee.Salary';
GO

-- Insert data into Employee table
INSERT INTO Employee (EmpNo, EmpFname, EmpLname, DeptNo, Salary) 
VALUES (25348, 'Mathew', 'Smith', 'd3', 2500);
INSERT INTO Employee (EmpNo, EmpFname, EmpLname, DeptNo, Salary) 
VALUES (10102, 'Ann', 'Jones', 'd3', 3000);
INSERT INTO Employee (EmpNo, EmpFname, EmpLname, DeptNo, Salary) 
VALUES (18316, 'John', 'Barrimore', 'd1', 2400);
INSERT INTO Employee (EmpNo, EmpFname, EmpLname, DeptNo, Salary) 
VALUES (29346, 'James', 'James', 'd2', 2800);
INSERT INTO Employee (EmpNo, EmpFname, EmpLname, DeptNo, Salary) 
VALUES (9031, 'Lisa', 'Bertoni', 'd2', 4000);
INSERT INTO Employee (EmpNo, EmpFname, EmpLname, DeptNo, Salary) 
VALUES (2581, 'Elisa', 'Hansel', 'd2', 3600);
INSERT INTO Employee (EmpNo, EmpFname, EmpLname, DeptNo, Salary) 
VALUES (28559, 'Sybl', 'Moser', 'd1', 2900);
GO
```

### Project Table (Using Wizard Instructions)

```sql
-- Create Project table
-- Note: This should be created using the wizard, but here's the equivalent code:
CREATE TABLE Project
(
    ProjectNo nchar(2) PRIMARY KEY,
    ProjectName nvarchar(50) NOT NULL,
    Budget decimal(15,2) NULL
);
GO

-- Insert data into Project table
INSERT INTO Project (ProjectNo, ProjectName, Budget) VALUES ('p1', 'Apollo', 120000);
INSERT INTO Project (ProjectNo, ProjectName, Budget) VALUES ('p2', 'Gemini', 95000);
INSERT INTO Project (ProjectNo, ProjectName, Budget) VALUES ('p3', 'Mercury', 185600);
GO
```

### Works_on Table (Using Wizard Instructions)

```sql
-- Create Works_on table
-- Note: This should be created using the wizard, but here's the equivalent code:
CREATE TABLE Works_on
(
    EmpNo int NOT NULL,
    ProjectNo nchar(2) NOT NULL,
    Job nvarchar(50) NULL,
    Enter_Date date NOT NULL DEFAULT GETDATE(),
    PRIMARY KEY (EmpNo, ProjectNo),
    FOREIGN KEY (EmpNo) REFERENCES Employee(EmpNo),
    FOREIGN KEY (ProjectNo) REFERENCES Project(ProjectNo)
);
GO

-- Insert data into Works_on table
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (10102, 'p1', 'Analyst', '2006-10-01');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (10102, 'p3', 'Manager', '2012-01-01');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (25348, 'p2', 'Clerk', '2007-02-15');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (18316, 'p2', NULL, '2007-06-01');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (29346, 'p2', NULL, '2006-12-15');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (2581, 'p3', 'Analyst', '2007-10-15');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (9031, 'p1', 'Manager', '2007-04-15');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (28559, 'p1', NULL, '2007-08-01');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (28559, 'p2', 'Clerk', '2012-02-01');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (9031, 'p3', 'Clerk', '2006-11-15');
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (29346, 'p1', 'Clerk', '2007-01-04');
GO
```

---

## Testing Referential Integrity

### 1. Add new employee with EmpNo = 11111 in the works_on table

```sql
-- This will FAIL because EmpNo 11111 doesn't exist in Employee table
INSERT INTO Works_on (EmpNo, ProjectNo, Job, Enter_Date) 
VALUES (11111, 'p1', 'Clerk', GETDATE());

-- Result: Error - Foreign Key constraint violation
-- The INSERT statement conflicted with the FOREIGN KEY constraint
```

### 2. Change the employee number 10102 to 11111 in the works_on table

```sql
-- This will FAIL because EmpNo 11111 doesn't exist in Employee table
UPDATE Works_on 
SET EmpNo = 11111 
WHERE EmpNo = 10102;

-- Result: Error - Foreign Key constraint violation
```

### 3. Modify the employee number 10102 in the employee table to 22222

```sql
-- This will FAIL because EmpNo 10102 is referenced in Works_on table
UPDATE Employee 
SET EmpNo = 22222 
WHERE EmpNo = 10102;

-- Result: Error - Cannot update because of referential integrity
-- The UPDATE statement conflicted with the REFERENCE constraint
```

### 4. Delete the employee with id 10102

```sql
-- This will FAIL because EmpNo 10102 is referenced in Works_on table
DELETE FROM Employee 
WHERE EmpNo = 10102;

-- Result: Error - Cannot delete because of referential integrity
-- The DELETE statement conflicted with the REFERENCE constraint
```

---

## Table Modification

### 1. Add TelephoneNumber column to the employee table (Programmatically)

```sql
ALTER TABLE Employee
ADD TelephoneNumber nvarchar(20);
GO
```

### 2. Drop this column (Programmatically)

```sql
ALTER TABLE Employee
DROP COLUMN TelephoneNumber;
GO
```

### 3. Build a diagram to show Relations between tables

```sql
-- To create a database diagram in SQL Server Management Studio:
-- 1. In Object Explorer, expand the database
-- 2. Right-click on "Database Diagrams" folder
-- 3. Select "New Database Diagram"
-- 4. Add all tables (Department, Employee, Project, Works_on)
-- 5. The relationships will be displayed automatically
-- 6. Save the diagram

-- Relationships:
-- Employee.DeptNo -> Department.DeptNo (Many-to-One)
-- Works_on.EmpNo -> Employee.EmpNo (Many-to-One)
-- Works_on.ProjectNo -> Project.ProjectNo (Many-to-One)
```

---

## 2. Create Schemas and Transfer Tables

### A. Company Schema

```sql
-- Create Company Schema
CREATE SCHEMA Company;
GO

-- Transfer Department table to Company schema (Programmatically)
ALTER SCHEMA Company TRANSFER dbo.Department;
GO

-- Transfer Project table to Company schema (Using wizard or code)
ALTER SCHEMA Company TRANSFER dbo.Project;
GO
```

### B. Human Resource Schema

```sql
-- Create Human Resource Schema
CREATE SCHEMA [Human Resource];
GO

-- Transfer Employee table to Human Resource schema (Programmatically)
ALTER SCHEMA [Human Resource] TRANSFER dbo.Employee;
GO
```

---

## 3. Display Constraints for Employee Table

```sql
-- Query to display all constraints for Employee table
SELECT 
    CONSTRAINT_NAME,
    CONSTRAINT_TYPE,
    TABLE_NAME,
    COLUMN_NAME
FROM 
    INFORMATION_SCHEMA.CONSTRAINT_COLUMN_USAGE
WHERE 
    TABLE_NAME = 'Employee'
UNION
SELECT 
    TC.CONSTRAINT_NAME,
    TC.CONSTRAINT_TYPE,
    TC.TABLE_NAME,
    NULL AS COLUMN_NAME
FROM 
    INFORMATION_SCHEMA.TABLE_CONSTRAINTS TC
WHERE 
    TC.TABLE_NAME = 'Employee';
GO

-- Alternative detailed query
SELECT 
    obj.name AS ConstraintName,
    obj.type_desc AS ConstraintType,
    OBJECT_NAME(obj.parent_object_id) AS TableName,
    col.name AS ColumnName
FROM 
    sys.objects obj
LEFT JOIN 
    sys.columns col ON obj.parent_object_id = col.object_id
WHERE 
    obj.parent_object_id = OBJECT_ID('[Human Resource].Employee')
    AND obj.type IN ('PK', 'F', 'UQ', 'C', 'D');
GO
```

---

## 4. Create Synonym and Test Queries

```sql
-- Create Synonym for Employee table
CREATE SYNONYM Emp FOR [Human Resource].Employee;
GO

-- Test queries and results:

-- a. Select * from Employee
SELECT * FROM Employee;
-- Result: ERROR - Invalid object name 'Employee' 
-- (because table was moved to [Human Resource] schema)

-- b. Select * from [Human Resource].Employee
SELECT * FROM [Human Resource].Employee;
-- Result: SUCCESS - Returns all employee records

-- c. Select * from Emp
SELECT * FROM Emp;
-- Result: SUCCESS - Returns all employee records
-- (Synonym works correctly)

-- d. Select * from [Human Resource].Emp
SELECT * FROM [Human Resource].Emp;
-- Result: ERROR - Invalid object name '[Human Resource].Emp'
-- (Synonym doesn't include schema prefix)
```

---

## 5. Increase Budget for Manager 10102's Project

```sql
-- Increase the budget by 10% for projects where manager number is 10102
UPDATE Company.Project
SET Budget = Budget * 1.10
WHERE ProjectNo IN (
    SELECT ProjectNo 
    FROM Works_on 
    WHERE EmpNo = 10102 AND Job = 'Manager'
);
GO

-- Verify the update
SELECT * FROM Company.Project;
```

---

## 6. Change Department Name for Employee James

```sql
-- Change the department name to 'Sales' for the department where James works
UPDATE Company.Department
SET DeptName = 'Sales'
WHERE DeptNo = (
    SELECT DeptNo 
    FROM [Human Resource].Employee 
    WHERE EmpFname = 'James'
);
GO

-- Verify the update
SELECT * FROM Company.Department;
```

---

## 7. Change Enter Date for Employees in Project p1 and Sales Department

```sql
-- Change enter date to 12.12.2007 for employees in project p1 who belong to Sales department
UPDATE Works_on
SET Enter_Date = '2007-12-12'
WHERE ProjectNo = 'p1'
AND EmpNo IN (
    SELECT e.EmpNo 
    FROM [Human Resource].Employee e
    INNER JOIN Company.Department d ON e.DeptNo = d.DeptNo
    WHERE d.DeptName = 'Sales'
);
GO

-- Verify the update
SELECT * FROM Works_on WHERE ProjectNo = 'p1';
```

---

## 8. Delete Works_on Records for Employees in KW Department

```sql
-- Delete information from works_on table for employees in department located in KW
DELETE FROM Works_on
WHERE EmpNo IN (
    SELECT e.EmpNo 
    FROM [Human Resource].Employee e
    INNER JOIN Company.Department d ON e.DeptNo = d.DeptNo
    WHERE d.Location = 'KW'
);
GO

-- Verify the deletion
SELECT * FROM Works_on;
```

---

## 9. Create Login and Grant Permissions (ITI Database)

```sql
-- Switch to ITI Database
USE ITI;
GO

-- Create SQL Server Login
CREATE LOGIN ITIStud WITH PASSWORD = 'Password123!';
GO

-- Create database user for the login
CREATE USER ITIStud FOR LOGIN ITIStud;
GO

-- Grant SELECT and INSERT permissions on Student table
GRANT SELECT, INSERT ON Student TO ITIStud;
GO

-- Grant SELECT and INSERT permissions on Course table
GRANT SELECT, INSERT ON Course TO ITIStud;
GO

-- Deny DELETE and UPDATE permissions on Student table
DENY DELETE, UPDATE ON Student TO ITIStud;
GO

-- Deny DELETE and UPDATE permissions on Course table
DENY DELETE, UPDATE ON Course TO ITIStud;
GO

-- Verify permissions
SELECT 
    prin.name AS UserName,
    perm.permission_name,
    perm.state_desc,
    obj.name AS ObjectName
FROM 
    sys.database_permissions perm
INNER JOIN 
    sys.database_principals prin ON perm.grantee_principal_id = prin.principal_id
INNER JOIN 
    sys.objects obj ON perm.major_id = obj.object_id
WHERE 
    prin.name = 'ITIStud';
GO
```

---

## Summary

This lab covers:

1. ✅ Database creation with multiple file groups
2. ✅ Table creation with various constraints (PK, FK, Unique, NOT NULL, Rules, Defaults)
3. ✅ User-defined data types with rules and defaults
4. ✅ Testing referential integrity
5. ✅ Table modifications (ALTER TABLE)
6. ✅ Schema creation and table transfer
7. ✅ Querying constraints
8. ✅ Creating and using synonyms
9. ✅ Data manipulation (UPDATE, DELETE with subqueries)
10. ✅ Security (Login creation and permission management)

---

## Notes

- All file paths in the database creation should be adjusted to match your SQL Server installation directory
- When using the wizard, follow the GUI steps but the code provided achieves the same result
- Referential integrity constraints prevent invalid data modifications
- Synonyms provide alternative names for database objects
- Always test security permissions in a development environment first
