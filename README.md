View defination

A view is a virtual table in a database that is created using a SELECT query.
It does not store data physically; instead, it displays data stored in other tables based on the query used to create it.
You can think of it like a saved SQL query that you can use like a table.

Syntax

CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;


---

1. View: Customer Order Summary

CREATE VIEW CustomerOrderSummary AS
SELECT 
    c.CustomerID,
    c.Name AS CustomerName,
    COUNT(o.OrderID) AS TotalOrders,
    SUM(o.TotalAmount) AS TotalSpent
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerID, c.Name;

Purpose:

Summarizes each customer's buying activity.

Shows how many orders they made and how much money they spent in total.


Key Points:

LEFT JOIN Orders → Ensures customers who haven’t ordered yet are still shown (with 0 orders and NULL total spent).

COUNT(o.OrderID) → Counts total orders per customer.

SUM(o.TotalAmount) → Adds up the bill amounts for each customer.

GROUP BY → Groups the results by each customer so the aggregates work correctly.


Example Output:

CustomerID	CustomerName	TotalOrders	TotalSpent

1	            John Doe	      1	      25500.00
2            	Alice Smith	    1	      500.00
3            	Bob Brown	      0	      NULL



---

2. View: Product Sales Report

CREATE VIEW ProductSalesReport AS
SELECT 
    p.ProductID,
    p.ProductName,
    cat.CategoryName,
    SUM(od.Quantity) AS TotalQuantitySold,
    SUM(od.Price * od.Quantity) AS TotalRevenue
FROM Products p
JOIN ProductCategory pc ON p.ProductID = pc.ProductID
JOIN Categories cat ON pc.CategoryID = cat.CategoryID
LEFT JOIN OrderDetails od ON p.ProductID = od.ProductID
GROUP BY p.ProductID, p.ProductName, cat.CategoryName;

Purpose:

Shows sales performance for each product.

Includes category name, total units sold, and total revenue.


Key Points:

JOIN ProductCategory + JOIN Categories → Fetch the category name for each product.

LEFT JOIN OrderDetails → Even if a product hasn’t sold yet, it still appears (with NULL totals).

SUM(od.Quantity) → Total units sold.

SUM(od.Price * od.Quantity) → Total money earned from that product.


Example Output:

ProductID	ProductName	CategoryName	TotalQuantitySold	  TotalRevenue

1	        Smartphone	  Electronics	      1	             25000.00
2	        T-Shirt	        Fashion	        2	              1000.00
3       Rice Bag 10kg	    Groceries	      NULL	            NULL



---

3. View: Orders with Customer and Product Details

CREATE VIEW OrderDetailsFull AS
SELECT 
    o.OrderID,
    o.OrderDate,
    c.Name AS CustomerName,
    p.ProductName,
    od.Quantity,
    od.Price,
    (od.Quantity * od.Price) AS LineTotal
FROM Orders o
JOIN Customers c ON o.CustomerID = c.CustomerID
JOIN OrderDetails od ON o.OrderID = od.OrderID
JOIN Products p ON od.ProductID = p.ProductID;

Purpose:

Combines orders, customers, and products into one detailed view.

Shows exactly who ordered what, when, and how much each item cost.


Key Points:

Multiple JOINs → Connects Orders → Customers → OrderDetails → Products.

(od.Quantity * od.Price) AS LineTotal → Calculates the total cost for each product line in the order.


Example Output:

OrderID  	OrderDate	  CustomerName	  ProductName	    Quantity	  Price	    LineTotal

1	      2025-08-01	    John Doe	    Smartphone	      1	        25000.0	    25000.0
1      	2025-08-01	    John Doe	    T-Shirt	          1	        500.00	      500.00
2	      2025-08-02	    Alice Smith	    T-Shirt	        1	          500.00	    500.00



---

4. View: Low Stock Products

CREATE VIEW LowStockProducts AS
SELECT 
    ProductID,
    ProductName,
    Stock
FROM Products
WHERE Stock < 10 OR Stock IS NULL;

Purpose:

Helps track products that need restocking.

Includes products with very low stock or unknown stock.


Key Points:

Stock < 10 → Finds items almost sold out.

Stock IS NULL → Finds items with missing stock data.


Example Output:

ProductID    	ProductName    	Stock

3	            Rice Bag 10kg    	NULL



---

Why These Views Fit 

Complex SELECTs with joins and aggregates → match the "complex SELECT" requirement.

Abstraction & Security → Hide raw table details, showing only relevant information.

Reusable Logic → Can be queried like a table without repeating the same joins.



