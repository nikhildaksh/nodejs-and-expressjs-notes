# Day 04 — MVC, Middleware and Validation

## Separation of Concerns aur MVC

- Professional Express projects mein routing, input checks, business logic aur database access alag modules mein rakhte hain. Is separation of concerns se har change ki jagah jaldi milti hai.
- **Model** database ki shape aur queries sambhalta hai. **Controller** request ke inputs se operation chalata hai aur response bhejta hai.
- Traditional MVC ki **View** HTML render karti hai. Yahaan REST API client ko JSON deti hai, isliye hum MVC-inspired structure use karenge.

```text
book-management-api/
├── src/
│   ├── config/
│   │   └── db.js
│   ├── models/
│   │   └── book.model.js
│   ├── controllers/
│   │   └── book.controller.js
│   ├── routes/
│   │   └── book.routes.js
│   ├── middlewares/
│   │   ├── error.middleware.js
│   │   └── validate.middleware.js
│   ├── validators/
│   │   └── book.validator.js
│   ├── services/
│   ├── utils/
│   │   └── api-error.js
│   └── app.js
├── server.js
├── .env
├── .env.example
├── .gitignore
└── package.json
```

| Folder | Kaam |
|---|---|
| `src/`, `src/config/` | App code aur database connection setup |
| `src/models/`, `src/controllers/` | Database models aur HTTP request handlers |
| `src/routes/`, `src/middlewares/` | Endpoint mapping aur shared request processing |
| `src/validators/`, `src/services/` | Zod schemas aur external services, jaise Day 06 ka SMTP |
| `src/utils/` | Chhote shared functions, jaise `createApiError()` |

## Validation aur middleware

