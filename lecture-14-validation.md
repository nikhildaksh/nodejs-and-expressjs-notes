# 📘 Lecture 14: Validation in Express.js & Mongoose

## 📌 What will you learn in this lecture?

After this lecture, a student will understand:

* What validation is
* Why validation is important
* Manual validation in Express
* Validation using Mongoose schema
* How validation errors are handled
* Best practices for beginner APIs

---

## 1️⃣ What is Validation?

**Validation** means:

> Checking whether the incoming data is correct before saving it.

Example:

* Name should not be empty
* Email should be valid
* Age should be a number

---

## 2️⃣ Why is Validation Important?

Without validation:

* Wrong data enters the database
* Application breaks
* Security issues occur

With validation:

* Clean data
* Fewer bugs
* Better user experience

---

## 3️⃣ Manual Validation in Express (Basic)

Manual validation is done inside controllers.

### Example:

```js
const createUser = async (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      message: "Name and email are required"
    });
  }

  res.status(201).json({
    message: "Validation passed"
  });
};
```

---

## 4️⃣ When to Use Manual Validation?

* For simple checks
* Required fields
* Basic format checking

👉 Manual validation is good for beginners.

---

## 5️⃣ Validation Using Mongoose Schema

Mongoose provides **built-in validation**.

### Example:

```js
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true,
    unique: true
  }
});
```

If required data is missing, Mongoose throws an error.

---

## 6️⃣ Common Mongoose Validation Rules

| Rule      | Use                   |
| --------- | --------------------- |
| required  | Field must be present |
| unique    | Value must be unique  |
| minlength | Minimum length        |
| maxlength | Maximum length        |
| match     | Regex validation      |

---

### Example with length:

```js
password: {
  type: String,
  minlength: 6
}
```

---

## 7️⃣ Handling Validation Errors

### Example:

```js
try {
  const user = await User.create(req.body);
  res.status(201).json(user);
} catch (error) {
  res.status(400).json({
    message: error.message
  });
}
```

---

## 8️⃣ Manual vs Mongoose Validation

| Manual Validation      | Mongoose Validation      |
| ---------------------- | ------------------------ |
| Written in controller  | Written in schema        |
| Good for simple checks | Good for data integrity  |
| Runs before DB         | Runs during DB operation |

👉 Best practice: **Use both**.

---

## 9️⃣ Validation Order (Important)

1. Manual validation (controller)
2. Mongoose validation (schema)
3. Save to database

---

## 🔑 Key Points to Remember

* Validation prevents bad data
* Manual validation is easy and flexible
* Mongoose validation ensures data consistency
* Always return proper error messages
* Use correct HTTP status codes

---

## 🧪 Practice Tasks

1. Add validation to User API:

   * name required
   * email required
2. Add validation to Product schema:

   * price must be number
   * name must be required
3. Test invalid requests using Postman

---

## ❓ Interview / Revision Questions

1. What is validation?
2. Why is validation important?
3. Difference between manual and Mongoose validation?
4. Where should validation logic be written?
5. What happens if validation fails?
