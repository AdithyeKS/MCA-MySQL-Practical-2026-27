# Day 01 – MySQL Basics

## Introduction

This practical session focuses on the fundamentals of MySQL and relational database management. It covers database creation, table design, SQL constraints, and database operations using MySQL Workbench.

## Objectives

- Understand MySQL database fundamentals.
- Create and manage databases and tables.
- Implement SQL constraints.
- Establish relationships between tables.
- Test constraints using valid and invalid data.
- Understand database integrity and validation.

## Practical Environment

| Component | Details |
|---|---|
| Database | MySQL |
| Interface | MySQL Workbench |
| Version | Add installed MySQL version |
| Operating System | Windows |
| Database Name | college_db |

---

<<<<<<< Updated upstream
## 1. Database Creation

**Objective:** Create the college database for storing and managing college-related information.

**Concepts:** CREATE DATABASE, USE, SHOW DATABASES.

**Output:**

<img width="1917" height="1078" alt="Screenshot 2026-12-04 121035" src="https://github.com/user-attachments/assets/b664fd2c-9dac-4c2e-8621-2d3e0d363912" />

## 2. Department Table Creation

**Objective:** Create a department table to store department details.

**Concepts:** CREATE TABLE, PRIMARY KEY, AUTO_INCREMENT, NOT NULL, UNIQUE.

**Output:**



## 3. Student Table Creation

**Objective:** Create a student table to maintain student information and department relationships.

**Concepts:** Data types, PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, CHECK.

**Output:**

<img width="1741" height="991" alt="Screenshot 2026-12-04 122419" src="https://github.com/user-attachments/assets/b442ecd0-f371-48ac-8aed-7cec576e206f" />


## 4. Course Table Creation

**Objective:** Create a course table to maintain course names, codes, duration, and fee details.

**Concepts:** CREATE TABLE, PRIMARY KEY, AUTO_INCREMENT, NOT NULL, UNIQUE.

**Output:**

<img width="1917" height="727" alt="Screenshot 2026-12-04 122807" src="https://github.com/user-attachments/assets/ac0864be-6037-466d-95e2-decd026e07cb" />


## 5. SQL Constraints Implementation

**Objective:** Implement SQL constraints to maintain data accuracy, consistency, and integrity.

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies records |
| AUTO_INCREMENT | Generates automatic ID values |
| NOT NULL | Prevents NULL values |
| UNIQUE | Prevents duplicate values |
| DEFAULT | Assigns default values |
| CHECK | Validates specified conditions |
| FOREIGN KEY | Maintains table relationships |

**Output:**

<img width="1567" height="711" alt="Screenshot 2026-12-04 122853" src="https://github.com/user-attachments/assets/62bfa135-ae72-4960-a7ca-9aef4bfdd3c2" />
<img width="1657" height="728" alt="Screenshot 2026-12-04 122926" src="https://github.com/user-attachments/assets/cab597cb-b711-4030-9622-fa49454129ab" />

<img width="1658" height="921" alt="Screenshot 2026-12-04 123355" src="https://github.com/user-attachments/assets/91dedf2e-93e3-4b58-9305-73e1ade6d59f" />
<img width="1665" height="940" alt="Screenshot 2026-12-04 123406" src="https://github.com/user-attachments/assets/c94f3774-71c9-4b04-b037-8a7a495f4727" />
<img width="1663" height="767" alt="Screenshot 2026-12-04 124413" src="https://github.com/user-attachments/assets/779bf762-41ba-4a1f-99cc-1385889d17da" />


## 6. Constraint Testing and Verification

**Objective:** Perform experiments to verify how MySQL constraints prevent invalid data insertion and maintain data integrity.

### 6.1 Duplicate Primary Key

Attempted to insert a student using an existing student ID to test primary key uniqueness.

<img width="1903" height="1078" alt="Screenshot 2026-12-05 022428" src="https://github.com/user-attachments/assets/5b8493bf-c021-42ea-9b8b-4bfd07cee053" />


### 6.2 NOT NULL Constraint

Attempted to insert a student without a name to verify the NOT NULL constraint.

<img width="1668" height="965" alt="Screenshot 2026-12-05 023159" src="https://github.com/user-attachments/assets/bc927abd-b602-4092-bfb6-d018ffba6191" />


### 6.3 UNIQUE Constraint

Attempted to insert a duplicate email address to verify the UNIQUE constraint.

<img width="1677" height="946" alt="Screenshot 2026-12-05 023316" src="https://github.com/user-attachments/assets/7eeed420-50b8-4f14-a239-e8f8ec0e94f8" />


### 6.4 CHECK Constraint

Attempted to insert a student with age 15 to test the age validation condition.

<img width="1682" height="506" alt="Screenshot 2026-12-05 023414" src="https://github.com/user-attachments/assets/aa9eb7ef-94ed-4115-8553-d01c18832483" />


### 6.5 FOREIGN KEY Constraint

Attempted to insert a student with a non-existing department ID (99) to verify referential integrity.

<img width="1672" height="647" alt="Screenshot 2026-12-05 023528" src="https://github.com/user-attachments/assets/db674da3-3387-49ba-af61-1196e68f79e2" />


### 6.6 DEFAULT Constraint

Inserted a valid student without specifying the status column and verified the automatically assigned default value.

<img width="1700" height="766" alt="Screenshot 2026-12-05 023702" src="https://github.com/user-attachments/assets/525565fc-fac5-41ab-8524-5b9f05c28661" />


---

## SQL Concepts Learned

- Database and table creation.
- Data types and column definitions.
- SQL constraints and data validation.
- Primary key and foreign key relationships.
- Data insertion and retrieval.
- Table structure verification.
- Constraint testing and error handling.

## Learning Outcomes

After completing this practical, I gained hands-on experience in creating relational databases, designing tables, implementing SQL constraints, testing invalid data, and understanding how MySQL maintains data integrity.

## Conclusion

Successfully completed the MySQL Basics practical by creating the college database, implementing tables and constraints, performing constraint testing, and completing the library database assignment.

**Practical Status: Completed**
=======
Successfully created databases and tables,
implemented SQL constraints, and tested
database operations.
>>>>>>> Stashed changes
