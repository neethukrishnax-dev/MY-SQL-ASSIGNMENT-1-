1)Database Creation
  DROP DATABASE IF EXISTS employee;
  CREATE DATABASE employee;
  USE employee;
2)Departments Table
  CREATE TABLE departments (
  department_id INT PRIMARY KEY,
  department_name VARCHAR(100) NOT NULL UNIQUE);
3)Location Table
  CREATE TABLE location (
  location_id INT AUTO_INCREMENT PRIMARY KEY,
  location VARCHAR(30) NOT NULL UNIQUE);
4)Employees Table
  CREATE TABLE employees (
  employee_id INT PRIMARY KEY,
  employee_name VARCHAR(50) NOT NULL,
  gender ENUM('M','F'),
  age INT CHECK (age >= 18),
  hire_date DATE DEFAULT (CURRENT_DATE),
  designation VARCHAR(100),
  department_id INT,
  location_id INT,
  salary DECIMAL(10,2),
  FOREIGN KEY (department_id) REFERENCES departments(department_id),
  FOREIGN KEY (location_id) REFERENCES location(location_id));
5)Add Email Column
  ALTER TABLE employees
  ADD COLUMN email VARCHAR(100);
  Modify Designation Column
  ALTER TABLE employees
  MODIFY COLUMN designation VARCHAR(150);
  Drop Age Column
  ALTER TABLE employees
  DROP COLUMN age;
  Rename Hire Date Column
  ALTER TABLE employees
  RENAME COLUMN hire_date TO date_of_joining;
6)Rename Tables
  RENAME TABLE departments TO Departments_Info;
  RENAME TABLE location TO Locations;
7) TRUNCATE Command
   TRUNCATE TABLE employees;
8) DROP TABLE employees;
   DROP DATABASE employee;
9) Database Recreation
    DROP DATABASE IF EXISTS employee;
     DATABASE employee;
     USE employee;




