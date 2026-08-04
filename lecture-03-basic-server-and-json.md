# Lecture 3: Basic Server and JSON

Now that we know how Node.js works and how to set up a project, it's time to build something exciting: our first web server. In this lecture, we will look at how clients and servers communicate, understand how computers address network services using ports, and build a simple server that sends structured data (JSON) back to the client.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What a server is and how it interacts with clients.
* What a port is and why network services require them.
* How to build a basic server using the Express framework.
* What JSON is and why it is the standard data format for modern APIs.
* The difference between `res.send()` and `res.json()`.

---

## 1. What is a Server?

In web development, a **server** is simply a computer program that sits waiting for incoming requests over the internet. When a request arrives, the server processes the data and sends a **response** back.

Think of a server like a librarian:
* You (the client) walk up and ask, "Do you have *The Great Gatsby*?" (Request)
* The librarian looks up the book in the catalog. (Processing)
* The librarian hands you the book, or tells you it's checked out. (Response)

Node.js allows us to write the code that handles this librarian logic.

---

## 2. What is a Client?

A **client** is any device or program that initiates a request to the server. Common examples include:
* **Web Browsers**: Like Google Chrome, Safari, or Firefox.
* **Mobile Apps**: Communicating with a backend server to load your social media feed.
* **Postman**: A popular tool developers use to test APIs.
* **Frontend Frameworks**: Like React or Vue apps running in the browser.

---

## 3. What is a Port?

Your computer runs many network-connected applications simultaneously: a web browser, a chat app, and your code editor. When a network request enters your computer, how does the operating system know which app it belongs to?

It uses **ports**. A port is a specific number that acts as a virtual doorway. 
* Imagine your computer is an apartment building.
* The IP address is the building's street address.
* The **port** is the individual apartment number.

When we write server code, we configure our program to "listen" on a specific port (like port `3000`). Only requests targeted at port `3000` will reach our server.

Common Ports:
* `80`: Standard HTTP (web pages).
* `443`: Secure HTTPS.
* `3000`, `5000`, `8000`: Commonly used by developers during local development.

---

## 4. Creating a Basic Express Server

Let's write a server using the **Express** framework, which simplifies HTTP server creation.

### Step 1: Install Express
In your project folder, install the Express package:
```bash
npm install express
```

### Step 2: Write your server code (`app.js`)
Create your `app.js` file and write the following code using ES Modules syntax:

```javascript
import express from "express";

// Initialize the Express application
const app = express();

// Define a "route" - what happens when a client visits the home URL "/"
app.get("/", (req, res) => {
 res.send("Hello! Your first Express server is officially up and running.");
});

// Configure the port and start listening for requests
const PORT = 3000;
app.listen(PORT, () => {
 console.log(`Server is running at http://localhost:${PORT}`);
});
```

### Step 3: Test in your browser
Run `npm run dev` to start your server with `nodemon`. Open your web browser and navigate to:
```text
http://localhost:3000
```
You should see the message: *"Hello! Your first Express server is officially up and running."* printed on the screen.

---

## 5. What is JSON?

When clients and servers communicate, they need a common language. Today, that language is **JSON** (JavaScript Object Notation).

JSON is a lightweight format for representing structured data. It looks almost identical to a standard JavaScript object:

```json
{
 "name": "Jane Doe",
 "role": "Developer",
 "isActive": true,
 "skills": ["JavaScript", "Node.js", "Express"]
}
```

Since JSON is plain text, any programming language can read and write it, making it perfect for APIs.

---

## 6. Sending JSON Responses from Express

If we are building APIs for web or mobile apps, we shouldn't send plain text or HTML; we should send structured JSON. In Express, we do this using `res.json()`.

Let's add a new endpoint to our `app.js`:

```javascript
// A route that returns a list of products
app.get("/api/products", (req, res) => {
 const products = [
 { id: 101, name: "Mechanical Keyboard", price: 89.99 },
 { id: 102, name: "Wireless Mouse", price: 49.99 }
 ];

 // Send the array as a JSON response
 res.json(products);
});
```

If you navigate to `http://localhost:3000/api/products` in your browser, you will see the structured JSON data.

---

## `res.send()` vs. `res.json()`

What is the difference between these two response methods?

| Method | Content-Type Header | Best Used For |
| :--- | :--- | :--- |
| `res.send()` | Automatically adjusts (can be `text/html`, `text/plain`, etc.) | Sending simple text messages or raw HTML. |
| `res.json()` | Always sets to `application/json` | Sending structured data, arrays, and API responses. |

**Rule of Thumb**: When building REST APIs, **always use `res.json()`** to ensure the client knows it is receiving structured JSON data.

---

## Key Takeaways

* A server listens for client requests on a designated port.
* Ports act as dedicated communication channels for different apps.
* Express makes handling web requests straightforward using HTTP handlers.
* JSON is the standard data exchange format for modern web APIs.
* `res.json()` converts JavaScript structures into JSON text and sets the appropriate headers.

---

## Hands-On Practice

1. In your `app.js` file, add a route `/api/status` that returns a JSON object representing server health, such as:
 ```json
 {
 "status": "healthy",
 "uptimeSeconds": 120
 }
 ```
2. Test the endpoint in your browser.
3. Try starting the server on port `4000` instead of `3000`. Run the script, update your browser URL, and check the response.
4. What happens if you try to start two different servers on port `3000` at the same time? Try it and observe the error.

---

## Test Your Knowledge

1. What is the difference between an IP address and a Port?
2. What are the key stages in a Client-Server request-response cycle?
3. Why is it preferable to send API responses using `res.json()` instead of `res.send()`?
4. How does the browser know that the server sent back JSON instead of plain text?
