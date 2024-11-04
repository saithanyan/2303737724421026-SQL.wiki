CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    item_name VARCHAR(100),
    order_amount DECIMAL(10, 2),
    order_date DATE
);

INSERT INTO Orders (order_id, item_name, order_amount, order_date)
VALUES
    (1, 'Desktop', 1200.00, '2024-09-20'),
    (2, 'Monitor', 250.00, '2024-09-21'),
    (3, 'Keyboard', 45.00, '2024-09-22'),
    (4, 'Mouse', 25.00, '2024-09-23'),
    (5, 'Printer', 200.00, '2024-09-24');

SELECT * FROM Orders;

![image](https://github.com/user-attachments/assets/cb055ba5-adb6-4702-a566-7e9a3449daf4)

## GROUP BY
SELECT item_name, SUM(order_amount) AS total_sales
FROM Orders
GROUP BY item_name;

![image](https://github.com/user-attachments/assets/4c92334e-7ffa-4cfc-bf32-b6bda79d6764)

## HAVING
SELECT item_name, SUM(order_amount) AS total_sales
FROM Orders
GROUP BY item_name
HAVING SUM(order_amount) > 200;

![image](https://github.com/user-attachments/assets/cdb86e3c-a775-431a-88b8-0f1b33e6639e)

## EXPLANATION

GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.

