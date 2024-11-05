CREATE TABLE students ( id INT PRIMARY KEY, name VARCHAR(50), gpa DECIMAL(3, 2) );
INSERT INTO students (id, name, gpa) VALUES (1, 'Soundar', 3.75), (2, 'Vinoth', 3.60), (3, 'John', 3.90), (4, 'Jana', 3.45), (5, 'Sam', 5.80), (6, 'Dinesh', 4.50), (7, 'Gowtham, 2.95), (8, 'Dharshan', 6.70);

![image](https://github.com/user-attachments/assets/998ab556-a869-416f-934b-02d2f0bce625)
EXPLANATION
CREATE TABLE: Creates a table named students with columns id, name, and gpa.
INSERT INTO: Adds 8 rows of student data with their ID, name, and GPA.
SELECT * FROM students: Retrieves and displays all records from the students table.