# Week 2 – Entity and Relationship Analysis
## E-Commerce Order Management Database System

This folder contains the Week 2 deliverables, continuing from the Week 1 Software
Requirement Specification (SRS). The goal of Week 2 is to identify the data
requirements of the system: entities, attributes, keys, and relationships.

## Contents

| File | Description |
|---|---|
| `Entity_Analysis_Report.pdf` | Entity Identification Report, Entity Attribute List, and Primary/Foreign Key Identification for all 12 entities. |
| `Entity_Relationship_Analysis.pdf` | Relationship Analysis, Cardinality Analysis, ER Diagram, and the summary Entity and Relationship Analysis Report. |
| `README.md` | This file. |

## Summary of Work

- **Entities identified (12):** Customer, Address, Category, Product, Cart, Cart_Item,
  Order, Order_Item, Payment, Shipment, Review, Coupon.
- **Keys:** Every entity has a single-column surrogate primary key. Foreign keys,
  `NOT NULL`, `UNIQUE`, `CHECK`, and `DEFAULT` constraints are documented per attribute.
- **Relationships:** 3 One-to-One, 12 One-to-Many, and 3 Many-to-Many (resolved via
  the `Cart_Item`, `Order_Item`, and `Review` associative entities).
- **ER Diagram:** Included in `Entity_Relationship_Analysis.pdf`, showing all entities,
  key attributes, and relationship cardinalities.

## Assumptions

No Week 1 SRS file was provided alongside this assignment, so the entities and business
rules below were derived from standard e-commerce order-management requirements
(customer registration, catalogue browsing, cart, checkout, payment, shipment, reviews,
and coupons). If your actual Week 1 SRS defines additional or different requirements
(e.g., multi-vendor/marketplace sellers, product variants/sizes, wishlists, or
multi-currency support), the entity list and diagram should be revised to match it.

## Next Steps (Week 3 onward)

Translate this ER model into normalized relational tables (up to 3NF), write the DDL
(`CREATE TABLE`) scripts, and populate sample data for testing.
