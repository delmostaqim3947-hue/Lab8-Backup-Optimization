-- ==========================================
-- LAB 8 : BACKUP AND OPTIMIZATION
-- Base de donnees : shop_db
-- MySQL Server 8.0
-- ==========================================


-- ==========================================
-- ETAPE 1 : PREPARATION DE LA BASE DE DONNEES
-- ==========================================

CREATE DATABASE IF NOT EXISTS shop_db;
USE shop_db;

CREATE TABLE customers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    total DECIMAL(10, 2) NOT NULL,
    status ENUM('pending', 'shipped', 'delivered') DEFAULT 'pending',
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

-- Insertion de donnees de test

INSERT INTO customers (name, email) VALUES
('Alice Martin', 'alice@example.com'),
('Bob Smith', 'bob@example.com'),
('Charlie Brown', 'charlie@example.com');

INSERT INTO orders (customer_id, total, status) VALUES
(1, 150.50, 'delivered'),
(2, 200.00, 'shipped'),
(3, 75.25, 'pending');

-- Verification des donnees

SELECT COUNT(*) FROM customers;
SELECT COUNT(*) FROM orders;


-- ==========================================
-- ETAPE 2 : SAUVEGARDE AVEC MYSQLDUMP
-- ==========================================

-- Commandes executees dans CMD :
-- mysqldump -u root -p shop_db > backup_shop_db.sql
-- mysqldump -u root -p --single-transaction --routines --triggers --add-drop-table shop_db > backup_shop_db_optimized.sql

-- Sauvegarde d'une table specifique :
-- mysqldump -u root -p shop_db customers > backup_customers_only.sql

-- Exclusion d'une table :
-- mysqldump -u root -p --ignore-table=shop_db.temp_logs shop_db > backup_no_logs.sql


-- ==========================================
-- ETAPE 3 : RESTAURATION
-- ==========================================

-- Commande executee dans CMD :
-- mysql -u root -p shop_db < backup_shop_db_optimized.sql

-- Verification de la restauration

USE shop_db;

SELECT COUNT(*) FROM customers;
SELECT * FROM orders LIMIT 5;


-- ==========================================
-- ETAPE 4 : ANALYSE DES REQUETES AVEC EXPLAIN
-- ==========================================

EXPLAIN SELECT * FROM orders
WHERE customer_id = 1;

SHOW INDEX FROM orders;


-- ==========================================
-- ETAPE 5 : CREATION DES INDEX
-- ==========================================

-- Index composite

CREATE INDEX idx_orders_customer_status
ON orders(customer_id, status);

-- Analyse avec EXPLAIN

EXPLAIN
SELECT customer_id, SUM(total) AS total_spent
FROM orders
WHERE status = 'delivered'
GROUP BY customer_id
ORDER BY total_spent DESC;

-- Index pour optimiser GROUP BY

CREATE INDEX idx_orders_status_customer
ON orders(status, customer_id, total);

-- Verification

EXPLAIN
SELECT customer_id, SUM(total) AS total_spent
FROM orders
WHERE status = 'delivered'
GROUP BY customer_id
ORDER BY total_spent DESC;


-- ==========================================
-- ETAPE 6 : SLOW QUERY LOG
-- ==========================================

SET GLOBAL slow_query_log = 'ON';

SET GLOBAL long_query_time = 1;

SHOW VARIABLES LIKE 'slow_query_log_file';

SHOW VARIABLES LIKE 'datadir';

-- Analyse de la requete lente

EXPLAIN
SELECT * FROM orders
WHERE total > 100
ORDER BY order_date DESC;

-- Index sur total et order_date

CREATE INDEX idx_orders_total_date
ON orders(total, order_date);

-- Execution de la requete

SELECT * FROM orders
WHERE total > 100
ORDER BY order_date DESC;


-- ==========================================
-- ETAPE 7 : DENORMALISATION
-- ==========================================

ALTER TABLE orders
ADD COLUMN customer_name VARCHAR(100);

UPDATE orders o
JOIN customers c ON o.customer_id = c.id
SET o.customer_name = c.name;

-- ==========================================
-- FIN DU LAB 8
-- ==========================================

