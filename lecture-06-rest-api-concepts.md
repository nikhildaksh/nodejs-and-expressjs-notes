# Lecture 6: REST API Concepts & CRUD Operations

When designing endpoints for an application, you want them to be intuitive and structured. In this lecture, we will explore **REST** (Representational State Transfer), the industry-standard architectural style for designing APIs. We will also learn about **CRUD** (Create, Read, Update, Delete) operations, HTTP status codes, and build a complete CRUD API using an in-memory array.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What an API is and how REST acts as a design style.
* What a resource is and how it maps to URLs.
* What CRUD stands for and how it aligns with HTTP methods.
* The meaning of common HTTP status codes.
* How to implement an in-memory CRUD service using Express.

---

## 1. What is an API?

An **API** (Application Programming Interface) is simply a bridge that allows two software programs to communicate with each other. 

In modern web systems, you have a client (such as a React web application or a Flutter mobile app) that needs data. It requests this data from the backend by calling an API. The API processes the request and sends the data back, usually as JSON.

---

## 2. What is REST?

**REST** is not a programming language, database, or library. **It is an architectural design style.** An API designed according to REST principles is called a **RESTful API**.

To design a RESTful API, you follow a set of conventions:
1. **Resource-Oriented Paths**: URLs represent "nouns" (things), not verbs (actions).
2. **Standard HTTP Methods**: Use GET, POST, PUT, and DELETE to determine the action.
3. **Statelessness**: Each request from the client must contain all the information needed to understand and process it.
4. **Standardized Responses**: Communicate success or failure using standard HTTP status codes and JSON.

---

## 3. What is a Resource?

In a REST API, everything is structured around a **Resource**. A resource is any data object that your application manages—such as a User, a Product, a Task, or a BlogPost.

Each resource is identified by a plural, clean URL path:
* Good REST design: `/users`, `/products`, `/tasks`
* Bad design: `/getUsers`, `/createNewProduct`, `/delete-task`

---

## 4. CRUD and HTTP Method Mapping

**CRUD** is an acronym representing the four basic operations you can perform on a database: **C**reate, **R**ead, **U**pdate, and **D**elete.

We map these operations directly to HTTP verbs:

| CRUD Operation | HTTP Method | REST Endpoint (Plural) | Description |
| :--- | :--- | :--- | :--- |
| **Create** | `POST` | `POST /users` | Creates a new user resource. |
| **Read (All)** | `GET` | `GET /users` | Retrieves a list of all users. |
| **Read (One)** | `GET` | `GET /users/:id` | Retrieves details for a specific user. |
| **Update** | `PUT` | `PUT /users/:id` | Replaces or updates details of a specific user. |
| **Delete** | `DELETE` | `DELETE /users/:id` | Removes a specific user from the collection. |

---

## 5. HTTP Status Codes

When your server returns a response, it must include an **HTTP Status Code**. This code tells the client immediately whether the request succeeded, failed due to client error, or failed due to server error.

Here are the most common status codes:

* **`200 OK`**: The request succeeded, and the server returned the requested data.
* **`201 Created`**: The request succeeded, and a new resource was successfully created.
* **`400 Bad Request`**: The client sent invalid data (e.g., missing required fields).
* **`401 Unauthorized`**: Authentication is required or has failed.
* **`404 Not Found`**: The requested resource (URL or ID) does not exist.
* **`500 Internal Server Error`**: Something went wrong on the server's side.

---

## 6. Building an In-Memory CRUD API

Let's build a prototype CRUD API. We will use a local JavaScript array (`users`) to act as a temporary database.

Create `app.js` and paste the following code:

```javascript
import express from "express";

const app = express();
const PORT = 3000;

// Middleware to parse incoming JSON request bodies (req.body)
app.use(express.json());

// In-memory data store
let users = [
 { id: 1, name: "Alice" },
 { id: 2, name: "Bob" }
];

// 1. READ: Get all users
app.get("/users", (req, res) => {
 res.status(200).json(users);
});

// 2. READ: Get user by ID
app.get("/users/:id", (req, res) => {
 const userId = parseInt(req.params.id);
 const user = users.find(u => u.id === userId);

 if (!user) {
 return res.status(404).json({ message: "User not found" });
 }

 res.status(200).json(user);
});

// 3. CREATE: Add a new user
app.post("/users", (req, res) => {
 // If request has no name, return a 400 Bad Request error
 if (!req.body.name) {
 return res.status(400).json({ message: "Name is a required field" });
 }

 const newUser = {
 id: users.length + 1,
 name: req.body.name
 };

 users.push(newUser);
 res.status(201).json(newUser);
});

// 4. UPDATE: Update a user's details
app.put("/users/:id", (req, res) => {
 const userId = parseInt(req.params.id);
 const user = users.find(u => u.id === userId);

 if (!user) {
 return res.status(404).json({ message: "User not found" });
 }

 if (!req.body.name) {
 return res.status(400).json({ message: "Name is required for update" });
 }

 user.name = req.body.name;
 res.status(200).json(user);
});

// 5. DELETE: Remove a user
app.delete("/users/:id", (req, res) => {
 const userId = parseInt(req.params.id);
 const userExists = users.some(u => u.id === userId);

 if (!userExists) {
 return res.status(404).json({ message: "User not found" });
 }

 users = users.filter(u => u.id !== userId);
 res.status(200).json({ message: "User successfully deleted" });
});

app.listen(PORT, () => {
 console.log(`CRUD API running at http://localhost:${PORT}`);
});
```

> [!NOTE]
> **Why `express.json()`?** 
> By default, Express cannot read incoming request bodies. Adding `app.use(express.json())` acts as a translator, reading incoming JSON streams and appending them to `req.body`. We will look closer at this in the next lecture.

---

## Key Takeaways

* REST is a set of design constraints that use plural resource names (e.g., `/products`) and standard HTTP verbs.
* CRUD operations map directly to HTTP methods: GET (Read), POST (Create), PUT (Update), and DELETE (Delete).
* HTTP status codes classify responses into success (2xx), client errors (4xx), or server errors (5xx).
* In-memory arrays are an excellent way to validate route logic before connecting a database.

---

## Hands-On Practice

1. Set up the in-memory user CRUD server on your machine.
2. Create a new collection for **books** with the fields: `id`, `title`, and `author`.
3. Implement the five standard REST endpoints for your books collection:
 * `GET /books`
 * `GET /books/:id`
 * `POST /books`
 * `PUT /books/:id`
 * `DELETE /books/:id`
4. Test reading and writing. What happens to the books list when you restart the Node.js process using `nodemon`? Why?

---

## Test Your Knowledge

1. Why are URLs like `/deleteUser` or `/createUser` not considered RESTful?
2. What is the difference between status codes `200` and `201`?
3. What is the purpose of `parseInt(req.params.id)` in our router code?
4. Why does our server return a status of `404` when an invalid ID is requested?
