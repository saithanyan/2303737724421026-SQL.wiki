CREATE TABLE department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL,
    established_date DATE,
    location VARCHAR(50)
);

CREATE TABLE employee (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30) NOT NULL,
    role VARCHAR(20) DEFAULT 'unassigned',
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);

INSERT INTO department (dept_id, dept_name, established_date, location)
VALUES
    (1, 'Research and Development', '2020-03-01', 'New York'),
    (2, 'Human Resources', '2021-07-15', 'Los Angeles');

INSERT INTO employee (emp_id, emp_name, role, dept_id)
VALUES
    (1, 'Alice', 'Researcher', 1),
    (2, 'Bob', 'HR Manager', 2),
    (3, 'Charlie', 'Analyst', 1);

SELECT * FROM department;

SELECT * FROM employee;
![image](https://github.com/user-attachments/assets/527b663a-97e5-470b-9f21-88b72bf19bd1)

## EXPLANATION

A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.