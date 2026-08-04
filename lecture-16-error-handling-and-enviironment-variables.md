# Lecture 16: Error Handling & Environment Variables

No matter how carefully you write code, things will go wrong: a database connection will drop, a user will submit corrupt data, or a external API will be down. If you do not plan for these issues, your Node.js server will crash and stop serving all users. In this lecture, we will study **Centralized Error Handling** and learn how to secure database connection strings and secret tokens using environment variables.

---

## Learning Objectives

By the end of this lecture, you will understand:
* Why unhandled errors are dangerous in a Node.js server runtime.
* How to use `try-catch` blocks and pass errors to Express.
* How to build and mount a centralized error-handling middleware.
* What environment variables are and why they are necessary.
* How to configure and read variables using `dotenv` inside ES Modules.

---

## 1. Why Error Handling is Vital

In some server environments (like PHP), if a single request crashes, the web server (like Apache) just drops that request and stays online. 

**Node.js is different.** Because Node.js runs on a single thread, an unhandled exception or an uncaught promise rejection will crash the entire Node process. If your server crashes, *every single user currently connected is disconnected*, and the site goes offline until someone logs into the server and restarts it.

Good error handling accomplishes two goals:
1. It catches the error and keeps the server running.
2. It returns a clean, helpful JSON message and HTTP status code to the client (instead of a messy stack trace that might leak security details).

---

## 2. The Asynchronous Error flow

When you use `async/await` in your controllers, you must wrap database calls inside `try-catch` blocks. If an error is caught, we send it to Express's internal queue by passing it into the `next()` function.

```javascript
// Example user retrieval controller
export const getUserProfile = async (req, res, next) => {
 try {
 const user = await User.findById(req.userId);
 if (!user) {
 return res.status(404).json({ error: "User not found" });
 }
 res.json(user);
 } catch (error) {
 // Passing the error to the next() callback sends it directly
 // to our centralized error handler middleware.
 next(error); 
 }
};
```

---

## 3. Centralized Error-Handling Middleware

Instead of writing custom `res.status(500).json(...)` lines in every catch block, we can write **one central handler**. 

Express identifies a middleware as an error handler if it takes exactly **four arguments**: `(err, req, res, next)`. Express will skip normal middleware and send errors straight to this function.

### `src/middlewares/error.middleware.js`
```javascript
const errorHandler = (err, req, res, next) => {
 console.error(`[SERVER ERROR] ${err.stack}`); // Log the full error path in the server terminal

 const statusCode = err.statusCode || 500;
 const message = err.message || "Internal Server Error";

 res.status(statusCode).json({
 success: false,
 error: {
 message: message,
 // Only show the detailed stack trace in development mode
 stack: process.env.NODE_ENV === "development" ? err.stack : undefined
 }
 });
};

export default errorHandler;
```

---

## 4. Registering the Error Middleware in `app.js`

To make the central error handler work, you must import and load it at the **very bottom** of your `app.js` file, *after* all your routes have been loaded.

### `src/app.js`
```javascript
import express from "express";
import dotenv from "dotenv";
import userRouter from "./routes/user.routes.js";
// Import our global error handler (include the .js extension!)
import errorHandler from "./middlewares/error.middleware.js";

dotenv.config();

const app = express();
app.use(express.json());

// Load routes
app.use("/api", userRouter);

// Global Error Handler MUST be registered at the very end of your app configurations
app.use(errorHandler);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
 console.log(`Server listening on port ${PORT}`);
});
```

---

## 5. Working with Environment Variables

An **environment variable** is a dynamic variable that is set outside of your program, usually inside the operating system or server runtime.

In Node.js, these are stored in the global object **`process.env`**.

### The `.env` Workflow
1. Install `dotenv` to load variables from a local text file: `npm install dotenv`.
2. Call `dotenv.config()` at the very top of your server execution.
3. Access values throughout your code using `process.env.VARIABLE_NAME`.

### Best Practices:
* **Default Values**: Always provide a fallback value for critical keys:
 ```javascript
 const PORT = process.env.PORT || 3000;
 ```
* **Git Safety**: Never add your `.env` file to your Git index. Instead, commit a template file named `.env.example` showing what variables are required (without the actual passwords):
 ```env
 # .env.example
 PORT=3000
 MONGO_URI=your_mongodb_connection_string
 JWT_SECRET=your_secret_key
 ```

---

## Key Takeaways

* Unhandled exceptions will terminate the Node.js server thread immediately; error handling is mandatory to maintain uptime.
* In async controllers, call `next(error)` inside `catch` blocks to redirect issues to the global error middleware.
* Centralized error middlewares require exactly four parameters: `(err, req, res, next)`.
* Register your error middleware at the bottom of your middleware chain, after your routes.
* Keep server keys secure by defining variables inside `.env` and referencing them via `process.env`.

---

## Hands-On Practice

1. Set up the custom `errorHandler` middleware in your local Express project.
2. Register the handler in your `app.js` file.
3. Write a test route `GET /api/test-error` that deliberately throws an error using:
 ```javascript
 throw new Error("This is a simulated server exception!");
 ```
4. Query the test route in Postman and check that the server stays online and returns a formatted JSON error response.
5. Create a `.env.example` file and configure it with template keys. Put it in your project root and add `.env` to your `.gitignore`.

---

## Test Your Knowledge

1. Why does an uncaught exception crash a Node.js server, but not a PHP/Apache server?
2. What are the four arguments required for a middleware to act as an error handler in Express?
3. What is the role of `next(error)`? How does it differ from a standard `next()` call?
4. Why is it a security risk to show code stack traces (`err.stack`) to end-users in a production application?
