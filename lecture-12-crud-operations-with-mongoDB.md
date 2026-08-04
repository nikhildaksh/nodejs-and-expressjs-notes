# Lecture 12: CRUD Operations with MongoDB & Mongoose

In previous lectures, we built custom API routes and designed a schema blueprint using Mongoose. Now, it's time to connect the pieces. In this lecture, we will replace our temporary, in-memory array with real, permanent database operations. We will learn how to write controllers that Create, Read, Update, and Delete documents inside MongoDB.

---

## Learning Objectives

By the end of this lecture, you will understand:
* How to use Mongoose model methods (`create`, `find`, `findById`, `findByIdAndUpdate`, `findByIdAndDelete`).
* How to write asynchronous controller functions using `async/await`.
* The necessity of `try-catch` blocks for robust database error handling.
* What the `{ new: true }` option does during document updates.
* How to connect Mongoose actions to your Express router using ES Modules.

---

## 1. Preparing the Controller

We will write all database-handling logic inside `src/controllers/user.controller.js`. 

First, we must import the `User` model we built in Lecture 11. Remember: because we are in an ES Modules context, we must use the `.js` file extension when importing local files.

```javascript
import User from "../models/user.model.js";
```

---

## 2. CREATE Operation (POST)

To create a new document in MongoDB, we use `User.create()`. Since writing to a database over the internet takes time, this is an asynchronous operation, so we must use `async/await`.

### Creating a User
```javascript
export const createUser = async (req, res) => {
 try {
 const { name, email, age } = req.body;

 // Save user to the MongoDB database
 const newUser = await User.create({ name, email, age });

 // Respond with success status and the saved document
 res.status(201).json({
 success: true,
 data: newUser
 });
 } catch (error) {
 res.status(500).json({
 success: false,
 message: "Failed to create user",
 error: error.message
 });
 }
};
```

---

## 3. READ Operations (GET)

We want to support two read operations: fetching all users, and fetching a single user by their unique ID.

### Fetching All Users
To get all documents from a collection, we call `User.find()` with no arguments.
```javascript
export const getAllUsers = async (req, res) => {
 try {
 const users = await User.find();

 res.status(200).json({
 success: true,
 count: users.length,
 data: users
 });
 } catch (error) {
 res.status(500).json({
 success: false,
 error: error.message
 });
 }
};
```

### Fetching One User by ID
MongoDB documents have a unique `_id`. Mongoose provides `User.findById()` to search for a single document by its database key.
```javascript
export const getUserById = async (req, res) => {
 try {
 const user = await User.findById(req.params.id);

 // If no document matches the ID, return a 404 error
 if (!user) {
 return res.status(404).json({
 success: false,
 message: "User not found"
 });
 }

 res.status(200).json({
 success: true,
 data: user
 });
 } catch (error) {
 res.status(500).json({
 success: false,
 message: "Invalid ID format or server error",
 error: error.message
 });
 }
};
```

---

## 4. UPDATE Operation (PUT)

To update a document, Mongoose provides `User.findByIdAndUpdate()`. It takes three arguments:
1. The ID of the document to update.
2. The new data to apply (`req.body`).
3. An optional configuration object (we use `{ new: true }`).

```javascript
export const updateUser = async (req, res) => {
 try {
 const updatedUser = await User.findByIdAndUpdate(
 req.params.id,
 req.body,
 { 
 new: true, // Tells Mongoose to return the UPDATED document, not the old one
 runValidators: true // Enforces schema validation rules during update
 }
 );

 if (!updatedUser) {
 return res.status(404).json({
 success: false,
 message: "User not found"
 });
 }

 res.status(200).json({
 success: true,
 data: updatedUser
 });
 } catch (error) {
 res.status(500).json({
 success: false,
 error: error.message
 });
 }
};
```

---

## 5. DELETE Operation (DELETE)

To delete a record, we use `User.findByIdAndDelete()`.

```javascript
export const deleteUser = async (req, res) => {
 try {
 const deletedUser = await User.findByIdAndDelete(req.params.id);

 if (!deletedUser) {
 return res.status(404).json({
 success: false,
 message: "User not found"
 });
 }

 res.status(200).json({
 success: true,
 message: "User record successfully deleted"
 });
 } catch (error) {
 res.status(500).json({
 success: false,
 error: error.message
 });
 }
};
```

---

## 6. Wiring Routes to Controllers

Now, let's connect these controller functions inside our router configuration.

### `src/routes/user.routes.js`
```javascript
import express from "express";
import {
 createUser,
 getAllUsers,
 getUserById,
 updateUser,
 deleteUser
} from "../controllers/user.controller.js"; // Include .js extension!

const router = express.Router();

router.post("/users", createUser);
router.get("/users", getAllUsers);
router.get("/users/:id", getUserById);
router.put("/users/:id", updateUser);
router.delete("/users/:id", deleteUser);

export default router;
```

---

## Key Takeaways

* Database operations are asynchronous; always use `async/await` and write code inside `try-catch` blocks to catch network errors.
* Use `User.create()` to create new documents, and `User.find()` to fetch all documents.
* `User.findById(id)` locates a specific document. Always check if the result is `null` to return a `404 Not Found` response.
* In updates, pass `{ new: true }` to receive the fresh, modified document back from MongoDB.
* Set `runValidators: true` inside updates so Mongoose checks your schema rules (like `required` or `min`) on new data inputs.

---

## Hands-On Practice

1. Set up the modular Controller and Routes files in your local workspace.
2. Link the user router in `app.js` and boot up your server.
3. Open Postman:
 * Send a `POST http://localhost:3000/api/users` request to create two different users.
 * Send a `GET http://localhost:3000/api/users` request and verify that the items have been stored in MongoDB.
 * Copy the `_id` of one user and test fetching them via `GET /api/users/:id`.
 * Update that user using `PUT /api/users/:id`, and delete them using `DELETE /api/users/:id`.
4. Check your MongoDB Atlas Dashboard to view the documents inside the GUI.

---

## Test Your Knowledge

1. What is the difference between `User.find()` and `User.findOne()`?
2. Why is `{ new: true }` important in `findByIdAndUpdate`? What happens if you omit it?
3. Why should you enable `runValidators: true` during update operations?
4. What kind of error occurs if a client passes a search ID that is not a valid 24-character hexadecimal string? How does your code handle it?
