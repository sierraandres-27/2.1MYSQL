

# MySQL - Database Fundamentals

## Project: Online Store Management System

### Objective

Develop a database for an online store using **MySQL**. The system should allow the management of customers, products, orders, and order details. The goal is to practise the most important SQL concepts and database operations.

### 1. Database Creation

- Create a database called `online_store`.
- Create the following tables:
  - `customers`: stores customer information.
  - `products`: stores product information.
  - `orders`: stores customer orders.
  - `order_details`: stores the products included in each order.

### 2. Table Structure and Relationships

Define the necessary columns and data types for each table.

- Use `INT` for identifiers.
- Use `VARCHAR` for names and text fields.
- Use `DECIMAL` for prices.
- Use `DATE` or `DATETIME` for dates.
- Define a **PRIMARY KEY** for each table.
- Define **FOREIGN KEYS** to establish relationships between tables.
- Apply constraints such as `NOT NULL`, `UNIQUE`, and `DEFAULT` where appropriate.

### 3. Data Manipulation (CRUD)

Insert sample data into all tables and practise the following operations:

- **INSERT**: Add new customers, products, and orders.
- **SELECT**: Retrieve information from the database.
- **UPDATE**: Modify customer or product information.
- **DELETE**: Remove records while respecting table relationships.

### 4. Basic SQL Queries

Write queries to:

- Display all customers and products.
- Find products with a price greater than €50.
- Search for customers by name.
- Display products ordered by price.
- Find products with a specific name or category.
- Retrieve orders
