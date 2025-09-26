#E-commerce SQL Database Project

This project demonstrates SQL operations on a sample E-commerce dataset.  
It covers basic to advanced SQL concepts, including `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `JOINS`, `Subqueries`, `Aggregate Functions`, `Views`, and `Indexes`.



We use a simple e-commerce schema with 4 tables:

1.Customers
   - `CustomerID`, `Name`, `Email`, `City`
2.Products
   - `ProductID`, `ProductName`, `Category`, `Price`
3.Orders
   - `OrderID`, `CustomerID`, `OrderDate`
4.orderItems
   - `OrderItemID`, `OrderID`, `ProductID`, `Quantity`

 Dataset available in CSV format:
- `ecommerce_customers.csv`
- `ecommerce_products.csv`
- `ecommerce_orders.csv`
- `ecommerce_orderitems.csv`



1.Basic Queries
- SELECT: Retrieve customer names and emails  
- WHERE: Find products in *Electronics* with price > 10,000  
- ORDER BY: Sort orders by latest date  
- GROUP BY: Count orders per customer  

2.Joins
- INNER JOIN: Orders with customer names  
- LEFT JOIN: Customers with/without orders  
- RIGHT JOIN: Orders with/without matching customers  

3.Aggregate Functions
- `SUM`: Total sales per customer  
- `AVG`: Average product price per category  

4.Subqueries
- Customers who spent above average  
- Find the most expensive product purchased  

5.Views
- `CustomerPurchases` view → summarizes all purchases with totals  

6.Index Optimization
Indexes added for faster queries:
- `Orders.CustomerID`
- `OrderItems.OrderID`, `OrderItems.ProductID`
- `Products.Category`
- `Customers.City`

