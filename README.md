# DQL (Data Query Language)

## Relational Model

```
Customer (Customer_id, customer_Name, customer_Tel)
Product (Product_id, product_name, category, Price)
Orders (#Customer_id, #Product_id, OrderDate, quantity, total_amount)
```

- **Customer_id**: primary key of `Customer`
- **Product_id**: primary key of `Product`
- **#Customer_id, #Product_id**: foreign keys in `Orders` (composite primary key)

---

## 1. Display all the data of customers

```sql
SELECT * FROM Customer;
```

---

## 2. Display the `product_name` and `category` for products whose price is between 5000 and 10000

```sql
SELECT product_name, category
FROM Product
WHERE Price BETWEEN 5000 AND 10000;
```

---

## 3. Display all the data of products sorted in descending order of price

```sql
SELECT * FROM Product
ORDER BY Price DESC;
```

---

## 4a. Display the total number of orders, the average amount, the highest and the lowest total amount

```sql
SELECT COUNT(*)          AS nb_orders,
       AVG(total_amount) AS avg_amount,
       MAX(total_amount) AS max_amount,
       MIN(total_amount) AS min_amount
FROM Orders;
```

## 4b. For each `product_id`, display the number of orders

```sql
SELECT Product_id, COUNT(*) AS nb_orders
FROM Orders
GROUP BY Product_id;
```

---

## 5. Display the `customer_id` which has more than 2 orders

```sql
SELECT Customer_id, COUNT(*) AS nb_orders
FROM Orders
GROUP BY Customer_id
HAVING COUNT(*) > 2;
```

---

## 6. For each month of the year 2020, display the number of orders

**Standard version (EXTRACT):**

```sql
SELECT EXTRACT(MONTH FROM OrderDate) AS order_month,
       COUNT(*) AS nb_orders
FROM Orders
WHERE EXTRACT(YEAR FROM OrderDate) = 2020
GROUP BY EXTRACT(MONTH FROM OrderDate)
ORDER BY order_month;
```

**Oracle version (TO_CHAR):**

```sql
SELECT TO_CHAR(OrderDate, 'MM') AS order_month,
       COUNT(*) AS nb_orders
FROM Orders
WHERE TO_CHAR(OrderDate, 'YYYY') = '2020'
GROUP BY TO_CHAR(OrderDate, 'MM')
ORDER BY order_month;
```

---

## 7. For each order, display the `product_name`, the `customer_Name` and the date of the order

```sql
SELECT p.product_name, c.customer_Name, o.OrderDate
FROM Orders o
JOIN Customer c ON o.Customer_id = c.Customer_id
JOIN Product p  ON o.Product_id  = p.Product_id;
```

---

## 8. Display all the orders made three months ago

**Oracle version:**

```sql
SELECT *
FROM Orders
WHERE OrderDate >= ADD_MONTHS(SYSDATE, -3);
```

**Exactly the month from 3 months ago (Oracle):**

```sql
SELECT *
FROM Orders
WHERE TO_CHAR(OrderDate, 'MM/YYYY') = TO_CHAR(ADD_MONTHS(SYSDATE, -3), 'MM/YYYY');
```

**MySQL version:**

```sql
SELECT *
FROM Orders
WHERE OrderDate >= DATE_SUB(CURDATE(), INTERVAL 3 MONTH);
```

---

## 9. Display customers (`customer_id`) who have never ordered a product

**Subquery version (NOT IN):**

```sql
SELECT Customer_id
FROM Customer
WHERE Customer_id NOT IN (SELECT Customer_id FROM Orders);
```

**Outer join variant (LEFT JOIN):**

```sql
SELECT c.Customer_id
FROM Customer c
LEFT JOIN Orders o ON c.Customer_id = o.Customer_id
WHERE o.Customer_id IS NULL;
```