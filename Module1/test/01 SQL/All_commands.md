CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    country VARCHAR(50)
);


INSERT INTO customers (customer_id, first_name, last_name, email, country) VALUES
(1, 'John', 'Smith', 'john.smith@email.com', 'United States'),
(2, 'Emma', 'Johnson', 'emma.johnson@email.com', 'Canada'),
(3, 'Michael', 'Brown', 'michael.brown@email.com', 'United States'),
(4, 'Olivia', 'Davis', 'olivia.davis@email.com', 'Australia'),
(5, 'William', 'Miller', 'william.miller@email.com', 'United States'),
(6, 'Sophia', 'Wilson', 'sophia.wilson@email.com', 'United Kingdom'),
(7, 'James', 'Moore', 'james.moore@email.com', 'United States'),
(8, 'Isabella', 'Taylor', 'isabella.taylor@email.com', 'India'),
(9, 'Benjamin', 'Anderson', 'ben.anderson@email.com', 'United States'),
(10, 'Mia', 'Thomas', 'mia.thomas@email.com', 'Germany'),
(11, 'Lucas', 'Jackson', 'lucas.jackson@email.com', 'United States'),
(12, 'Charlotte', 'White', 'charlotte.white@email.com', 'France'),
(13, 'Henry', 'Harris', 'henry.harris@email.com', 'United States'),
(14, 'Amelia', 'Martin', 'amelia.martin@email.com', 'Japan'),
(15, 'Alexander', 'Thompson', 'alex.thompson@email.com', 'United States'),
(16, 'Evelyn', 'Garcia', 'evelyn.garcia@email.com', 'Brazil'),
(17, 'Daniel', 'Martinez', 'daniel.martinez@email.com', 'United States'),
(18, 'Harper', 'Robinson', 'harper.robinson@email.com', 'Mexico'),
(19, 'Matthew', 'Clark', 'matthew.clark@email.com', 'United States'),
(20, 'Ella', 'Rodriguez', 'ella.rodriguez@email.com', 'Spain');


SELECT first_name, last_name, email
FROM customers
WHERE country = 'United States';


CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    status VARCHAR(20)
);

INSERT INTO orders (order_id, customer_id, order_date, total_amount, status) VALUES
(1, 101, '2023-12-15', 120.50, 'Delivered'),
(2, 102, '2024-01-05', 75.00, 'Delivered'),
(3, 103, '2024-01-10', 230.99, 'Shipped'),
(4, 104, '2024-02-01', 450.75, 'Delivered'),
(5, 105, '2023-11-20', 99.99, 'Cancelled'),
(6, 106, '2024-02-15', 180.00, 'Processing'),
(7, 107, '2024-03-05', 320.40, 'Delivered'),
(8, 108, '2024-03-12', 89.50, 'Shipped'),
(9, 109, '2023-10-25', 150.00, 'Delivered'),
(10, 110, '2024-04-01', 275.25, 'Processing'),
(11, 111, '2024-04-18', 60.00, 'Delivered'),
(12, 112, '2024-05-02', 410.80, 'Shipped'),
(13, 113, '2023-09-30', 135.60, 'Cancelled'),
(14, 114, '2024-05-20', 299.99, 'Delivered'),
(15, 115, '2024-06-01', 525.00, 'Processing'),
(16, 116, '2024-06-15', 70.45, 'Delivered'),
(17, 117, '2024-07-01', 199.99, 'Shipped'),
(18, 118, '2023-08-12', 45.00, 'Delivered'),
(19, 119, '2024-07-22', 380.00, 'Processing'),
(20, 120, '2024-08-05', 150.75, 'Delivered');


SELECT * FROM orders
WHERE order_date > '2024-01-01';

INSERT INTO customers (customer_id, first_name, last_name, email, country) VALUES
(101, 'John', 'Smith', 'john.smith@email.com', 'United States'),
(102, 'Emma', 'Johnson', 'emma.johnson@email.com', 'Canada'),
(103, 'Michael', 'Brown', 'michael.brown@email.com', 'United States'),
(104, 'Olivia', 'Davis', 'olivia.davis@email.com', 'Australia'),
(105, 'William', 'Miller', 'william.miller@email.com', 'United States'),
(106, 'Sophia', 'Wilson', 'sophia.wilson@email.com', 'United Kingdom'),
(107, 'James', 'Moore', 'james.moore@email.com', 'United States'),
(108, 'Isabella', 'Taylor', 'isabella.taylor@email.com', 'India'),
(109, 'Benjamin', 'Anderson', 'ben.anderson@email.com', 'United States'),
(110, 'Mia', 'Thomas', 'mia.thomas@email.com', 'Germany');

INSERT INTO orders (order_id, customer_id, order_date, total_amount, status) VALUES
(21, 101, '2024-09-01', 120.50, 'Delivered'),
(22, 102, '2024-09-02', 75.00, 'Delivered'),
(23, 103, '2024-09-03', 230.99, 'Shipped'),
(24, 104, '2024-09-04', 450.75, 'Delivered'),
(25, 105, '2024-09-05', 99.99, 'Cancelled'),
(26, 106, '2024-09-06', 180.00, 'Processing'),
(27, 107, '2024-09-07', 320.40, 'Delivered'),
(28, 108, '2024-09-08', 89.50, 'Shipped'),
(29, 109, '2024-09-09', 150.00, 'Delivered'),
(30, 110, '2024-09-10', 275.25, 'Processing');


SELECT customers.first_name,
       customers.last_name,
       orders.order_id
FROM customers
INNER JOIN orders
ON customers.customer_id = orders.customer_id;

SELECT * FROM customers LIMIT 5;
SELECT * FROM orders LIMIT 5;

CREATE TABLE sales (
    sale_id INT PRIMARY KEY,
    product_id INT,
    customer_id INT,
    sale_date DATE,
    amount DECIMAL(10,2)
);

INSERT INTO sales (sale_id, product_id, customer_id, sale_date, amount) VALUES
(1, 101, 1, '2024-01-05', 500.00),
(2, 102, 2, '2024-01-06', 750.00),
(3, 101, 3, '2024-01-07', 500.00),
(4, 103, 4, '2024-01-08', 1200.00),
(5, 101, 5, '2024-01-09', 500.00),
(6, 102, 6, '2024-01-10', 750.00),
(7, 104, 7, '2024-01-11', 300.00),
(8, 103, 8, '2024-01-12', 1200.00),
(9, 101, 9, '2024-01-13', 500.00),
(10, 105, 10, '2024-01-14', 950.00),
(11, 102, 11, '2024-01-15', 750.00),
(12, 103, 12, '2024-01-16', 1200.00),
(13, 104, 13, '2024-01-17', 300.00),
(14, 101, 14, '2024-01-18', 500.00),
(15, 105, 15, '2024-01-19', 950.00),
(16, 102, 16, '2024-01-20', 750.00),
(17, 101, 17, '2024-01-21', 500.00),
(18, 103, 18, '2024-01-22', 1200.00),
(19, 104, 19, '2024-01-23', 300.00),
(20, 105, 20, '2024-01-24', 950.00);


SELECT product_id, COUNT(*) AS total_sales
FROM sales
GROUP BY product_id;


