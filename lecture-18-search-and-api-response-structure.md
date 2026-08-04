# Lecture 18: Search, Filtering & API Standardization

In the last lecture, we learned how to paginate our database records. However, a user browsing an e-commerce catalog or a directory doesn't just click through pages—they want to type keywords into a search bar, select filter checkboxes (like "In Stock only"), and see instant, clean results. In this lecture, we will learn how to build search and filtering mechanisms using MongoDB, and study how to standardize our JSON responses across our entire application.

---

## Learning Objectives

By the end of this lecture, you will understand:
* How to implement fuzzy text search using MongoDB's `$regex` operator.
* How to apply query filters based on active attributes (e.g., `isActive` or `price`).
* How to combine search, filtering, and pagination into a single, unified database query.
* Why standardizing API responses is vital for client-side applications.
* How to structure success and error response payloads consistently.

---

## 1. Implementing Fuzzy Search with MongoDB

When a user searches for a user named "John", they might search for "john", "John", or even just "jo". If we do a direct match (`name: search`), it will fail unless the string matches exactly.

To solve this, we use MongoDB's **`$regex`** (Regular Expression) query operator, combined with the **`$options: "i"`** option, which enables case-insensitive matching.

### MongoDB Query Example:
```javascript
// This search will match "john", "Johnathan", and "rebecca-johnson"
const users = await User.find({
 name: { $regex: "john", $options: "i" }
});
```

---

## 2. Dynamic Filtering

Filtering narrows down query results based on exact conditions. For example:
* Active accounts only: `isActive: true`
* Products within a category: `category: "electronics"`

To implement dynamic filtering, we inspect the client's query parameters (`req.query`) and construct a filter object dynamically:

```javascript
const filter = {};

// Check if the client requested an activity status
if (req.query.isActive !== undefined) {
 // Convert the URL string "true" or "false" to an actual Boolean
 filter.isActive = req.query.isActive === "true";
}

// Check if the client requested a role
if (req.query.role) {
 filter.role = req.query.role;
}

// Find documents matching our filter criteria
const users = await User.find(filter);
```

---

## 3. Combining Search, Filters, and Pagination

Let’s look at a complete controller that combines all three concepts into a single robust endpoint.

### `src/controllers/user.controller.js`
```javascript
import User from "../models/user.model.js";

export const getAdvancedUsers = async (req, res, next) => {
 try {
 // 1. Setup Pagination values
 const page = parseInt(req.query.page, 10) || 1;
 const limit = parseInt(req.query.limit, 10) || 10;
 const skip = (page - 1) * limit;

 // 2. Build the query object
 const queryObj = {};

 // Fuzzy text search on username
 if (req.query.search) {
 queryObj.name = { $regex: req.query.search, $options: "i" };
 }

 // Exact boolean filter on isActive status
 if (req.query.isActive !== undefined) {
 queryObj.isActive = req.query.isActive === "true";
 }

 // 3. Query the database
 const users = await User.find(queryObj)
 .sort({ createdAt: -1 })
 .skip(skip)
 .limit(limit);

 // Get the total document count matching this specific query
 const totalMatchingUsers = await User.countDocuments(queryObj);

 // 4. Return standard response wrapper (Standardized structure)
 res.status(200).json({
 success: true,
 message: "Users fetched successfully",
 count: users.length,
 data: users,
 pagination: {
 totalItems: totalMatchingUsers,
 currentPage: page,
 totalPages: Math.ceil(totalMatchingUsers / limit)
 }
 });
 } catch (error) {
 next(error);
 }
};
```

---

## 4. Standardizing API Responses

When frontend developers build applications (using React, Flutter, or Swift), they write code to parse the JSON returned by your server. If one endpoint returns:
`{ "userList": [ ... ] }` 
And another returns: 
`{ "data": [ ... ], "success": true }` 
And error responses return: 
`{ "err": "Something broke" }` or `{ "message": "Failed" }`

The frontend code becomes messy and prone to parsing bugs. A professional backend API defines a **unified response format** that is identical across all endpoints.

### Standard Success Structure
```json
{
 "success": true,
 "message": "Human-friendly success statement",
 "count": 2, // (If returning arrays)
 "data": { ... } // Contains the payload (can be an object or array)
}
```

### Standard Error Structure
```json
{
 "success": false,
 "message": "Human-friendly explanation of why it failed",
 "error": {
 "code": "VALIDATION_ERROR", // Optional categorizing code
 "details": [ ... ] // Array of specific field failures
 }
}
```

By keeping this format consistent, frontend developers can write one global function to handle all server responses, accelerating client-side development.

---

## Key Takeaways

* Fuzzy search is implemented using the `$regex` operator and `$options: "i"` for case-insensitivity.
* Build filters dynamically by initializing a query object (`{}`) and adding keys only if query parameters are defined.
* When pagination is combined with search, ensure `countDocuments()` uses the query object to calculate correct page sizes.
* Standardize API responses so that all success and error packets use a predictable JSON structure.

---

## Hands-On Practice

1. Set up the dynamic search/filter/pagination handler on your computer.
2. Seed your users database with a mix of active/inactive users and different names.
3. Test using Postman:
 * Fetch all users matching `"John"`: `GET /api/users?search=john`.
 * Fetch active users matching `"Jane"`: `GET /api/users?search=jane&isActive=true`.
 * Combine them with page limits: `GET /api/users?search=j&isActive=true&limit=2&page=1`.
4. Refactor the global error handler you built in Lecture 16 to ensure that its JSON response matches the Standard Error Structure.

---

## Test Your Knowledge

1. What is fuzzy search? How does it differ from a literal match query?
2. What is the role of `$options: "i"` inside a MongoDB regex query?
3. Why is it important that `countDocuments(queryObj)` receives the query filters? What happens if you call `countDocuments()` without it?
4. How does API response standardization help teams build mobile and web clients?
