# Lecture 15: Basic Authentication & Protected Routes

When you log into a website like Gmail or Netflix, the server needs a way to remember who you are as you navigate from page to page. In this lecture, we will study **Authentication** fundamentals, differentiate it from **Authorization**, and build a simple token-based verification middleware to lock down private routes on our server.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What authentication is and how it differs from authorization.
* The role of security tokens in stateless APIs.
* How to write an Express middleware that reads request headers.
* How to protect specific routes using custom authentication filters.
* How to test authenticated API endpoints using Postman.

---

## 1. Authentication vs. Authorization

Although they sound similar, these two security steps handle different responsibilities:

* **Authentication (AuthN)**: Verifying *who you are*. This is like showing your passport at airport security to prove your identity.
* **Authorization (AuthZ)**: Verifying *what you are allowed to do*. Once inside the airport, having a boarding pass for Flight A does not authorize you to board Flight B.

In backend systems, we always **authenticate first** (confirm the user is logged in) and then **authorize second** (confirm the user has the permissions needed to modify or view a resource).

---

## 2. What is an API Token?

HTTP is a **stateless** protocol. This means each request sent to the server is treated as a completely new, independent conversation. The server has no memory of previous requests.

To stay authenticated, we use a **Token**:
1. The user logs in with a password.
2. The server verifies the password and issues a secure string (a **token**) back to the client.
3. The client saves this token (like a temporary security badge).
4. For every subsequent action (like fetching messages or making a purchase), the client automatically sends this token in the request headers.
5. The server inspects the token. If it is valid, access is granted.

*Note: In the final project, we will use JSON Web Tokens (JWT). In this lecture, we will build a simplified token verification middleware to master the routing concepts first.*

---

## 3. Creating the Authentication Middleware

Our middleware will check the incoming headers for a specific token value. If the token matches, it lets the request continue. Otherwise, it blocks the request and sends an immediate `401 Unauthorized` status response.

### `src/middlewares/auth.middleware.js`
```javascript
const authMiddleware = (req, res, next) => {
 // Extract the Authorization header
 const authHeader = req.headers["authorization"];

 // 1. Check if the header is missing
 if (!authHeader) {
 return res.status(401).json({
 success: false,
 error: "Access denied. Authorization header is missing."
 });
 }

 // 2. Validate the token content
 // For this introduction, we check against a static string
 if (authHeader !== "mysecrettoken123") {
 return res.status(401).json({
 success: false,
 error: "Access denied. Invalid authentication token."
 });
 }

 // 3. Validation passed! Move to the route controller
 next();
};

export default authMiddleware;
```

---

## 4. Protecting Routes

Now, let's apply the authentication middleware to lock down specific routes inside our router configuration.

### `src/routes/user.routes.js`
```javascript
import express from "express";
import { getAllUsers, createUser } from "../controllers/user.controller.js";
// Import our auth guard middleware (include the .js extension!)
import authMiddleware from "../middlewares/auth.middleware.js";

const router = express.Router();

// PUBLIC ROUTE: Anyone can access the user registration
router.post("/users", createUser);

// PROTECTED ROUTE: Client must provide a token in the headers to get users
router.get("/users", authMiddleware, getAllUsers);

export default router;
```

---

## 5. Testing Protected Routes in Postman

If you send a request to `GET http://localhost:3000/api/users` without doing anything else, your server will respond with:
`401 Unauthorized` (Token is missing).

To test successfully in Postman:
1. Open your request tab for `GET http://localhost:3000/api/users`.
2. Select the **Headers** tab (located just below the URL bar).
3. In a new row, add:
 * **Key**: `Authorization`
 * **Value**: `mysecrettoken123`
4. Click **Send**.
5. The request passes the middleware check and returns the user array!

---

## Key Takeaways

* Authentication answers "Who are you?"; Authorization answers "What can you do?".
* Tokens are transmitted inside the HTTP headers to maintain state across independent requests.
* The `401 Unauthorized` status code indicates a missing or invalid credential payload.
* Route-level middleware intercepts private routes and redirects or aborts them before controller execution.
* Ensure code is clean by splitting middlewares into separate files under a `src/middlewares/` directory.

---

## Hands-On Practice

1. Implement the static `authMiddleware` inside your Express project.
2. Protect the `GET /api/users` route with the middleware, and verify that Postman blocks unauthorized requests with a `401` status code.
3. Test passing the correct header and verify the request succeeds.
4. Try modifying your middleware to support a list of allowed developer tokens instead of a single static string.
5. Practice routing flow: add a `console.log("auth check passed")` inside your middleware right before `next()` and a log inside the controller. Observe the sequence in your server console.

---

## Test Your Knowledge

1. What is the difference between Authentication and Authorization?
2. Why are request headers, rather than query parameters, the standard location for API keys and auth tokens?
3. What is the meaning of the `401` HTTP status code? How does it differ from a `403` status code?
4. What happens if your authentication middleware runs, confirms a token is correct, but forgets to call `next()`?
