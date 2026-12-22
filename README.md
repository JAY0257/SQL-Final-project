University Course Management Database (UniversityCourseDB)

This repository contains the SQL script (Final Project.sql) for creating, populating, and querying a relational database designed to manage university departments, students, courses, instructors, and course enrollments.

Database Schema

The database consists of five normalized tables linked by primary and foreign keys:

Departments

DepartmentID (INT, Primary Key)

DepartmentName (VARCHAR(100), Not Null)

Students

StudentID (INT, Primary Key)

FirstName (VARCHAR(50), Not Null)

LastName (VARCHAR(50), Not Null)

Email (VARCHAR(100), Unique, Not Null)

BirthDate (DATE)

EnrollmentDate (DATE, Not Null)

Courses

CourseID (INT, Primary Key)

CourseName (VARCHAR(100), Not Null)

DepartmentID (INT, Foreign Key → Departments.DepartmentID)

Credits (INT, Not Null)

Instructors

InstructorID (INT, Primary Key)

FirstName (VARCHAR(50), Not Null)

LastName (VARCHAR(50), Not Null)

Email (VARCHAR(100), Unique, Not Null)

DepartmentID (INT, Foreign Key → Departments.DepartmentID)

Salary (DECIMAL(10, 2), Default 0.00)

Enrollments

EnrollmentID (INT, Primary Key)

StudentID (INT, Foreign Key → Students.StudentID, ON DELETE CASCADE)

CourseID (INT, Foreign Key → Courses.CourseID, ON DELETE CASCADE)

EnrollmentDate (DATE, Not Null)

Features & SQL Operations Included

1. Initial Data Seeding

Populates each table with initial sample records for Computer Science and Mathematics departments, students (John Doe, Jane Smith), courses (Introduction to SQL, Data Structures), instructors (Alice Johnson, Bob Lee), and corresponding enrollments.

2. CRUD Operations

Demonstrates full Create, Read, Update, and Delete workflows:

CREATE: Inserts temporary records for a Physics department, student Mike Brown, course Quantum Mechanics, instructor Carol White, and an enrollment record.

READ: Retrieves all records from each table using SELECT *.

UPDATE: Modifies the temporary records (e.g., renaming Physics to Applied Physics, updating email, credits, salary, and enrollment date).

DELETE: Cleans up the temporary records added during the demonstration.

3. Analytical & Reporting Queries

The script includes queries showcasing various SQL concepts:

Filtering: Students enrolled after 2022 and courses in the Mathematics department (limited to 5).

Aggregation & Grouping:

Courses with more than 5 enrolled students.

Average course credits.

Maximum salary among Computer Science instructors.

Total unique enrolled students per department (using LEFT JOIN).

Set/Membership Logic:

Students enrolled in both Introduction to SQL and Data Structures.

Students enrolled in either Introduction to SQL or Data Structures.

Joins: Examples of both INNER JOIN and LEFT JOIN across Students, Enrollments, and Courses.

Subqueries: Finding students enrolled in courses with more than 10 enrollments.

Scalar & String Functions:

Extracting the enrollment year with YEAR(EnrollmentDate).

Concatenating instructor first and last names with CONCAT().

Window Functions: Calculating a running total of enrollments ordered by EnrollmentDate and EnrollmentID.

Conditional Logic: Classifying students as 'Senior' or 'Junior' based on whether they have been enrolled for more than 4 years using CASE and TIMESTAMPDIFF().

How to Run

Prerequisites: MySQL Server (uses MySQL-specific syntax such as YEAR(), TIMESTAMPDIFF(), CURDATE(), and LIMIT).

Execution:

Open your MySQL client (e.g., MySQL Workbench, DBeaver, or the mysql CLI).

Run the entire Final Project.sql script:

mysql -u your_username -p < "Final Project.sql"


The script will automatically create the UniversityCourseDB database, build the tables, seed the data, execute the CRUD operations, and run all reporting queries.
