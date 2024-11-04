CREATE TABLE learners (
    learner_id INT PRIMARY KEY,
    learner_name VARCHAR(50),
    average_score DECIMAL(3, 2)
);

INSERT INTO learners (learner_id, learner_name, average_score) VALUES 
    (1, 'Amit', 3.85),
    (2, 'Priya', 3.60),
    (3, 'Ravi', 3.90),
    (4, 'Lakshmi', 3.50),
    (5, 'Meena', 3.70),
    (6, 'Karthik', 3.45),
    (7, 'Anu', 3.95),
    (8, 'Rajesh', 3.75);

SELECT * FROM learners;

![image](https://github.com/user-attachments/assets/e474078a-c94b-4e9a-b8da-19ace1f263aa)

## EXPLANATION
1.CREATE TABLE: Creates a table named students with columns id, name, and gpa.
2.INSERT INTO: Adds 8 rows of student data with their ID, name, and GPA.
3.SELECT * FROM students: Retrieves and displays all records from the students table.