# UKM TU2983: Advanced Databases — SurfSEA Retail & Inventory Management System

This repository contains the full-stack database application developed for the **TU2983: Advanced Databases** course at Universiti Kebangsaan Malaysia (UKM). The project, titled **SurfSEA**, implements a Windows-based desktop management system for a surfing equipment and apparel retail business, utilizing a robust, highly-constrained relational database backend.

---

## 🛠️ Tech Stack & Tools
* **Frontend GUI Application:** Windows Desktop App (.NET Framework 4.7.2)
* **Database Engine:** Microsoft Access Relational Database Engine (`.accdb`)
* **Query Language:** SQL (Structured Query Language)
* **Development Environment:** Visual Studio & MS Access Query Designer

---

## 🧠 Core Database Concepts Implemented

### 1. Database Object Naming Conventions
Followed strict enterprise-standard naming conventions to guarantee structural clarity and clear proof of project ownership across all systems:
* **Databases:** `DB_SurfSEA_A202757.accdb`
* **Executable Application:** `prj_SurfSEA_A202757.exe`

### 2. Data & Referential Integrity Constraints
* **Relational Schema Dependencies:** Designed an optimized database structural framework mapping out client-side operations (Customers, Staff) against operational stock (Products, Brands, Orders).
* **Enforced Referential Integrity:** Bound tables with structured One-to-Many (1:M) cardinalities to protect system assets, ensuring transaction IDs and foreign references align correctly without creating orphaned entries.
* **Cascade Actions:** * Implemented **Cascade Update** rules so inventory shifts or brand name modifications automatically propagate through the system.
  * Configured intentional **Cascade Delete** rules on transactional bridges to safely wipe dependent invoice rows whenever a main transaction instance is expunged.

### 3. Advanced Querying & Business Logic
* **Multi-Table Joins:** Engineered SQL queries bridging products, brands, orders, and sales representatives to synthesize customer invoices dynamically.
* **Data Filtering & Inventory Scoping:** Applied logical operators (`AND`, `OR`) alongside wildcard strings (`Like`) to enable real-time searches filtering items by types (e.g., Shortboards, Longboards, Wax Comps) or specifications (e.g., Epoxy, Polyester Glass).
* **Data Aggregation:** Constructed summary queries using `GROUP BY` and mathematical aggregation metrics to keep track of store earnings, top-selling gear brands, and general item availability.

---

## 📊 Implemented Schema Architecture

The database structure maps out a complete e-commerce workflow across the following custom-built entities:
* `TBL_PRODUCTS_A202757` — Catalogues inventory item details including type, sizing metrics, unit price, material comps, and color.
* `TBL_BRAND_A202757` — Manages major surfing manufacturing labels (e.g., Olaian, FireWire, Channel Islands, Takayama).
* `TBL_CUSTOMER_A202757` — Tracks consumer registration data and profile information.
* `TBL_STAFF_A202757` — Details operational retail personnel handling backend checkouts.
* `TBL_ORDER_A202757` — Captures basic purchase records, tracking timestamps, total checkout prices, and assigned cashier links.
* `TBL_ORDER_DETAILS_A202757` / `TBL_ORDER_PRODUCT_A202757` — A bridging entity acting as an operational receipt to log precise quantities of specific products inside individual orders.

---

## This is the Interface
<img width="826" height="504" alt="Capture" src="https://github.com/user-attachments/assets/d53e390b-db93-46ea-94e9-3551fb3508d6" />
<img width="1148" height="585" alt="Capture1" src="https://github.com/user-attachments/assets/3e9d667b-d792-4019-81a9-df52e167da8b" />
<img width="914" height="517" alt="Capture2" src="https://github.com/user-attachments/assets/582d4645-aa3f-46b4-be12-4195dfc22440" />
<img width="749" height="496" alt="3" src="https://github.com/user-attachments/assets/37445d35-4784-4520-8da5-d3c7fe87deec" />
<img width="1312" height="734" alt="4" src="https://github.com/user-attachments/assets/dd44f0b9-fc2f-4219-8e22-24895431166d" />
<img width="853" height="781" alt="5" src="https://github.com/user-attachments/assets/f8d3ae2d-b164-48ad-83e2-c50c89c6de39" />
<img width="1149" height="780" alt="6" src="https://github.com/user-attachments/assets/de465452-6e0d-4219-ae81-1c1a0501e34a" />







