
# 📘 Lecture 15: Authentication & Auth Middleware

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What authentication is
* Authentication vs authorization
* What a token is
* How token-based authentication works (basic)
* How to create a simple auth middleware
* How to protect API routes

---

## 1️⃣ What is Authentication?

**Authentication** means:

> Verifying who the user is.

Example:

* Login using email & password
* Server checks credentials
* Server allows or denies access

---

## 2️⃣ Authentication vs Authorization

| Authentication | Authorization                |
| -------------- | ---------------------------- |
| Who you are    | What you can do              |
| Login          | Permissions                  |
| Happens first  | Happens after authentication |

---

## 3️⃣ What is a Token?

A **token** is a string that:

* Proves user identity
* Is sent with every request
* Is usually stored on client side

👉 For simplicity, we use a **basic token**, not JWT yet.

---

## 4️⃣ Simple Token-Based Authentication Flow

1. User logs in
2. Server generates a token
3. Client stores the token
4. Client sends token in headers
5. Server verifies token
6. Access is granted or denied

---

## 5️⃣ Creating a Simple Auth Middleware

### File structure

```text
src/middlewares/auth.middleware.js
```

---

### `auth.middleware.js`

```js
const authMiddleware = (req, res, next) => {
  const token = req.headers["authorization"];

  if (!token) {
    return res.status(401).json({
      message: "Access denied. Token missing"
    });
  }

  if (token !== "mysecrettoken") {
    return res.status(401).json({
      message: "Invalid token"
    });
  }

  next();
};

module.exports = authMiddleware;
```

---

## 6️⃣ Protecting Routes Using Auth Middleware

### `user.routes.js`

```js
const authMiddleware = require("../middlewares/auth.middleware");

router.get("/users", authMiddleware, getUsers);
```

👉 Now this route is **protected**.

---

## 7️⃣ Sending Token from Client (Postman)

In **Headers**:

```
Key: Authorization
Value: mysecrettoken
```

---

## 8️⃣ What Happens If Token is Missing or Wrong?

* Server returns `401 Unauthorized`
* Request does not reach controller

---

## 9️⃣ Why This Simple Auth is Enough for Beginners?

* Easy to understand
* Explains middleware concept clearly
* Prepares base for JWT later
* Focuses on REST API logic

---

## 🔑 Key Points to Remember

* Authentication verifies user identity
* Tokens are used to authenticate requests
* Auth middleware protects routes
* Middleware runs before controller
* Unauthorized users get 401 error

---

## 🧪 Practice Tasks

1. Create an auth middleware
2. Protect `/users` route
3. Test API with and without token
4. Change token value and test again

---

## ❓ Interview / Revision Questions

1. What is authentication?
2. Difference between authentication and authorization?
3. What is a token?
4. Where is token sent in request?
5. What does auth middleware do?
