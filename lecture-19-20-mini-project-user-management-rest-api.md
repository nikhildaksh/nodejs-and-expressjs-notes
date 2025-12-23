
# 📘 **Task Management REST API with OTP Authentication**

## 🎯 Project Objective

This project is a **complete real-world REST API** where:

* Users can **sign up using OTP**
* Users can **verify account using OTP**
* Users can **log in using email & password**
* Users can **reset password using OTP**
* Users can **create, read, update, delete tasks**
* Every task belongs to **one specific user**
* A user can manage **only their own tasks**
* All task APIs are **protected (JWT required)**

---

## 🧠 Technologies Used

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT (Authentication)
* OTP (Email verification & password reset)
* ES Modules (`import / export`)

---

## 🔐 Authentication & Security Rules

### OTP Rules

* OTP length: **6 digits**
* OTP expiry: **5 minutes**
* OTP attempts: **maximum 4**
* OTP used for:

  * Account verification
  * Forgot password

### JWT Rules

* JWT required for all task APIs
* JWT sent in header:

```
Authorization: Bearer <token>
```

---

## 📂 Complete Project Structure

```text
task-manager-api/
│
├── src/
│   ├── config/
│   │   └── db.js
│   │
│   ├── models/
│   │   ├── user.model.js
│   │   ├── task.model.js
│   │   └── otp.model.js
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── otp.controller.js
│   │   └── task.controller.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── otp.routes.js
│   │   └── task.routes.js
│   │
│   ├── middlewares/
│   │   └── auth.middleware.js
│   │
│   ├── utils/
│   │   ├── otp.js
│   │   └── mail.js
│   │
│   └── app.js
│
├── .env
├── package.json
└── .gitignore
```

---

## ⚙️ package.json (IMPORTANT)

```json
{
  "name": "task-manager-api",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "nodemon src/app.js"
  },
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^8.5.0"
  }
}
```

---

## 🔑 How to Generate JWT Secret Key (Terminal)

### Method 1: Using Node.js

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Method 2: Using OpenSSL

```bash
openssl rand -hex 32
```

### Example Output

```
a9c3f21c5d7e0a8b7e4a6b2c9d1f8a7c...
```

### Add it to `.env`

```env
JWT_SECRET=a9c3f21c5d7e0a8b7e4a6b2c9d1f8a7c
```

---

## 🌍 Environment File

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_generated_secret
```

---

# 🔌 Database Connection

### `src/config/db.js`

```js
import mongoose from "mongoose";

const connectDB = async () => {
  await mongoose.connect(process.env.MONGO_URI);
  console.log("MongoDB connected");
};

export default connectDB;
```

---

# 🗄️ MODELS

---

## 👤 User Model

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
    name: String,
    email: { type: String, unique: true },
    password: String,
    isVerified: { type: Boolean, default: false }
  },
  { timestamps: true }
);

export default mongoose.model("User", userSchema);
```

---

## 🔢 OTP Model

```js
import mongoose from "mongoose";

const otpSchema = new mongoose.Schema(
  {
    email: String,
    otp: String,
    attempts: { type: Number, default: 0 },
    expiresAt: Date,
    purpose: {
      type: String,
      enum: ["VERIFY_ACCOUNT", "RESET_PASSWORD"]
    }
  },
  { timestamps: true }
);

export default mongoose.model("OTP", otpSchema);
```

---

## ✅ Task Model

```js
import mongoose from "mongoose";

const taskSchema = new mongoose.Schema(
  {
    title: { type: String, required: true },
    description: String,
    completed: { type: Boolean, default: false },

    user: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true
    }
  },
  { timestamps: true }
);

export default mongoose.model("Task", taskSchema);
```

---

# 🧰 UTILS

### OTP Generator

```js
export const generateOTP = () =>
  Math.floor(100000 + Math.random() * 900000).toString();
```

### Mail Utility (console)

```js
export const sendOTP = async (email, otp) => {
  console.log(`OTP for ${email}: ${otp}`);
};
```

---

# 🔐 AUTH MIDDLEWARE

```js
import jwt from "jsonwebtoken";

const authMiddleware = (req, res, next) => {
  const token = req.headers.authorization?.split(" ")[1];

  if (!token)
    return res.status(401).json({ message: "Authentication required" });

  const decoded = jwt.verify(token, process.env.JWT_SECRET);
  req.userId = decoded.id;
  next();
};

export default authMiddleware;
```

---

# 🎮 CONTROLLERS

---

## Auth Controller (Signup, Login, Forgot, Reset)

