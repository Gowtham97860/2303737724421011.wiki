CREATE TABLE


CREATE TABLE employes ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );  INSERT INTO employes (id, name, jobdesp, salary) VALUES (1,'Deena', 'Software Engineer', 70000.00), (2, 'Mani', 'Data Analyst', 65000.00), (3, 'Kanesh', 'HR Manager', 60000.00), (4, 'Dharaneesh', 'Marketing Specialist', 55000.00), (5, 'Jana', 'Product Manager', 80000.00); select * from employes;  
![image](https://github.com/user-attachments/assets/37342364-50db-495f-ad9e-02bb9a0ab2d1)
WHERE
SELECT * FROM employes WHERE salary > 60000;
![image](https://github.com/user-attachments/assets/1c4e0e93-ed75-4edf-9861-0909cbcd7d55)
AND
SELECT * FROM employes WHERE jobdesp = 'Software Engineer' AND salary > 65000;
![image](https://github.com/user-attachments/assets/08800572-ebd1-40b8-910f-57a3e66d4019)
OR
SELECT * FROM employees WHERE jobdesp = 'Data Analyst' OR jobdesp = 'HR Manager';
![image](https://github.com/user-attachments/assets/5d95743f-0b2f-4682-b077-8078472d212d)
IN
SELECT * FROM employees WHERE name IN ('Dev', 'Mukesh', 'Dharaneesh');
![image](https://github.com/user-attachments/assets/50fb13ee-d9e6-406d-905e-ff746b5a4354)
NOT IN
SELECT * FROM employees WHERE jobdesp NOT IN ('Product Manager', 'HR Manager');
![image](https://github.com/user-attachments/assets/52027f56-5cb4-4eb0-b2ae-1a22d2060632)
LIKE
SELECT * FROM employees WHERE name LIKE 'D%';
![image](https://github.com/user-attachments/assets/4f97539c-06e8-459b-b1ba-ab8d3207267c)
UPDATE
UPDATE employes SET salary = 75000.00 WHERE name = 'Deena';
![image](https://github.com/user-attachments/assets/9d5dd379-e4fd-4d95-87fd-f6106fb01d58)
EXPLANATION

1.WHERE Clause: Retrieves employees with a salary greater than 60,000.

2.AND Clause: Retrieves employees who are Software Engineers and earn more than 65,000.

3.OR Clause: Retrieves employees who are either Data Analysts or HR Managers.

4.IN Clause: Retrieves employees whose names are Dev, Mukesh, or Dharshan.

5.NOT IN Clause: Retrieves employees whose job description is not Product Manager or HR Manager.

6.LIKE Clause: Retrieves employees whose names start with the letter 'D'.

7.** UPDATE Clause:** Updates the salary of the employee 'Dev' to 75,000

