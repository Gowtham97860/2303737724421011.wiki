CREATE TABLE project ( project_id INT PRIMARY KEY , project_name VARCHAR(50) NOT NULL, start_date DATE, end_date DATE );

CREATE TABLE EMP ( emp_id INT PRIMARY KEY , emp_name VARCHAR(30) NOT NULL, job_title VARCHAR(20) DEFAULT 'unassigned', project_id INT, FOREIGN KEY (project_id) REFERENCES project(project_id) );

INSERT INTO project (project_id,project_name, start_date, end_date) VALUES (1,'App devop', '2024-05-05', '2024-06-06'), (2,'Financial management', '2024-02-12', '2024-08-08'); 

INSERT INTO ab (emp_id,emp_name, job_title, project_id) VALUES (1,'Thiru', 'Developer', 1), (2,'Tamil', 'Manager', 2); 

SELECT * FROM project;

SELECT * FROM EMP;
![image](https://github.com/user-attachments/assets/0edf8542-639e-468d-bedb-44b10dfbab19)
![image](https://github.com/user-attachments/assets/b5b7b7fa-5bc4-41ad-8acb-37380587a084)
EXPLANATION
A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.