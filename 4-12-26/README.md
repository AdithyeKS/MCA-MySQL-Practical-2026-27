# CityCare Hospital Database – MySQL Practical

## 1. Practical Overview

**Date:** 04 December 2026  
**Student:** Adithye K S  
**Register Number:** 26PMC105  
**Database:** `citycare_db`

### Aim

To create a hospital database using MySQL and understand how SQL constraints maintain data accuracy and consistency.

### Problem Statement

A hospital needs to maintain information about its departments, doctors, patients, and appointments. Without proper database rules, duplicate information, invalid values, and incorrect relationships may be stored.

### Solution

We create a relational database with four tables and apply SQL constraints to prevent invalid data.

## 2. Database and Table Creation

### Database

```sql
CREATE DATABASE citycare_db;
USE citycare_db;
```

**Explanation:** Creates the hospital database and selects it for further operations.

**Expected Result:** The database is created and selected successfully.

### Tables

| Table | Purpose |
|---|---|
| department | Stores department information |
| doctor | Stores doctor information |
| patient | Stores patient information |
| appointment | Stores appointment information |

**Screenshot – Database and Tables**

<img width="1462" height="626" alt="Screenshot 2026-12-07 111259" src="https://github.com/user-attachments/assets/17c36181-1955-466d-9853-fa5157d087b0" />

<img width="1446" height="592" alt="Screenshot 2026-12-07 111340" src="https://github.com/user-attachments/assets/cfe86849-d9bf-43e5-91f5-e202148de1b0" />

<img width="1043" height="626" alt="Screenshot 2026-12-07 111417" src="https://github.com/user-attachments/assets/28e0919f-91f3-4e77-8851-6f37f34aba8a" />

<img width="1161" height="622" alt="Screenshot 2026-12-07 111437" src="https://github.com/user-attachments/assets/4498db54-e4ab-4779-92e7-fb03e8475c1e" />

<img width="1052" height="610" alt="Screenshot 2026-12-07 111444" src="https://github.com/user-attachments/assets/b4cc84e7-d38e-4601-8394-8a2e6a50e91c" />

## 3. SQL Constraints Used

### 3.1 PRIMARY KEY

**Problem:** Two records should not have the same primary ID.

**Solution:** PRIMARY KEY uniquely identifies each record.

**Expected Result:** Duplicate primary key values are rejected.

### 3.2 AUTO_INCREMENT

**Purpose:** Automatically generates a new ID when a record is inserted.

**Expected Result:** MySQL generates the next available ID.

### 3.3 NOT NULL

**Problem:** Important information should not be left empty.

**Solution:** NOT NULL prevents inserting NULL into a required column.

**Expected Result:** MySQL rejects the insertion when a required value is missing.

### 3.4 UNIQUE

**Problem:** Duplicate phone numbers should not be accepted where uniqueness is required.

**Solution:** UNIQUE prevents duplicate values in the specified column.

**Expected Result:** MySQL returns duplicate-entry error 1062.

### 3.5 FOREIGN KEY

**Problem:** A doctor should not be assigned to a department that does not exist.

**Solution:** FOREIGN KEY connects related tables and checks whether the referenced record exists.

**Expected Result:** MySQL rejects an invalid reference with error 1452.

### 3.6 CHECK

**Problem:** Invalid values, such as an unsupported blood group, should not be accepted.

**Solution:** CHECK validates data against a specified condition.

**Expected Result:** MySQL returns check constraint error 3819 when the condition is violated.

### 3.7 DEFAULT

**Purpose:** Automatically assigns a predefined value when an optional column is not provided.

**Expected Result:** MySQL inserts the default value.

## 4. Inserting Sample Records

Insert sample records into the department, doctor, patient, and appointment tables.

**Explanation:** INSERT INTO is used to add new records to a table.

**Expected Result:** The records are stored successfully if all constraints are satisfied.

**Screenshot – Inserted Records**

<img width="1040" height="605" alt="Screenshot 2026-12-07 112526" src="https://github.com/user-attachments/assets/d63b56a3-2de3-4dff-b850-b7fbfafdc460" />

<img width="1107" height="587" alt="Screenshot 2026-12-07 112612" src="https://github.com/user-attachments/assets/dd5aad0a-2eb3-4678-b270-29e1ac624492" />

<img width="1142" height="607" alt="image" src="https://github.com/user-attachments/assets/48d407d7-3b1b-4cab-bc56-f40cd22bf1cd" />

<img width="940" height="616" alt="image" src="https://github.com/user-attachments/assets/175ed136-7dbe-4706-ad5a-b95e08abd9d8" />


## 5. Constraint Testing and Error Handling

This section demonstrates how the database handles invalid data.

| Test | Problem | Expected MySQL result |
|---|---|---|
| Foreign key test | Referencing a non-existing department ID | Error 1452 |
| CHECK test | Inserting an invalid blood group | Error 3819 |
| UNIQUE test | Inserting a duplicate phone number | Error 1062 |
| NOT NULL test | Leaving a required column empty | NOT NULL constraint error |

### Why did these errors occur?

These errors are not database failures. They show that the constraints are working and preventing invalid records from being inserted.

**Screenshots – Constraint Testing**


<img width="1482" height="313" alt="Screenshot 2026-12-07 112826" src="https://github.com/user-attachments/assets/369f9419-56c1-4703-a5c0-0ab280f6c567" />


## 6. Verifying the Database

```sql
SHOW TABLES;

SELECT * FROM department;
SELECT * FROM doctor;
SELECT * FROM patient;
SELECT * FROM appointment;
```

**Explanation:** SELECT retrieves records from the tables. SHOW TABLES displays the tables available in the selected database.

**Expected Result:** The database tables and their stored records are displayed.


## 7. What We Learned

- How to create a database and tables in MySQL.
- How to establish relationships between tables.
- How to use PRIMARY KEY and FOREIGN KEY.
- How to apply NOT NULL, UNIQUE, CHECK, DEFAULT, and AUTO_INCREMENT.
- How to test database constraints.
- How to identify and understand MySQL error messages.
- How constraints help maintain data integrity.

## 8. Conclusion

The CityCare Hospital Database practical demonstrates how MySQL can be used to create and manage a relational database. By applying SQL constraints and testing invalid records, we understand how a database prevents duplicate, incomplete, and inconsistent information.

**Technology Used:** MySQL  
**Practical:** CityCare Hospital Database  
**Prepared by:** Adithye K S  
**Register Number:** 26PMC105
