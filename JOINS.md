CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Employees ( EmpID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES (1, 'HR'), (2, 'Engineering'), (3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) VALUES (1, 'Gowtham', 1), (2, 'Mani', 2), (3, 'Nakul', NULL), (4, 'Dinesh', 1); 

SELECT * FROM Employees; SELECT * FROM Departments;
![image](https://github.com/user-attachments/assets/2b3bebdd-1a65-4681-abc8-587af4a85eec)
![image](https://github.com/user-attachments/assets/d70e447f-7603-48d2-b880-1b11d3fe832a)

INNER JOIN

![image](https://github.com/user-attachments/assets/c50aa265-90bf-455b-8b5c-e4f2729849be)

LEFT JOIN

SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees LEFT JOIN Departments ON Employees.DeptID = Departments.DeptID;
![image](https://github.com/user-attachments/assets/5567c53b-61eb-4ac1-b23d-b28ce18d5032)

RIGHT JOIN


SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees RIGHT JOIN Departments ON Employees.DeptID = Departments.DeptID;

![image](https://github.com/user-attachments/assets/81acb191-66b9-48d5-b2d7-77e1466954a5)

EXPLANATION

INNER JOIN: Returns rows with matching values in both tables.
LEFT JOIN: Returns all rows from the left table, with matched rows from the right or NULL if no match.
RIGHT JOIN: Returns all rows from the right table, with matched rows from the left or NULL if no match.
FULL OUTER JOIN: Returns all rows from both tables, with NULL for unmatched rows in either table.
