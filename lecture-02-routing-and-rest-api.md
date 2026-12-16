# Day 02 — Routing and REST APIs

## Request aur response

- Request mein client HTTP method, URL, headers aur zarurat par body bhejta hai. Express ye sab `req` object par deta hai.
- Response mein server status, headers aur zarurat par data bhejta hai. Express mein `res` se response set aur send hota hai.
- `req.params.id` URL path se ID deta hai. `req.query.category` URL ke `?` ke baad se filter deta hai.
- `req.body` parsed input deta hai. `req.headers` mein `content-type` jaise headers milte hain.
- `res.send("Hello")` text bhejta hai, `res.json({ data: [] })` JSON bhejta hai, aur `res.status(201).json(...)` status ke saath JSON bhejta hai.

## Methods aur status codes

| Method | Kaam |
|---|---|
| GET | Resource read karna |
| POST | Naya resource create karna |
| PUT | Resource ki poori representation replace karna |
| PATCH | Sirf bheje gaye fields update karna |
| DELETE | Resource remove karna |

| Status | Use |
|---|---|
| 200 OK | Read ya update successful |
| 201 Created | Naya resource save hua |
| 204 No Content | Action successful, response body empty |
| 400 Bad Request | Invalid input ya malformed JSON |
| 401 Unauthorized | Login ya valid credentials chahiye |
| 403 Forbidden | User authenticated hai, permission missing hai |
| 404 Not Found | Route ya resource missing hai |
| 409 Conflict | Request existing data se conflict karti hai, jaise duplicate email |
| 500 Internal Server Error | Server mein unexpected error aaya |

## Routing aur REST conventions

- Route ek HTTP method aur path ko handler se jodti hai.
- `GET /api/books` static path hai. `GET /api/books/123` dynamic `/api/books/:id` route par match hoti hai aur `req.params.id` ki value `"123"` hogi.
- `GET /api/books?category=programming` wahi listing path use karta hai. `req.query.category` ki value `"programming"` hogi.
- Express routes registration order mein check karta hai. Agar `/api/books/search` aur `/api/books/:id` dono hon, pehle `/search` register karein, warna `search` ID ban sakta hai. Is project mein search listing ke query parameter se hoga. Catch-all 404 handler ko routes ke baad rakhein. [Express routing guide](https://expressjs.com/en/guide/routing/)
- Resource ka plural naam use karein, jaise `POST /api/books`. Method action batata hai aur status result.
- Body wali success response `{ data: ... }` rakhein aur error response `{ message: ... }`. Har request apne inputs aur zaroori credentials bhejti hai. Ye stateless API ka basic rule hai.

| Operation | Method | Endpoint |
|---|---|---|
| Create | POST | `/api/books` |
| Read All | GET | `/api/books` |
| Read Single | GET | `/api/books/:id` |
| Update | PATCH | `/api/books/:id` |
| Delete | DELETE | `/api/books/:id` |

## Array se Book CRUD

- `server.js` mein ye import upar add karein. Abhi books memory mein hain. Server restart par array reset ho jayega.

```javascript
import { randomUUID } from "node:crypto";
```

- Ye block `const app` ke baad aur Day 01 routes se pehle add karein. `express.json()` JSON text ko JavaScript value mein parse karta hai. Parser routes se pehle hona chahiye taaki handlers ko `req.body` mile.

```javascript
app.use(express.json());

const books = [];
```

- Day 01 routes ke baad aur `app.listen()` se pehle ye routes add karein.
- POST mein `req.body` se book banti hai aur `randomUUID()` uski `_id` banata hai. PATCH mein body ke fields existing book par apply hote hain.

```javascript
app.post("/api/books", (req, res) => {
  const book = { ...req.body, _id: randomUUID() };
  books.push(book);
  res.status(201).json({ data: book });
});

app.get("/api/books", (req, res) => {
  const category = req.query.category;
  if (category) {
    const matchingBooks = books.filter((book) => book.category === category);
    return res.json({ data: matchingBooks });
  }
  res.json({ data: books });
});

app.get("/api/books/:id", (req, res) => {
  const book = books.find((item) => item._id === req.params.id);
  if (!book) return res.status(404).json({ message: "Book not found" });
  res.json({ data: book });
});

app.patch("/api/books/:id", (req, res) => {
  const index = books.findIndex((book) => book._id === req.params.id);
  if (index === -1) return res.status(404).json({ message: "Book not found" });

  const book = books[index];
  const updatedBook = { ...book, ...req.body, _id: book._id };
  books[index] = updatedBook;
  res.json({ data: updatedBook });
});

app.delete("/api/books/:id", (req, res) => {
  const index = books.findIndex((book) => book._id === req.params.id);
  if (index === -1) return res.status(404).json({ message: "Book not found" });

  books.splice(index, 1);
  res.status(204).end();
});

app.use((req, res) => {
  res.status(404).json({ message: "Route not found" });
});
```

## Postman ya Thunder Client mein test karein

- Method `POST`, URL `http://127.0.0.1:3000/api/books` aur header `Content-Type: application/json` set karein. Body mein JSON select karke ye data bhejein.

```json
{
  "title": "JavaScript Basics",
  "author": "Asha Sharma",
  "description": "JavaScript ke practical examples",
  "price": 499,
  "category": "programming",
  "stock": 8
}
```

- `201` aur response mein `data._id` check karein. Single book request mein URL ke `:id` ki jagah wahi ID lagayein.
- Params tab mein `category=programming` set karke GET list test karein. PATCH mein `{"stock": 5}` bhejkar `200` aur updated stock dekhein.
- DELETE par `204` aur empty body check karein. Usi ID ke liye dobara GET par `404` milega.
