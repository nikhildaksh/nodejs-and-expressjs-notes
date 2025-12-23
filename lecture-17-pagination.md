# 📘 Lecture 17: Pagination with MongoDB

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What pagination is
* Why pagination is important
* What `page` and `limit` mean
* How pagination works in MongoDB
* How to implement pagination using Mongoose
* How to send pagination metadata in API response

---

## 1️⃣ What is Pagination?

**Pagination** means:

> Dividing large data into smaller pages.

Example:

* Page 1 → first 10 users
* Page 2 → next 10 users

👉 Pagination improves:

* Performance
* User experience
* API response time

---

## 2️⃣ Why Do We Need Pagination?

Without pagination:

* API returns too much data
* Response becomes slow
* Memory usage increases

With pagination:

* Faster APIs
* Less data transfer
* Scalable applications

---

## 3️⃣ Pagination Parameters

Pagination mainly uses two query parameters:

| Parameter | Meaning                    |
| --------- | -------------------------- |
| page      | Page number                |
| limit     | Number of records per page |

Example:

```
GET /api/users?page=2&limit=5
```

---

## 4️⃣ Pagination Logic (Important)

```text
skip = (page - 1) × limit
```

Example:

* page = 2
* limit = 5
* skip = (2 − 1) × 5 = 5

---

## 5️⃣ Implementing Pagination with Mongoose

### Example: Paginated Users API

```js
const getUsers = async (req, res) => {
  try {
    const page = parseInt(req.query.page) || 1;
    const limit = parseInt(req.query.limit) || 5;

    const skip = (page - 1) * limit;

    const users = await User.find()
      .skip(skip)
      .limit(limit);

    const totalUsers = await User.countDocuments();

    res.status(200).json({
      success: true,
      data: users,
      pagination: {
        total: totalUsers,
        page,
        limit,
        totalPages: Math.ceil(totalUsers / limit)
      }
    });
  } catch (error) {
    res.status(500).json({
      message: error.message
    });
  }
};
```

---

## 6️⃣ Understanding the Response Structure

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "total": 50,
    "page": 2,
    "limit": 5,
    "totalPages": 10
  }
}
```

👉 This helps frontend developers a lot.

---

## 7️⃣ Default Values (Best Practice)

Always provide default values:

```js
const page = req.query.page || 1;
const limit = req.query.limit || 10;
```

---

## 8️⃣ Pagination with Sorting (Optional)

```js
const users = await User.find()
  .sort({ createdAt: -1 })
  .skip(skip)
  .limit(limit);
```

---

## 9️⃣ Common Pagination Mistakes

❌ Forgetting `parseInt()`
❌ Not returning total count
❌ Negative page values

✔ Always validate query params

---

## 🔑 Key Points to Remember

* Pagination divides data into pages
* Use `page` and `limit`
* MongoDB uses `skip()` and `limit()`
* Always return pagination info
* Important for real-world APIs

---

## 🧪 Practice Tasks

1. Add pagination to Product API
2. Use `page` and `limit` query params
3. Return total records and total pages
4. Test with different values in Postman

---

## ❓ Interview / Revision Questions

1. What is pagination?
2. Why pagination is important?
3. How is `skip` calculated?
4. Which MongoDB methods are used for pagination?
5. What data should pagination response include?
