# Day 03 — MongoDB and Mongoose

## Database aur MongoDB

- Database app ka data save karta hai taaki restart ke baad bhi books mil sakein.
- SQL databases aam taur par rows aur tables use karte hain. MongoDB ek NoSQL database hai jo BSON documents store karta hai. Documents JavaScript objects jaise dikhte hain.
- `book_management` ek database hai. `books` uski collection hai. Har book ek document hai, jiska `_id` aam taur par MongoDB ka `ObjectId` hota hai.

## MongoDB setup

### MongoDB Atlas

- Beginners ke liye Atlas aasaan hai kyunki MongoDB cloud par manage hota hai. Account banayein aur ek database deployment create karein.
- App ke liye database user banayein aur `book_management` par read/write permission dein. Network access list mein apna current public IP allow karein. [Atlas connection guide](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)
- Deployment mein Connect aur Drivers select karein. URI mein database user aur password set karein, password ke special characters URL-encode karein aur host ke baad database name `book_management` lagayein.

### Local MongoDB

- MongoDB Community Server install karein aur platform guide se MongoDB service start karein. [MongoDB Community installation](https://www.mongodb.com/docs/manual/administration/install-community/)
- Documents dekhne ke liye MongoDB Compass mein `mongodb://127.0.0.1:27017/book_management` se connect karein. [MongoDB Compass](https://www.mongodb.com/docs/compass/)

## Mongoose connection

- Mongoose ek ODM library hai. Ye JavaScript models ke through MongoDB documents validate, query aur update karti hai.
- Ab `.env` load karne ke liye `dotenv` use karenge. Scripts se Node ka `--env-file` flag hata dein.

```bash
npm install mongoose@9 dotenv
npm pkg set 'scripts.start=node server.js' 'scripts.dev=nodemon server.js'
```

- `.env` mein `PORT` ke saath ek `MONGO_URI` add karein. Atlas ke liye apni deployment URI use karein. Local value neeche hai.

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/book_management
```

## Schema aur model

- Schema fields, types aur rules define karti hai. Model us schema se banta hai aur collection par queries chalata hai.
- Is course mein `Book` model `books` collection use karta hai. `timestamps: true` se Mongoose `createdAt` aur `updatedAt` manage karta hai.

### `book.model.js`

```javascript
import mongoose from "mongoose";

const bookSchema = new mongoose.Schema(
  {
    title: { type: String, required: true, trim: true },
    author: { type: String, required: true, trim: true },
    description: { type: String, trim: true, default: "" },
    price: { type: Number, required: true, min: 0, max: 10_000_000 },
    category: {
      type: String,
      required: true,
      enum: ["programming", "fiction", "business"],
    },
    stock: { type: Number, default: 0, min: 0, validate: Number.isSafeInteger },
  },
  { timestamps: true },
);

export default mongoose.model("Book", bookSchema);
```

- `validate: Number.isSafeInteger` mein hum JavaScript ka function Mongoose ko dete hain. Mongoose stock ki value ke saath ise call karta hai, jaise `Number.isSafeInteger(5)`.
- Ye check JavaScript ki safe integer range mein whole numbers accept karta hai. `5` pass hota hai aur `5.5` fail hota hai.
- `min: 0` ki wajah se `-1` reject hota hai. Stock field missing ho to `default: 0` lagta hai.

| Schema option | Kaam |
|---|---|
| `String`, `Number`, `Boolean`, `Date` | Text, number, true/false aur date ke field types |
| `[String]`, `mongoose.Schema.Types.ObjectId` | Text array aur document ID ke types |
| `required`, `default` | Field mandatory hai ya missing value par default milega |
| `enum`, `min`, `max`, `trim` | Allowed values, number bounds aur text ki extra spaces hatana |
| `unique: true` | MongoDB unique index define karta hai. Duplicate check database mein, Mongoose validators ke bahar hota hai. |

- Unique index mein duplicate value par MongoDB error code `11000` deta hai. Day 05 mein email ke saath use karenge. [Mongoose validation reference](https://mongoosejs.com/docs/validation.html#the-unique-option-is-not-a-validator)

## Query quick reference

| Query | Result |
|---|---|
| `await Book.find({ category: "programming" })` | Matching books ki array |
| `await Book.findOne({ title: "JavaScript Basics" })` | Pehli matching book ya `null` |
| `await Book.findById(id)` | ID se book ya `null` |
| `await Book.create(bookInput)` | Naya saved document |
| `await Book.findByIdAndUpdate(id, { $set: { stock: 5 } }, options)` | Matched document update karta hai |
| `await Book.findByIdAndDelete(id)` | Deleted book ya `null` |
| `await Book.countDocuments({ category: "programming" })` | Matching documents ki count |

- Query chain example `await Book.find().select("title price").sort({ price: 1 }).skip(10).limit(10)`. `select` fields chunata hai, `sort` order set karta hai, aur `skip` aur `limit` result window set karte hain.
- Update mein `returnDocument: "after"` updated document return karta hai. `runValidators: true` update kiye gaye fields par supported schema validators chalata hai. [Mongoose model reference](https://mongoosejs.com/docs/api/model.html#Model.findByIdAndUpdate())

## MongoDB CRUD

- `server.js` ke imports replace karein. `const books = []` delete karein. JSON parser, Day 01 routes aur aakhri 404 handler rakhein.

```javascript
import "dotenv/config";
import express from "express";
import mongoose from "mongoose";
import Book from "./book.model.js";
```

- Paanch Book route handlers ko neeche wale block se replace karein. `getBookFields()` save hone wale fields choose karta hai aur Mongoose unki values check karta hai.
- `app.param()` MongoDB ID check karta hai. Invalid format par `400`, valid ID ki book missing ho to `404` milega.

```javascript
const categories = ["programming", "fiction", "business"];
const bookFields = ["title", "author", "description", "price", "category", "stock"];

function getBookFields(body = {}) {
  const fields = {};
  for (const field of bookFields) {
    if (body[field] !== undefined) fields[field] = body[field];
  }
  return fields;
}

app.param("id", (req, res, next, id) => {
  if (!mongoose.isObjectIdOrHexString(id)) {
    return res.status(400).json({ message: "Invalid book ID" });
  }
  next();
});

app.post("/api/books", async (req, res) => {
  const fields = getBookFields(req.body);
  const book = await Book.create(fields);
  res.status(201).json({ data: book });
});

app.get("/api/books", async (req, res) => {
  const { category } = req.query;
  if (category !== undefined && !categories.includes(category)) {
    return res.status(400).json({ message: "Invalid category" });
  }

  const filter = category === undefined ? {} : { category };
  res.json({ data: await Book.find(filter) });
});

app.get("/api/books/:id", async (req, res) => {
  const book = await Book.findById(req.params.id);
  if (!book) return res.status(404).json({ message: "Book not found" });
  res.json({ data: book });
});

app.patch("/api/books/:id", async (req, res) => {
  const fields = getBookFields(req.body);
  if (Object.keys(fields).length === 0) {
    return res.status(400).json({ message: "Send at least one book field" });
  }

  const book = await Book.findByIdAndUpdate(
    req.params.id,
    { $set: fields },
    { returnDocument: "after", runValidators: true },
  );
  if (!book) return res.status(404).json({ message: "Book not found" });
  res.json({ data: book });
});

app.delete("/api/books/:id", async (req, res) => {
  const book = await Book.findByIdAndDelete(req.params.id);
  if (!book) return res.status(404).json({ message: "Book not found" });
  res.status(204).end();
});
```

- 404 handler ke baad ye error handler add karein. Express 5 rejected async handlers ko is middleware tak bhejta hai. [Express error handling](https://expressjs.com/en/guide/error-handling/)

```javascript
app.use((error, req, res, next) => {
  if (res.headersSent) return next(error);
  if (error.name === "ValidationError") {
    return res.status(400).json({ message: "Invalid book data" });
  }
  if (error.expose && error.status >= 400 && error.status < 500) {
    return res.status(error.status).json({ message: "Invalid request body" });
  }
  res.status(500).json({ message: "Internal server error" });
});
```

- Purane `app.listen()` block ko isse replace karein. MongoDB connect hone par hi server start hoga.

```javascript
try {
  if (!process.env.MONGO_URI) throw new Error("MONGO_URI is required");
  await mongoose.connect(process.env.MONGO_URI);
  app.listen(port, "127.0.0.1", () => {
    console.log(`API running at http://127.0.0.1:${port}`);
  });
} catch (error) {
  console.error("Startup failed:", error.name);
  process.exit(1);
}
```

- Day 02 request se book create karein aur naya `data._id` copy karein. Restart ke baad usi ID ko GET karke persistence check karein.
