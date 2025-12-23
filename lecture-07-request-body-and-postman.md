# 📘 Lecture 7: Request Body, JSON Middleware & Postman

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What request body is
* Why JSON middleware is required
* How to access `req.body`
* How data is sent from client to server
* How to use Postman to test APIs
* How to test POST and PUT requests

---

## 1️⃣ What is Request Body?

The **request body** contains data sent by the client to the server.

👉 It is mainly used with:

* POST requests
* PUT requests

### Example:

When creating a user:

```json
{
  "name": "John",
  "email": "john@example.com"
}
```

---

## 2️⃣ Why JSON Middleware is Required?

By default, Express **cannot read JSON data**.

To read JSON from request body, we must use:

```js
app.use(express.json());
```

👉 This middleware converts JSON into JavaScript objects.

---

## 3️⃣ Using `express.json()`

### Correct setup:

```js
const express = require("express");
const app = express();

app.use(express.json());
```

⚠️ This line must be written **before routes**.

---

## 4️⃣ Accessing Request Body (`req.body`)

Example:

```js
app.post("/users", (req, res) => {
  console.log(req.body);

  res.json({
    success: true,
    data: req.body
  });
});
```

---

## 5️⃣ Complete Example: Create User API

```js
app.post("/users", (req, res) => {
  const { name, email } = req.body;

  res.status(201).json({
    success: true,
    message: "User created",
    user: {
      name,
      email
    }
  });
});
```

---

## 6️⃣ Testing APIs using Postman

### Step 1: Open Postman

* Create a new request

### Step 2: Select Method

* POST

### Step 3: Enter URL

```
http://localhost:3000/users
```

### Step 4: Add Body

* Go to **Body**
* Select **raw**
* Select **JSON**

```json
{
  "name": "Alice",
  "email": "alice@example.com"
}
```

### Step 5: Send Request

* Click **Send**
* Check response

---

## 7️⃣ Testing PUT Request

```js
app.put("/users/:id", (req, res) => {
  res.json({
    message: "User updated",
    data: req.body
  });
});
```

Test in Postman with:

* Method: PUT
* URL: `/users/1`
* Body: JSON data

---

## 8️⃣ Common Mistakes (Important)

❌ Forgetting `express.json()`
❌ Sending body in GET request
❌ Wrong content type

✔ Always use:

```
Content-Type: application/json
```

---

## 9️⃣ Difference Between `req.params`, `req.query`, `req.body`

| Type         | Used For             |
| ------------ | -------------------- |
| `req.params` | Route values         |
| `req.query`  | URL query values     |
| `req.body`   | Data sent in request |

---

## 🔑 Key Points to Remember

* Request body is used to send data
* `express.json()` is required
* `req.body` contains request data
* Postman is used to test APIs
* POST and PUT use request body

---

## 🧪 Practice Tasks

1. Create a POST API `/products`
2. Accept:

   * name
   * price
3. Return the same data as response
4. Test using Postman
5. Modify API to handle PUT request

---

## ❓ Interview / Revision Questions

1. What is request body?
2. Why do we use `express.json()`?
3. How do you access request body?
4. Which HTTP methods use request body?
5. What tool is used to test APIs?
