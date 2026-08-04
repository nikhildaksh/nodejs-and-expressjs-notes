# Lecture 14: Input Validation (with Zod)

A database is only as good as the quality of the data inside it. If users can register without passwords, or enter negative numbers as product prices, your application will eventually break. In this lecture, we will study **Validation**—the gatekeeper of our data. We will move beyond repetitive manual checks and learn how to use **Zod**, the industry-standard schema validation library, to secure our Express endpoints.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What validation is and why request-level verification is critical.
* The limitations of writing manual `if/else` checks inside controllers.
* What Zod is and how to install and define schemas using it.
* How to write a reusable Express validation middleware using Zod.
* How request-level validation (Zod) and database-level validation (Mongoose) work together.

---

## 1. What is Validation?

Validation is the process of verifying that incoming request data conforms to specific criteria before your application processes or stores it.

For example, when creating a new user, you might enforce:
* The name must not be blank and must be at least 3 characters.
* The email must match a correct email format (e.g., `user@domain.com`).
* The age must be a positive number and at least 18.

---

## 2. Why Manual Validation is Not Enough

In earlier lectures, we wrote manual validation inside our controllers:

```javascript
if (!name || !email) {
 return res.status(400).json({ error: "Name and email are required" });
}
```

While this works for 2 or 3 fields, imagine a registration form with 15 fields (address, profile details, phone numbers, etc.). Writing manual `if/else` checks for every field makes your controllers massive, repetitive, and extremely difficult to read. 

To solve this, modern Node.js applications use schema validation libraries like **Zod**.

---

## 3. Introducing Zod

**Zod is a schema declaration and validation library.** You define the "schema" (the shape and rules of your data), and Zod validates incoming objects against that schema with a single line of code.

### Step 1: Install Zod
Open your terminal and run:
```bash
npm install zod
```

### Step 2: Define a Zod Schema
Here is how we define a validation schema for user registration:

```javascript
import { z } from "zod";

// Create a validation schema object
export const signupSchema = z.object({
 name: z
 .string({ required_error: "Name is required" })
 .min(3, "Name must be at least 3 characters long")
 .trim(),
 
 email: z
 .string({ required_error: "Email is required" })
 .email("Please enter a valid email address")
 .trim(),

 password: z
 .string({ required_error: "Password is required" })
 .min(6, "Password must be at least 6 characters long"),
 
 age: z
 .number()
 .min(18, "You must be at least 18 years old")
 .optional() // This field is not mandatory
});
```

---

## 4. Writing a Reusable Express Validation Middleware

Instead of running schema parsing manually inside each controller, we can write a reusable middleware. This middleware will intercept the request, validate the data, and if any validation errors occur, return a standardized error response before reaching the controller.

### `src/middlewares/validate.middleware.js`
```javascript
export const validate = (schema) => (req, res, next) => {
 try {
 // Validate incoming body payload
 // schema.parse() throws an error if validation fails
 schema.parse(req.body);
 
 // If validation passes, move to the controller
 next();
 } catch (error) {
 // Zod throws a specific error containing an array of issues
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

---

## 5. Applying Zod Validation in Routes

Now, our controllers can remain completely clean. They can assume that any request reaching them is already validated and 100% correct.

### `src/routes/auth.routes.js`
```javascript
import express from "express";
import { signup } from "../controllers/auth.controller.js";
import { validate } from "../middlewares/validate.middleware.js";
import { signupSchema } from "../validations/auth.validation.js";

const router = express.Router();

// Mount the validation middleware between the path and the controller
router.post("/signup", validate(signupSchema), signup);

export default router;
```

If a client sends an invalid email or short password, the server responds with a `400 Bad Request` and a clean list of errors:
```json
{
 "success": false,
 "message": "Validation failed",
 "errors": [
 {
 "field": "email",
 "message": "Please enter a valid email address"
 },
 {
 "field": "password",
 "message": "Password must be at least 6 characters long"
 }
 ]
}
```

---

## 6. Zod (Request-Level) vs. Mongoose (Database-Level)

You might wonder: "Since we already have validation in our Mongoose schemas, why do we need Zod?"

In professional architectures, we use **both** because they protect different layers of the application:

| Aspect | Request Validation (Zod) | Database Validation (Mongoose) |
| :--- | :--- | :--- |
| **Where it runs** | At the server entry point (router layer). | At the database storage layer (model layer). |
| **Purpose** | Validate incoming user inputs and request formats immediately. | Ensure data integrity before saving records to MongoDB. |
| **Execution Point**| Before the controller starts running. | When you call `.save()` or `.create()`. |
| **Use Cases** | Validating password confirmations, reset tokens, or query parameters. | Enforcing unique database columns (like `unique: true` for emails). |

By combining Zod and Mongoose, your backend becomes double-secured. Bad inputs are rejected at the door (Zod), and database rules are strictly enforced at the drawer (Mongoose).

---

## Key Takeaways

* Zod is a schema declaration and validation library that cleans up controller code.
* Reusable validation middleware intercepts requests and checks them against Zod schemas.
* Zod validates fields before they reach the controller, saving CPU cycles and database load.
* Mongoose schema validation acts as the final line of defense at the database layer.

---

## Hands-On Practice

1. Initialize a clean Express project with ES Modules enabled.
2. Install `zod` using your terminal.
3. Create a folder `src/validations/` and write a validation schema for a Product collection:
 * `name`: string, required, minimum 3 characters.
 * `price`: number, required, positive.
 * `category`: string, restricted to `["electronics", "clothing", "books"]`.
4. Create the `validate` middleware and test your product route in Postman. Verify that passing an invalid price or category triggers the Zod error formatter.

---

## Test Your Knowledge

1. Why are manual `if/else` checks not scalable for large API payloads?
2. How does the `validate` middleware run? What does it do if a validation error occurs?
3. Can Mongoose validate fields like `passwordConfirmation` that are not stored in the database? Why does Zod excel at this?
4. What does the `.errors` property of a Zod error contain? How do we map over it?
