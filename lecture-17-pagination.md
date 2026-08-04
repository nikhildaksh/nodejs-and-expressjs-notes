# Lecture 17: Database Pagination

If your application has 50 users, fetching them all at once is quick. But what happens when your user base grows to 50,000 or 5 million? Querying and transferring a 100MB JSON response will slow your API to a crawl and exhaust your server's memory. In this lecture, we will study **Pagination**—the technique of dividing large datasets into digestible pages—and learn how to implement it using Mongoose.

---

## Learning Objectives

By the end of this lecture, you will understand:
* What database pagination is and why it is critical for API performance.
* How query parameters (`page` and `limit`) are used to steer search bounds.
* How to calculate the offset limit using the skip formula: `(page - 1) * limit`.
* How to implement `.skip()` and `.limit()` chain methods in Mongoose.
* How to design a standardized JSON pagination metadata envelope.

---

## 1. What is Pagination?

Think of pagination like a textbook:
* You don't print all 500 pages of a textbook on a single, massive roll of paper. 
* Instead, you split the contents into structured pages, each containing a set amount of text. 

In API development, pagination is the process of returning a small subset of database records at a time. The client controls the subset they want to see by passing parameters:
* **`page`**: The target page number (e.g., page 2).
* **`limit`**: The maximum number of records to return on that page (e.g., 10 records).

---

## 2. The Pagination Math: `skip` and `limit`

MongoDB uses two query modifiers to slice database results:
* **`limit(N)`**: Restricts the search result size to a maximum of `N` documents.
* **`skip(S)`**: Skips the first `S` documents in the collection, starting the query slice from index `S + 1`.

To connect the client's requested `page` to Mongoose's `skip` command, we use this formula:

$$\text{skip} = (\text{page} - 1) \times \text{limit}$$

### Let's walk through an example (Limit = 10):
* **Page 1**: 
 $$\text{skip} = (1 - 1) \times 10 = 0$$ 
 *Result*: Skip 0, return the first 10 documents (records 1 to 10).
* **Page 2**: 
 $$\text{skip} = (2 - 1) \times 10 = 10$$ 
 *Result*: Skip the first 10, return the next 10 documents (records 11 to 20).
* **Page 3**: 
 $$\text{skip} = (3 - 1) \times 10 = 20$$ 
 *Result*: Skip the first 20, return the next 10 documents (records 21 to 30).

---

## 3. Implementing Pagination in Mongoose

Let’s write a paginated user list controller. We will read query parameters from `req.query`.

```javascript
import User from "../models/user.model.js";

export const getPaginatedUsers = async (req, res, next) => {
 try {
 // 1. Read query parameters and parse them to integers.
 // Always provide safe default values in case parameters are missing or invalid!
 const page = parseInt(req.query.page, 10) || 1;
 const limit = parseInt(req.query.limit, 10) || 10;

 // Guard against negative page numbers or limits
 if (page < 1 || limit < 1) {
 return res.status(400).json({
 success: false,
 error: "Page and limit parameters must be positive integers."
 });
 }

 // 2. Calculate the skip index
 const skip = (page - 1) * limit;

 // 3. Query the database
 // We run find(), sort by newest, skip the offset, and limit the page size.
 const users = await User.find()
 .sort({ createdAt: -1 }) // Sort newest first
 .skip(skip)
 .limit(limit);

 // 4. Retrieve the total count of documents in the collection
 const totalUsers = await User.countDocuments();

 // 5. Calculate total pages
 const totalPages = Math.ceil(totalUsers / limit);

 // 6. Return standard paginated envelope
 res.status(200).json({
 success: true,
 count: users.length,
 data: users,
 pagination: {
 totalItems: totalUsers,
 currentPage: page,
 itemsPerPage: limit,
 totalPages: totalPages,
 hasNextPage: page < totalPages,
 hasPrevPage: page > 1
 }
 });
 } catch (error) {
 next(error); // Forward to global error handler
 }
};
```

---

## 4. Designing the Response Envelope

Notice the structure of the JSON returned by the server. Instead of sending raw arrays, we package the results in a standard wrapper:

```json
{
 "success": true,
 "count": 5,
 "data": [ ... ],
 "pagination": {
 "totalItems": 47,
 "currentPage": 2,
 "itemsPerPage": 5,
 "totalPages": 10,
 "hasNextPage": true,
 "hasPrevPage": true
 }
}
```

This structure is highly appreciated by frontend developers. It gives them all the data they need to build page navigation links, page buttons (like `[Prev] [2] [Next]`), or trigger dynamic infinite scrolling behaviors.

---

## Key Takeaways

* Pagination protects your server and database from heavy, resource-intensive queries.
* Query parameters from `req.query` are parsed as strings; always use `parseInt(val, 10)` to safely convert them.
* Calculate pagination offset using the skip formula: `(page - 1) * limit`.
* Chain `.skip(skip).limit(limit)` directly after Mongoose collection searches.
* Provide clean metadata envelopes containing `totalPages`, `currentPage`, and boolean indicators (`hasNextPage`) for frontend ease-of-use.

---

## Hands-On Practice

1. Set up the `getPaginatedUsers` controller inside your local Express app.
2. Seed your MongoDB database with at least 15 mock users (use your POST registration endpoint or write a mock script).
3. Test using Postman:
 * Query `GET http://localhost:3000/api/users?page=1&limit=5`.
 * Query `GET http://localhost:3000/api/users?page=2&limit=5`. Verify that you see a completely different set of users.
 * Check the `pagination` metadata object in both queries to ensure keys like `hasNextPage` update correctly.
4. Try passing values that are not numbers (e.g., `?page=abc&limit=xyz`). Verify that the server falls back gracefully to default values without crashing.

---

## Test Your Knowledge

1. Why should you avoid returning the entire database list in a single API call?
2. What are the roles of `.skip()` and `.limit()` inside Mongoose queries?
3. If you have 55 documents and configure `limit = 10`, what will be the value of `totalPages`? What math operation helps you calculate this?
4. How do you parse query parameters safely when a client submits invalid string values?
