# 📘 Lecture 5: Routing in Express.js

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What routing is
* HTTP methods (GET, POST, PUT, DELETE)
* How to create routes in Express
* Route parameters
* Query parameters
* How routing is used in REST APIs

---

## 1️⃣ What is Routing?

**Routing** means:

> Deciding how an application responds to a client request for a specific URL and HTTP method.

Example:

* `GET /users` → return users list
* `POST /users` → create a new user

---

## 2️⃣ HTTP Methods (Very Important)

REST APIs use HTTP methods to define actions.

| Method | Use         |
| ------ | ----------- |
| GET    | Read data   |
| POST   | Create data |
| PUT    | Update data |
| DELETE | Delete data |

---

## 3️⃣ Creating Routes in Express

### General syntax:

```js
app.METHOD(PATH, HANDLER)
```

Example:

```js
app.get("/hello", (req, res) => {
  res.send("Hello World");
});
```

---

## 4️⃣ GET Request Example

```js
app.get("/users", (req, res) => {
  res.json({
    success: true,
    users: []
  });
});
```

👉 Used to **fetch data**.

---

## 5️⃣ POST Request Example

```js
app.post("/users", (req, res) => {
  res.json({
    success: true,
    message: "User created"
  });
});
```

👉 Used to **create data**.

---

## 6️⃣ PUT Request Example

```js
app.put("/users/:id", (req, res) => {
  res.json({
    success: true,
    message: `User with id ${req.params.id} updated`
  });
});
```

👉 Used to **update data**.

---

## 7️⃣ DELETE Request Example

```js
app.delete("/users/:id", (req, res) => {
  res.json({
    success: true,
    message: `User with id ${req.params.id} deleted`
  });
});
```

👉 Used to **delete data**.

---

## 8️⃣ Route Parameters (`req.params`)

Route parameters are dynamic values in the URL.

Example:

```js
app.get("/users/:id", (req, res) => {
  const userId = req.params.id;

  res.json({
    userId: userId
  });
});
```

Request:

```
GET /users/101
```

---

## 9️⃣ Query Parameters (`req.query`)

Query parameters are optional key-value pairs in the URL.

Example:

```
GET /users?page=1&limit=10
```

Code:

```js
app.get("/users", (req, res) => {
  const page = req.query.page;
  const limit = req.query.limit;

  res.json({
    page,
    limit
  });
});
```

---

## 🔟 Route Order Matters

Express checks routes **top to bottom**.

Wrong order:

```js
app.get("/users/:id", ...)
app.get("/users", ...)
```

Correct order:

```js
app.get("/users", ...)
app.get("/users/:id", ...)
```

---

## 🔑 Key Points to Remember

* Routing maps URL + HTTP method to a function
* Use GET for reading data
* Use POST for creating data
* Use PUT for updating data
* Use DELETE for deleting data
* `req.params` for route values
* `req.query` for query values

---

## 🧪 Practice Tasks

1. Create routes:

   * `GET /products`
   * `GET /products/:id`
   * `POST /products`
   * `PUT /products/:id`
   * `DELETE /products/:id`
2. Send proper JSON response
3. Test all routes using Postman

---

## ❓ Interview / Revision Questions

1. What is routing?
2. Difference between GET and POST?
3. What are route parameters?
4. What are query parameters?
5. Why does route order matter?
