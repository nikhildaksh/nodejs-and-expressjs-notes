# Lectures 19–20: Capstone Project - Task Management REST API

Congratulations on reaching the final module of this course! In this final double lecture, we will apply everything we have learned—routing, ES Modules, environment variables, MongoDB schemas, controllers, authentication middlewares, global error handling, Zod validation, and **CORS configurations**—to build a production-ready **Task Management REST API** from scratch.

---

## Capstone Project Objective

We will build a secure backend for a task management application (like Todoist or Trello). The application will support:
* **CORS Support**: The backend allows cross-origin requests, enabling frontend clients (like React or mobile apps) to consume our endpoints.
* **Zod Input Validation**: Incoming requests (signup, login, create task, reset password) will be validated using Zod schemas via middleware before reaching controllers.
* **OTP-based User Registration**: Users sign up with their details, receive a 6-digit OTP in their console (simulating an email), and verify their accounts.
* **Secure Login**: Verified users log in using their email and password, receiving a JSON Web Token (JWT) in return.
* **Password Reset Flow**: Users can request an OTP to securely change their password if they forget it.
* **Protected Task Operations**: Users can Create, Read, Update, and Delete tasks. 
* **Strict User Ownership**: Users can only manage their own tasks. They cannot read or modify tasks belonging to other users.
* **Unified Error Handling**: The application uses global error middleware to log and format unexpected error outputs.

---

## Complete Project Structure

Here is how our complete application directory will look:

```text
task-manager-api/
├── src/
│ ├── config/
│ │ └── db.js
│ │
│ ├── models/
│ │ ├── user.model.js
│ │ ├── task.model.js
│ │ └── otp.model.js
│ │
│ ├── validations/
│ │ ├── auth.validation.js
│ │ └── task.validation.js
│ │
│ ├── controllers/
│ │ ├── auth.controller.js
│ │ ├── otp.controller.js
│ │ └── task.controller.js
│ │
│ ├── routes/
│ │ ├── auth.routes.js
│ │ ├── otp.routes.js
│ │ └── task.routes.js
│ │
│ ├── middlewares/
│ │ ├── auth.middleware.js
│ │ ├── validate.middleware.js
│ │ └── error.middleware.js
│ │
│ ├── utils/
│ │ ├── otp.js
│ │ └── mail.js
│ │
│ └── app.js
│
├── .env
├── .gitignore
├── package.json
└── package-lock.json
```

---

## 1. Project Configuration Files

### `package.json`
Configure your project dependencies. We include `"cors"` to resolve cross-origin blocks and `"zod"` for input validations.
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
 "cors": "^2.8.5",
 "dotenv": "^16.4.5",
 "express": "^4.19.2",
 "jsonwebtoken": "^9.0.2",
 "mongoose": "^8.5.0",
 "zod": "^3.23.8"
 },
 "devDependencies": {
 "nodemon": "^3.1.4"
 }
}
```

### `.env` (Environment Config)
Create a `.env` file in the root directory. To generate a secure `JWT_SECRET` key, open your terminal and run:
```bash
node -e "import('crypto').then(c => console.log(c.randomBytes(32).toString('hex')))"
```
Add your configuration keys:
```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_generated_random_hex_string
```

---

## 2. Database Connection

### `src/config/db.js`
```javascript
import mongoose from "mongoose";

const connectDB = async () => {
 try {
 await mongoose.connect(process.env.MONGO_URI);
 console.log("Database connected successfully");
 } catch (error) {
 console.error("Database connection failed:", error.message);
 process.exit(1);
 }
};

export default connectDB;
```

---

## 3. Database Models

### User Model (`src/models/user.model.js`)
```javascript
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
 {
 name: { type: String, required: true, trim: true },
 email: { type: String, required: true, unique: true, lowercase: true, trim: true },
 password: { type: String, required: true },
 isVerified: { type: Boolean, default: false }
 },
 { timestamps: true }
);

const User = mongoose.model("User", userSchema);
export default User;
```

### OTP Model (`src/models/otp.model.js`)
```javascript
import mongoose from "mongoose";

