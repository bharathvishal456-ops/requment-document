# E-Commerce Order Management System
## Week 2 – Entity & Relationship Analysis

### Project Overview
The E-Commerce Order Management System is designed to manage customer orders, products, payments, and shipments efficiently. This document identifies the database entities, their attributes, primary keys, foreign keys, and relationships required to build the system.

---

## Objectives
- Identify all database entities.
- Define attributes for each entity.
- Specify primary and foreign keys.
- Establish relationships between entities.
- Create a structured database design.

---

## Entities

### 1. Customer
**Primary Key:** Customer_ID

**Attributes**
- Customer_ID
- Name
- Email
- Phone
- Address
- Password

---

### 2. Product
**Primary Key:** Product_ID

**Foreign Key:** Category_ID

**Attributes**
- Product_ID
- Product_Name
- Description
- Price
- Stock_Quantity
- Category_ID

---

### 3. Category
**Primary Key:** Category_ID

**Attributes**
- Category_ID
- Category_Name
- Description

---

### 4. Order
**Primary Key:** Order_ID

**Foreign Key:** Customer_ID

**Attributes**
- Order_ID
- Order_Date
- Total_Amount
- Status
- Customer_ID

---

### 5. Order_Item
**Primary Key:** Order_Item_ID

**Foreign Keys**
- Order_ID
- Product_ID

**Attributes**
- Order_Item_ID
- Order_ID
- Product_ID
- Quantity
- Price

---

### 6. Payment
**Primary Key:** Payment_ID

**Foreign Key:** Order_ID

**Attributes**
- Payment_ID
- Order_ID
- Payment_Date
- Payment_Method
- Payment_Status

---

### 7. Shipment
**Primary Key:** Shipment_ID

**Foreign Key:** Order_ID

**Attributes**
- Shipment_ID
- Order_ID
- Shipment_Date
- Delivery_Date
- Shipment_Status
- Tracking_Number

---

## Relationships

| Entity 1 | Relationship | Entity 2 | Cardinality |
|----------|--------------|----------|-------------|
| Customer | Places | Order | One-to-Many (1:M) |
| Order | Contains | Order_Item | One-to-Many (1:M) |
| Product | Appears In | Order_Item | One-to-Many (1:M) |
| Category | Contains | Product | One-to-Many (1:M) |
| Order | Has | Payment | One-to-One (1:1) |
| Order | Has | Shipment | One-to-One (1:1) |

---

## Database Design Summary

- Customers can place multiple orders.
- Each order can contain multiple products.
- Products are organized into categories.
- Every order has a payment record.
- Every order has shipment details.
- Primary Keys uniquely identify each record.
- Foreign Keys maintain relationships and data integrity.

---

## Conclusion

The Entity Relationship Analysis provides a structured database design for the E-Commerce Order Management System. It ensures efficient management of customers, products, orders, payments, and shipments while maintaining data consistency and scalability.

---

**Prepared By:** D. Bharath Vishal  
**Course:** Bachelor of Computer Applications (BCA)  
**Project:** E-Commerce Order Management System  
**Week:** 2 – Entity & Relationship Analysis
