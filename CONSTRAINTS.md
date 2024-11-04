Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(30) NOT NULL,
    position VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    tax_id VARCHAR(10) UNIQUE
);

INSERT INTO employees (employee_id, employee_name, position, salary, tax_id) VALUES 
    (1, 'Ravi', 'Analyst', 100000, 'QWERT1234Y'),
    (2, 'Meena', 'Consultant', 130000, 'ZXCVB5678M'),
    (3, 'Lakshmi', 'unassigned', 90000, 'ASDFG9876L');

SELECT * FROM employees;

![image](https://github.com/user-attachments/assets/3c5ca808-4cf7-4eaf-82e5-df069c090a14)