const otpSchema = new mongoose.Schema(
 {
 email: { type: String, required: true, lowercase: true, trim: true },
 otp: { type: String, required: true },
 attempts: { type: Number, default: 0 },
 expiresAt: { type: Date, required: true },
 purpose: {
 type: String,
 required: true,
 enum: ["VERIFY_ACCOUNT", "RESET_PASSWORD"]
 }
 },
 { timestamps: true }
);

const OTP = mongoose.model("OTP", otpSchema);
export default OTP;
```

### Task Model (`src/models/task.model.js`)
Links a task to a user record using a MongoDB ObjectId reference.
```javascript
import mongoose from "mongoose";

const taskSchema = new mongoose.Schema(
 {
 title: { type: String, required: true, trim: true },
 description: { type: String, trim: true, default: "" },
 completed: { type: Boolean, default: false },
 user: {
 type: mongoose.Schema.Types.ObjectId,
 ref: "User",
 required: true
 }
 },
 { timestamps: true }
);

const Task = mongoose.model("Task", taskSchema);
export default Task;
```

---

## 4. Zod Input Schema Declarations

We organize validation rules for user forms and task requests in separate files inside `src/validations/`.

### Auth validations (`src/validations/auth.validation.js`)
```javascript
import { z } from "zod";

export const signupSchema = z.object({
 name: z
 .string({ required_error: "Name is required" })
 .min(3, "Name must be at least 3 characters long")
 .trim(),
 email: z
 .string({ required_error: "Email is required" })
 .email("Please provide a valid email address")
 .trim(),
 password: z
 .string({ required_error: "Password is required" })
 .min(6, "Password must be at least 6 characters long")
});

export const loginSchema = z.object({
 email: z
 .string({ required_error: "Email is required" })
 .email("Please provide a valid email address")
 .trim(),
 password: z
 .string({ required_error: "Password is required" })
});

export const forgotPasswordSchema = z.object({
 email: z
 .string({ required_error: "Email is required" })
 .email("Please provide a valid email address")
 .trim()
});

export const resetPasswordSchema = z.object({
 email: z
 .string({ required_error: "Email is required" })
 .email("Please provide a valid email address")
 .trim(),
 otp: z
 .string({ required_error: "OTP code is required" })
 .length(6, "OTP code must be exactly 6 characters"),
 newPassword: z
 .string({ required_error: "New password is required" })
 .min(6, "New password must be at least 6 characters long")
});
```

### Task validations (`src/validations/task.validation.js`)
```javascript
import { z } from "zod";

export const createTaskSchema = z.object({
 title: z
 .string({ required_error: "Task title is required" })
 .min(1, "Task title cannot be empty")
 .trim(),
 description: z
 .string()
 .optional()
});

export const updateTaskSchema = z.object({
 title: z
 .string()
 .min(1, "Task title cannot be empty")
 .trim()
 .optional(),
 description: z
 .string()
 .optional(),
 completed: z
 .boolean()
 .optional()
});
```

---

## 5. Helper Utilities

### OTP Generator (`src/utils/otp.js`)
```javascript
export const generateOTP = () => {
 return Math.floor(100000 + Math.random() * 900000).toString();
};
```

### Mail Simulator (`src/utils/mail.js`)
In a real application, you would connect this utility to a mailing platform like Nodemailer or SendGrid. For this classroom project, we will log the mail codes to our server console.
```javascript
export const sendOTP = async (email, otp, purpose) => {
 console.log(`\n======================================================`);
 console.log(`[EMAIL SEND SIMULATOR] to: ${email}`);
 console.log(`Subject: Your Verification Code`);
 console.log(`Body: Code is [${otp}] for purpose [${purpose}]. Expires in 5 minutes.`);
 console.log(`======================================================\n`);
};
```

---

## 6. Middleware Configurations

### Request Validation Middleware (`src/middlewares/validate.middleware.js`)
A reusable middleware function that checks incoming request payloads against our Zod schemas.
```javascript
export const validate = (schema) => (req, res, next) => {
 try {
 // Validate request body
 schema.parse(req.body);
 next();
 } catch (error) {
 // Format and return Zod errors
 const errorDetails = error.errors.map((err) => ({
 field: err.path.join("."),
 message: err.message
 }));

 return res.status(400).json({
 success: false,
 message: "Validation failed",
 errors: errorDetails
 });
 }
};
```

### Authentication Guard (`src/middlewares/auth.middleware.js`)
```javascript
import jwt from "jsonwebtoken";

