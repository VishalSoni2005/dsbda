# ALL STUDENT PROBLEMS

# 1

Write an application using HiveQL which will include ( Student Record)
A. Creating, Dropping, and altering Database tables.
B. Load table with data
C. Creating an external Hive table.

# ans;

a:
CREATE DATABASE student_db;
USE student_db;

-- Create Table
CREATE TABLE student (
sid INT,
sname STRING,
sgpa INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
STORED AS TEXTFILE;

-- Insert Data
INSERT INTO student VALUES (1, 'Vishal', 9);

-- Rename Table
ALTER TABLE student RENAME TO student_info;

-- Add New Column
ALTER TABLE student_info ADD COLUMNS (sbranch STRING);

-- Drop Table
DROP TABLE student_info;

b: load data
load data local INPATH '/usr/hadoop/student_info.txt' into table student_info;

c:
CREATE EXTERNAL TABLE student_ext (
sid INT,
sname STRING,
sgpa INT,
sbranch STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
LOCATION '/user/hadoop/student_data';

# 2

Write an application using HiveQL for Student information system which
will include
A. Creating, Dropping, and altering Database tables.

Table 1: Stu ID, Stu Name, Stu branch
Table2:StuID,Subject,Marks

B. Load table with data
C. Join tables with Hive(Table1andTable2)
D. Find list of students having marks greater than 80.

# ANS

a: creating altering table
-- Create Database
CREATE DATABASE student_db;
USE student_db;

-- Table 1
CREATE TABLE student (
sid INT,
sname STRING,
sbranch STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
STORED AS TEXTFILE;

-- Table 2
CREATE TABLE student_merit (
sid INT,
subject STRING,
marks INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
STORED AS TEXTFILE;

-- Rename Table
ALTER TABLE student RENAME TO student_cred;

b: load
load data local inpath '/home/hadoop/student_cred.txt' into table student_cred;
load data local inpath '/home/hadoop/student_merit.txt' into table student_merit;

c: join
SELECT s.sid, s.sname, s.sbranch,
m.subject, m.marks
FROM student_cred s
JOIN student_merit m
ON s.sid = m.sid;

d: agregate fn
SELECT s.sname, m.subject, m.marks
FROM student_cred s
JOIN student_merit m
ON s.sid = m.sid
WHERE m.marks > 80;

# ALL PATIENT PROBLEMS

Write an application using HiveQL which will include ( Patient Record )
A. Create a Table
B. Load table with data
C. Insert new values and field in the table
D. Join tables with Hive

a: creating table
create table patient (
pid int,
pname string,
pdisease string,
phealth string
)
row format delimited
feilds terminated by ','
lines terminated by '\n'
stored as textfile,

b: load data
load data local inpath './home/hadoop/patient_data.txt' into table patient;

c: inserting new values
INSERT INTO patient VALUES (1, 'Vishal', 'Glaucoma', 'Recovered');

-- Add new column
ALTER TABLE patient ADD COLUMNS (pfee INT COMMENT 'Paid');

d: join
create table patient_test (
pid int,
ptest string
)
row format delimited
fields terminated by ','
lines terminated by '\n'
stored as textfile;

insert into patient_test (1, 'glucoma test');

SELECT p.pid, p.pname, p.phealth, t.ptest
FROM patient p
JOIN patient_test t
ON p.pid = t.pid;

# ALL Employee PROBLEMS

Write an application using HiveQL for Employee information system which
will include
A. Creating, Dropping, and altering Database tables.

Table1:EmpID,EmpName,EmpDesignation,Dept.
Table 2:Emp ID, Salary, Leaves_Taken

B. Creating an external Hive table.

C. Load table with data, insert new values and field in the table, Join tables
with Hive(Table 1 and Table 2)

## ANS

A: create database emp_db;
use emp_db;

CREATE TABLE emp_details (
empId INT,
empName STRING,
empDesignation STRING,
dept STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
STORED AS TEXTFILE;

CREATE TABLE emp_salary (
empId INT,
salary INT,
leaves_taken INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
STORED AS TEXTFILE;

-- Insert Data
INSERT INTO emp_details VALUES (4, 'Amit', 'Manager', 'HR');

-- Add New Column
ALTER TABLE emp_details ADD COLUMNS (experience INT);

B: Creating new external table:
create EXTERNAL table emp_ext (
empId int,
empName string,
empDesignation string,
dept int
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
LOCATION '/user/hadoop/employee'; # 👉 ⚠️ Always use HDFS path, not ./employee

c: loading data in table
LOAD DATA LOCAL INPATH '/home/hadoop/emp_details.csv'
INTO TABLE emp_details;

LOAD DATA LOCAL INPATH '/home/hadoop/emp_salary.csv'
INTO TABLE emp_salary;

d: joining

SELECT e.emp_id, e.emp_name, e.emp_designation, e.dept, s.salary, s.leaves_taken
FROM emp_details e
JOIN emp_salary s
ON e.emp_id = s.emp_id;

# ALL flight PROBLEMS

Write an application using HiveQL for flight information system which will
include
A. Create a Table
B. Load table with data
C. Create index on Flight Information Table
D. Find the average departure delay per day in 2008.

## ANS

A: CREATE DATABASE flight_db;
USE flight_db;

CREATE TABLE flight (
flight_id INT,
flight_date STRING,
departure_delay INT
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\N'
STORED AS TEXTFILE;

B: LOAD DATA LOCAL INPATH '/home/hadoop/flight.csv'
INTO TABLE flight;

C: CREATE INDEX flight_index
ON TABLE flight (flight_id)
AS 'COMPACT'
WITH DEFERRED REBUILD;

ALTER INDEX flight_index ON flight REBUILD;

D: Select flight_date, AVG(departure_delay) as avg_delay from flight where flight_date LIKE "%2008" group by flight_date;
