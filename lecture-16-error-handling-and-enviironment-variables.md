
# 📘 Lecture 16: Error Handling & Environment Variables

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* Why error handling is important
* How to handle errors using `try–catch`
* How to send proper error responses
* What environment variables are
* How to use `.env` file with `dotenv`
* Best practices for clean APIs

---

## 1️⃣ Why Error Handling is Important?

Errors can happen due to:

* Wrong input
* Database issues
* Server problems
* Missing data

👉 Proper error handling:

* Prevents app crashes
* Sends clear messages to client
* Makes debugging easier

---

## 2️⃣ Basic Error Handling Using try–catch

In async functions, always use `try–catch`.

### Example:

```js
const getUsers = async (req, res) => {
  try {
    const users = await User.find();
    res.status(200).json(users);
  } catch (error) {
    res.status(500).json({
      message: error.message
    });
  }
};
```

---

## 3️⃣ Sending Proper Error Responses

Use proper status codes.

Example:

```js
res.status(400).json({
  success: false,
  message: "Invalid request"
});
```

---

## 4️⃣ Common HTTP Error Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 404  | Not Found             |
| 500  | Internal Server Error |

---

## 5️⃣ Central Error Handling Middleware

Instead of repeating error handling everywhere, we can use a **central error handler**.

### Create error middleware

```js
const errorHandler = (err, req, res, next) => {
  res.status(500).json({
    success: false,
    message: err.message
  });
};

module.exports = errorHandler;
```

---

### Use in `app.js`

```js
const errorHandler = require("./middlewares/error.middleware");

app.use(errorHandler);
```

👉 This middleware catches errors globally.

---

## 6️⃣ What are Environment Variables?

Environment variables are used to:

* Store sensitive data
* Store configuration values

Examples:

* PORT
* Database URL
* Secret keys

---

## 7️⃣ Why Use `.env` File?

* Keeps secrets safe
* Avoids hardcoding values
* Easy to change per environment

---

## 8️⃣ Using `dotenv`

### Install dotenv

```bash
npm install dotenv
```

---

### Setup in `app.js`

```js
const dotenv = require("dotenv");
dotenv.config();
```

---

### Example `.env` file

```env
PORT=3000
MONGO_URI=your_mongodb_url
```

---

## 9️⃣ Accessing Environment Variables

```js
const PORT = process.env.PORT || 3000;
```

---

## 🔟 Best Practices

✔ Always use try–catch in async code
✔ Do not expose internal errors to client
✔ Never push `.env` file to GitHub
✔ Use environment variables for secrets

---

## 🔑 Key Points to Remember

* Error handling prevents crashes
* Use try–catch in async functions
* Central error handler simplifies code
* `.env` file stores sensitive data
* `dotenv` loads environment variables

---

## 🧪 Practice Tasks

1. Add try–catch to all controllers
2. Create a central error handler
3. Move PORT to `.env`
4. Test error responses in Postman

---

## ❓ Interview / Revision Questions

1. Why is error handling important?
2. What is a central error handler?
3. What is `.env` file?
4. Why should `.env` not be committed?
5. How do you access environment variables?
