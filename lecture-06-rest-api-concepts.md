# 📘 Lecture 6: REST API Concepts & CRUD Operations

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What a REST API is
* What a resource is
* What CRUD means
* How REST APIs are designed
* HTTP status codes
* How to build a basic CRUD API using Express

---

## 1️⃣ What is an API?

**API (Application Programming Interface)** is a way for:

* One application to talk to another application

Example:

* Frontend → Backend API
* Mobile App → Server API

👉 APIs mostly work using **HTTP requests**.

---

## 2️⃣ What is REST?

**REST (Representational State Transfer)** is a set of rules for designing APIs.

REST APIs:

* Use HTTP methods
* Use URLs to represent resources
* Send and receive data in JSON format

👉 REST is not a library or framework, it is a **design style**.

---

## 3️⃣ What is a Resource?

A **resource** is any data object in your application.

Examples:

* User
* Product
* Order

Each resource has its own URL.

Example:

```
/users
/products
/orders
```

---

## 4️⃣ CRUD Operations

CRUD represents four basic operations:

| Operation | HTTP Method | Example      |
| --------- | ----------- | ------------ |
| Create    | POST        | `/users`     |
| Read      | GET         | `/users`     |
| Read one  | GET         | `/users/:id` |
| Update    | PUT         | `/users/:id` |
| Delete    | DELETE      | `/users/:id` |

---

## 5️⃣ REST API Design Example

For a **User** resource:

```
GET     /users          → Get all users
GET     /users/:id      → Get one user
POST    /users          → Create user
PUT     /users/:id      → Update user
DELETE  /users/:id      → Delete user
```

👉 This is a **proper REST design**.

---

## 6️⃣ HTTP Status Codes (Very Important)

Status codes tell the client what happened.

| Code | Meaning      |
| ---- | ------------ |
| 200  | OK (Success) |
| 201  | Created      |
| 400  | Bad Request  |
| 401  | Unauthorized |
| 404  | Not Found    |
| 500  | Server Error |

---

## 7️⃣ Building a Simple CRUD API (Without Database)

We will use a **simple array** as data storage.

### Step 1: Sample data

```js
let users = [
  { id: 1, name: "John" },
  { id: 2, name: "Alice" }
];
```

---

### Step 2: Get all users

```js
app.get("/users", (req, res) => {
  res.status(200).json(users);
});
```

---

### Step 3: Get user by id

```js
app.get("/users/:id", (req, res) => {
  const user = users.find(
    u => u.id === parseInt(req.params.id)
  );

  if (!user) {
    return res.status(404).json({ message: "User not found" });
  }

  res.status(200).json(user);
});
```

---

### Step 4: Create a user

```js
app.post("/users", (req, res) => {
  const newUser = {
    id: users.length + 1,
    name: req.body.name
  };

  users.push(newUser);
  res.status(201).json(newUser);
});
```

---

### Step 5: Update a user

```js
app.put("/users/:id", (req, res) => {
  const user = users.find(
    u => u.id === parseInt(req.params.id)
  );

  if (!user) {
    return res.status(404).json({ message: "User not found" });
  }

  user.name = req.body.name;
  res.status(200).json(user);
});
```

---

### Step 6: Delete a user

```js
app.delete("/users/:id", (req, res) => {
  users = users.filter(
    u => u.id !== parseInt(req.params.id)
  );

  res.status(200).json({ message: "User deleted" });
});
```

---

## 8️⃣ Why Use Dummy Data First?

* Easy to understand
* Focus on API logic
* No database complexity
* Later we replace it with MongoDB

---

## 🔑 Key Points to Remember

* REST is a design style
* Resources represent data
* CRUD maps to HTTP methods
* Always use proper status codes
* APIs usually return JSON

---

## 🧪 Practice Tasks

1. Create a CRUD API for **products**
2. Product fields:

   * id
   * name
   * price
3. Implement all CRUD routes
4. Test using Postman

---

## ❓ Interview / Revision Questions

1. What is REST?
2. What is a resource?
3. What does CRUD stand for?
4. Which HTTP method is used to create data?
5. What is status code 201?
