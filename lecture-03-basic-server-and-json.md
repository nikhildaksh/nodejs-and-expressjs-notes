# 📘 Lecture 3: Basic Server and JSON

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What a server is
* What a port is
* How client–server communication works
* How to create a basic Express server
* How to send JSON responses
* How to test an API in the browser and Postman

---

## 1️⃣ What is a Server?

A **server** is a program that:

* Listens for requests
* Processes those requests
* Sends responses back to the client

### Example:

* Browser sends a request
* Server sends a response

👉 In backend development, **Node.js is used to create servers**.

---

## 2️⃣ What is a Client?

A **client** is any application that sends requests to a server.

Examples of clients:

* Web browser (Chrome, Firefox)
* Mobile app
* Postman
* Frontend application (React)

---

## 3️⃣ What is a Port?

A **port** is a number used by the server to listen for requests.

### Common ports:

* `3000` – Development
* `80` – HTTP
* `443` – HTTPS

👉 One server runs on one port.

---

## 4️⃣ Client–Server Communication (Simple Flow)

1. Client sends a request (GET, POST, etc.)
2. Server receives the request
3. Server processes the request
4. Server sends a response

---

## 5️⃣ What is Express?

**Express.js** is a Node.js framework used to:

* Create servers easily
* Handle routes
* Build REST APIs

👉 Express reduces a lot of boilerplate code.

---

## 6️⃣ Creating Your First Express Server

### Step 1: Install Express

```bash
npm install express
```

---

### Step 2: Create `app.js`

```js
const express = require("express");

const app = express();
```

---

### Step 3: Create a route

```js
app.get("/", (req, res) => {
  res.send("Server is running");
});
```

---

### Step 4: Start the server

```js
const PORT = 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

### Step 5: Run the server

```bash
npm run dev
```

---

### Step 6: Test in browser

Open:

```
http://localhost:3000
```

---

## 7️⃣ What is JSON?

**JSON (JavaScript Object Notation)** is a data format used to:

* Send data between client and server
* Represent objects in text form

### Example JSON:

```json
{
  "name": "John",
  "age": 25,
  "isStudent": true
}
```

👉 REST APIs mostly send and receive JSON.

---

## 8️⃣ Sending JSON Response from Express

### Example:

```js
app.get("/api/user", (req, res) => {
  res.json({
    id: 1,
    name: "John",
    email: "john@example.com"
  });
});
```

### Output:

```json
{
  "id": 1,
  "name": "John",
  "email": "john@example.com"
}
```

---

## 9️⃣ `res.send()` vs `res.json()`

| Method       | Use               |
| ------------ | ----------------- |
| `res.send()` | Send text or HTML |
| `res.json()` | Send JSON data    |

👉 For APIs, **always prefer `res.json()`**.

---

## 🔑 Key Points to Remember

* A server listens for requests
* A port is required to run a server
* Express makes server creation easy
* APIs communicate using JSON
* `app.listen()` starts the server

---

## 🧪 Practice Tasks

1. Create an Express server on port 4000
2. Create a route `/api/hello` that returns:

```json
{
  "message": "Hello API"
}
```

3. Test it in browser and Postman
4. Change the port number and run again

---

## ❓ Interview / Revision Questions

1. What is a server?
2. What is a port?
3. What is Express?
4. Why do APIs use JSON?
5. Difference between `res.send()` and `res.json()`?
