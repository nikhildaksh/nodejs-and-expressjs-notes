# Lecture 9: MongoDB Basics

Up to this point, our API has been using a JavaScript array to store data. While this was helpful for testing, it has a massive problem: every time we restart our server, all our users, products, or changes vanish! In this lecture, we will study database fundamentals, compare SQL and NoSQL systems, and learn how MongoDB organizes data in a cloud environment.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What a database is and why applications require persistent storage.
* The difference between relational (SQL) and non-relational (NoSQL) databases.
* What MongoDB is and how it organizes data (Collections and Documents).
* How SQL terms (Tables, Rows, Columns) translate to MongoDB terms.
* What MongoDB Atlas is and how cloud databases work.

---

## 1. What is a Database?

A **database** is a dedicated software application designed to store, manage, and retrieve data efficiently and securely. 

Why do we need one?
* **Persistence**: Data stays safe even when the server restarts or crashes.
* **Speed**: Databases use sophisticated indexing algorithms to search millions of records in milliseconds.
* **Security**: They restrict who can read or write specific tables.
* **Scale**: They manage datasets far larger than your computer's RAM.

---

## 2. SQL vs. NoSQL Databases

Databases are generally grouped into two major categories: Relational (SQL) and Non-Relational (NoSQL).

### Relational Databases (SQL)
Think of a SQL database like an Excel workbook. It stores data in strict, pre-defined tables. Each table has rows (records) and columns (attributes). The tables are connected to each other through relationships.
* *Examples*: MySQL, PostgreSQL, SQLite.
* *Best For*: Applications requiring high consistency, such as banking or accounting systems.

### Non-Relational Databases (NoSQL)
NoSQL databases throw away the Excel table model. Instead of columns and rows, they store data as documents, graphs, key-value pairs, or columns. They are highly flexible and designed to scale horizontally.
* *Examples*: MongoDB, Redis, Cassandra.
* *Best For*: Modern real-time apps, content systems, social networks, and rapidly evolving data schemas.

---

## 3. What is MongoDB?

**MongoDB is a NoSQL, document-oriented database.** It is one of the most popular databases in the modern tech stack (including the MERN stack).

Instead of tables and rows, MongoDB organizes data into:
1. **Documents**: A single, complete record (like an individual user profile).
2. **Collections**: A group of related documents (like a "users" group or a "products" group).

Documents in MongoDB are written in **BSON** (Binary JSON), which is simply a fast, binary representation of JSON. That means reading data from MongoDB feels completely natural to a JavaScript developer.

---

## 4. Vocabulary Mapping: SQL vs. MongoDB

If you have worked with SQL databases before, here is a quick translation guide:

| Relational (SQL) Concept | MongoDB equivalent | Analogy |
| :--- | :--- | :--- |
| **Database** | **Database** | The entire filing cabinet. |
| **Table** | **Collection** | A folder inside the cabinet (e.g., "Invoices"). |
| **Row** | **Document** | A single sheet of paper inside that folder. |
| **Column** | **Field** | A specific line item on that sheet (e.g., "Amount"). |
| **Primary Key** | **`_id`** | A unique barcode printed on the sheet. |

---

## 5. Anatomy of a MongoDB Document

Here is what an actual record (document) looks like inside a MongoDB collection:

```json
{
 "_id": "60c72b2f9b1d8a23d88a10a1",
 "username": "coder_jane",
 "email": "jane@gmail.com",
 "age": 28,
 "skills": ["JavaScript", "Node.js"],
 "createdAt": "2026-08-04T03:10:00Z"
}
```

Notice a few details:
* The key **`_id`** is a unique value generated automatically by MongoDB. It uses a specific format called an `ObjectId` to guarantee that no two documents in the universe have the same ID.
* We can nest arrays (like `skills`) directly inside fields, which is difficult to do in traditional SQL databases.

---

## 6. What is MongoDB Atlas?

In the past, developers had to download, install, and run MongoDB database engines locally on their computers. This often led to compatibility issues.

Today, we use **MongoDB Atlas**. MongoDB Atlas is a fully managed cloud database service. It runs MongoDB on servers managed by AWS, Google Cloud, or Azure. 
* It handles database maintenance, scaling, and backups automatically.
* It offers a generous, forever-free tier (`M0` Sandbox) which is perfect for students and small projects.
* You can access your database securely from anywhere in the world.

---

## Key Takeaways

* Databases provide persistent data storage, meaning data is not lost on server restarts.
* SQL databases use structured tables and columns, while NoSQL databases use flexible formats.
* MongoDB is NoSQL and stores records as JSON-like documents grouped into collections.
* Every MongoDB document contains a unique identifier under the key `_id`.
* MongoDB Atlas is a cloud service that hosts our database without local setup hassles.

---

## Hands-On Practice

1. Go to [mongodb.com/atlas](https://www.mongodb.com/cloud/atlas) and register for a free account.
2. Follow the setup wizard to deploy a free-tier cluster (choose AWS or Google Cloud, and select a region close to you).
3. Set up your database access:
 * Create a database user with a username and a strong password (keep these credentials handy).
 * Whitelist your current IP address or allow access from anywhere (`0.0.0.0/0`) under Network Access so your server can connect.
4. Locate the **Connection String** for your cluster (it will look like `mongodb+srv://username:password@cluster...`). We will use this in the next lecture.

---

## Test Your Knowledge

1. Why are in-memory arrays unsuitable for storing application data in production?
2. What are the key architectural differences between a SQL database and a NoSQL database?
3. How does MongoDB handle data fields? What happens if you insert a new document with an entirely new field into an existing collection?
4. What is the role of the `_id` field in MongoDB? Who generates it?
