CREATE TABLE college ( student_id INT PRIMARY KEY, student_name VARCHAR(50), department VARCHAR(50), age INT, marks INT ); INSERT INTO college (student_id, student_name, department, age, marks) VALUES (1, 'Gowtham', 'IT', 21, 86), (2, 'Vishal', 'IT', 22, 93), (3, 'Sanjay', 'EEE', 29, 77), (4, 'Kishore', 'MCT', 23, 90), (5, 'Jana', 'IT', 21, 96);
select * from college;
![image](https://github.com/user-attachments/assets/e084097b-029a-4d88-b272-74f3f954aa23)
AGGREGATE FUNCTION
COUNT
SELECT COUNT(*) AS student_count FROM college;
![image](https://github.com/user-attachments/assets/58246b13-d0b5-4856-85a9-0470eae2c3da)
SUM
SELECT SUM(marks) AS total_marks FROM college;
![image](https://github.com/user-attachments/assets/8b701902-ed06-43e6-a7f5-42aa129ea9ac)
AVG
SELECT AVG(marks) AS average_marks FROM college;
![image](https://github.com/user-attachments/assets/5732eaa2-ae2a-4b3f-9d1b-e0f16cdee252)
MAX AND MIN
SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM college;
![image](https://github.com/user-attachments/assets/718a49b5-efe3-4f6c-9da2-d2ae26f95c53)
STRING FUNCTIONS
UPPER
SELECT UPPER(student_name) AS name_upper FROM college;
![image](https://github.com/user-attachments/assets/8f31bb8e-d220-42c3-b2c6-8f1aa28e1f26)
CONCAT
SELECT student_name || ' - ' || department AS name_department FROM college;
![image](https://github.com/user-attachments/assets/e8fe9bb2-0fd0-4d3e-8d2b-edbe9f8591a4)
EXPLANATION

COUNT(): Returns the total number of rows that match a condition.
SUM(): Calculates the total sum of a numeric column.
AVG(): Computes the average value of a numeric column.
MAX(): Finds the highest value in a column.
MIN(): Finds the lowest value in a column.
UPPER(): Converts a string to uppercase.
CONCAT(): Joins two or more strings into a single string (use || for SQLite).