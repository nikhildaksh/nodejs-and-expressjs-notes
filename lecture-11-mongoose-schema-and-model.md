# Lecture 11: Mongoose Schema & Model

In the previous lecture, we established a connection to our MongoDB database. However, before we can write data, we must specify the shape and rules of that data. In this lecture, we will look at **Schemas** and **Models**—the building blocks of Mongoose data structures—and learn how to define database **Relationships** by linking collections together.

---

## Learning Objectives

By the end of this lecture, you will understand:
* The difference between a Schema and a Model.
* How to define schemas with types, default values, and constraints.
* How Mongoose maps model names to MongoDB collections.
* What Database Relationships (One-to-Many) are and how they represent connections.
* How to use Mongoose references (`ObjectId` and `ref`) to link documents across different collections.

---

## 1. What is a Schema?

Think of a **Schema** as a structural blueprint. 
* If you are building a house, you need a blueprint showing the layout of the rooms.
* If you are structuring data, you need a Schema showing what fields exist and what type of data they hold.

A Schema defines:
* The names of the fields (e.g., `username`, `email`).
* The data types allowed (e.g., `String`, `Number`, `Boolean`, `Date`).
* Validation rules (e.g., `"email is required"`, `"age must be at least 18"`).
* Automatic settings (e.g., default values, or timestamp logs).

---

## 2. What is a Model?

A **Model** is a class constructed from the Schema. While the Schema is just a blueprint, the Model is the actual builder that works on the database. 

You use the Model to perform all database operations:
* Creating a new record: `User.create(...)`
* Searching for records: `User.find(...)`
* Updating records: `User.updateOne(...)`
* Deleting records: `User.deleteOne(...)`

In short: **Schema defines the structure; Model executes the actions.**

---

## 3. Creating a User Schema and Model

Let’s create a clean database model file. In our project structure, database models live in the `src/models/` directory.

### `src/models/user.model.js`
```javascript
import mongoose from "mongoose";

// 1. Define the Schema blueprint
const userSchema = new mongoose.Schema(
 {
 name: {
 type: String,
 required: [true, "Name is a required field"], // Custom error message
 trim: true // Removes accidental leading/trailing spaces
 },
 email: {
 type: String,
 required: [true, "Email is a required field"],
 unique: true, // Prevents duplicate email signups
 lowercase: true, // Automatically converts emails to lowercase
 trim: true
 },
 age: {
 type: Number,
 default: 18 // Default value if none is provided
 },
 isActive: {
 type: Boolean,
 default: true
 }
 },
 {
 // Automatically adds 'createdAt' and 'updatedAt' timestamp fields to each record
 timestamps: true 
 }
);

// 2. Create and export the Model class
const User = mongoose.model("User", userSchema);
export default User;
```

---

## 4. Understanding Collection Mapping

Notice that we named our model `"User"` (singular, capitalized):
```javascript
mongoose.model("User", userSchema);
```

When you do this, Mongoose performs a neat trick. It automatically looks for a collection in MongoDB that is the **lowercase, pluralized** version of your model name. 
* Model: `User` -> Collection: `users`
* Model: `Product` -> Collection: `products`
* Model: `Task` -> Collection: `tasks`

This convention keeps your code looking clean while maintaining database standards.

---

## 5. Introduction to Database Relationships

In real-world applications, data does not live in isolation. Different entities relate to each other. For example:
* A **User** can write multiple **Tasks** (One-to-Many relationship).
* An **Author** can write multiple **Books** (One-to-Many relationship).

In NoSQL databases, there are two primary ways to design relationships:
1. **Embedding**: Nesting the related data directly inside the document (e.g. putting an array of task objects inside the user document). Good for small, static datasets.
2. **Referencing (Normalization)**: Storing the unique database `_id` of one document inside another document. This keeps documents small and is preferred for relationships that grow dynamically (like users and tasks).

---

## 6. How to Reference Documents in Mongoose

To create a reference link, we configure a schema field to store an `ObjectId` (the standard 24-character ID format MongoDB uses) and tell Mongoose which Model it refers to using the **`ref`** keyword.

Let’s look at a task schema that references a user as its owner:

### `src/models/task.model.js`
```javascript
import mongoose from "mongoose";

const taskSchema = new mongoose.Schema(
 {
 title: {
 type: String,
 required: [true, "Task title is required"],
 trim: true
 },
 completed: {
 type: Boolean,
 default: false
 },
 // Linking this task to a specific User
 user: {
 type: mongoose.Schema.Types.ObjectId, // Stores the unique _id of the User
 ref: "User", // Tells Mongoose that this ID matches a document in the "User" collection
 required: [true, "A task must belong to a user"]
 }
 },
 { timestamps: true }
);

const Task = mongoose.model("Task", taskSchema);
export default Task;
```

### Why this is powerful:
By defining `ref: "User"`, Mongoose knows exactly how to connect these collections. Later, when you query a task from the database, Mongoose can automatically fetch the owner user's details for you.

---

## 7. Using the Model in Your Code

Once the model is exported, you can import it into other files (like controllers) to write and read data.

```javascript
import User from "./models/user.model.js";

// Creating a new document locally
const newUser = new User({
 name: " John Doe ", // Will be trimmed to "John Doe"
 email: "JohnDoe@Example.com", // Will be lowercased to "johndoe@example.com"
 age: 21
});

// Saving the document to the MongoDB database
try {
 await newUser.save();
 console.log("User successfully saved!");
} catch (error) {
 console.error("Validation or save error:", error.message);
}
```

---

## Key Takeaways

* A Schema is the blueprint defining fields, types, and validation rules.
* A Model is a helper class built from the schema used to execute database operations.
* Mongoose automatically maps singular model names to lowercase, plural collections (e.g. `User` -> `users`).
* Relationships can be modeled by storing references to other documents.
* Use `type: mongoose.Schema.Types.ObjectId` and `ref: "ModelName"` to connect collections dynamically.

---

## Hands-On Practice

1. Set up the directory structure and create the `user.model.js` file on your system.
2. Create a new model file `src/models/product.model.js` representing a store product.
3. Configure the Product schema with:
 * `name`: String, required, trimmed, unique.
 * `price`: Number, required, default `0`.
 * `category`: String, required, default `"General"`.
 * `inStock`: Boolean, default `true`.
4. Create a new model file `src/models/review.model.js` representing a product review. Link the review to a product by adding a `product` field that references `"Product"`.

---

## Test Your Knowledge

1. What is the difference between a Schema and a Model in Mongoose?
2. What are the two main patterns for designing relationships in NoSQL databases? When is referencing preferred over embedding?
3. What is the purpose of `type: mongoose.Schema.Types.ObjectId` in a reference field? What does `ref` do?
4. If you name your model `"Mouse"`, what collection name will Mongoose look for in MongoDB?
