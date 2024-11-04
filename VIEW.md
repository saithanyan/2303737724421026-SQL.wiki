CREATE TABLE Users (
    user_id INT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    account_status VARCHAR(10)
);

INSERT INTO Users (user_id, first_name, last_name, account_status) 
VALUES 
    (1, 'Aditi', 'Sharma', 'active'),
    (2, 'Rohan', 'Patel', 'inactive'),
    (3, 'Priya', 'Verma', 'active');

SELECT * FROM Users;

![image](https://github.com/user-attachments/assets/67dc6192-a1c7-460b-adf6-088841f052b2)

## VIEW

CREATE VIEW ActiveUsers AS
SELECT user_id, first_name, last_name
FROM Users
WHERE account_status = 'active';

SELECT * FROM ActiveUsers;

![image](https://github.com/user-attachments/assets/67ce6bba-c51e-4ee9-8616-e748084b999c)

## EXPLANATION
A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.