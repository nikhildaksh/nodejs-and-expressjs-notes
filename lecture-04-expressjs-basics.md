# Lecture 4: Express.js Basics

In the previous lecture, we built our first basic web server. You might be wondering: "Why did we use a library called Express instead of just using Node.js directly?" In this lecture, we will dive deeper into what Express is, compare it with Node's native networking capabilities, and take a close look at the Request (`req`) and Response (`res`) objects that form the heart of backend communication.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What Express.js is and how it fits into the Node.js ecosystem.
* The advantages of using a framework like Express over raw Node.js code.
* The fundamental request-response cycle in Express.
* How to read and manipulate the Request (`req`) and Response (`res`) objects.
* How to set up multiple routes on your server.

---

## 1. What is Express.js?

Node.js provides a built-in module called `http` that allows you to create servers. However, using it to build complex APIs is extremely tedious. 

**Express.js is a minimal, lightweight, and flexible web framework built on top of Node.js.** It doesn't replace Node; instead, it provides a clean, developer-friendly interface to handle routes, process requests, send responses, and run middleware.

Think of it this way:
* **Node.js** is like the engine of a car. It does all the hard work.
* **Express.js** is the dashboard, steering wheel, and pedals. It makes driving the car easy and safe.

---

## 2. Express vs. Raw Node.js HTTP Module

To see the difference, let's compare how we handle routing and JSON parsing:

| Feature | Raw Node.js `http` Module | Express.js Framework |
| :--- | :--- | :--- |
| **Routing** | Manual parsing of `req.url` and `req.method` using conditional blocks (`if/else`). | Express routing methods like `app.get()`, `app.post()`. |
| **JSON Handling** | Requires manual assembly of incoming data streams chunk-by-chunk. | Built-in parsing using `express.json()`. |
| **Response Headers** | Must be set manually (e.g., `res.writeHead(...)`). | Automatic setting based on the response method. |
| **Boilerplate** | A lot of repetitive code to handle basic actions. | Extremely clean, short, and readable code. |

---

## 3. The Request-Response Lifecycle in Express

When a user visits a URL (like clicking a link or typing a web address), a cycle begins:

```text
 Client (Browser/Postman)
 │
 ▼ (1. Request sent: GET /api/status)
 Express Server
 │
 ├─► Middleware 1 (e.g., Log request method and time)
 ├─► Middleware 2 (e.g., Parse JSON body)
 ▼
 Route Handler (The function matching GET /api/status)
 │
 ▼ (2. Response sent: res.json(...))
 Client receives output
```

The Express server listens for the request, forwards it through any interceptors (known as **middleware**), processes it inside the matched route handler, and sends back a response, concluding the cycle.

---

## 4. Understanding `req` (Request) and `res` (Response)

Whenever you define a route handler in Express, you pass it a callback function with two crucial parameters: `(req, res)`.

```javascript
app.get("/api", (req, res) => {
 // code goes here
});
```

### The Request Object (`req`)
The `req` object represents the HTTP request sent by the client. It contains all the incoming data, including:
* `req.url`: The URL path requested (e.g., `/api/status`).
* `req.method`: The HTTP method (e.g., `GET`, `POST`).
* `req.headers`: Meta-information like browser details, authentication tokens, and content type.
* `req.query`: Key-value pairs from the URL search string (e.g., `?category=books`).
* `req.params`: Dynamic path parameters (e.g., `/users/:id`).
* `req.body`: Data submitted by the client (used in POST/PUT requests).

### The Response Object (`res`)
The `res` object is what you use to send a response back to the client's screen. Common methods include:
* `res.send()`: Sends a plain text or HTML string.
* `res.json()`: Converts a JavaScript array or object to JSON and sends it.
* `res.status()`: Sets the HTTP status code (e.g., `res.status(404).json({ error: "Not Found" })`).

---

## 5. Setting Up Multiple Routes

Let's look at how we can manage multiple routes cleanly in a single application:

```javascript
import express from "express";

const app = express();
const PORT = 3000;

// Home route
app.get("/", (req, res) => {
 res.send("Welcome to the Home Page!");
});

// About page route
app.get("/about", (req, res) => {
 res.send("This is the About Page, where you can learn more about us.");
});

// API route returning user data
app.get("/api/users", (req, res) => {
 const users = [
 { id: 1, name: "Alice" },
 { id: 2, name: "Bob" }
 ];
 res.json(users);
});

// Start the server
app.listen(PORT, () => {
 console.log(`Server is running at http://localhost:${PORT}`);
});
```

---

## Key Takeaways

* Express is a minimal web framework built on top of Node.js to simplify server creation.
* The request-response lifecycle connects client requests to matching handler functions.
* The `req` object contains incoming data from the client, while the `res` object handles sending data back.
* Status codes tell the client the outcome of their request (e.g., `200` for OK, `404` for Not Found).

---

## Hands-On Practice

1. Modify your server to add a new route: `/api/info`.
2. Inspect the `req` object by logging `req.method` and `req.url` to the console inside that route handler.
3. Add a fallback route that matches any unknown URL and returns a `404` status code with a message like `"Resource not found"`.
 *(Hint: Put this route at the very bottom of your file using `app.use()` or `app.get("*", ...)`).*

---

## Test Your Knowledge

1. Why do developers prefer Express over the built-in Node.js HTTP module for backend development?
2. What is the role of `req` and `res` parameters in an Express route callback?
3. How can you set a custom HTTP status code when sending a response in Express?
4. What happens to a client request if your Express handler function never calls `res.send()` or `res.json()`? Try it out and see!
