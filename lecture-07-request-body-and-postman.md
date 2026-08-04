# Lecture 7: Request Body, JSON Middleware & Postman

In the previous lecture, we built our first mock CRUD API, but we skipped a detailed explanation of how backend applications read data sent from a client. In this lecture, we will look at the **Request Body**, understand why Express needs a translation step (`express.json()`) to read it, and walk through how to test client payloads using **Postman**.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What the Request Body is and when it is used.
* Why Express needs `express.json()` middleware to read JSON payloads.
* How to access incoming client data using `req.body`.
* How to install and use Postman to send mock POST and PUT requests.
* The differences between `req.params`, `req.query`, and `req.body`.

---

## 1. What is the Request Body?

When a client wants to write or update data (such as creating a user account or publishing a post), sending that data in the URL is not practical or secure. The URL has character limits, and sensitive data (like passwords) would be exposed in browser history and server logs.

Instead, the client packages this data inside the **Request Body** (the payload). The request body travels hidden inside the HTTP package, and is primarily used with write operations:
* **`POST`**: To submit data to create a new resource.
* **`PUT`**: To send updated data to replace or modify a resource.

---

## 2. Why Express Needs `express.json()` Middleware

By default, an Express server sees the incoming request body as a raw stream of bytes. It does not parse it automatically. If you attempt to print `req.body` without setup, it will output `undefined`.

To solve this, we use built-in middleware: **`express.json()`**.

```javascript
import express from "express";

const app = express();

// Enable the built-in JSON parser middleware
app.use(express.json());
```

This acts as a gateway translator. For every incoming request, it checks if the client sent JSON. If yes, it reads the stream, parses the JSON string into a native JavaScript object, and attaches it directly to the `req` object as `req.body`.

> [!IMPORTANT]
> **Order of Middleware Matters!** 
> You must put the `app.use(express.json())` line **above** any of your route handlers. If a request hits a route handler before passing through the JSON parser, `req.body` will remain `undefined`.

---

## 3. Reading the Request Body: A Code Example

Let's look at an endpoint designed to receive a user's details and return a confirmation message:

```javascript
import express from "express";

const app = express();
const PORT = 3000;

app.use(express.json());

// Handling a POST request
app.post("/users", (req, res) => {
 // Destructuring properties directly from the request body
 const { name, email } = req.body;

 if (!name || !email) {
 return res.status(400).json({ error: "Name and email are required fields" });
 }

 // Responding with a success status and returning the created user data
 res.status(201).json({
 message: "User account created successfully!",
 user: { name, email }
 });
});

app.listen(PORT, () => {
 console.log(`Server listening on http://localhost:${PORT}`);
});
```

---

## 4. Testing Your API with Postman

Since web browsers can only send `GET` requests easily when typing in the address bar, we need a developer tool to test `POST` and `PUT` requests. **Postman** is the industry standard for this task.

### Step-by-Step Guide to Testing a POST Endpoint:

1. **Install Postman**: Download and install it from [postman.com](https://www.postman.com).
2. **Create a Request**: Open Postman, click on the **+** tab to create a new request.
3. **Set the HTTP Method**: Change the dropdown method from `GET` to `POST`.
4. **Enter the URL**: Input your server's endpoint: `http://localhost:3000/users`.
5. **Configure the Body**:
 * Click on the **Body** tab underneath the URL bar.
 * Select the **raw** radio button.
 * Click the dropdown on the far right (usually text) and change it to **JSON**.
6. **Enter JSON Payload**:
 ```json
 {
 "name": "David",
 "email": "david@example.com"
 }
 ```
7. **Submit**: Click the blue **Send** button and observe the status code (`201 Created`) and the JSON response returned in the bottom panel.

---

## 5. Parameter Types: Summary & Comparison

As a backend developer, you will extract incoming data using three properties of the `req` object. Here is how they compare:

| Type | How it looks in the Client URL | Express Access | Best Used For |
| :--- | :--- | :--- | :--- |
| **Route Params** | `/users/42` | `req.params.id` | Accessing a specific resource by its unique identifier (e.g., matching a database key). |
| **Query Params** | `/users?role=admin` | `req.query.role` | Filtering, sorting, searching, or paginating lists of items. (Optional settings). |
| **Request Body** | *Hidden inside the request envelope* | `req.body` | Sending complex objects, large datasets, or sensitive info (like passwords) during creation or update. |

---

## Key Takeaways

* The Request Body is used to submit complex data payloads to the server, mostly via POST and PUT requests.
* Without the `express.json()` middleware configured at the top of your app, `req.body` will return `undefined`.
* Postman allows you to mock client actions and test POST/PUT requests using custom headers and JSON payloads.
* Understand the distinction: Path params identify the resource, queries filter/sort the resource list, and the body provides data details.

---

## Hands-On Practice

1. Setup the `/users` POST server on your computer.
2. In Postman, send a POST request with an empty body (`{}`) and confirm that the server correctly returns a `400 Bad Request` status code.
3. Create a `PUT /users/:id` route that captures the `id` param from `req.params`, reads the updated user profile from `req.body`, and returns a consolidated response.
4. Test your PUT route using Postman, verifying that your headers and raw JSON body configuration are correct.

---

## Test Your Knowledge

1. Why shouldn't you send passwords or sensitive credentials using URL query parameters?
2. What happens step-by-step behind the scenes when a client sends JSON data to your Express server?
3. What is the default content type header set by Postman when you select the raw JSON input option? Why is this header important?
4. How would you access a request body if the client sent data as URL-encoded forms instead of JSON? *(Hint: Look up `express.urlencoded()`)*.
