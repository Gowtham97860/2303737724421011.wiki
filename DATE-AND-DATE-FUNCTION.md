CREATE TABLE Studentattendance ( student_id INT PRIMARY KEY, student_name VARCHAR(100), attendance_date DATE DEFAULT CURRENT_DATE, status VARCHAR(10) ); INSERT INTO Studentattendance (student_id, student_name, status) VALUES (1, 'Gowtham', 'Present'); select * from Studentattendance;
![image](https://github.com/user-attachments/assets/00d93715-562c-4f8e-b7a4-0a70602ce942)
EXPLANATION

1.DATE is used for date values (year, month, day). 2.The function used is CURRENT_DATE.