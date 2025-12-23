# 📘 Lecture 4: Express.js Basics

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What Express.js is
* Why Express.js is used
* How Express works internally (basic idea)
* How to create an Express application
* How routing works at a basic level
* What `app.listen()` does

---

## 1️⃣ What is Express.js?

**Express.js is a minimal and flexible Node.js framework** used to build:

* Web servers
* RESTful APIs

👉 Express sits **on top of Node.js** and makes backend development easier.

In simple words:

> Express helps us write less code to create servers and APIs.

---

## 2️⃣ Why Do We Use Express.js?

Without Express, creating a server in Node.js:

* Requires more code
* Is harder to manage
* Becomes messy as the project grows

### Express.js advantages:

* Easy routing
* Built-in middleware support
* Clean and readable code
* Very popular and well supported

---

## 3️⃣ Express vs Node HTTP Module

| Feature         | Node HTTP | Express  |
| --------------- | --------- | -------- |
| Code length     | More      | Less     |
| Routing         | Manual    | Easy     |
| Middleware      | ❌ No      | ✅ Yes    |
| JSON handling   | Manual    | Built-in |
| API development | Difficult | Easy     |

👉 For REST APIs, **Express is the standard choice**.

---

## 4️⃣ How Express Works (Basic Flow)

1. Client sends a request
2. Express receives the request
3. Express checks the route
4. Middleware (if any) runs
5. Route handler sends response

---

## 5️⃣ Creating an Express Application

### Step 1: Import Express

```js
const express = require("express");
```

---

### Step 2: Create an app

```js
const app = express();
```

👉 `app` is the main Express application.

---

### Step 3: Create a route

```js
app.get("/", (req, res) => {
  res.send("Welcome to Express");
});
```

---

## 6️⃣ Understanding `req` and `res`

### `req` (Request Object)

Contains data sent by the client:

* URL
* Headers
* Params
* Query
* Body

### `res` (Response Object)

Used to send response to the client:

* `res.send()`
* `res.json()`
* `res.status()`

---

## 7️⃣ Starting the Server using `app.listen()`

```js
const PORT = 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### What `app.listen()` does:

* Starts the server
* Listens for incoming requests
* Binds server to a port

---

## 8️⃣ Multiple Routes Example

```js
app.get("/", (req, res) => {
  res.send("Home Page");
});

app.get("/about", (req, res) => {
  res.send("About Page");
});
```

---

## 9️⃣ Sending JSON Response

```js
app.get("/api/status", (req, res) => {
  res.json({
    success: true,
    message: "API is working"
  });
});
```

---

## 🔑 Key Points to Remember

* Express is a Node.js framework
* Express simplifies server and API creation
* `app` is the main Express instance
* `req` contains request data
* `res` is used to send response
* `app.listen()` starts the server

---

## 🧪 Practice Tasks

1. Create an Express app
2. Create routes:

   * `/`
   * `/api/status`
3. Send text response on `/`
4. Send JSON response on `/api/status`
5. Change port number and test again

---

## ❓ Interview / Revision Questions

1. What is Express.js?
2. Why do we use Express?
3. Difference between Node HTTP and Express?
4. What is `req`?
5. What is `res`?
6. What does `app.listen()` do?
