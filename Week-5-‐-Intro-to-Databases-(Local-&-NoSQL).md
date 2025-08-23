# Week 5 – Databases Introduction

Welcome to Week 5 at DBZen!  
This week, you’ll get a clear, hands-on intro to databases. You won’t just learn how data is stored—you’ll learn why different databases exist and when to use each one. You’ll try two kinds of SQL databases (a simple file-based one and a powerful server-based one) and explore NoSQL with JSON documents. By the end, you’ll understand the core ideas behind today’s data systems.

---

## Core Ideas: The Multi-Paradigm World of Data

- Data comes in different shapes: structured, semi-structured, and unstructured. Different data needs different storage.  
- Three approaches you’ll try:  
  - **SQLite:** Lightweight, file-based, great for simple apps and local development.  
  - **PostgreSQL:** Server-based, feature-rich, great for larger apps and strong data integrity.  
  - **MongoDB (NoSQL):** Document-oriented, flexible, great for JSON-style data.  
- Right tool for the job: Learn each database’s “sweet spot.”  
- Different query styles: SQL for relational databases; document queries/APIs for NoSQL.  
- Setup and care: Practice installing, connecting, and managing each environment.

---

## Phase 1: Set up SQL Databases and Learn Basics (Days 1–2)

### 1) Install SQLite and PostgreSQL  
- Install and configure both locally.  
- Learn the difference: file-based (SQLite) vs server-based (PostgreSQL).

**Actions:**  
- **SQLite:** Install DB Browser for SQLite. It stores everything in one local file — no server needed.  
- **PostgreSQL:** Install from the official site. It runs as a service, often includes pgAdmin. Note the superuser password and default port (5432).

**Goal:** Have both running and understand their basic models.

---

### 2) Learn GUI Tools for SQL  
Use visual tools to work with your databases.

**Actions:**  
- SQLite: Use DB Browser for SQLite.  
- PostgreSQL: Use pgAdmin or DBeaver (works with both).

**Goal:** Connect, create tables, and run SQL with a GUI.

---

### 3) Learn Basic SQL  
Focus on the essential commands:  
`CREATE TABLE`, `INSERT INTO`, `SELECT` (with `WHERE`, `ORDER BY`, `LIMIT`), `UPDATE`, `DELETE FROM`.

**Actions:**  
Try interactive tutorials (e.g., W3Schools, SQLZoo).

**Goal:** Write and run basic CRUD queries confidently.

---

## Phase 2: NoSQL and a Mini-Project (Days 3–4)

### 4) Install MongoDB and Learn the Basics  
- Install MongoDB Community Server and MongoDB Compass (GUI).  
- Use Compass to connect locally.  
- Create a database and collection, then practice:  
  `insertOne`, `find`, `updateOne`, `deleteOne`.

**Goal:** Run MongoDB locally and perform basic JSON document CRUD.

---

### 5) Build a Small Database Project  
Main project in PostgreSQL, plus quick demos in SQLite and MongoDB.

**Actions:**  
- **PostgreSQL (main):** Choose “Book Library” or “Contacts DB.” Design tables and relationships. Write `CREATE TABLE`, `INSERT`, `SELECT` (with `JOIN`s), `UPDATE`, `DELETE`.  
- **SQLite demo:** Create `simple_demo.db` with a small table (e.g., Users). Insert and query sample records.  
- **MongoDB demo:** Create a collection (e.g., `blog_posts`). Insert nested JSON documents with arrays, then query/update/delete.

**Goal:** A complete Postgres project plus simple SQLite and MongoDB demos.

---

## Phase 3: Document and Share

### 6) Put Everything on GitHub  
- Create a public repo.  
- Add a detailed README with:  
  - Postgres project purpose, schema, setup, and SQL scripts.  
  - SQLite demo instructions and SQL.  
  - MongoDB setup, example commands, and screenshots.  
  - A comparison of when to use each database.  
- Commit often with clear messages.

**Goal:** A well-documented repo showing all three systems.

---

### 7) Write a Short Blog Recap  
Explain database diversity in your own words.  
- Compare SQLite, PostgreSQL, and MongoDB (strengths, weaknesses, and use cases).  
- Show example queries and mention any setup challenges and takeaways.

**Goal:** Show clear understanding and reflection.

---

### 8) Record a 5–8 Minute Video  
Walk through:  
- Connecting to Postgres (show schema and a JOIN).  
- Viewing a table in SQLite.  
- Browsing documents in MongoDB Compass and running find queries.  
- Key differences between relational and NoSQL, and how to choose.

**Goal:** An engaging, clear demo of what you built and learned.