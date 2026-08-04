# Lecture 2: Modules and Project Setup

As your applications grow, putting all your code in a single file becomes impossible to manage. In this lecture, we will explore how to divide our code into reusable components called **Modules**, configure our environment for modern **ES Modules**, set up a package manager, and automate our development workflow.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What a module is and how it helps organize code.
* The difference between built-in, user-defined, and third-party modules.
* How to use modern ES Modules syntax (`import` and `export`).
* How to initialize a Node.js project using `npm`.
* The purpose and structure of `package.json`.
* How to configure `"type": "module"` to use ES Modules in Node.js.
* How to install development tools like `nodemon` to speed up your coding.

---

## 1. What is a Module?

In Node.js, **every JavaScript file is treated as a separate module**. A module is simply a file containing code (variables, functions, classes) that is isolated from the rest of the application unless we explicitly choose to share it.

By breaking code into modules, we achieve:
* **Separation of Concerns**: Each file does one thing well (e.g., database connection, helper functions, or email utilities).
* **Reusability**: Write a helper function once and use it across multiple files.
* **Maintainability**: Bugs are easier to locate and fix when code is organized logically.

---

## 2. The Three Types of Modules

Node.js modules fall into three categories:

1. **Built-in Modules**: Core libraries provided by Node.js out of the box (e.g., `fs` for file management, `path` for handling directory structures, and `http` for networking).
2. **User-Defined Modules**: Local files created by you to organize your own code (e.g., `math.js`, `db.js`).
3. **Third-Party Modules**: Libraries built by other developers that you install using npm (e.g., `express`, `mongoose`).

---

## 3. ES Modules: `import` and `export`

Historically, Node.js used a module system called **CommonJS** (which used `require()` and `module.exports`). Today, the standard is **ES Modules** (using `import` and `export`), which is the same module system used in browser-side JavaScript (like React). We will use ES Modules throughout this course.

There are two primary ways to export and import code in ES Modules:

### Type A: Default Exports
Use a default export when a file only needs to export a single major item (like a class, a function, or a config object).

#### 1. Creating the module (`math.js`):
```javascript
// A simple function we want to share
function add(a, b) {
 return a + b;
}

// Exporting it as the default output of this file
export default add;
```

#### 2. Importing the module (`app.js`):
```javascript
// When importing a local file in Node.js ES Modules, 
// you MUST specify the file extension (.js)!
import add from "./math.js";

console.log(add(5, 7)); // Output: 12
```

---

### Type B: Named Exports
Use named exports when a module needs to share multiple helper functions or variables.

#### 1. Creating the module (`utils.js`):
```javascript
export function multiply(a, b) {
 return a * b;
}

export function divide(a, b) {
 if (b === 0) return "Cannot divide by zero";
 return a / b;
}

export const PI = 3.14159;
```

#### 2. Importing the module (`app.js`):
```javascript
// We destructure the specific items we need inside curly braces
import { multiply, divide, PI } from "./utils.js";

console.log(multiply(4, 5)); // Output: 20
console.log(PI); // Output: 3.14159
```

> [!IMPORTANT]
> **The Node.js `.js` Extension Rule** 
> In browser frameworks (like React or Vite), you can often write `import add from './math'`. However, Node.js is strict. When importing user-defined modules locally, you **must** include the `.js` extension (e.g., `./math.js`). Omitting it will throw a `ERR_MODULE_NOT_FOUND` error.

---

## 4. Project Initialization with npm

To manage third-party libraries and project settings, every Node.js project needs a package configuration file.

### Step 1: Create a Project Directory
Open your terminal and run:
```bash
mkdir my-first-api
cd my-first-api
```

### Step 2: Initialize npm
Initialize the project configuration:
```bash
npm init -y
```
The `-y` flag tells npm to automatically skip all configuration prompts and generate a default configuration file named `package.json`.

---

## 5. Configuring `package.json` for ES Modules

Open the newly created `package.json` file in your code editor. By default, Node.js expects CommonJS syntax. To tell Node.js that we want to use ES Modules (`import`/`export`), we must add the `"type": "module"` configuration:

```json
{
 "name": "my-first-api",
 "version": "1.0.0",
 "type": "module",
 "main": "app.js",
 "scripts": {
 "start": "node app.js"
 }
}
```

Now, Node.js will let you write `import` and `export` statements inside any `.js` file in this directory.

---

## 6. Automating Development with `nodemon`

Normally, when you make a change to your code, you have to manually stop your server (using `Ctrl + C`) and restart it (`node app.js`) in the terminal to see changes. This quickly becomes tedious.

`nodemon` is a development tool that monitors your files. Whenever you save a change, it automatically restarts your server for you.

### Step 1: Install nodemon as a Dev Dependency
We install it as a *development dependency* (`--save-dev`) because we only need this tool during development, not when our app is running live in production.
```bash
npm install nodemon --save-dev
```

### Step 2: Add a Development Script
Open `package.json` and add a `dev` script inside the `"scripts"` section:
```json
"scripts": {
 "start": "node app.js",
 "dev": "nodemon app.js"
}
```

### Step 3: Run your project
You can now start your server in development mode by running:
```bash
npm run dev
```

---

## Recommended Project Structure

Here is how a clean, basic Node.js workspace should look:
```text
my-first-api/
├── node_modules/ # Folder where installed npm libraries live
├── app.js # Main server entry file
├── package.json # Project configuration and metadata
├── package-lock.json # Precise log of installed dependencies
├── .env # Environment configuration (We will introduce this in Lecture 10)
└── .gitignore # Files to ignore in Git (always include node_modules!)
```

### Example `.gitignore` file:
```text
node_modules/
.env # (Note: We will learn about the .env file in Lecture 10 when connecting the database)
```

---

## Key Takeaways

* Every file in Node.js is isolated as a module.
* We use `import` to import modules, and `export` or `export default` to share code.
* Node.js local imports require a file extension (e.g., `import add from './math.js'`).
* Setting `"type": "module"` in `package.json` enables ES Modules.
* `nodemon` is a dev tool that auto-restarts the server on file updates.

---

## Hands-On Practice

1. Initialize a new project directory using `npm init -y`.
2. Configure `package.json` to enable ES Modules.
3. Install `nodemon` as a development dependency.
4. Create a module file named `calculator.js` that exports four basic operations: `add`, `subtract`, `multiply`, and `divide` as named exports.
5. Create a main file named `app.js`. Import all calculator functions and call them with different arguments.
6. Add the `"dev": "nodemon app.js"` script to your configuration, run the project with `npm run dev`, and modify your logs to observe `nodemon` in action.

---

## Test Your Knowledge

1. What is the difference between a Default export and a Named export? When would you use each?
2. What happens if you try to use `import` syntax without configuring `"type": "module"` in your `package.json`?
3. Why is it important to include `node_modules/` in your `.gitignore` file?
4. What is the difference between dependencies and devDependencies in `package.json`? Give an example of each?
5. Why must you include the `.js` extension when importing local files in Node.js ES Modules?
