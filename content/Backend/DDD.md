---
title: Domain Driven Design
publish: true
date created: 2026-12-19
tags:
  - backend
  - software-architecture-patterns
---
# **What is Domain-Driven Design (DDD)?**

**Domain-Driven Design (DDD)** is a software design approach that focuses on understanding the business domain and designing the software around its business concepts and rules.

The main idea is that software should reflect how the business actually works, rather than being designed only around technical components such as databases, APIs, and controllers.

## **1. What is a Domain?**

A **Domain** is the specific business area that a software application is built to support.

For example, consider an online shopping application.

Its domain includes concepts such as:

- Customers
    
- Products
    
- Orders
    
- Payments
    
- Inventory
    
- Shipping
    

DDD starts by understanding these concepts and how they relate to each other.

## **2. Main Principles of DDD**

### **1. Understanding the Business Domain**

Before designing the software, developers need to understand:

- What problems does the business solve?
    
- What are its business rules?
    
- What are its important concepts?
    
- How do different business processes work?
    

For example, an order might not be allowed to enter the shipping process until its payment is confirmed.

This is a business rule that should be reflected in the software design.

### **2. Ubiquitous Language**

**Ubiquitous Language** means using a common language between developers and domain experts (people who understand the business).

For example, in an online shopping application, everyone should understand terms such as:

- Order
    
- Payment
    
- Refund
    
- Shipment
    

Developers should use these same terms in the code.

This reduces misunderstandings between the technical team and the business team.

### **3. Bounded Context**

A **Bounded Context** is a clearly defined boundary within which a particular domain model and its terminology apply.

For example, consider an online shopping system:

- **Sales Context:** Deals with orders and purchases.
    
- **Payment Context:** Deals with transactions and refunds.
    
- **Inventory Context:** Deals with products and stock.
    

The same word can have different meanings in different contexts.

For example, a `Product` in the Sales Context might contain a name and price, while a `Product` in the Inventory Context might contain a SKU and stock quantity.

Each context has its own model and responsibilities.

## **3. Tactical DDD Concepts**

DDD also provides concepts for modeling the business inside the code.

|Concept|Meaning|
|---|---|
|Entity|An object identified by its unique identity, such as a Customer.|
|Value Object|An object defined by its values rather than its identity, such as Money.|
|Aggregate|A group of related objects managed as one consistency boundary.|
|Repository|An abstraction for retrieving and storing domain objects.|
|Domain Service|Business logic that doesn't naturally belong to a single Entity or Value Object.|

## **4. Why do we use DDD?**

- **Better business understanding:** Software reflects actual business requirements.
    
- **Clearer structure:** Business responsibilities are easier to identify.
    
- **Maintainability:** Changes in business rules can be handled more systematically.
    
- **Reduced complexity:** Bounded Contexts help separate different business areas.
    
- **Better communication:** Developers and business experts share the same terminology.
    

## **5. DDD and Traditional Software Design**

|Traditional approach|Domain-Driven Design|
|---|---|
|Often starts from technical requirements.|Starts from understanding the business domain.|
|May organize code mainly around technical layers.|Organizes the domain model around business concepts and rules.|
|Business logic may be spread across components.|Aims to keep business rules within the domain model.|

**Remember:** Domain-Driven Design is an approach to designing software around the business domain. Its goal is to make the software structure and business logic reflect how the business actually works.

---
[[Backend]]