const authMiddleware = (req, res, next) => {
 try {
 const authHeader = req.headers.authorization;

 if (!authHeader || !authHeader.startsWith("Bearer ")) {
 return res.status(401).json({ success: false, error: "Access denied. Token missing or invalid format." });
 }

 const token = authHeader.split(" ")[1];
 const decoded = jwt.verify(token, process.env.JWT_SECRET);
 req.userId = decoded.id; 
 
 next();
 } catch (error) {
 res.status(401).json({ success: false, error: "Session expired or invalid authentication token." });
 }
};

export default authMiddleware;
```

### Global Error Handler (`src/middlewares/error.middleware.js`)
```javascript
const errorHandler = (err, req, res, next) => {
 console.error(`[ERROR LOG] ${err.stack}`);
 
 const statusCode = err.statusCode || 500;
 const message = err.message || "Internal Server Error";

 res.status(statusCode).json({
 success: false,
 error: {
 message,
 stack: process.env.NODE_ENV === "development" ? err.stack : undefined
 }
 });
};

export default errorHandler;
```

---

## 7. Route Controllers

Notice how clean the controllers are. Because Zod handles data type and format checks before reaching the controllers, we do not need to write redundant input checks.

### Auth Controller (`src/controllers/auth.controller.js`)
```javascript
import bcrypt from "bcryptjs";
import jwt from "jsonwebtoken";
import User from "../models/user.model.js";
import OTP from "../models/otp.model.js";
import { generateOTP } from "../utils/otp.js";
import { sendOTP } from "../utils/mail.js";

// Signup
export const signup = async (req, res, next) => {
 try {
 const { name, email, password } = req.body;

 // Database check for duplicate registration
 const existingUser = await User.findOne({ email });
 if (existingUser) {
 return res.status(400).json({ success: false, error: "Email is already registered" });
 }

 const hashedPassword = await bcrypt.hash(password, 10);
 const user = await User.create({ name, email, password: hashedPassword });

 const otpCode = generateOTP();
 await OTP.create({
 email,
 otp: otpCode,
 purpose: "VERIFY_ACCOUNT",
 expiresAt: new Date(Date.now() + 5 * 60 * 1000)
 });

 await sendOTP(email, otpCode, "VERIFY_ACCOUNT");

 res.status(201).json({
 success: true,
 message: "Registration successful. Please verify using the OTP sent to your console."
 });
 } catch (error) {
 next(error);
 }
};

// Login
export const login = async (req, res, next) => {
 try {
 const { email, password } = req.body;

 const user = await User.findOne({ email });
 if (!user) {
 return res.status(400).json({ success: false, error: "Invalid credentials" });
 }

 if (!user.isVerified) {
 return res.status(400).json({ success: false, error: "Account not verified. Please verify first." });
 }

 const isPasswordCorrect = await bcrypt.compare(password, user.password);
 if (!isPasswordCorrect) {
 return res.status(400).json({ success: false, error: "Invalid credentials" });
 }

 const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET, { expiresIn: "7d" });

 res.status(200).json({
 success: true,
 message: "Login successful",
 token
 });
 } catch (error) {
 next(error);
 }
};

// Forgot Password Request
export const forgotPassword = async (req, res, next) => {
 try {
 const { email } = req.body;
 const user = await User.findOne({ email });

 if (!user) {
 return res.status(404).json({ success: false, error: "User not found with this email" });
 }

 const otpCode = generateOTP();
 await OTP.create({
 email,
 otp: otpCode,
 purpose: "RESET_PASSWORD",
 expiresAt: new Date(Date.now() + 5 * 60 * 1000)
 });

 await sendOTP(email, otpCode, "RESET_PASSWORD");

 res.status(200).json({ success: true, message: "Password reset OTP logged to server console" });
 } catch (error) {
 next(error);
 }
};

