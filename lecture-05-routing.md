# Lecture 5: Routing in Express.js

In previous lectures, we created basic servers with a couple of endpoints. However, real-world applications have hundreds of URLs. In this lecture, we will explore **Routing**—the system that allows us to map URLs and HTTP methods to specific backend code. We will also learn how to capture dynamic values from URLs using route and query parameters.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What routing is and how it powers web applications.
* The purpose of standard HTTP methods (GET, POST, PUT, DELETE).
* How to define routes in Express.
* The difference between route parameters (`req.params`) and query parameters (`req.query`).
* Why the order of your route definitions matters.

---

## 1. What is Routing?

Routing determines how your application responds to client requests at a particular endpoint (a combination of a URI path and an HTTP method).

For example, a user visiting a bookstore website might expect:
* `GET /books` -> Retrieves a list of all books.
* `POST /books` -> Adds a new book to the library.
* `DELETE /books/42` -> Deletes the book with ID `42`.

Express makes mapping these combinations simple using dedicated methods like `app.get()`, `app.post()`, and so on.

---

## 2. HTTP Methods (The API Verbs)

Every HTTP request includes a "method" or "verb" indicating what action the client wants to perform. The four most common methods are:

| HTTP Method | Operation | Role in REST APIs |
| :--- | :--- | :--- |
| **GET** | Read | Retrieve data from the server. (Safe: should never modify server state). |
| **POST** | Create | Submit new data to the server to create a new resource. |
| **PUT** | Update | Replace an existing resource or update its properties. |
| **DELETE** | Delete | Remove a resource from the server. |

---

## 3. Basic Route Handlers in Action

Let’s write an Express server simulating a simple product inventory using all four HTTP verbs:

```javascript
import express from "express";

const app = express();
const PORT = 3000;

// GET: Retrieve products
app.get("/products", (req, res) => {
 res.json({ message: "Fetched all products from the catalog" });
});

// POST: Create a product
app.post("/products", (req, res) => {
 res.json({ message: "Successfully created a new product listing" });
});

// PUT: Update product details
app.put("/products", (req, res) => {
 res.json({ message: "Successfully updated product details" });
});

// DELETE: Remove a product
app.delete("/products", (req, res) => {
 res.json({ message: "Successfully deleted the product" });
});

app.listen(PORT, () => {
 console.log(`Inventory server running at http://localhost:${PORT}`);
});
```

---

## 4. Route Parameters (`req.params`)

What if we want to fetch details for a single, specific product? We cannot create individual routes like `/products/1`, `/products/2`, etc. Instead, we use **Route Parameters**, which act as dynamic placeholders in our URL path.

We define them by putting a colon (`:`) before the variable name in the path:

```javascript
// Express captures whatever is entered in place of ':productId'
app.get("/products/:productId", (req, res) => {
 const id = req.params.productId; // Accessing the path variable

 res.json({
 message: `Details of product with ID: ${id}`,
 productId: id
 });
});
```

If the client sends a request to: 
`GET /products/789` 
Express automatically populates `req.params.productId` with `"789"`.

---

## 5. Query Parameters (`req.query`)

Sometimes, we aren't targeting a single resource, but we want to filter or sort a list of resources. For this, we use **Query Parameters**. They are appended to the end of a URL using a question mark (`?`) and structured as `key=value` pairs separated by ampersands (`&`).

Unlike route parameters, query parameters are **optional** and do not change the matching route path.

For example, a request to: 
`GET /products?search=keyboard&limit=10` 
Can be captured in Express like this:

```javascript
app.get("/products", (req, res) => {
 const searchTerm = req.query.search; // "keyboard"
 const limitValue = req.query.limit; // "10"

 res.json({
 search: searchTerm,
 limit: limitValue,
 message: `Displaying products matching "${searchTerm}" (limit: ${limitValue})`
 });
});
```

---

## 6. Route Order Matters

Express evaluates routes in the order they are written in your code (from top to bottom). This can lead to bugs if you are not careful.

Look at this example:

```javascript
// Route 1 (Dynamic Param)
app.get("/users/:id", (req, res) => {
 res.send(`User Details for ID: ${req.params.id}`);
});

// Route 2 (Static Path)
app.get("/users/active", (req, res) => {
 res.send("List of active users");
});
```

If a client visits `GET /users/active`, Express will match Route 1 first, thinking the user is looking for an ID of `"active"`. Route 2 will never run!

**The Golden Rule**: Always define your specific, static routes (like `/users/active`) **above** your dynamic routes (like `/users/:id`).

---

## Key Takeaways

* Routing defines how requests mapping to specific endpoints (path + HTTP method) are handled.
* GET, POST, PUT, and DELETE align with CRUD operations (Create, Read, Update, Delete).
* Use Route Parameters (`req.params`) for dynamic, mandatory segments in the URL path.
* Use Query Parameters (`req.query`) for optional settings like search queries, filters, or pagination.
* Define static routes before dynamic routes to prevent route hijacking.

---

## Hands-On Practice

1. Set up an Express server and create a mock array of user objects.
2. Build a route `GET /users/:username` that returns a personalized greeting.
3. Build a route `GET /search` that reads `q` (search term) and `sort` (e.g., `asc` or `desc`) query parameters and sends them back in a JSON response.
4. Experiment with route ordering: create `/users/admin` below `/users/:username`. Send a request to `/users/admin` and observe the output. Then, move `/users/admin` above and verify it works correctly.

---

## Test Your Knowledge

1. When would you use a route parameter versus a query parameter? Give examples of both.
2. What are the key differences between the GET and POST HTTP methods?
3. How does Express parse query parameters? What data structure does it use?
4. If you have the paths `/flights/:from/:to` and `/flights/all`, in what order should they be defined? Why?
