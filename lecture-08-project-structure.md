# Lecture 8: Project Structure and Clean Code

So far, we have written all our server code inside a single file: `app.js`. For tiny prototypes, this is fine. But in a real job or group project, write-everything-in-one-file quickly leads to chaos. In this lecture, we will study **Separation of Concerns** and reorganize our API into a clean, modular structure using ES Modules.

---

## Learning Objectives

By the end of this lecture, you will understand:
* Why a clean project structure is critical for scalability and teamwork.
* The principle of **Separation of Concerns** (SoC).
* How to separate endpoints (Routes) from business logic (Controllers).
* How to link separate modules together in an ES Modules context.
* Best practices for organizing folder layouts in an Express backend.

---

## 1. Why Project Structure Matters

In small applications, you might have one file containing 50 lines of code. But what happens when you build a real web service? You will have paths for users, products, orders, cart checkouts, ratings, and analytics. If you keep all of this in `app.js`:
* The file will quickly grow to thousands of lines.
* Merging changes with team members will lead to constant git conflicts.
* Finding where a specific bug is located will feel like finding a needle in a haystack.

A good project structure is like a well-organized filing cabinet. You know exactly where everything belongs.

---

## 2. Separation of Concerns (SoC)

**Separation of Concerns** is a fundamental software design principle. It states that:
> A program should be split into distinct sections, where each section addresses a separate concern or responsibility.

For an API backend, we divide responsibilities like this:
* **`src/app.js` (The Server Entry)**: Sets up the server, enables global middleware, and links routes. It does not contain route logic.
* **Routes (The Map)**: Files inside `src/routes/` define the endpoints and HTTP methods. They act as traffic directors, saying: *"If a request comes in for GET /users, send it to the user controller."*
* **Controllers (The Brain)**: Files inside `src/controllers/` contain the actual functions that process requests, fetch database data, and send responses.

---

## 3. Recommended Project Structure (Beginner Friendly)

Here is the clean, industry-standard project layout we will use:

```text
my-api/
├── node_modules/
├── src/
│ ├── controllers/
│ │ └── user.controller.js
│ │
│ ├── routes/
│ │ └── user.routes.js
│ │
│ └── app.js
├── package.json
├── .gitignore
└── .env # (Note: We will learn about the .env file in Lecture 10 when connecting the database)
```

Let's build these files step-by-step.

---

## 4. Step 1: Writing the Controller

The controller holds the execution functions. We will use **Named Exports** so we can export multiple handlers from a single file.

### `src/controllers/user.controller.js`
```javascript
// Local database simulation
let users = [
 { id: 1, name: "Alice" },
 { id: 2, name: "Bob" }
];

export const getAllUsers = (req, res) => {
 res.status(200).json(users);
};

export const createUser = (req, res) => {
 const { name } = req.body;
 if (!name) {
 return res.status(400).json({ error: "Name is required" });
 }

 const newUser = { id: users.length + 1, name };
 users.push(newUser);

 res.status(201).json(newUser);
};
```

---

## 5. Step 2: Writing the Route Mapping

Now we create the route file, which imports our controller functions and binds them to specific paths. We will use an Express router.

### `src/routes/user.routes.js`
```javascript
import express from "express";
// IMPORTANT: You MUST include the '.js' extension when importing local files in Node.js!
import { getAllUsers, createUser } from "../controllers/user.controller.js";

const router = express.Router();

// Define route mapping (paths are relative to where the router is loaded in app.js)
router.get("/users", getAllUsers);
router.post("/users", createUser);

// Export the router as the default export
export default router;
```

---

## 6. Step 3: Wire Everything in `app.js`

Finally, we hook up our route configurations inside `app.js`.

### `src/app.js`
```javascript
import express from "express";
// Import our user routing setup
import userRouter from "./routes/user.routes.js";

const app = express();
const PORT = 3000;

app.use(express.json());

// Load our routers. This mounts all routes in userRouter under '/api' prefix
app.use("/api", userRouter);

// The endpoints are now:
// - GET http://localhost:3000/api/users
// - POST http://localhost:3000/api/users

app.listen(PORT, () => {
 console.log(`Modular server running on http://localhost:${PORT}`);
});
```

---

## Key Takeaways

* Never write all code in one file; keep `app.js` slim and dedicated to configuration.
* Divide logic using the MVC-like routing model: **Routes** map paths, **Controllers** execute instructions.
* Use `express.Router()` to package routes in modular files.
* In Node.js ES Modules, local file imports always require explicit extension names (e.g., `.js`).
* Mount routers in `app.js` with prefixes to organize API versions (e.g., `/api`).

---

## Hands-On Practice

1. Set up the modular file structure outlined above on your local computer.
2. Verify the server starts and that you can query `GET http://localhost:3000/api/users` in your browser.
3. Create a product catalog module by adding:
 * `src/controllers/product.controller.js` (with a dummy inventory list and mock CRUD handlers).
 * `src/routes/product.routes.js`.
4. Register the product router in `app.js` under the `/api` prefix (so you can test `GET /api/products`).
5. What happens if you forget the `.js` file extension in `import userRouter from "./routes/user.routes"`? Test it in your console and observe the stack trace.

---

## Test Your Knowledge

1. What is the role of `express.Router()`? How does it differ from a standard `app` instance?
2. What are the key benefits of separating route files from controller files?
3. How does the prefixing system work when you call `app.use("/api", userRouter)`? If `userRouter` defines a route for `/profile`, what is the final URL path?
4. In what directory should configurations like database connections or environment variables live? Why?