// Reset Password Execution
export const resetPassword = async (req, res, next) => {
 try {
 const { email, otp, newPassword } = req.body;

 const record = await OTP.findOne({ email, purpose: "RESET_PASSWORD" });
 if (!record || record.expiresAt < new Date()) {
 return res.status(400).json({ success: false, error: "OTP expired or invalid request" });
 }

 if (record.otp !== otp) {
 record.attempts += 1;
 await record.save();
 return res.status(400).json({ success: false, error: "Invalid OTP code" });
 }

 const hashedPassword = await bcrypt.hash(newPassword, 10);
 await User.updateOne({ email }, { password: hashedPassword });
 await OTP.deleteOne({ _id: record._id });

 res.status(200).json({ success: true, message: "Password has been successfully updated" });
 } catch (error) {
 next(error);
 }
};
```

### OTP Verification Controller (`src/controllers/otp.controller.js`)
```javascript
import OTP from "../models/otp.model.js";
import User from "../models/user.model.js";

export const verifyUser = async (req, res, next) => {
 try {
 const { email, otp } = req.body;

 if (!email || !otp) {
 return res.status(400).json({ success: false, error: "Email and OTP are required" });
 }

 const record = await OTP.findOne({ email, purpose: "VERIFY_ACCOUNT" });
 if (!record) {
 return res.status(400).json({ success: false, error: "Verification record not found" });
 }

 if (record.attempts >= 4) {
 return res.status(400).json({ success: false, error: "Too many failed attempts. Request a new OTP." });
 }

 if (record.expiresAt < new Date()) {
 return res.status(400).json({ success: false, error: "OTP has expired." });
 }

 if (record.otp !== otp) {
 record.attempts += 1;
 await record.save();
 return res.status(400).json({ success: false, error: "Invalid OTP code." });
 }

 await User.updateOne({ email }, { isVerified: true });
 await OTP.deleteOne({ _id: record._id });

 res.status(200).json({ success: true, message: "Account verified successfully. You can now log in." });
 } catch (error) {
 next(error);
 }
};
```

### Task Controller (`src/controllers/task.controller.js`)
```javascript
import Task from "../models/task.model.js";

// CREATE
export const createTask = async (req, res, next) => {
 try {
 const { title, description } = req.body;

 const task = await Task.create({
 title,
 description,
 user: req.userId 
 });

 res.status(201).json({ success: true, data: task });
 } catch (error) {
 next(error);
 }
};

// READ
export const getMyTasks = async (req, res, next) => {
 try {
 const page = parseInt(req.query.page, 10) || 1;
 const limit = parseInt(req.query.limit, 10) || 10;
 const skip = (page - 1) * limit;

 const tasks = await Task.find({ user: req.userId })
 .skip(skip)
 .limit(limit);

 const totalTasks = await Task.countDocuments({ user: req.userId });

 res.status(200).json({
 success: true,
 count: tasks.length,
 data: tasks,
 pagination: {
 totalItems: totalTasks,
 currentPage: page,
 totalPages: Math.ceil(totalTasks / limit)
 }
 });
 } catch (error) {
 next(error);
 }
};

// UPDATE
export const updateTask = async (req, res, next) => {
 try {
 const task = await Task.findOneAndUpdate(
 { _id: req.params.id, user: req.userId },
 req.body,
 { new: true, runValidators: true }
 );

 if (!task) {
 return res.status(404).json({ success: false, error: "Task not found or unauthorized access" });
 }

 res.status(200).json({ success: true, data: task });
 } catch (error) {
 next(error);
 }
};

// DELETE
export const deleteTask = async (req, res, next) => {
 try {
 const task = await Task.findOneAndDelete({
 _id: req.params.id,
 user: req.userId
 });

 if (!task) {
 return res.status(404).json({ success: false, error: "Task not found or unauthorized access" });
 }

 res.status(200).json({ success: true, message: "Task deleted successfully" });
 } catch (error) {
 next(error);
 }
};
```

---

## 8. Routing Configurations with Validation Mounted

Here is where we hook up the `validate` middleware alongside the respective Zod schema definitions.

### Auth Routing (`src/routes/auth.routes.js`)
```javascript
import { Router } from "express";
import { signup, login, forgotPassword, resetPassword } from "../controllers/auth.controller.js";
import { validate } from "../middlewares/validate.middleware.js";
import { 
 signupSchema, 
 loginSchema, 
 forgotPasswordSchema, 
 resetPasswordSchema 
} from "../validations/auth.validation.js"; // Include .js extensions!

