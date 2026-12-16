# Day 05 — Authentication and Authorization

## Identity aur permissions

- Authentication check karta hai ki user kaun hai. Login password verify karta hai aur protected requests JWT se identity verify karti hain.
- Authorization check karta hai ki authenticated user kya kar sakta hai. Yahaan permission user ke role se decide hoti hai.
- Password database mein save karne se pehle bcrypt se hash karein. `bcrypt.hash()` salted hash banata hai aur `bcrypt.compare()` login password ko stored hash se verify karta hai.
- JWT ka full form JSON Web Token hai. Header signing algorithm batata hai, payload claims rakhta hai aur signature token mein changes detect karta hai.
- Signed JWT ka payload default mein readable hota hai. Passwords aur secrets server par rakhein. `jwt.sign()` token issue karta hai aur `jwt.verify()` signature aur expiration check karta hai. [jsonwebtoken reference](https://github.com/auth0/node-jsonwebtoken#usage)

```bash
npm install bcrypt jsonwebtoken
node --input-type=module -e 'import { randomBytes } from "node:crypto"; console.log(randomBytes(32).toString("hex"));'
```

- Generated value `.env` ke `JWT_SECRET` mein paste karein. `.env.example` mein sirf `JWT_SECRET=` add karein. App aur token verification dono same secret use karte hain.

## User aur registration input

### `src/models/user.model.js`

```javascript
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
    name: { type: String, required: true, trim: true },
    email: { type: String, required: true, trim: true, lowercase: true, unique: true },
    password: { type: String, required: true, select: false },
    role: { type: String, enum: ["user", "admin", "team"], default: "user" },
  },
  { timestamps: true },
);

export default mongoose.model("User", userSchema);
```

### `src/validators/auth.validator.js`

```javascript
import { Buffer } from "node:buffer";
import { z } from "zod";

const email = z.string().trim().toLowerCase().max(254).pipe(z.email());
const password = z.string().min(8).refine(
  (value) => Buffer.byteLength(value, "utf8") <= 72,
  { message: "Password must be at most 72 bytes" },
);

export const registerSchema = z.strictObject({
  name: z.string().trim().min(1).max(100),
  email,
  password,
});

export const loginSchema = z.strictObject({ email, password });
```

- Bcrypt input ke pehle 72 bytes use karta hai. Byte length check se long passwords silently truncate hone se bach jaate hain. [bcrypt reference](https://github.com/kelektiv/node.bcrypt.js#security-issues-and-concerns)
- Register schema sirf `name`, `email` aur `password` accept karti hai. Model naye accounts par default role `user` lagata hai.

## Register aur login

### `src/controllers/auth.controller.js`

```javascript
import bcrypt from "bcrypt";
import jwt from "jsonwebtoken";
import User from "../models/user.model.js";
import { createApiError } from "../utils/api-error.js";

function publicUser({ _id, name, email, role }) {
  return { _id, name, email, role };
}

export async function register(req, res) {
  const { name, email, password } = res.locals.body;
  const existingUser = await User.findOne({ email }).select("_id");
  if (existingUser) throw createApiError(409, "Email already registered");

  const hash = await bcrypt.hash(password, 12);
  const user = await User.create({ name, email, password: hash });
  res.status(201).json({ data: publicUser(user) });
}

export async function login(req, res) {
  const { email, password } = res.locals.body;
  const user = await User.findOne({ email }).select("+password");
  if (!user || !(await bcrypt.compare(password, user.password))) {
    throw createApiError(401, "Invalid email or password");
  }

  const token = jwt.sign({}, process.env.JWT_SECRET, {
    algorithm: "HS256",
    subject: user.id,
    expiresIn: "1h",
  });
  res.json({ data: { token, user: publicUser(user) } });
}
```

- Register par existence check fast feedback deta hai. Saath aayi duplicate requests ko unique index rokta hai aur error middleware `409` bhejti hai.
- Login hash ko explicitly select karta hai. Response sirf safe user fields aur 1-hour token deta hai. `sub` claim user ID hai.

### `src/routes/auth.routes.js`

```javascript
import express from "express";
import { register, login } from "../controllers/auth.controller.js";
import { validate } from "../middlewares/validate.middleware.js";
import { loginSchema, registerSchema } from "../validators/auth.validator.js";

const router = express.Router();

router.post("/register", validate(registerSchema), register);
router.post("/login", validate(loginSchema), login);

export default router;
```

- `src/app.js` ke imports mein auth router add karein.

```javascript
import authRouter from "./routes/auth.routes.js";
```

- Mount line ko Book router aur catch-all 404 se pehle rakhein.

```javascript
app.use("/api/auth", authRouter);
```

- `server.js` mein ye imports add karein.

```javascript
import { Buffer } from "node:buffer";
import User from "./src/models/user.model.js";
```

- Existing `try` block se pehle secret check add karein.

```javascript
if (!process.env.JWT_SECRET || Buffer.byteLength(process.env.JWT_SECRET, "utf8") < 32) {
  console.error("Set a strong JWT_SECRET in .env");
  process.exit(1);
}
```

- Existing `try` block mein connection ke turant baad `await User.init()` add karein. Ye email index ready hone ka wait karta hai.

```javascript
await connectDB();
await User.init();
```

## Bearer token aur role checks

```http
Authorization: Bearer <token>
```

### `src/middlewares/auth.middleware.js`

```javascript
import jwt from "jsonwebtoken";
import mongoose from "mongoose";
import User from "../models/user.model.js";
import { createApiError } from "../utils/api-error.js";

function rejectToken(res) {
  res.set("WWW-Authenticate", "Bearer");
  return res.status(401).json({ message: "Valid Bearer token required" });
}

export async function authenticate(req, res, next) {
  const header = req.headers.authorization ?? "";
  const token = /^Bearer ([^\s]+)$/i.exec(header)?.[1];
  if (!token) return rejectToken(res);

  let payload;
  try {
    payload = jwt.verify(token, process.env.JWT_SECRET, { algorithms: ["HS256"] });
  } catch {
    return rejectToken(res);
  }
  if (!mongoose.isObjectIdOrHexString(payload?.sub)) return rejectToken(res);

  const user = await User.findById(payload.sub).select("name email role");
  if (!user) return rejectToken(res);

  req.user = user;
  next();
}

export function authorize(...roles) {
  return (req, res, next) => {
    if (!req.user) return rejectToken(res);
    if (!roles.includes(req.user.role)) {
      return next(createApiError(403, "Insufficient permissions"));
    }
    next();
  };
}
```

- Invalid, expired ya missing token par `401` milta hai. Valid user ki permission missing ho to `403` milta hai. Har protected request current user role database se leti hai.

| Action | User | Team | Admin |
|---|---|---|---|
| View Books | Yes | Yes | Yes |
| Create Books | No | Yes | Yes |
| Update Books | No | Yes | Yes |
| Delete Books | No | No | Yes |

- `src/routes/book.routes.js` mein middleware import add karein aur paanch route registrations ko replace karein. `router.use(authenticate)` ko routes se pehle rakhein. Existing `router.param("id", ...)` handler rakhein.

```javascript
import { authenticate, authorize } from "../middlewares/auth.middleware.js";
```

```javascript
router.use(authenticate);
router.get("/", validate(bookListQuery, "query"), getBooks);
router.post("/", authorize("admin", "team"), validate(createBookSchema), createBook);
router.get("/:id", getBook);
router.patch("/:id", authorize("admin", "team"), validate(updateBookSchema), updateBook);
router.delete("/:id", authorize("admin"), deleteBook);
```

## Protected API test

- Postman ya Thunder Client mein `POST /api/auth/register` par JSON `name`, `email` aur apna local test `password` bhejein. Response `201` aur role `user` check karein. Body mein `role` bhejne par `400` check karein.
- `POST /api/auth/login` par wahi email aur password bhejein. `data.token` copy karein aur Book request ke Authorization tab mein type Bearer Token select karke paste karein.
- Token ke bina list par `401`, valid user token ke saath list par `200`, aur user token ke saath create par `403` check karein.
- Team aur admin test ke liye alag accounts register karein. Apne development database mein Compass se `users` collection ke test accounts ki `role` value trusted operator ke taur par update karein. Team se create aur update check karein, phir admin se delete.
- Hosted API ke liye HTTPS use karein. Tokens aur passwords ko logs ya shared request exports mein na rakhein.
