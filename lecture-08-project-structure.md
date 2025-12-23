# 📘 Lecture 8: Project Structure & Clean Code

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* Why project structure is important
* How to organize an Express REST API project
* What separation of concerns means
* How to use routes and controllers
* How clean structure helps in real projects

---

## 1️⃣ Why Project Structure is Important?

In small projects, everything can be written in one file.
But as the project grows, this becomes **hard to manage**.

Problems with bad structure:

* One big file
* Difficult to read
* Hard to debug
* Not reusable

👉 A good structure keeps code **clean, readable, and scalable**.

---

## 2️⃣ Separation of Concerns (Very Important Concept)

**Separation of Concerns** means:

> Each file should handle only one responsibility.

Examples:

* Routes → define URLs
* Controllers → write business logic
* Models → handle database logic (later)
* Config → app configuration

---

## 3️⃣ Recommended Project Structure (Beginner Friendly)

```text
node-api/
│
├── src/
│   ├── routes/
│   │   └── user.routes.js
│   │
│   ├── controllers/
│   │   └── user.controller.js
│   │
│   ├── app.js
│
├── package.json
├── .gitignore
└── .env
```

👉 This structure is **simple and professional**.

---

## 4️⃣ Moving Routes into a Separate File

### `src/routes/user.routes.js`

```js
const express = require("express");
const router = express.Router();

router.get("/users", (req, res) => {
  res.json({ message: "Get all users" });
});

router.post("/users", (req, res) => {
  res.json({ message: "Create user" });
});

module.exports = router;
```

---

## 5️⃣ Using Routes in `app.js`

### `src/app.js`

```js
const express = require("express");
const app = express();

app.use(express.json());

const userRoutes = require("./routes/user.routes");

app.use("/api", userRoutes);

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

👉 Now endpoints become:

```
GET  /api/users
POST /api/users
```

---

## 6️⃣ Introducing Controllers

Controllers contain **business logic**.

### Why controllers?

* Keep routes clean
* Easy to maintain
* Better readability

---

## 7️⃣ Creating a Controller

### `src/controllers/user.controller.js`

```js
const getUsers = (req, res) => {
  res.json({ message: "All users" });
};

const createUser = (req, res) => {
  res.json({ message: "User created" });
};

module.exports = {
  getUsers,
  createUser
};
```

---

## 8️⃣ Using Controller in Routes

### `src/routes/user.routes.js`

```js
const express = require("express");
const router = express.Router();

const {
  getUsers,
  createUser
} = require("../controllers/user.controller");

router.get("/users", getUsers);
router.post("/users", createUser);

module.exports = router;
```

---

## 9️⃣ Benefits of This Structure

✔ Clean code
✔ Easy to debug
✔ Easy to add new features
✔ Industry-standard approach
✔ Good for team projects

---

## 🔑 Key Points to Remember

* Never write all code in one file
* Routes define endpoints
* Controllers handle logic
* Use folders to organize code
* Clean structure is very important

---

## 🧪 Practice Tasks

1. Create a `product.routes.js`
2. Create a `product.controller.js`
3. Add GET and POST routes
4. Connect routes to `app.js`
5. Test APIs using Postman

---

## ❓ Interview / Revision Questions

1. Why is project structure important?
2. What is separation of concerns?
3. What is the role of routes?
4. What is the role of controllers?
5. Why should logic not be inside routes?
