CREATE TABLE home ( id INT, name VARCHAR(50), city VARCHAR(50) );

CREATE TABLE orders ( order_id INT, home_id INT, amount DECIMAL(10, 2) ); INSERT INTO home (id, name, city) VALUES (1, 'Gowtham', 'New York'), (2, 'Ram', 'China'), (3, 'Nirmal', 'London'); 

INSERT INTO orders (order_id, home_id, amount) VALUES (1, 1, 1000), (2, 1, 500), (3, 2, 200), (4, 3, 1500);

ALL

SELECT name FROM home WHERE id = ALL (SELECT home_id FROM orders WHERE amount > 100);

![image](https://github.com/user-attachments/assets/6a040519-1ce5-4111-854c-63049b538ec0)

ANY

SELECT name FROM home WHERE id = ANY (SELECT home_id FROM orders WHERE amount > 1000);

![image](https://github.com/user-attachments/assets/9901181f-99da-4ff1-a427-d25fb2dfd3a3)

EXISTS

SELECT name FROM home WHERE EXISTS (SELECT 1 FROM orders WHERE home.id = orders.home_id);

![image](https://github.com/user-attachments/assets/677a3d4f-7c84-4a31-a996-4dcd77f653e9)

EXPLANATION

ALL: Requires a match with all values returned by the subquery. 
ANY: Requires a match with at least one value returned by the subquery.
EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.
