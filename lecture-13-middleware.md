# Lecture 13: Middleware in Express.js

Express has a simple, minimalist core, but it is extremely powerful. That power comes almost entirely from a concept called **Middleware**. In this lecture, we will demystify middleware, explore how it intercepts and modifies requests, and learn how to enable **CORS** so our API can connect to React or mobile applications.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What middleware is and where it fits in the request-response cycle.
* The purpose of `req`, `res`, and the `next()` callback function.
* The difference between application-level (global) and route-level middleware.
* What CORS (Cross-Origin Resource Sharing) is and why it blocks frontend requests.
* How to use the third-party `cors` middleware to connect your API to frontend clients.

---

## 1. What is Middleware?

In Express, **middleware** is simply a function that executes *after* the server receives a request, but *before* that request matches a route handler and sends a response. 

### The Security Guard Analogy
Imagine a concert venue:
* The **Client** is a fan trying to enter. (Request)
* The **Route Handler** is the stage where the band is playing. (Destination)
* The **Middleware** is the security team at the entrance.

Before you can see the band, the security team checks your ticket. 
* If you have a valid ticket, they let you pass: they call **`next()`** to send you to the next check or to the stage.
* If you don't have a ticket, they block you: they send a response immediately ("Access Denied") and you never get to see the band.

---

## 2. Middleware Flow and the Crucial `next()` Function

A middleware function has access to three arguments: the Request object (`req`), the Response object (`res`), and the next middleware function in the queue, traditionally named `next`.

```text
 Client Request ──► [ Middleware 1 ] ──► [ Middleware 2 ] ──► [ Route Handler ] ──► Client Response
 (next()) (next()) (res.json())
```

If a middleware function finishes its task, it **must** call `next()`. If you forget to call `next()`, your application will hang forever, and the client browser will eventually time out.

---

## 3. Writing Custom Middleware

Let's look at how to build a basic middleware function:

```javascript
const myLogger = (req, res, next) => {
 // Perform an action
 console.log(`[LOG] Request received at: ${new Date().toISOString()}`);

 // Crucial: call next() to pass control to the next handler!
 next(); 
};
```

---

## 4. Application-Level vs. Route-Level Middleware

In Express, you can apply middleware in two ways depending on how widely you want it to run.

### 1. Application-Level (Global) Middleware
This middleware runs for **every single request** that hits your server, regardless of the URL path or HTTP method. You apply it using `app.use()`.

```javascript
import express from "express";

const app = express();

// A custom logging middleware applied globally
app.use((req, res, next) => {
 console.log(`Global intercept: ${req.method} request to ${req.url}`);
 next();
});

// Built-in parser applied globally
app.use(express.json());
```

---

### 2. Route-Level Middleware
This middleware only runs for **specific endpoints**. You pass it as an argument directly into your route configuration, placed between the path and the controller handler.

Let's look at a security middleware that blocks access unless a special query header `isAdmin=true` is present:

```javascript
// Middleware definition
const adminCheck = (req, res, next) => {
 if (req.query.isAdmin === "true") {
 // Client is authorized, let them proceed
 next(); 
 } else {
 // Block the client immediately by sending a 403 Forbidden response
 res.status(403).json({ error: "Access denied. Admin privileges required." });
 }
};

// Route config: 'adminCheck' runs ONLY when a request hits '/api/dashboard'
app.get("/api/dashboard", adminCheck, (req, res) => {
 res.json({ message: "Welcome to the secret admin dashboard!" });
});

// This route does NOT have 'adminCheck', so anyone can access it
app.get("/api/info", (req, res) => {
 res.json({ message: "General public server info." });
});
```

---

## 5. Third-Party Middleware: Resolving CORS Blocks

When you try to fetch data from your Express API (running on `localhost:3000`) using JavaScript inside a frontend application (running on `localhost:5173`), the browser will block the request and show a red error in the console:

`Access to fetch at 'http://localhost:3000/api/users' from origin 'http://localhost:5173' has been blocked by CORS policy...`

### What is CORS?
**CORS (Cross-Origin Resource Sharing)** is a browser security mechanism. By default, browsers prevent scripts running on one origin (e.g. your frontend website) from reading resources on another origin (e.g. your backend API server) to prevent data theft.

To allow our frontend to read our API, the backend server must send special headers in response telling the browser: *"It's okay to share these resources with this origin."*

To do this easily in Express, we use the third-party **`cors`** middleware.

#### Step A: Install the package
```bash
npm install cors
```

#### Step B: Enable CORS globally
In your `app.js` file, load and mount the middleware:
```javascript
import express from "express";
import cors from "cors";

const app = express();

// Enable CORS for all incoming origins and methods
app.use(cors());

app.use(express.json());
```

---

## 6. The Four Types of Middleware in Express

When writing Express APIs, you will work with four distinct types:

1. **Built-in Middleware**: Bundled with Express. Examples: `express.json()` (parses JSON payloads) and `express.static()` (serves images/CSS files).
2. **Third-Party Middleware**: Installed via npm. Examples: `cors` (enables cross-origin requests) and `morgan` (HTTP request logger).
3. **Custom Middleware**: Written by you to handle app-specific features (like the `adminCheck` example).
4. **Error-Handling Middleware**: Takes four parameters `(err, req, res, next)` to capture server-wide exceptions (we will explore this in Lecture 16).

---

## Key Takeaways

* Middleware executes code between the incoming request and the final route response.
* Every middleware function must call `next()` to pass control forward, or send a response to close the loop.
* CORS is a browser security filter that blocks scripts from requesting data from other domains unless authorized.
* Use the third-party `cors` middleware (`app.use(cors())`) on your backend to authorize client-side frontend calls.
* Common middleware tasks include logging, user authentication, parsing request bodies, and input validation.

---

## Hands-On Practice

1. Create a new Express project with ES Modules enabled.
2. Write a custom middleware file `src/middlewares/logger.middleware.js` that logs the request method, URL, and execution time.
3. Install the `cors` package. Mount it globally in `app.js` using `app.use(cors())`.
4. Test making a `fetch()` request to your API from a browser console on a different website (like `google.com`). Confirm that the browser no longer throws a CORS block error.

---

## Test Your Knowledge

1. What happens to an incoming request if a middleware function neither calls `next()` nor sends a response?
2. What are the three parameters passed to a standard middleware function? What does the third parameter do?
3. What is CORS? Why does the browser block fetch requests to different origins by default?
4. How does the `cors` middleware resolve origin blocks? What headers does it add to the response?
