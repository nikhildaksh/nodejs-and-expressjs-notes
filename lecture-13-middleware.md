# 📘 Lecture 13: Middleware in Express.js

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What middleware is
* Why middleware is used
* How middleware works
* What `req`, `res`, and `next` are
* Types of middleware
* How to create custom middleware
* How middleware is used in real REST APIs

---

## 1️⃣ What is Middleware?

**Middleware** is a function that:

* Runs **between request and response**
* Has access to:

  * request (`req`)
  * response (`res`)
  * next function (`next`)

👉 Middleware can:

* Modify request
* Check permissions
* Log data
* Stop or allow the request

---

## 2️⃣ Simple Definition (Very Important)

> Middleware is a function that runs **before the route handler**.

---

## 3️⃣ Middleware Flow (How it Works)

1. Client sends request
2. Middleware runs
3. Route handler runs
4. Response is sent

If middleware does **not call `next()`**, the request **stops**.

---

## 4️⃣ Middleware Function Syntax

```js
(req, res, next) => {
  // logic
  next();
}
```

### Meaning:

* `req` → request data
* `res` → response object
* `next()` → move to next middleware or route

---

## 5️⃣ Example: Simple Middleware

```js
const myMiddleware = (req, res, next) => {
  console.log("Middleware executed");
  next();
};
```

---

## 6️⃣ Using Middleware Globally

Global middleware runs for **every request**.

### In `app.js`

```js
app.use((req, res, next) => {
  console.log("Request received");
  next();
});
```

---

## 7️⃣ Example: Logger Middleware

Logger middleware logs request method and URL.

```js
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
};

app.use(logger);
```

Output:

```
GET /api/users
POST /api/users
```

---

## 8️⃣ Route-Level Middleware

Middleware can be applied to **specific routes only**.

```js
router.get(
  "/users",
  logger,
  getUsers
);
```

👉 Here, `logger` runs only for `/users`.

---

## 9️⃣ Types of Middleware (Basic)

### 1. Application-level middleware

```js
app.use(express.json());
```

---

### 2. Route-level middleware

```js
router.get("/users", middleware, controller);
```

---

### 3. Built-in middleware

* `express.json()`
* `express.urlencoded()`

---

### 4. Custom middleware

* Auth middleware
* Logger middleware

---

## 🔟 Middleware Without `next()`

```js
const blockRequest = (req, res, next) => {
  return res.status(403).json({
    message: "Access denied"
  });
};
```

👉 This **stops** the request.

---

## 1️⃣1️⃣ Real-Life Use Cases of Middleware

* Authentication
* Authorization
* Logging
* Validation
* Error handling

---

## 🔑 Key Points to Remember

* Middleware runs before route handler
* `next()` is required to continue
* Middleware can stop a request
* Used heavily in real APIs
* Express is powerful because of middleware

---

## 🧪 Practice Tasks

1. Create a middleware that prints:

   * Request method
   * Request URL
2. Apply it globally
3. Create another middleware that blocks a route
4. Test behavior using Postman

---

## ❓ Interview / Revision Questions

1. What is middleware?
2. Why do we use middleware?
3. What happens if `next()` is not called?
4. Difference between global and route middleware?
5. Give real use cases of middleware.
