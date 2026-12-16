# Day 06 — Advanced API Features

## Nodemailer aur SMTP

- Nodemailer Node.js se email bhejne ki library hai. SMTP mail server ko message deliver karne ka protocol hai.
- SMTP host server ka address hai, port connection ka endpoint hai, aur username/password provider ke credentials hain.
- Transporter ek reusable mail client hai. `createTransport()` config leta hai aur `sendMail()` message bhejta hai.
- Common use cases welcome email, order confirmation, OTP aur password reset hain. Yahaan registration par sirf welcome email implement karenge.

```bash
npm install nodemailer
```

- Ye keys `.env.example` mein add karein. Development mein test SMTP inbox ke credentials apni local `.env` mein bharein.

```dotenv
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM=
```

### `src/services/email.service.js`

```javascript
import nodemailer from "nodemailer";

let transporter;

export async function sendWelcomeEmail({ email, name }) {
  const { SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS, SMTP_FROM } = process.env;
  const port = Number(SMTP_PORT || 587);

  if (!SMTP_HOST || !SMTP_USER || !SMTP_PASS || !SMTP_FROM) {
    throw new Error("SMTP settings are missing");
  }
  if (port !== 465 && port !== 587) {
    throw new Error("Use SMTP port 465 or 587");
  }

  transporter ??= nodemailer.createTransport({
    host: SMTP_HOST,
    port,
    secure: port === 465,
    requireTLS: port === 587,
    auth: { user: SMTP_USER, pass: SMTP_PASS },
    connectionTimeout: 5000,
    greetingTimeout: 5000,
    socketTimeout: 10000,
  });

  await transporter.sendMail({
    from: SMTP_FROM,
    to: email,
    subject: "Welcome to Book Management",
    text: `Hi ${name}, welcome to Book Management!`,
  });
}
```

- Port `465` par TLS connection shuru se use hota hai. Port `587` par is config mein STARTTLS required hai. `SMTP_FROM` mein provider se approved sender address dein. [Nodemailer SMTP guide](https://nodemailer.com/smtp)
- Auth controller ke imports mein ye line add karein. `register()` mein user create hone ke baad aur `201` response se pehle `try/catch` add karein. Email fail hone par saved registration successful rehti hai.

```javascript
import { sendWelcomeEmail } from "../services/email.service.js";
```

```javascript
try {
  await sendWelcomeEmail(user);
} catch (error) {
  console.warn("Welcome email failed:", error.name);
}
```

## Listing query parameters

| Query example | Kaam |
|---|---|
| `?page=2&limit=10` | Dusri page ki 10 books |
| `?search=javascript` | Title ya author mein case-insensitive text match |
| `?category=programming` | Sirf programming books |
| `?minPrice=100&maxPrice=1000` | Dono bounds include karke price range |
| `?sortBy=price&order=asc` | Price low se high |
| `?sortBy=createdAt&order=desc` | Nayi books pehle |

- Pagination se client ko manageable batches milte hain. `skip = (page - 1) * limit` pehli matching entries skip karta hai aur `limit` page size set karta hai.
- Query values URL se strings aati hain. Pehle digits ya decimal format check karein, phir number mein convert karke range check karein. `limit` max 100 aur `page` max 100,000 hai.
- Category aur sort fields allowlists se aate hain. `minPrice` kabhi `maxPrice` se bada nahi ho sakta.

### `src/validators/book.validator.js`

- Sirf purana `bookListQuery` export replace karein. Upar existing `category` schema reuse ho raha hai.

```javascript
const positiveInteger = (max) => z.string().regex(/^\d+$/)
  .transform(Number).pipe(z.int().min(1).max(max));

const queryPrice = z.string().regex(/^\d+(?:\.\d+)?$/)
  .transform(Number).pipe(z.number().min(0).max(10_000_000));

export const bookListQuery = z.strictObject({
  search: z.string().trim().min(1).max(100).optional(),
  category: category.optional(),
  minPrice: queryPrice.optional(),
  maxPrice: queryPrice.optional(),
  page: positiveInteger(100_000).default(1),
  limit: positiveInteger(100).default(10),
  sortBy: z.enum(["createdAt", "price", "title"]).default("createdAt"),
  order: z.enum(["asc", "desc"]).default("desc"),
}).refine(
  ({ minPrice, maxPrice }) =>
    minPrice === undefined || maxPrice === undefined || minPrice <= maxPrice,
  { path: ["maxPrice"], message: "maxPrice must be at least minPrice" },
);
```

## Search, filter, sort aur pagination ek endpoint par

- MongoDB `$regex` text match karta hai. `$options: "i"` case ignore karta hai. `$or` mein title ya author mein se koi ek match kaafi hai. Regex special characters escape karein taaki `C++` jaise terms literal text ki tarah match hon. [MongoDB regex reference](https://www.mongodb.com/docs/manual/reference/operator/query/regex/)
- `$gte` minimum aur `$lte` maximum include karta hai. Category, price aur search conditions ek hi MongoDB filter mein combine hoti hain.
- `.countDocuments(filter)` sab matching books count karta hai. `Math.ceil(totalRecords / limit)` total pages deta hai. Sort values tie hon to `_id` consistent order deta hai.

### `src/controllers/book.controller.js`

- Purani `getBooks()` ko is block se replace karein. Route pehle se `bookListQuery` validate karta hai.

```javascript
function escapeRegex(text) {
  return text.replace(/[.*+?^$(){}|[\]\\]/g, "\\$&");
}

export async function getBooks(req, res) {
  const { search, category, minPrice, maxPrice, page, limit, sortBy, order } =
    res.locals.query;
  const filter = {};

  if (category !== undefined) filter.category = category;

  if (minPrice !== undefined || maxPrice !== undefined) {
    filter.price = {};
    if (minPrice !== undefined) filter.price.$gte = minPrice;
    if (maxPrice !== undefined) filter.price.$lte = maxPrice;
  }

  if (search !== undefined) {
    const match = { $regex: escapeRegex(search), $options: "i" };
    filter.$or = [{ title: match }, { author: match }];
  }

  const direction = order === "asc" ? 1 : -1;
  const skip = (page - 1) * limit;
  const [books, totalRecords] = await Promise.all([
    Book.find(filter).sort({ [sortBy]: direction, _id: direction }).skip(skip).limit(limit).lean(),
    Book.countDocuments(filter),
  ]);

  res.json({
    data: books,
    pagination: {
      currentPage: page,
      totalPages: Math.ceil(totalRecords / limit),
      totalRecords,
      limit,
    },
  });
}
```

## Test karein

- Authenticated GET request mein filters combine karein aur response ke `data` aur `pagination` verify karein.

```text
GET /api/books?search=javascript&category=programming&page=1&limit=10&sortBy=price&order=asc
```

- `?page=0`, `?limit=101`, `?minPrice=abc`, `?minPrice=500&maxPrice=100` aur `?sortBy=password` par `400` check karein.
- `C++` test karne ke liye Params tab mein term enter karein ya `?search=C%2B%2B` use karein.
- Naya test user register karein aur test SMTP inbox mein welcome email dekhein. SMTP config missing ho to registration `201` rehti hai aur failure terminal mein log hoti hai.
