# 📘 Lecture 18: Search, Filter & Standard API Response

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What search and filtering are
* How to implement search using query parameters
* How to filter data using MongoDB
* Why standard API responses are important
* How to design a clean and consistent API response

---

## 1️⃣ What is Search?

**Search** means:

> Finding specific data based on a keyword.

Example:

* Search users by name
* Search products by title

Example request:

```
GET /api/users?search=john
```

---

## 2️⃣ Implementing Search in MongoDB

### Example: Search Users by Name

```js
const getUsers = async (req, res) => {
  try {
    const search = req.query.search || "";

    const users = await User.find({
      name: { $regex: search, $options: "i" }
    });

    res.status(200).json({
      success: true,
      data: users
    });
  } catch (error) {
    res.status(500).json({
      message: error.message
    });
  }
};
```

👉 `$regex` is used for text search
👉 `i` means case-insensitive

---

## 3️⃣ Combining Search with Pagination

```js
const page = parseInt(req.query.page) || 1;
const limit = parseInt(req.query.limit) || 5;
const skip = (page - 1) * limit;

const search = req.query.search || "";

const users = await User.find({
  name: { $regex: search, $options: "i" }
})
  .skip(skip)
  .limit(limit);
```

---

## 4️⃣ What is Filtering?

**Filtering** means:

> Getting data based on conditions.

Examples:

* Active users only
* Products with price less than 500

---

## 5️⃣ Filtering Example

```js
const isActive = req.query.isActive;

let filter = {};

if (isActive !== undefined) {
  filter.isActive = isActive === "true";
}

const users = await User.find(filter);
```

---

## 6️⃣ Why Use Standard API Response?

Without standard responses:

* APIs are confusing
* Frontend becomes difficult
* Debugging is harder

With standard responses:

* Clean structure
* Easy to use
* Professional APIs

---

## 7️⃣ Standard API Response Format

### Success Response

```json
{
  "success": true,
  "message": "Users fetched successfully",
  "data": []
}
```

---

### Error Response

```json
{
  "success": false,
  "message": "Something went wrong"
}
```

---

## 8️⃣ Applying Standard Response in Controller

```js
res.status(200).json({
  success: true,
  message: "Users fetched successfully",
  data: users
});
```

---

## 9️⃣ Best Practices

✔ Always return `success` flag
✔ Always send meaningful messages
✔ Keep response format same everywhere
✔ Do not expose internal errors

---

## 🔑 Key Points to Remember

* Search uses query parameters
* MongoDB `$regex` is used for search
* Filtering narrows down results
* Standard API response improves usability
* Important for frontend integration

---

## 🧪 Practice Tasks

1. Add search to Product API
2. Add filter by price or availability
3. Combine search + pagination
4. Use standard response format everywhere

---

## ❓ Interview / Revision Questions

1. What is search in API?
2. What is filtering?
3. What is `$regex`?
4. Why standard API response is important?
5. Difference between search and filter?
