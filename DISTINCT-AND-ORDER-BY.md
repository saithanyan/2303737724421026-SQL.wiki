CREATE TABLE departments ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) );

INSERT INTO departments (dept_id, dept_name) VALUES (1, 'Engineering'), (2, 'Marketing'), (3, 'HR'), (4, 'Finance'), (5, 'Marketing'), (6, 'Engineering'); select * from departments;

![image](https://github.com/user-attachments/assets/bfcb1d8d-9020-4c16-bc49-2dcf0b7a52e3)

## DISTINCT
SELECT DISTINCT division_name FROM Divisions;

![image](https://github.com/user-attachments/assets/82d7f8c5-09c7-4e3c-9aed-e924218bf9d0)

## ORDER BY
SELECT * FROM Divisions ORDER BY division_name ASC;
![image](https://github.com/user-attachments/assets/1d772f29-43b8-48c9-9135-91be7a250bdf)

## EXPLANATION
DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.

