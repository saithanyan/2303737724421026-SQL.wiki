CREATE TABLE Teams (
    TeamID INT PRIMARY KEY,
    TeamName VARCHAR(50)
);

CREATE TABLE Members (
    MemberID INT PRIMARY KEY,
    MemberName VARCHAR(50),
    TeamID INT,
    FOREIGN KEY (TeamID) REFERENCES Teams(TeamID)
);
INSERT INTO Teams (TeamID, TeamName)
VALUES 
    (1, 'Design'),
    (2, 'Development'),
    (3, 'Sales');
INSERT INTO Members (MemberID, MemberName, TeamID)
VALUES 
    (1, 'Ravi', 1),
    (2, 'Anjali', 2),
    (3, 'Kiran', NULL),
    (4, 'Sara', 1);

SELECT * FROM Members;
SELECT * FROM Teams;

![image](https://github.com/user-attachments/assets/e732c8de-dda9-4ed8-918d-d7bba271b788)

![image](https://github.com/user-attachments/assets/be4c2e2f-3653-438a-8242-ea731b22d74e)

## INNER JOIN
SELECT Members.MemberID, Members.MemberName, Teams.TeamName
FROM Members
INNER JOIN Teams ON Members.TeamID = Teams.TeamID;

![image](https://github.com/user-attachments/assets/fa17ee25-5929-43dd-920f-74bf59aa0dab)

## LEFT JOIN
SELECT Members.MemberID, Members.MemberName, Teams.TeamName
FROM Members
LEFT JOIN Teams ON Members.TeamID = Teams.TeamID;

![image](https://github.com/user-attachments/assets/233a3a3f-61dd-42f3-97eb-0f477bcad652)

## RIGHT JOIN
SELECT Members.MemberID, Members.MemberName, Teams.TeamName
FROM Members
RIGHT JOIN Teams ON Members.TeamID = Teams.TeamID;

![image](https://github.com/user-attachments/assets/6eec2d65-c97d-4811-bde2-75d03a2e0e99)

## EXPLANATION

INNER JOIN: Returns rows with matching values in both tables.

LEFT JOIN: Returns all rows from the left table, with matched rows from the right or NULL if no match.

RIGHT JOIN: Returns all rows from the right table, with matched rows from the left or NULL if no match.

FULL OUTER JOIN: Returns all rows from both tables, with NULL for unmatched rows in either table.