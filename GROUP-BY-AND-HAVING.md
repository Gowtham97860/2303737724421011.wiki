CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Airpods', 1500.00, '2024-05-05'), (2, 'Airpods', 1400.00, '2024-03-12'), (3, 'Laptop', 800.00, '2024-02-24'), (4, 'Laptop', 750.00, '2024-10-18'), (5, 'Phone', 300.00, '2024-11-15'); SELECT * FROM SalesData;

![image](https://github.com/user-attachments/assets/8a5a7f72-c095-4416-b58c-a46d0c5e780e)

GROUP BY


CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Airpods', 1500.00, '2024-05-05'), (2, 'Airpods', 1400.00, '2024-03-12'), (3, 'Laptop', 800.00, '2024-02-24'), (4, 'Laptop', 750.00, '2024-10-18'), (5, 'Phone', 300.00, '2024-11-15'); SELECT product_name, COUNT(*) AS total_sales FROM SalesData GROUP BY product_name;
![image](https://github.com/user-attachments/assets/0b52645f-d429-4474-9a63-93cb1d3622e5)
![image](https://github.com/user-attachments/assets/98fd19e2-a868-4d2d-b6e1-e8a784a6d624)

HAVING


CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Airpods', 1500.00, '2024-10-10'), (2, 'Airpods', 1400.00, '2024-03-12'), (3, 'Laptop', 800.00, '2024-02-24'), (4, 'Laptop', 750.00, '2024-10-18'), (5, 'Phone', 300.00, '2024-11-15'); SELECT product_name, SUM(sale_amount) AS total_amount FROM SalesData GROUP BY product_name HAVING SUM(sale_amount) > 1000;
![image](https://github.com/user-attachments/assets/f222c310-93a3-4af6-bfe2-1e412cb70f0b)
![image](https://github.com/user-attachments/assets/db04cf88-127c-413e-8367-e820f95a4209)
EXPLANATION


GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.

 
