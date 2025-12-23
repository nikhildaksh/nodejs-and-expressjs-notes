
# 📘 Lecture 9: MongoDB Basics

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What a database is
* Why databases are used
* What NoSQL means
* What MongoDB is
* MongoDB vs SQL databases
* What MongoDB Atlas is

---

## 1️⃣ What is a Database?

A **database** is a place where we store data in an organized way.

Examples of data:

* Users
* Products
* Orders
* Messages

👉 Without a database, data is lost when the server restarts.

---

## 2️⃣ Why Do We Need a Database?

We need databases to:

* Store data permanently
* Read data quickly
* Update and delete data
* Manage large amounts of data

---

## 3️⃣ Types of Databases (Basic Idea)

### 1. SQL Databases

* Store data in tables
* Fixed schema (columns & rows)

Examples:

* MySQL
* PostgreSQL

---

### 2. NoSQL Databases

* Store data in flexible format
* Schema is not strict

Examples:

* MongoDB
* Firebase

---

## 4️⃣ What is NoSQL?

**NoSQL** means:

> Not Only SQL

NoSQL databases:

* Do not use tables
* Store data as documents, key-value pairs, etc.
* Are flexible and scalable

---

## 5️⃣ What is MongoDB?

**MongoDB** is a **NoSQL, document-based database**.

MongoDB stores data in:

* **Collections**
* **Documents**

👉 Documents are stored in **JSON-like format**.

---

## 6️⃣ MongoDB Data Structure

| SQL      | MongoDB    |
| -------- | ---------- |
| Database | Database   |
| Table    | Collection |
| Row      | Document   |
| Column   | Field      |

---

## 7️⃣ Example MongoDB Document

```json
{
  "_id": "123abc",
  "name": "John",
  "email": "john@example.com",
  "age": 25
}
```

👉 `_id` is automatically created by MongoDB.

---

## 8️⃣ MongoDB vs SQL (Simple Comparison)

| Feature     | MongoDB     | SQL              |
| ----------- | ----------- | ---------------- |
| Schema      | Flexible    | Fixed            |
| Data format | JSON-like   | Tables           |
| Scalability | Easy        | Complex          |
| Best for    | Modern apps | Traditional apps |

---

## 9️⃣ What is MongoDB Atlas?

**MongoDB Atlas** is a **cloud-based MongoDB service**.

Benefits:

* No local installation required
* Free tier available
* Easy to connect with Node.js

👉 We will use MongoDB Atlas in this course.

---

## 🔟 Real-Life Example

Think of MongoDB like:

* One **database** = one application
* One **collection** = one feature (users, products)
* One **document** = one record

---

## 🔑 Key Points to Remember

* Database stores data permanently
* MongoDB is a NoSQL database
* MongoDB stores data as documents
* Collections contain documents
* MongoDB Atlas is cloud MongoDB

---

## 🧪 Practice Tasks

1. Create a free account on MongoDB Atlas
2. Explore dashboard (no coding yet)
3. Identify:

   * Database
   * Collection
   * Document

---

## ❓ Interview / Revision Questions

1. What is a database?
2. What is NoSQL?
3. Difference between SQL and MongoDB?
4. What is a collection?
5. What is MongoDB Atlas?
