## CREATE TABLE
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    job_title VARCHAR(100),
    emp_salary DECIMAL(10, 2)
);

INSERT INTO Employees (emp_id, emp_name, job_title, emp_salary) 
VALUES 
    (1, 'Alice', 'Web Developer', 75000.00), 
    (2, 'Bob', 'Data Scientist', 85000.00), 
    (3, 'Charlie', 'Project Coordinator', 60000.00), 
    (4, 'Diana', 'Graphic Designer', 50000.00), 
    (5, 'Eve', 'Business Analyst', 70000.00);

SELECT * FROM Employees;

![image](https://github.com/user-attachments/assets/e0f53b54-de69-4ed5-a92d-1222a8c26121)

## WHERE
SELECT * FROM Employees WHERE emp_salary > 60000;

![image](https://github.com/user-attachments/assets/072f163d-6e4b-49ac-b404-de6000846e1e)

## AND
SELECT * FROM Employees WHERE emp_salary > 60000 AND job_title LIKE '%Developer%';

![image](https://github.com/user-attachments/assets/ffdf6dc7-8007-44ec-80b3-29b16933460d)

## OR
SELECT * FROM Employees WHERE emp_name = 'Alice' OR emp_name = 'Diana';

![image](https://github.com/user-attachments/assets/01113a4d-47b6-49a1-a3ee-41dd8df44e2e)

## IN
SELECT * FROM Employees WHERE job_title IN ('Web Developer', 'Data Scientist');

![image](https://github.com/user-attachments/assets/ce090250-4688-41b0-b3e1-cc44e9eba277)

## NOT IN
SELECT * FROM Employees WHERE job_title NOT IN ('Graphic Designer', 'Project Coordinator');

![image](https://github.com/user-attachments/assets/1db5db46-1479-4906-b20d-552cdb82a089)

## LIKE
SELECT * FROM Employees WHERE emp_name LIKE 'A%';

![image](https://github.com/user-attachments/assets/11fa98a2-377b-4650-80ed-e234a6156b24)

## UPDATE
UPDATE Employees SET emp_salary = emp_salary * 1.10 WHERE emp_name = 'Eve';
SELECT * FROM Employees WHERE emp_name = 'Eve';

![image](https://github.com/user-attachments/assets/b32a9870-c688-44ed-ae8e-5aef66eda815)

## EXPLANATION

1.Table Creation: The `Employees` table is created with columns for ID, name, job title, and salary, with `emp_id` as the primary key.

2.Data Insertion: Five employee records are added, each with unique details.

3.Basic Querying: The `SELECT *` statement retrieves all employee records.

4.Filtering with WHERE: The `WHERE` clause filters records based on conditions, like salary thresholds.

5.AND/OR Conditions: `AND` combines multiple conditions, while `OR` retrieves records matching any specified condition.

6.IN and NOT IN: `IN` selects records matching any value from a list, and `NOT IN` excludes those records.

7.Pattern Matching and Updates: The `LIKE` operator performs pattern matching, and the `UPDATE` statement modifies existing records, such as adjusting salaries.
