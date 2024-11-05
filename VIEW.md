CREATE TABLE home ( id INT, column1 VARCHAR(50), column2 VARCHAR(50), status VARCHAR(10) );

INSERT INTO home (id, column1, column2, status) VALUES (1, 'Gowtham', 'London', 'active'), (2, 'Ram', 'Dubai', 'inactive'), (3, 'Virat', 'China', 'active'); 

SELECT * FROM home;
![image](https://github.com/user-attachments/assets/fc98ad09-bc74-417b-92cb-bd06a814ff3c)

VIEW


CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;
![image](https://github.com/user-attachments/assets/cb9e7585-2542-4697-98b4-1004111a9342)

EXPLANATION

A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.