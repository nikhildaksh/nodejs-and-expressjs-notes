# 📘 Lecture 10: Mongoose Introduction & MongoDB Connection

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What Mongoose is
* Why Mongoose is used
* Difference between MongoDB and Mongoose
* How to connect MongoDB with Node.js
* How to use environment variables for database connection
* How to structure database configuration

---

## 1️⃣ What is Mongoose?

**Mongoose** is an **ODM (Object Data Modeling) library** for MongoDB and Node.js.

👉 Mongoose helps us:

* Define data structure (Schema)
* Interact with MongoDB easily
* Perform CRUD operations
* Add validation

---

## 2️⃣ MongoDB vs Mongoose

| MongoDB              | Mongoose                    |
| -------------------- | --------------------------- |
| Database             | Library                     |
| Stores data          | Controls how data is stored |
| No schema by default | Schema-based                |
| Harder queries       | Easy and readable queries   |

👉 MongoDB stores data, Mongoose manages data.

---

## 3️⃣ Why Use Mongoose?

Without Mongoose:

* No data structure
* No validation
* Hard to manage large projects

With Mongoose:

* Clean schema
* Built-in validation
* Easy CRUD operations
* Better code organization

---

## 4️⃣ Installing Required Packages

```bash
npm install mongoose dotenv
```

---

## 5️⃣ Using Environment Variables (`.env`)

### Why `.env` file?

* Hide sensitive data
* Keep config separate from code

---

### Create `.env` file

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
```

⚠️ Never push `.env` to GitHub.

---

### Add `.env` to `.gitignore`

```text
.env
```

---

## 6️⃣ Creating MongoDB Connection File

### Folder structure

```text
src/
 ├── config/
 │   └── db.js
```

---

### `src/config/db.js`

```js
const mongoose = require("mongoose");

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("MongoDB connected");
  } catch (error) {
    console.error("MongoDB connection failed", error);
    process.exit(1);
  }
};

module.exports = connectDB;
```

---

## 7️⃣ Using DB Connection in `app.js`

### `src/app.js`

```js
const express = require("express");
const dotenv = require("dotenv");
const connectDB = require("./config/db");

dotenv.config();

const app = express();
app.use(express.json());

connectDB();

app.get("/", (req, res) => {
  res.send("API running with MongoDB");
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

## 8️⃣ MongoDB Connection Flow

1. App starts
2. `.env` variables load
3. `connectDB()` runs
4. MongoDB connects
5. Server starts listening

---

## 9️⃣ Common Connection Errors

❌ Wrong connection string
❌ IP not whitelisted in Atlas
❌ Internet not working
❌ `.env` not loaded

✔ Always check console logs

---

## 🔑 Key Points to Remember

* Mongoose is used with MongoDB
* `.env` keeps secrets safe
* DB connection should be separate
* Always handle connection errors
* Do not commit `.env` file

---

## 🧪 Practice Tasks

1. Create MongoDB Atlas cluster
2. Copy connection string
3. Add it to `.env` file
4. Connect MongoDB using Mongoose
5. Print “MongoDB connected” message

---

## ❓ Interview / Revision Questions

1. What is Mongoose?
2. Difference between MongoDB and Mongoose?
3. Why use `.env` file?
4. How do you connect MongoDB with Node.js?
5. Where should DB connection logic be written?
