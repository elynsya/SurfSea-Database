#  Advanced Databases — Relational Foundations & SQL Refresher

This repository contains the practical implementations completed during the **TU2983: Advanced Databases** course at Universiti Kebangsaan Malaysia (UKM). The focus of this lab was refreshing core relational database mechanics, enforcing complex data integrity constraints, and manipulating data via Structured Query Language (SQL)

---

## 🛠️ Tech Stack & Tools
* **Database Engine:** Microsoft Access (Portable File-Based DBMS)[cite: 2]
* **Query Language:** SQL (Structured Query Language)[cite: 2]
* **Development Environment:** Microsoft Windows / MS Access Query Designer[cite: 2]

---

## 🧠 Core Database Concepts Implemented

### 1. Database Object Naming Conventions
Followed strict enterprise-standard naming conventions to ensure code readability and proof of work ownership[cite: 2]:
* **Databases:** `DB_SurfSEA_A202757`[cite: 2]
* **Tables:** `TBL_<name>_<matric>`[cite: 2]
* **Attributes/Fields:** `FLD_<name>`[cite: 2]
* **Queries/Views:** `QRY_<name>`[cite: 2]

### 2. Data & Referential Integrity Constraints
* **Primary & Composite Keys:** Designed optimized schemas using string-based identifiers for stable relational integrity, alongside four-attribute composite keys (`FLD_SESSION`, `FLD_SEMESTER`, `FLD_MATRIC`, `FLD_COURSE_CODE`) to prevent duplicate registration anomalies[cite: 2].
* **Enforced Referential Integrity:** Set up strict One-to-Many (1:M) relationships to eliminate orphaned data and block invalid foreign key injections[cite: 2].
* **Cascade Actions:** 
  * Implemented **Cascade Update** to automatically propagate primary key changes across related tables[cite: 2].
  * Configured cautious **Cascade Delete** protocols to automatically handle student withdrawal records safely across multi-table dependencies without corrupting the wider schema[cite: 2].

### 3. Advanced Querying & Database Views
Designed and executed prepared SQL views to abstract data complexity[cite: 2]:
* **Multi-Table Joins:** Combined distributed data across student, department, and course tables using qualified table attributes[cite: 2].
* **Data Filtering:** Crafted precise conditional logic utilizing `AND`, `OR`, and pattern-matching `Like` clauses[cite: 2].
* **Data Aggregation:** Engineered analytical queries utilizing `GROUP BY` and `Count()` aggregation functions to calculate real-time student distributions across faculties[cite: 2].
* **Direct CRUD Scripting:** Executed pure SQL scripts for data modification, including `INSERT INTO`, `UPDATE...SET`, and `DELETE` operations[cite: 2].

---



## 🚀 How to Run and Inspect the Database

1. Clone this repository locally:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
