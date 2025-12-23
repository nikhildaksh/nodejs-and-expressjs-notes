# 📘 Lecture 11: Mongoose Schema & Model

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What a Schema is
* What a Model is
* Why Schema and Model are needed
* Common Mongoose data types
* Basic validation rules
* How to create a model

---

## 1️⃣ What is a Schema?

A **Schema** defines:

* Structure of a document
* Fields and their data types
* Validation rules

👉 Schema is like a **blueprint** for data.

---

## 2️⃣ What is a Model?

A **Model** is:

* A wrapper around the schema
* Used to interact with the database
* Used to perform CRUD operations

👉 Schema defines structure, Model handles database actions.

---

## 3️⃣ Why Do We Need Schema and Model?

Without schema:

* Data becomes messy
* No validation
* Hard to maintain

With schema:

* Data is consistent
* Validation is automatic
* Clean structure

---

## 4️⃣ Common Mongoose Data Types

| Type     | Example      |
| -------- | ------------ |
| String   | `"John"`     |
| Number   | `25`         |
| Boolean  | `true`       |
| Date     | `Date.now`   |
| Array    | `[]`         |
| ObjectId | Reference ID |

---

## 5️⃣ Creating a User Schema

### File structure

```text
src/
 ├── models/
 │   └── user.model.js
```

---

### `src/models/user.model.js`

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true
    },
    email: {
      type: String,
      required: true,
      unique: true
    },
    age: {
      type: Number,
      default: 18
    },
    isActive: {
      type: Boolean,
      default: true
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model("User", userSchema);
```

---

## 6️⃣ Explanation of Schema Fields

* `type` → Data type
* `required` → Field must be provided
* `unique` → Value must be unique
* `default` → Default value
* `timestamps` → Automatically adds `createdAt` and `updatedAt`

---

## 7️⃣ Creating a Model

```js
const User = mongoose.model("User", userSchema);
```

👉 Model name should be **singular and capitalized**.

MongoDB collection becomes:

```
users
```

---

## 8️⃣ Using Model in Code

Example:

```js
const User = require("../models/user.model");

const user = new User({
  name: "John",
  email: "john@example.com"
});

await user.save();
```

---

## 9️⃣ Schema Validation (Basic)

### Required field example:

```js
name: {
  type: String,
  required: true
}
```

If missing, Mongoose throws an error.

---

## 🔑 Key Points to Remember

* Schema defines data structure
* Model interacts with database
* Mongoose provides validation
* Model names are singular
* Collections are plural

---

## 🧪 Practice Tasks

1. Create a Product schema with:

   * name (String, required)
   * price (Number, required)
   * inStock (Boolean)
2. Export Product model
3. Import and create a product document

---

## ❓ Interview / Revision Questions

1. What is a Schema?
2. What is a Model?
3. Difference between Schema and Model?
4. What does `required: true` mean?
5. Why does Mongoose create plural collections?