```js
import bcrypt from "bcryptjs";
import jwt from "jsonwebtoken";
import User from "../models/user.model.js";
import OTP from "../models/otp.model.js";
import { generateOTP } from "../utils/otp.js";
import { sendOTP } from "../utils/mail.js";

export const signup = async (req, res) => {
  const hashed = await bcrypt.hash(req.body.password, 10);

  await User.create({
    name: req.body.name,
    email: req.body.email,
    password: hashed
  });

  const otp = generateOTP();

  await OTP.create({
    email: req.body.email,
    otp,
    purpose: "VERIFY_ACCOUNT",
    expiresAt: new Date(Date.now() + 5 * 60 * 1000)
  });

  await sendOTP(req.body.email, otp);

  res.json({ message: "OTP sent for verification" });
};

export const login = async (req, res) => {
  const user = await User.findOne({ email: req.body.email });

  if (!user || !user.isVerified)
    return res.status(400).json({ message: "Account not verified" });

  const isMatch = await bcrypt.compare(
    req.body.password,
    user.password
  );

  if (!isMatch)
    return res.status(400).json({ message: "Invalid credentials" });

  const token = jwt.sign(
    { id: user._id },
    process.env.JWT_SECRET,
    { expiresIn: "7d" }
  );

  res.json({ token });
};

export const forgotPassword = async (req, res) => {
  const otp = generateOTP();

  await OTP.create({
    email: req.body.email,
    otp,
    purpose: "RESET_PASSWORD",
    expiresAt: new Date(Date.now() + 5 * 60 * 1000)
  });

  await sendOTP(req.body.email, otp);

  res.json({ message: "OTP sent for password reset" });
};

export const resetPassword = async (req, res) => {
  const record = await OTP.findOne({
    email: req.body.email,
    purpose: "RESET_PASSWORD"
  });

  if (!record || record.expiresAt < new Date())
    return res.status(400).json({ message: "OTP expired or invalid" });

  if (record.otp !== req.body.otp) {
    record.attempts += 1;
    await record.save();
    return res.status(400).json({ message: "Invalid OTP" });
  }

  const hashed = await bcrypt.hash(req.body.newPassword, 10);
  await User.updateOne(
    { email: req.body.email },
    { password: hashed }
  );

  await OTP.deleteOne({ _id: record._id });

  res.json({ message: "Password reset successful" });
};
```

---

## OTP Verification Controller

```js
import OTP from "../models/otp.model.js";
import User from "../models/user.model.js";

export const verifyOTP = async (req, res) => {
  const record = await OTP.findOne({
    email: req.body.email,
    purpose: "VERIFY_ACCOUNT"
  });

  if (!record)
    return res.status(400).json({ message: "OTP not found" });

  if (record.attempts >= 4)
    return res.status(400).json({ message: "OTP attempts exceeded" });

  if (record.expiresAt < new Date())
    return res.status(400).json({ message: "OTP expired" });

  if (record.otp !== req.body.otp) {
    record.attempts += 1;
    await record.save();
    return res.status(400).json({ message: "Invalid OTP" });
  }

  await User.updateOne(
    { email: req.body.email },
    { isVerified: true }
  );

  await OTP.deleteOne({ _id: record._id });

  res.json({ message: "Account verified" });
};
```

---

## ✅ Task Controller (FULL REST API)

```js
import Task from "../models/task.model.js";

/* CREATE */
export const createTask = async (req, res) => {
  const task = await Task.create({
    title: req.body.title,
    description: req.body.description,
    user: req.userId
  });

  res.status(201).json(task);
};

/* READ (My Tasks) */
export const getMyTasks = async (req, res) => {
  const tasks = await Task.find({ user: req.userId });
  res.json(tasks);
};

/* UPDATE */
export const updateTask = async (req, res) => {
  const task = await Task.findOneAndUpdate(
    { _id: req.params.id, user: req.userId },
    req.body,
    { new: true }
  );

  if (!task)
    return res.status(404).json({ message: "Task not found" });

  res.json(task);
};

/* DELETE */
export const deleteTask = async (req, res) => {
  const task = await Task.findOneAndDelete({
    _id: req.params.id,
    user: req.userId
  });

  if (!task)
    return res.status(404).json({ message: "Task not found" });

  res.json({ message: "Task deleted" });
};
```

---

# 🛣️ ROUTES

---

## Auth Routes

```js
import { Router } from "express";
import {
  signup,
  login,
  forgotPassword,
  resetPassword
} from "../controllers/auth.controller.js";

const router = Router();

router.post("/signup", signup);
router.post("/login", login);
router.post("/forgot-password", forgotPassword);
router.post("/reset-password", resetPassword);

export default router;
```

---

## OTP Routes

```js
import { Router } from "express";
import { verifyOTP } from "../controllers/otp.controller.js";

const router = Router();
router.post("/verify", verifyOTP);

export default router;
```

---

## Task Routes (FULL REST)

```js
import { Router } from "express";
import auth from "../middlewares/auth.middleware.js";
import {
  createTask,
  getMyTasks,
  updateTask,
  deleteTask
} from "../controllers/task.controller.js";

const router = Router();

router.post("/", auth, createTask);
router.get("/", auth, getMyTasks);
router.put("/:id", auth, updateTask);
router.delete("/:id", auth, deleteTask);

export default router;
```

---

# 🚀 app.js

```js
import express from "express";
import dotenv from "dotenv";
import connectDB from "./config/db.js";

import authRoutes from "./routes/auth.routes.js";
import otpRoutes from "./routes/otp.routes.js";
import taskRoutes from "./routes/task.routes.js";

dotenv.config();
connectDB();

const app = express();
app.use(express.json());

app.use("/api/auth", authRoutes);
app.use("/api/otp", otpRoutes);
app.use("/api/tasks", taskRoutes);

app.listen(process.env.PORT, () => {
  console.log(`Server running on port ${process.env.PORT}`);
});
```

---

## 📌 REST API Summary

| Method | Endpoint                  | Description    |
| ------ | ------------------------- | -------------- |
| POST   | /api/auth/signup          | Signup (OTP)   |
| POST   | /api/otp/verify           | Verify account |
| POST   | /api/auth/login           | Login          |
| POST   | /api/auth/forgot-password | Send OTP       |
| POST   | /api/auth/reset-password  | Reset password |
| POST   | /api/tasks                | Create task    |
| GET    | /api/tasks                | Get my tasks   |
| PUT    | /api/tasks/:id            | Update task    |
| DELETE | /api/tasks/:id            | Delete task    |

