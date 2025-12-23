# 📘 Lecture 12: CRUD Operations with MongoDB & Mongoose

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* How to create data in MongoDB
* How to read data from MongoDB
* How to update data
* How to delete data
* How to use Mongoose models inside controllers
* How CRUD APIs work with real database

---

## 1️⃣ Preparing the Controller

We will use the **User model** created earlier.

### File:

```text
src/controllers/user.controller.js
```

---

### Import User Model

```js
const User = require("../models/user.model");
```

---

## 2️⃣ CREATE Operation (POST)

### Create User API

```js
const createUser = async (req, res) => {
  try {
    const { name, email, age } = req.body;

    const user = await User.create({
      name,
      email,
      age
    });

    res.status(201).json({
      success: true,
      data: user
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message
    });
  }
};
```

---

## 3️⃣ READ Operation – Get All Users (GET)

```js
const getUsers = async (req, res) => {
  try {
    const users = await User.find();

    res.status(200).json({
      success: true,
      data: users
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message
    });
  }
};
```

---

## 4️⃣ READ Operation – Get User by ID

```js
const getUserById = async (req, res) => {
  try {
    const user = await User.findById(req.params.id);

    if (!user) {
      return res.status(404).json({
        message: "User not found"
      });
    }

    res.status(200).json({
      success: true,
      data: user
    });
  } catch (error) {
    res.status(500).json({
      message: error.message
    });
  }
};
```

---

## 5️⃣ UPDATE Operation (PUT)

```js
const updateUser = async (req, res) => {
  try {
    const updatedUser = await User.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true }
    );

    res.status(200).json({
      success: true,
      data: updatedUser
    });
  } catch (error) {
    res.status(500).json({
      message: error.message
    });
  }
};
```

---

## 6️⃣ DELETE Operation (DELETE)

```js
const deleteUser = async (req, res) => {
  try {
    await User.findByIdAndDelete(req.params.id);

    res.status(200).json({
      success: true,
      message: "User deleted"
    });
  } catch (error) {
    res.status(500).json({
      message: error.message
    });
  }
};
```

---

## 7️⃣ Exporting Controller Functions

```js
module.exports = {
  createUser,
  getUsers,
  getUserById,
  updateUser,
  deleteUser
};
```

---

## 8️⃣ Connecting Routes to Controller

### `src/routes/user.routes.js`

```js
const express = require("express");
const router = express.Router();

const {
  createUser,
  getUsers,
  getUserById,
  updateUser,
  deleteUser
} = require("../controllers/user.controller");

router.post("/users", createUser);
router.get("/users", getUsers);
router.get("/users/:id", getUserById);
router.put("/users/:id", updateUser);
router.delete("/users/:id", deleteUser);

module.exports = router;
```

---

## 9️⃣ Testing APIs Using Postman

| Method | Endpoint         |
| ------ | ---------------- |
| POST   | `/api/users`     |
| GET    | `/api/users`     |
| GET    | `/api/users/:id` |
| PUT    | `/api/users/:id` |
| DELETE | `/api/users/:id` |

---

## 🔑 Key Points to Remember

* Use async/await with Mongoose
* Always use try–catch
* Model handles database logic
* Controllers handle business logic
* CRUD maps to HTTP methods

---

## 🧪 Practice Tasks

1. Create CRUD APIs for **Product**
2. Fields:

   * name
   * price
   * category
3. Test all endpoints using Postman
4. Try updating and deleting records

---

## ❓ Interview / Revision Questions

1. How do you create data using Mongoose?
2. Which method is used to fetch all documents?
3. Difference between `findById` and `findOne`?
4. What does `{ new: true }` do?
5. Which method deletes a document?
