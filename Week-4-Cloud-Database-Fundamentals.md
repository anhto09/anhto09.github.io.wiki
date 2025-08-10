This week, we focus to foundational cloud computing concepts. The goal is to understand what cloud computing is and explore both user interfaces (UI) and command-line tools (CLI) without incurring any costs. Don’t worry if these platforms seem complex at first — this guide will walk you through each task step-by-step.

---

## Theme  
**Cloud Awareness (no spend)**

## Goal  
Understand cloud fundamentals and explore UI + CLI tools.

---

## Weekly Task Plan: Daily Breakdown

Each task should take approximately **1 hour**. Pace yourself — your goal is progress, not perfection.

### 1. AWS Cloud Practitioner Essentials (Free Learning Module)
- Visit the [AWS Training and Certification](https://aws.amazon.com/training/) website.
- Find and start the free **AWS Cloud Practitioner Essentials** course.
- Focus on:  
  - Core cloud concepts  
  - AWS global infrastructure  
  - Key AWS services  
- No certification needed this week; just engage with the content.

### 2. Azure Fundamentals (Microsoft Learn - Free Learning Module)
- Go to [Microsoft Learn](https://learn.microsoft.com/en-us/training/).
- Find and start the **Azure Fundamentals** learning path (AZ-900 equivalent content).
- Explore modules on cloud concepts, Azure architecture, and services.

### 3. Google Cloud Skills Boost Intro Module (Free Learning Module)
- Access [Google Cloud Skills Boost](https://www.cloudskillsboost.google/).
- Enroll in an introductory learning path or module covering basic Google Cloud Platform (GCP) concepts.
- Choose quests that use free credits or incur no costs.

### 4. CLI Installation (AWS CLI, Azure CLI, gcloud SDK)
- Install the following command-line tools on your local machine:  
  - [AWS CLI](https://aws.amazon.com/cli/)  
  - [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)  
  - [Google Cloud SDK (gcloud CLI)](https://cloud.google.com/sdk/docs/install)  
- Verify installation by running these commands in your terminal:  
  ```bash
  aws --version
  az --version
  gcloud --version

# Week 5 – Intro to Databases (Local & NoSQL)

**Theme:** Databases for Developers and DBAs - Understanding the "Why" and "Where"  
**Goal:** Understand SQL and basic relational models, explore NoSQL concepts, and grasp the fundamental use cases for different database types.

---

## Welcome to Week 5 at DBZen!

This week, we're taking a foundational dive into the world of Databases. Beyond just learning how data is stored, we'll explore why different types of databases exist and where each is best used. You'll get hands-on with both traditional SQL databases (a lightweight file-based one and a robust server-based one) and step into the world of NoSQL with JSON documents.

Our goal is to equip you with the understanding of these diverse data management paradigms, which is essential for any modern software professional.

---

## DBZEN Intro: The Multi-Paradigm Core of Data Management

- **Data Diversity:** Recognize that data comes in many forms (structured, semi-structured, unstructured) and demands different storage solutions.  
- **Balance of Paradigms:** You'll explore three distinct approaches:  
  - SQLite: The lightweight, embedded, file-based SQL database.  
  - PostgreSQL: The robust, feature-rich, server-based relational SQL database.  
  - MongoDB (NoSQL): The flexible, document-oriented NoSQL database.  
- **Zenith of Use Cases:** Understand the "sweet spot" for each—when to use it and where it excels, balancing structure with flexibility.  
- **Exploration through Varied Queries:** Each paradigm has its own querying method (SQL for relational, document APIs for NoSQL).  
- **Nurturing and Management:** Experience setting up and interacting with different database environments.

---

## Phase 1: Dual SQL Database Setup & Core Concepts (Days 1–2)

### 1. Dual SQL Database System Installation & Setup

- **Task:** Install and configure both SQLite and PostgreSQL locally. Understand their differences in data storage and management.  
- **Action:**  
  - **SQLite Setup:**  
    - Download [DB Browser for SQLite](https://sqlitebrowser.org/) — a file-based database stored in a single local file, no separate server needed. Ideal for simple apps and local dev.  
  - **PostgreSQL Setup:**  
    - Download and install from [PostgreSQL Downloads](https://www.postgresql.org/download/). A client-server relational DBMS, runs as a service, great for large apps with strong data integrity. Note superuser password and default port (5432). Usually includes pgAdmin GUI.  
- **Goal:** Have SQLite and PostgreSQL instances ready and understand file-based vs. server-based relational models.

### 2. Database GUI Tool Familiarization (for SQL DBs)

- **Task:** Install GUI tools to visually interact with your SQL databases.  
- **Action:**  
  - SQLite: Use DB Browser for SQLite.  
  - PostgreSQL: Use pgAdmin (bundled) or [DBeaver Community Edition](https://dbeaver.io/download/), a universal tool supporting both SQLite and PostgreSQL.  
- **Goal:** Connect to both databases, create tables, and run SQL queries via GUI.

### 3. Learn Basic SQL (Structured Query Language)

- **Task:** Understand core SQL commands to define, manipulate, and retrieve data in relational databases.  
- **Focus On:**  
  - `CREATE TABLE`  
  - `INSERT INTO`  
  - `SELECT` (including `WHERE`, `ORDER BY`, `LIMIT`)  
  - `UPDATE`  
  - `DELETE FROM`  
- **Resources:**  
  - [W3Schools SQL Tutorial](https://www.w3schools.com/sql/)  
  - [SQLZoo Interactive SQL Tutorials](https://sqlzoo.net/)  
- **Goal:** Write and execute basic CRUD SQL commands confidently.

---

## Phase 2: NoSQL Introduction & Project Work (Days 3–4)

### 4. NoSQL (MongoDB) Setup & Basics

- **Task:** Install MongoDB and understand its document-oriented data model.  
- **Action:**  
  - Install [MongoDB Community Server](https://www.mongodb.com/try/download/community) for local use.  
  - Install [MongoDB Compass](https://www.mongodb.com/products/compass), the official GUI.  
  - Connect Compass to your local MongoDB instance.  
  - Create a database and a collection (like a table).  
  - Practice CRUD operations: `insertOne`, `find`, `updateOne`, `deleteOne`.  
- **Goal:** Run MongoDB locally, connect via Compass, perform basic JSON document CRUD.

### 5. Build a Small Database Project

- **Task:** Apply knowledge in a main PostgreSQL project plus demos for SQLite and MongoDB.  
- **Action:**  
  - **Primary Project (PostgreSQL):**  
    - Choose "Book Library" or "Contacts DB."  
    - Design schema (tables, relations).  
    - Write `CREATE TABLE`, `INSERT`, `SELECT` (with JOINs), `UPDATE`, `DELETE`.  
  - **SQLite Demo:**  
    - Create `simple_demo.db` with a simple table (e.g., Users).  
    - Insert sample records and query them.  
  - **MongoDB Demo:**  
    - Create a database and collection (e.g., `blog_posts`).  
    - Insert nested JSON docs with sub-documents and arrays.  
    - Query with `find`, update and delete documents.  
- **Goal:** Complete PostgreSQL project and demos showcasing SQLite and MongoDB basics.

### 6. Document Project in GitHub

- **Task:** Version control all work and share publicly.  
- **Action:**  
  - Create a public GitHub repository.  
  - Add a detailed `README.md` covering:  
    - PostgreSQL project purpose, schema, setup, SQL scripts.  
    - SQLite demo instructions and SQL.  
    - MongoDB setup, demo details, example commands/screenshots.  
    - Comparison: When and why to use SQLite, PostgreSQL, MongoDB.  
  - Commit frequently with clear messages.  
- **Goal:** Well-documented GitHub repo demonstrating all three DB systems.

---

## Phase 3: Reflection & Sharing

### 7. Blog Post Recap

- **Task:** Write a concise blog post summarizing your learning.  
- **Content Ideas:**  
  - Introduction to database diversity (your weekly "DBZEN").  
  - Compare SQLite, PostgreSQL, MongoDB architectures, strengths, weaknesses.  
  - Use cases with concrete examples.  
  - Showcase cool queries from PostgreSQL and MongoDB demos.  
  - Discuss setup challenges and key takeaways.  
- **Goal:** Demonstrate understanding of different database paradigms and applications.

### 8. Video Recap

- **Task:** Create a 5–8 minute video demonstrating your work and insights.  
- **Content Ideas:**  
  - Intro on database diversity and weekly goals.  
  - Screen share:  
    - Connect to PostgreSQL via pgAdmin, show schema and JOIN query.  
    - Show SQLite simple table in DB Browser.  
    - Show MongoDB Compass, sample documents, find queries.  
  - Discuss relational vs. NoSQL differences and decision points.  
  - Summarize main takeaways.  
- **Goal:** Clear, engaging video highlighting hands-on experience and understanding.
