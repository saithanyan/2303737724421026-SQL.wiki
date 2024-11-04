CREATE TABLE university (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    major VARCHAR(50),
    age INT,
    gpa DECIMAL(3, 2)
);

INSERT INTO university (student_id, student_name, major, age, gpa)
VALUES
    (1, 'Aditi', 'Physics', 21, 3.8),
    (2, 'Rohan', 'Mathematics', 20, 3.6),
    (3, 'Priya', 'Chemistry', 22, 3.7),
    (4, 'Naveen', 'Biology', 19, 3.9),
    (5, 'Karthik', 'Physics', 21, 3.5);

SELECT * FROM university;

![image](https://github.com/user-attachments/assets/8f32dec7-ebe5-43e8-928a-d2ffbe2ab921)

## AGGREGATE FUNCTION

## COUNT
SELECT COUNT(*) AS total_students FROM university;

![image](https://github.com/user-attachments/assets/8f316779-93e7-4b0f-8064-7cfb291384da)

## SUM
SELECT SUM(gpa) AS total_gpa FROM university;

![image](https://github.com/user-attachments/assets/e2b70903-1d3c-4918-b796-40e9393a8991)

## AVG
SELECT AVG(gpa) AS average_gpa FROM university;

![image](https://github.com/user-attachments/assets/045e4269-cda8-4e25-b74d-12f40248b688)

## MAX AND MIN
SELECT MAX(gpa) AS max_gpa FROM university;,SELECT MIN(gpa) AS min_gpa FROM university;

![image](https://github.com/user-attachments/assets/69c69e1b-6d26-4679-af78-84d8db28d7f3)

## STRING FUNCTIONS
## UPPER

SELECT student_id, UPPER(student_name) AS student_name_upper, major, age, gpa FROM university;
![image](https://github.com/user-attachments/assets/6910a3ac-39e4-4b59-8b00-d69515c405f4)

## CONCAT
SELECT student_id, CONCAT(student_name, ' - ', major) AS student_major, age, gpa FROM university;

![image](https://github.com/user-attachments/assets/608d6d99-8067-49da-810a-a91d329eb8d1)

## EXPLANATION

1.COUNT(): Returns the total number of rows that match a condition.

2.SUM(): Calculates the total sum of a numeric column.

3.AVG(): Computes the average value of a numeric column.

4.MAX(): Finds the highest value in a column.

5.MIN(): Finds the lowest value in a column.

6.UPPER(): Converts a string to uppercase.

7.CONCAT(): Joins two or more strings into a single string (use || for SQLite).