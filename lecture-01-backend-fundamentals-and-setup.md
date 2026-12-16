# Day 01 — Backend Fundamentals and Project Setup

## Backend, client aur server

- Frontend browser ya app mein user ko UI dikhata hai. Backend server par requests handle karta hai aur business rules apply karta hai.
- Backend APIs banata hai aur database mein data save aur retrieve karta hai. Isi layer mein registration, login, authentication aur permissions handle hote hain.
- Email, file uploads aur payment processing bhi backend ke common kaam hain. Is course mein Book Management REST API banayenge.
- Browser, mobile app aur Postman clients hain. Client HTTP request bhejta hai, server zarurat par database se baat karta hai aur HTTP response bhejta hai.

```text
Client --> Request --> Server --> Database
Client <-- Response <-- Server <-- Database
```

## Node.js aur Express.js

- JavaScript language hai aur Node.js uska runtime hai. Node.js browser ke bahar JavaScript chalata hai.
- Express.js Node.js par chalne wala web framework hai. Isme routes, middleware aur HTTP responses likhna aasaan hota hai.

## Project setup

- Node.js 24 LTS aur npm use karein. Version check aur project setup ke liye ye commands chalayein. [Node.js downloads](https://nodejs.org/en/download)

```bash
node -v
npm -v
mkdir book-management-api
cd book-management-api
npm init -y
npm install express@5
npm install -D nodemon
npm pkg set type=module 'scripts.start=node --env-file=.env server.js' 'scripts.dev=nodemon --exec "node --env-file=.env" server.js'
```

| Item | Kaam |
|---|---|
| `npm` | Packages install karta hai aur project scripts chalata hai. |
| `package.json` | Project metadata, package lists aur scripts rakhta hai. |
| `package-lock.json` | Exact dependency versions record karta hai. Ise Git mein commit karein. |
| `node_modules/` | Installed packages yahan aate hain. |
| `dependencies` | App chalane wale packages, jaise Express. |
| `devDependencies` | Development tools, jaise nodemon, jo file changes par app restart karta hai. |
| `"type": "module"` | `.js` files mein ES Modules ke `import` aur `export` enable karta hai. |
| `scripts` | `npm start` normal run karta hai. `npm run dev` file changes watch karta hai. |

### `.gitignore`

```gitignore
node_modules/
.env
```

### `.env`

```dotenv
PORT=3000
```

- `PORT` batata hai ki server kis port par requests lega. Node ka `--env-file` flag values ko `process.env` mein load karta hai. [Node.js CLI reference](https://nodejs.org/api/cli.html#--env-filefile)
- `.env` ko Git mein commit na karein. Aage isi file mein database aur JWT secrets aayenge.

## Pehla Express server

### `server.js`

```javascript
import express from "express";

const app = express();
const port = Number(process.env.PORT ?? 3000);

app.get("/", (req, res) => {
  res.send("Book Management API");
});

app.get("/api/health", (req, res) => {
  res.json({ data: { status: "ok" } });
});

app.listen(port, "127.0.0.1", () => {
  console.log(`API running at http://127.0.0.1:${port}`);
});
```

- `express()` app banata hai. `app.get()` URL par aane wali GET request handle karta hai.
- `app.listen()` port par server start karta hai. `127.0.0.1` isi machine ka localhost address hai.
- `npm run dev` chalayein. Browser mein `http://127.0.0.1:3000/` par text aur `http://127.0.0.1:3000/api/health` par JSON dekhein.
