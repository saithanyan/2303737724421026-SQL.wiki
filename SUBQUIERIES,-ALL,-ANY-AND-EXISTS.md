CREATE TABLE Customer (customer_id INT, customer_name VARCHAR(50),location VARCHAR(50));
CREATE TABLE Purchases (purchase_id INT,customer_id INT,total DECIMAL(10, 2)
);

INSERT INTO Customer (customer_id, customer_name, location)
VALUES 
    (1, 'Amit', 'New York'),
    (2, 'Leena', 'Mumbai'),
    (3, 'Carlos', 'Madrid');

INSERT INTO Purchases (purchase_id, customer_id, total)
VALUES 
    (1, 1, 1200),
    (2, 1, 800),
    (3, 2, 450),
    (4, 3, 900);

SELECT * FROM Customer;
SELECT * FROM Purchases;

![image](https://github.com/user-attachments/assets/dc3f1de4-b8f3-474c-861d-49aa4c7fc618)

## ALL
SELECT customer_name
FROM Customer
WHERE customer_id > ALL (SELECT customer_id FROM Purchases WHERE total > 0);

![image](https://github.com/user-attachments/assets/7adcaa34-7255-470b-85b4-e1398a734d20)

## ANY
SELECT customer_name
FROM Customer
WHERE customer_id = ANY (SELECT customer_id FROM Purchases);

![image](https://github.com/user-attachments/assets/5dd04bab-3467-4d1e-a167-d747b6556640)

## EXISTS
SELECT customer_name
FROM Customer c
WHERE EXISTS (SELECT 1 FROM Purchases p WHERE c.customer_id = p.customer_id);

![image](https://github.com/user-attachments/assets/4cde59a9-f641-4d05-adca-9cec391e3365)

## EXPLANATION

ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.