- Middleware request aane aur response jaane ke beech chalti hai. `next()` control aage bhejta hai. Response bhejne ke baad wahi handler finish karein.
- Logger custom aur application-level middleware hai. `express.json()` built-in application-level middleware hai. `validate(...)` individual route ki middleware hai.
- Pehle logger aur JSON parser lagayein, phir routes aur unke controllers. Catch-all 404 aur error handler aakhir mein rakhein. `next(error)` normal handlers skip karke error handler tak jaata hai.
- Zod HTTP input par rules lagata hai. Mongoose model database operations par schema rules lagata hai. Dono checks ki jagah alag hai.
- `z.object()` object shape define karta hai. `z.strictObject()` extra keys par error deta hai. `z.string()`, `z.number()`, `z.email()` aur `z.enum()` type aur format check karte hain. `.min()`, `.max()` aur `.optional()` field rules set karte hain. `.safeParse()` se result mein parsed data ya issues milte hain. [Zod 4 API](https://zod.dev/api)

```bash
npm install zod@4
```

## Refactor karein

- Day 03 ka `book.model.js` root se `src/models/book.model.js` mein move karein. Neeche wali files banayein aur root `server.js` replace karein.

### `src/config/db.js`

```javascript
import mongoose from "mongoose";

export async function connectDB() {
  if (!process.env.MONGO_URI) throw new Error("MONGO_URI is required");
  await mongoose.connect(process.env.MONGO_URI);
}
```

### `src/utils/api-error.js`

- `createApiError()` ek `Error` banata hai aur us par HTTP status set karta hai. `isPublic` se error middleware ko pata chalta hai ki message client ko bhej sakte hain.

```javascript
export function createApiError(status, message) {
  const error = new Error(message);
  error.status = status;
  error.isPublic = true;
  return error;
}
```

### `src/validators/book.validator.js`

```javascript
import { z } from "zod";

const category = z.enum(["programming", "fiction", "business"]);

export const createBookSchema = z.strictObject({
  title: z.string().trim().min(1),
  author: z.string().trim().min(1),
  description: z.string().trim().optional(),
  price: z.number().min(0).max(10_000_000),
  category,
  stock: z.int().min(0).optional(),
});

export const updateBookSchema = createBookSchema.partial().refine(
  (book) => Object.keys(book).length > 0,
  { message: "Send at least one field" },
);

export const bookListQuery = z.strictObject({
  category: category.optional(),
});
```

### `src/middlewares/validate.middleware.js`

```javascript
export function validate(schema, source = "body") {
  return (req, res, next) => {
    const result = schema.safeParse(req[source]);
    if (!result.success) {
      return res.status(400).json({
        message: "Validation failed",
        details: result.error.issues.map((issue) => ({
          field: issue.path.join(".") || source,
          message: issue.message,
        })),
      });
    }

    res.locals[source] = result.data;
    next();
  };
}
```

- POST mein required book fields bhejein. PATCH mein `.partial()` se har field optional hai, aur empty object reject hota hai. Controller `res.locals.body` ya `res.locals.query` se validated values lega.

### `src/controllers/book.controller.js`

```javascript
import Book from "../models/book.model.js";
import { createApiError } from "../utils/api-error.js";

export async function createBook(req, res) {
  const book = await Book.create(res.locals.body);
  res.status(201).json({ data: book });
}

export async function getBooks(req, res) {
  const { category } = res.locals.query;
  const filter = category === undefined ? {} : { category };
  const books = await Book.find(filter);
  res.json({ data: books });
}

export async function getBook(req, res) {
  const book = await Book.findById(req.params.id);
  if (!book) throw createApiError(404, "Book not found");
  res.json({ data: book });
}

export async function updateBook(req, res) {
  const book = await Book.findByIdAndUpdate(
    req.params.id,
    { $set: res.locals.body },
    { returnDocument: "after", runValidators: true },
  );
  if (!book) throw createApiError(404, "Book not found");
  res.json({ data: book });
}

export async function deleteBook(req, res) {
  const book = await Book.findByIdAndDelete(req.params.id);
  if (!book) throw createApiError(404, "Book not found");
  res.status(204).end();
}
```

### `src/routes/book.routes.js`

- `express.Router()` related routes group karta hai. `app.use("/api/books", bookRouter)` se router ka `/` path `/api/books` par milta hai.

```javascript
import express from "express";
import mongoose from "mongoose";
import {
  createBook, getBooks, getBook, updateBook, deleteBook,
} from "../controllers/book.controller.js";
import { validate } from "../middlewares/validate.middleware.js";
import { createApiError } from "../utils/api-error.js";
import {
  bookListQuery, createBookSchema, updateBookSchema,
} from "../validators/book.validator.js";

const router = express.Router();

router.param("id", (req, res, next, id) => {
  if (!mongoose.isObjectIdOrHexString(id)) {
    return next(createApiError(400, "Invalid book ID"));
  }
  next();
});

router.get("/", validate(bookListQuery, "query"), getBooks);
router.post("/", validate(createBookSchema), createBook);
router.get("/:id", getBook);
router.patch("/:id", validate(updateBookSchema), updateBook);
router.delete("/:id", deleteBook);

export default router;
```

### `src/middlewares/error.middleware.js`

- `try/catch` tab lagayein jab error ko handle karna ho, jaise startup failure. Express 5 mein async controller ke `throw` aur rejected promises automatically error middleware tak jaate hain. [Express error handling](https://expressjs.com/en/guide/error-handling/)
- Known errors ka safe message client ko bhejein. Unexpected errors ka stack trace aur internal detail server side rakhein.

```javascript
export function errorHandler(error, req, res, next) {
  if (res.headersSent) return next(error);

  if (error.isPublic === true) {
    return res.status(error.status).json({ message: error.message });
  }
  if (error.type === "entity.parse.failed") {
    return res.status(400).json({ message: "Invalid JSON" });
  }
  if (error.expose && error.status >= 400 && error.status < 500) {
    return res.status(error.status).json({ message: "Invalid request body" });
  }
  if (error.name === "ValidationError" || error.name === "CastError") {
    return res.status(400).json({ message: "Invalid request data" });
  }
  if (error.code === 11000) {
    return res.status(409).json({ message: "Resource already exists" });
  }

  console.error("Request failed:", error.name);
  res.status(500).json({ message: "Internal server error" });
}
```

### `src/app.js`

```javascript
import express from "express";
import bookRouter from "./routes/book.routes.js";
import { errorHandler } from "./middlewares/error.middleware.js";
import { createApiError } from "./utils/api-error.js";

const app = express();

app.use((req, res, next) => {
  console.log(req.method, req.path);
  next();
});
app.use(express.json());

app.get("/", (req, res) => {
  res.send("Book Management API");
});
app.get("/api/health", (req, res) => {
  res.json({ data: { status: "ok" } });
});
app.use("/api/books", bookRouter);
app.use((req, res, next) => {
  next(createApiError(404, "Route not found"));
});
app.use(errorHandler);

export default app;
```

### `server.js`

```javascript
import "dotenv/config";
import app from "./src/app.js";
import { connectDB } from "./src/config/db.js";

const port = Number(process.env.PORT ?? 3000);

try {
  await connectDB();
  app.listen(port, "127.0.0.1", () => {
    console.log(`API running at http://127.0.0.1:${port}`);
  });
} catch (error) {
  console.error("Startup failed:", error.name);
  process.exit(1);
}
```

### `.env.example`

```dotenv
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/book_management
```

- `.env.example` ko safe values ke saath share karein. Day 02 ka valid POST dobara test karein. `{"price": "499"}` aur empty PATCH body par `400`, aur unknown path par JSON `404` check karein.
