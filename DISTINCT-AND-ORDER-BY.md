CREATE TABLE departments ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) );

INSERT INTO departments (dept_id, dept_name) VALUES (1, 'Engineering'), (2, 'Marketing'), (3, 'HR'), (4, 'Finance'), (5, 'Marketing'), (6, 'Engineering'); select * from departments;
![image](https://github.com/user-attachments/assets/8e355f72-e5a3-4ef7-9385-fdc53cfb753f)
DISTINCT

SELECT DISTINCT dept_name FROM department;
![image](https://github.com/user-attachments/assets/43b27c19-df91-4709-9e30-a6e1b7a4f536)
ORDER BY

SELECT * FROM departments ORDER BY dept_name ASC;
![image](https://github.com/user-attachments/assets/09cd7805-9ea1-4d0e-8ac8-c985de3f0316)
EXPLANATION

DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.