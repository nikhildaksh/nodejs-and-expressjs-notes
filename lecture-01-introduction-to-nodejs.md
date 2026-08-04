# Lecture 1: Introduction to Node.js

Welcome to the world of backend development! In this first lecture, we will explore the foundational technology that makes server-side JavaScript possible: Node.js. If you have already built frontend web pages using JavaScript, you are about to unlock a whole new superpower.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What Node.js is and how it differs from browser JavaScript.
* Why Node.js is widely used in modern web development.
* The basic architecture of Node.js (V8 Engine, single-threading, and non-blocking I/O).
* How to install Node.js and verify your setup.
* How to write and execute your very first Node.js program.

---

## 1. What is Node.js?

For a long time, JavaScript was confined to web browsers. If you wanted to make a web page interactive, you wrote JavaScript. But if you wanted to build a backend server, handle databases, or write system scripts, you had to learn another language like Python, PHP, or Java.

All of that changed in 2009. **Node.js is a runtime environment that allows us to run JavaScript code outside of the browser.** 

In simple terms, Node.js takes Google Chrome’s ultra-fast JavaScript execution engine (called V8) and lets it run directly on your computer or server. Now, you can use a single programming language—JavaScript—to write both the frontend (what users see) and the backend (the database and server logic) of your application.

---

## 2. Why Choose Node.js?

Many of the world's largest companies—including Netflix, Uber, PayPal, and LinkedIn—rely heavily on Node.js. Here is why:

* **Unified Language**: You only need to master JavaScript to build complete full-stack web applications.
* **Extremely Fast**: Powered by Google’s V8 engine, it compiles JavaScript code directly into machine code.
* **Highly Scalable**: Its unique architecture allows a single Node.js server to handle thousands of concurrent client connections with minimal system resource usage.
* **Vibrant Ecosystem**: Through npm (Node Package Manager), you gain access to millions of free, open-source libraries that speed up development.

---

## 3. Node.js vs. Browser JavaScript

It is common to confuse Node.js with the JavaScript you write for the browser. However, they serve completely different environments:

| Feature | JavaScript in the Browser | Node.js |
| :--- | :--- | :--- |
| **Execution Environment** | Runs inside web browsers (Chrome, Safari, Firefox). | Runs directly on your computer's operating system. |
| **Primary Use Case** | Building user interfaces, handling UI events, and animations. | Building web servers, APIs, database integrations, and utility scripts. |
| **Access to Document Object Model (DOM)** | Yes. You can use global objects like `window` and `document` to manipulate web pages. | No. There is no web page to interact with, so `window` and `document` do not exist. |
| **System Access** | Blocked. For security reasons, browser JS cannot read/write files or check system specs. | Allowed. You can read/write local files, run background tasks, and interact with the OS. |

---

## 4. How Node.js Works: Under the Hood

To understand why Node.js is so fast, we need to look at two core concepts: **Single-Threaded** execution and **Non-Blocking I/O**.

### The Restaurant Analogy
Imagine a traditional restaurant where each table has a dedicated waiter. If Table 1 orders a steak that takes 20 minutes to cook, the waiter stands at the kitchen counter waiting for it. During those 20 minutes, that waiter cannot serve any other table. This is how **blocking** servers work (e.g., traditional PHP/Java setups). To handle more tables, the restaurant must hire more waiters (multi-threading), which consumes more resources.

Now, imagine a **Node.js restaurant**. There is only **one waiter** (single-threaded). When Table 1 orders a steak, the waiter writes it down, hands the order to the chef, and immediately moves to Table 2 to take their order. When the chef finishes the steak, they ring a bell (an event). The waiter then delivers the steak to Table 1. 

By not waiting around, a single waiter can efficiently manage a dozen tables. This is **non-blocking I/O** powered by an **Event Loop**. It allows Node.js to handle thousands of incoming network requests without getting bogged down by slow operations like reading files or querying databases.

---

## 5. Installing Node.js

Let's get Node.js set up on your machine.

### Step 1: Download
* Visit the official website: [https://nodejs.org](https://nodejs.org).
* Download the **LTS (Long Term Support)** version. The LTS version is thoroughly tested and recommended for most users.

### Step 2: Run the Installer
* Open the downloaded file and follow the installation wizard (click "Next" for the default settings).

### Step 3: Verify the Installation
Open your terminal (Terminal on macOS/Linux, Command Prompt or PowerShell on Windows) and run the following commands:

```bash
# Check your Node.js version
node -v
```

```bash
# Check your npm (Node Package Manager) version
npm -v
```

If both commands return version numbers (e.g., `v20.x.x` and `10.x.x`), you have successfully installed Node.js!

---

## 6. Writing Your First Node.js Script

Let's write a simple script to verify everything works end-to-end.

### Step 1: Create the script file
Create a folder named `hello-node` on your computer, open it in your code editor, and create a file named:
```text
app.js
```

### Step 2: Add your code
Add the following line of code to `app.js`:
```javascript
console.log("Hello, Node.js! The server environment is working.");
```

### Step 3: Run the code
Open your terminal inside the folder containing `app.js` and run:
```bash
node app.js
```

You should see this output printed in your terminal:
```text
Hello, Node.js! The server environment is working.
```

Congratulations! You have officially written and run your first server-side JavaScript program.

---

## Key Takeaways

* Node.js is a runtime that lets us execute JavaScript outside the web browser, such as on backend servers.
* It is built on Chrome's V8 JavaScript engine.
* Node.js is fast and resource-efficient because it uses a single-threaded, non-blocking event loop architecture.
* You run any JavaScript file in Node.js using the command: `node <filename>.js`.

---

## Hands-On Practice

1. Verify that both `node` and `npm` are correctly installed on your machine.
2. Create a new JavaScript file named `profile.js`.
3. In this file, print your name, your favorite programming language, and your learning goals to the console.
4. Execute the file using the terminal and verify the output.
5. Try executing `console.log(window);` in your Node script and observe what happens. Why does it fail?

---

## Test Your Knowledge

1. What does "runtime environment" mean in the context of Node.js?
2. Why is Node.js described as "single-threaded"? How does it handle multiple requests?
3. What is the difference between Node.js and the JavaScript that runs inside a Google Chrome browser window?
4. How is the global execution context different in Node.js compared to the browser?
