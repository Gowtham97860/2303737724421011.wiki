Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

CREATE TABLE em ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );
INSERT INTO em (emp_id,ename, job_desc, salary, pan) VALUES (1,'Aakash', 'Manager', 200000, 'ABCDE1234F'), (2,'Amar', 'Developer', 300000, 'FGHIJ5678K'), (3,'Sunil', 'unassigned', 150000, 'KLMNO9876P'); 
![image](https://github.com/user-attachments/assets/31465144-d6e7-4ad4-a46f-9274d2f5f095)

ERRORS

SELECT * FROM em;

![image](https://github.com/user-attachments/assets/14a2fb90-3eb1-48d7-90e5-0a2ab76bd9df)


EXPLANATION
PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.
NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.
DEFAULT: Specifies a default value for a column when no value is provided during record insertion.
UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.