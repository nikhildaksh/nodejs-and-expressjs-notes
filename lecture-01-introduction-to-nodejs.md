# 📘 Lecture 1: Introduction to Node.js

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What Node.js is
* Why Node.js is used
* Node.js vs Browser JavaScript
* How Node.js works (basic idea)
* How to install Node.js
* How to run the first Node.js program

---

## 1️⃣ What is Node.js?

**Node.js is a JavaScript runtime environment** that allows us to run JavaScript code **outside the browser**.

👉 Earlier, JavaScript could only run inside browsers like Chrome or Firefox.
👉 With Node.js, JavaScript can run on the **server side**.

### In simple words:

> Node.js allows us to build backend applications using JavaScript.

---

## 2️⃣ Why do we use Node.js?

Node.js is used to:

* Build **backend servers**
* Create **RESTful APIs**
* Handle **multiple users at the same time**
* Build **fast and scalable applications**

### Popular companies using Node.js:

* Netflix
* Uber
* PayPal
* LinkedIn

---

## 3️⃣ Node.js vs Browser JavaScript

| Feature            | Browser JavaScript | Node.js             |
| ------------------ | ------------------ | ------------------- |
| Runs on            | Browser            | Server              |
| Access DOM         | Yes                | ❌ No                |
| Access File System | ❌ No               | ✅ Yes               |
| Used for           | UI, events         | APIs, backend logic |
| Can create server  | ❌ No               | ✅ Yes               |

👉 **Important**:
Node.js does NOT have `window`, `document`, or DOM.

---

## 4️⃣ How Node.js Works (Basic Idea)

Node.js uses:

* **V8 JavaScript Engine** (same engine used by Chrome)
* **Single-threaded**
* **Non-blocking I/O**

### Simple explanation:

* Node.js can handle many requests without waiting
* It uses an **event loop**
* This makes Node.js very fast

⚠️ At beginner level, just remember:

> Node.js is fast because it does not block execution.

---

## 5️⃣ What can we build using Node.js?

Using Node.js, we can build:

* REST APIs
* Authentication systems
* Backend for web & mobile apps
* Real-time apps (chat, notifications)

---

## 6️⃣ Installing Node.js

### Step 1: Download Node.js

* Go to: [https://nodejs.org](https://nodejs.org)
* Download **LTS version** (Recommended)

### Step 2: Install

* Next → Next → Finish

---

## 7️⃣ Verify Installation

Open **Command Prompt / Terminal** and run:

```bash
node -v
```

You should see Node.js version.

```bash
npm -v
```

You should see npm version.

👉 **npm (Node Package Manager)** is used to install libraries.

---

## 8️⃣ Your First Node.js Program

### Step 1: Create a file

Create a file named:

```text
app.js
```

### Step 2: Write code

```js
console.log("Hello Node.js");
```

### Step 3: Run the file

```bash
node app.js
```

### Output:

```text
Hello Node.js
```

🎉 Congratulations!
You just ran your first Node.js program.

---

## 9️⃣ Key Points to Remember

* Node.js runs JavaScript on the server
* It is used to build APIs and backend apps
* It uses the V8 engine
* Node.js is fast and non-blocking
* `node filename.js` is used to run files

---

## 🧪 Practice Tasks (Very Important)

1. Install Node.js on your system
2. Check Node and npm versions
3. Create a JS file and print:

   * Your name
   * Your course name
4. Modify the program and run it again

---

## ❓ Interview / Revision Questions

1. What is Node.js?
2. Can Node.js run in a browser?
3. What engine does Node.js use?
4. What is npm?
5. How do you run a Node.js file?
