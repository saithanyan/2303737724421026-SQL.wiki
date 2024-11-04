CREATE TABLE AttendanceRecords (
    record_id INT PRIMARY KEY,
    attendee_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    attendance_status VARCHAR(10)
);

INSERT INTO AttendanceRecords (record_id, attendee_name, attendance_status) VALUES 
    (1, 'Amit', 'Present');

SELECT * FROM AttendanceRecords;
![image](https://github.com/user-attachments/assets/4a66c574-78b2-4ed0-bd1f-1df7e71e1bb2)

## EXPLANATION
1.DATE is used for date values (year, month, day). 2.The function used is CURRENT_DATE.