const router = Router();

router.post("/signup", validate(signupSchema), signup);
router.post("/login", validate(loginSchema), login);
router.post("/forgot-password", validate(forgotPasswordSchema), forgotPassword);
router.post("/reset-password", validate(resetPasswordSchema), resetPassword);

export default router;
```

### OTP Routing (`src/routes/otp.routes.js`)
```javascript
import { Router } from "express";
import { verifyUser } from "../controllers/otp.controller.js";

const router = Router();
router.post("/verify", verifyUser);

export default router;
```

### Task Routing (`src/routes/task.routes.js`)
```javascript
import { Router } from "express";
import auth from "../middlewares/auth.middleware.js";
import { createTask, getMyTasks, updateTask, deleteTask } from "../controllers/task.controller.js";
import { validate } from "../middlewares/validate.middleware.js";
import { createTaskSchema, updateTaskSchema } from "../validations/task.validation.js";

const router = Router();

router.post("/", auth, validate(createTaskSchema), createTask);
router.get("/", auth, getMyTasks);
router.put("/:id", auth, validate(updateTaskSchema), updateTask);
router.delete("/:id", auth, deleteTask);

export default router;
```

---

## 9. Server Setup (`src/app.js`)

Assemble all routes, databases, and global CORS and error handlers.

```javascript
import express from "express";
import cors from "cors";
import dotenv from "dotenv";
import connectDB from "./config/db.js";

import authRoutes from "./routes/auth.routes.js";
import otpRoutes from "./routes/otp.routes.js";
import taskRoutes from "./routes/task.routes.js";
import errorHandler from "./middlewares/error.middleware.js";

dotenv.config();

// Establish MongoDB connection
connectDB();

const app = express();

// Enable Cross-Origin Resource Sharing globally
app.use(cors());

app.use(express.json());

// Routes
app.use("/api/auth", authRoutes);
app.use("/api/otp", otpRoutes);
app.use("/api/tasks", taskRoutes);

// Centralized error handler catches errors thrown in any of the routes above
app.use(errorHandler);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
 console.log(`Task API server running on port ${PORT}`);
});
```

---

## Endpoint Summary Table

| Method | Endpoint | Description | Protected (JWT)? | Zod Schema Validation |
| :--- | :--- | :--- | :--- | :--- |
| **POST** | `/api/auth/signup` | Sign up user account | No | `signupSchema` |
| **POST** | `/api/otp/verify` | Verify OTP code | No | *Manual OTP Check* |
| **POST** | `/api/auth/login` | Log in user | No | `loginSchema` |
| **POST** | `/api/auth/forgot-password`| Send recovery OTP | No | `forgotPasswordSchema` |
| **POST** | `/api/auth/reset-password` | Set new password | No | `resetPasswordSchema` |
| **POST** | `/api/tasks` | Create new task | **Yes** (Bearer Token) | `createTaskSchema` |
| **GET** | `/api/tasks` | Get user task list | **Yes** (Bearer Token) | *Query limits & pages* |
| **PUT** | `/api/tasks/:id` | Update task details | **Yes** (Bearer Token) | `updateTaskSchema` |
| **DELETE**| `/api/tasks/:id` | Remove user task | **Yes** (Bearer Token) | None |

---

## Validation Testing Exercises
1. **Zod Validation Failure**: Send a `POST /api/auth/signup` using Postman with a blank password and an invalid email (e.g. `"email": "invalid-email"`). Verify that Zod returns a detailed `400` validation error response.
2. **CORS Testing**: If you boot this API and query it from a frontend running on `localhost:5173`, the `cors()` middleware automatically appends headers enabling safe data consumption without throwing browser access errors.
3. **Database Constraints (Mongoose)**: Register a user successfully. Then, try registering another user with the *same* email address. Mongoose database validation will catch the duplicate email at the db layer and trigger a duplicate key index error. This demonstrates the two validation layers working in harmony.
