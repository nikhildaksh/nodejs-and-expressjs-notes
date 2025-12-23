# 📘 Lecture 2: Modules and Project Setup

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What modules are in Node.js
* Why modules are needed
* How to use `require()`
* How to export code using `module.exports`
* How to initialize a Node.js project
* What `package.json` is
* How to use `nodemon`

---

## 1️⃣ What is a Module in Node.js?

A **module** is a file that contains code (functions, variables, logic)
which can be **reused in other files**.

👉 In Node.js, **each file is a module**.

### Why modules are important:

* Keep code clean
* Reuse logic
* Easy maintenance
* Better project structure

---

## 2️⃣ Types of Modules in Node.js

### 1. Built-in Modules

Provided by Node.js itself.

Examples:

* `fs` (File System)
* `path`
* `http`
* `os`

---

### 2. User-Defined Modules

Modules created by us.

Example:

* `math.js`
* `utils.js`

---

### 3. Third-Party Modules

Modules installed using npm.

Examples:

* `express`
* `mongoose`
* `dotenv`

---

## 3️⃣ Using `require()` (Importing a Module)

`require()` is used to **import a module**.

### Example: Using a built-in module

```js
const fs = require("fs");
```

---

## 4️⃣ Exporting Code using `module.exports`

### Step 1: Create a file

`math.js`

```js
function add(a, b) {
  return a + b;
}

module.exports = add;
```

---

### Step 2: Import the module

`app.js`

```js
const add = require("./math");

console.log(add(2, 3));
```

### Output:

```text
5
```

---

## 5️⃣ Exporting Multiple Values

### `utils.js`

```js
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = {
  add,
  subtract
};
```

### `app.js`

```js
const utils = require("./utils");

console.log(utils.add(10, 5));
console.log(utils.subtract(10, 5));
```

---

## 6️⃣ Project Initialization using npm

### Step 1: Create a folder

```text
node-api
```

### Step 2: Open terminal in the folder

```bash
npm init -y
```

### This creates:

```text
package.json
```

---

## 7️⃣ What is `package.json`?

`package.json` contains:

* Project name
* Version
* Installed dependencies
* Scripts

### Example:

```json
{
  "name": "node-api",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  }
}
```

---

## 8️⃣ Installing nodemon

### What is nodemon?

`nodemon` automatically restarts the server when files change.

### Install nodemon:

```bash
npm install nodemon --save-dev
```

---

### Update `package.json`

```json
"scripts": {
  "start": "node app.js",
  "dev": "nodemon app.js"
}
```

---

### Run using nodemon:

```bash
npm run dev
```

---

## 9️⃣ Basic Project Structure

```text
node-api/
│
├── app.js
├── package.json
├── node_modules/
└── .gitignore
```

### `.gitignore`

```text
node_modules
.env
```

---

## 🔑 Key Points to Remember

* Every file in Node.js is a module
* `require()` imports a module
* `module.exports` exports code
* npm manages dependencies
* `nodemon` saves development time

---

## 🧪 Practice Tasks

1. Create a new Node.js project
2. Initialize it using `npm init`
3. Create a module that exports:

   * add function
   * multiply function
4. Import and use those functions
5. Run project using `nodemon`

---

## ❓ Interview / Revision Questions

1. What is a module?
2. Why do we use modules?
3. What is `require()`?
4. What is `module.exports`?
5. What is `package.json`?
6. What is nodemon?
