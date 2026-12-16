# Day 07 — Redis and Caching

- Ye optional advanced day hai. Day 06 ki API ready rakhein, phir Book listing ko Redis cache se extend karein.

## Cache aur Redis

- Cache frequently used data ki temporary copy rakhta hai. Same listing query dobara aaye to har baar MongoDB query chalane ki zaroorat kam hoti hai.
- TTL ka full form Time To Live hai. Redis TTL ke baad key expire kar deta hai.
- Redis in-memory key-value store hai. Keys se values jaldi read hoti hain. Common uses API caching, temporary data, OTP storage aur rate limiting hain. Yahaan sirf Book list cache karenge.

## Docker fundamentals aur Linux setup

- Docker app aur dependencies ko container mein run karta hai. Image package hoti hai aur container us image ka running ya stopped instance hota hai.
- Volume container ke bahar data store karta hai. Temporary Redis cache ke liye is example mein volume optional hai.
- Port mapping host port ko container port se jodti hai. `127.0.0.1:6379:6379` Redis port ko local machine tak bind karta hai.
- Apni distribution ki official Docker Engine install guide follow karein. Phir `docker version` se client aur engine check karein. [Debian installation](https://docs.docker.com/engine/install/debian/) · [Ubuntu installation](https://docs.docker.com/engine/install/ubuntu/)

```bash
docker pull redis
docker run -d --name redis-server -p 127.0.0.1:6379:6379 redis
docker exec -it redis-server redis-cli
```

- `pull` official image download karta hai. `run -d` named container background mein start karta hai. `exec -it` running container mein interactive Redis CLI kholta hai. [Official Redis image](https://hub.docker.com/_/redis)

| Docker command | Kaam |
|---|---|
| `docker images` | Local images dekhein |
| `docker ps` / `docker ps -a` | Running containers / sab containers dekhein |
| `docker start redis-server` | Stopped container start karein |
| `docker stop redis-server` | Running container stop karein |
| `docker restart redis-server` | Container restart karein |
| `docker logs redis-server` | Container logs dekhein |
| `docker exec -it redis-server redis-cli` | Redis CLI kholein |
| `docker rm redis-server` | Stopped container remove karein |
| `docker rmi redis` | Image remove karein |

- Normal removal ke liye pehle container stop karein. Image remove karne se pehle us image par dependent containers remove karein.

## Redis CLI quick reference

| Command | Kaam |
|---|---|
| `PING` | Connection check, expected result `PONG` |
| `SET demo:book-count 3` | Key par value save karein |
| `GET demo:book-count` | Stored value read karein |
| `EXISTS demo:book-count` | Key hai to `1`, warna `0` |
| `EXPIRE demo:book-count 60` | Bachi hui life 60 seconds set karein |
| `TTL demo:book-count` | Bache seconds dekhein. `-1` ka matlab expiry set nahi, `-2` ka matlab key missing |
| `SCAN 0 MATCH demo:* COUNT 10` | Keys ki ek batch dekhein. Agli batch ke liye returned cursor use karein jab tak `0` mile |
| `DEL demo:book-count` | Key delete karein |

## Redis client

```bash
npm install redis@5
```

- `.env` aur `.env.example` mein `REDIS_URL=redis://localhost:6379` add karein.

### `src/config/redis.js`

```javascript
import { createClient } from "redis";

export let redisClient = null;

export async function connectRedis() {
  if (!process.env.REDIS_URL) return;

  try {
    const client = createClient({
      url: process.env.REDIS_URL,
      disableOfflineQueue: true,
      socket: { connectTimeout: 1000 },
    });
    client.on("error", (error) => console.warn("Redis error:", error.name));
    redisClient = client;
    await client.connect();
  } catch (error) {
    console.warn("Redis connection failed:", error.name);
  }
}
```

- `createClient()` config set karta hai. `client.connect()` connection kholta hai. Node Redis reconnect try karta hai. `disableOfflineQueue` se disconnected client cache commands ko wait queue mein nahi rakhta. [Node Redis client configuration](https://github.com/redis/node-redis/blob/redis%405.11.0/docs/client-configuration.md)
- `server.js` ke imports mein `connectRedis` add karein. `User.init()` ke baad aur `app.listen()` se pehle `void connectRedis();` call karein. API start karne ke liye Redis connection ka wait nahi chahiye.

```javascript
import { connectRedis } from "./src/config/redis.js";
```

| Connected client example | Kaam |
|---|---|
| `await client.set("demo:book-count", "3")` | Value save karein |
| `await client.get("demo:book-count")` | String ya missing key par `null` milega |
| `await client.del("demo:book-count")` | Key delete karein |
| `await client.setEx("demo:book-count", 60, "3")` | Value aur 60-second TTL ek command mein set karein |

- `setEx()` purana command hai. Cache implementation mein `set()` ke saath `EX` option se value aur TTL ek saath set karein. [Redis SETEX reference](https://redis.io/docs/latest/commands/setex/)

## Cache-aside flow

```text
GET /api/books --> Authenticate --> Validate query --> Check Redis
                                                          |
                           Hit  --> Return cached listing <+
                                                          |
                           Miss --> Query MongoDB --> Save listing with TTL
                                                              |
                                                              v
                                                       Return listing
```

- Cache check se pehle authentication aur query validation hoti hai. Book listing sab allowed roles ke liye same hai, isliye shared cache mein sirf book data aur pagination metadata save karte hain.
- Cache key validated query values ka hash aur current listing version use karti hai. Param order badalne par same validated values ke liye same key milti hai.
- Book create, update ya delete successful ho to version change karein. Isse saare cached list variants nayi keys use karte hain. Purani keys 60 seconds mein expire hoti hain. Write ke waqt Redis down ho tab bhi version change hota hai.
- Ye version ek API process mein rakha hai. In-flight request purani key par likhe to nayi requests us key ko use nahi karti. MongoDB ko seedha edit karein to cached result TTL tak reh sakta hai.

### `src/services/book-cache.service.js`

```javascript
import { createHash, randomUUID } from "node:crypto";
import { redisClient } from "../config/redis.js";

const ttlSeconds = 60;
let listingVersion = randomUUID();

export function getBookListCacheKey(query) {
  const { search, category, minPrice, maxPrice, page, limit, sortBy, order } = query;
  const searchOptions = [search, category, minPrice, maxPrice, page, limit, sortBy, order];
  const hash = createHash("sha256").update(JSON.stringify(searchOptions)).digest("hex");
  return `books:list:${listingVersion}:${hash}`;
}

export function invalidateBookLists() {
  listingVersion = randomUUID();
}

export async function readBookListCache(key) {
  if (!redisClient?.isReady) return null;

  try {
    const value = await redisClient.get(key);
    return value === null ? null : JSON.parse(value);
  } catch {
    return null;
  }
}

export async function writeBookListCache(key, payload) {
  if (!redisClient?.isReady) return;

  try {
    await redisClient.set(key, JSON.stringify(payload), {
      expiration: { type: "EX", value: ttlSeconds },
    });
  } catch (error) {
    console.warn("Book cache write failed:", error.name);
  }
}
```

### `src/controllers/book.controller.js`

- Cache service import karein. `getBooks()` ki shuruaat mein validated query se key banayein aur hit par response bhej dein.

```javascript
import {
  getBookListCacheKey,
  invalidateBookLists,
  readBookListCache,
  writeBookListCache,
} from "../services/book-cache.service.js";
```

```javascript
const cacheKey = getBookListCacheKey(res.locals.query);
const cached = await readBookListCache(cacheKey);
if (cached !== null) return res.json(cached);
```

- Cache miss ya cache read failure par Day 06 ki MongoDB queries chalti hain. `getBooks()` ke aakhri response block ko is block se replace karein.

```javascript
const payload = {
  data: books,
  pagination: {
    currentPage: page,
    totalPages: Math.ceil(totalRecords / limit),
    totalRecords,
    limit,
  },
};
await writeBookListCache(cacheKey, payload);
res.json(payload);
```

- `createBook()`, `updateBook()` aur `deleteBook()` mein DB operation successful hone aur existing 404 checks ke baad, response se pehle ye line add karein.

```javascript
invalidateBookLists();
```

## Cache test

- Valid token se same GET listing do baar bhejein. Redis CLI mein `SCAN 0 MATCH books:list:* COUNT 100` se key dekhein aur `TTL` check karein. Cache hit par TTL reset nahi hoti.
- Do alag listing queries cache karein. Book create, update ya delete karein aur queries dobara bhejein. Response current MongoDB data dikhayega aur Redis mein nayi version keys dikhegi.
- `docker stop redis-server` ke baad wahi GET test karein. MongoDB se valid listing milni chahiye. `docker start redis-server` ke baad app reconnect karke cache use karegi.

## Final project revision

```text
book-management-api/
├── src/
│   ├── config/
│   │   ├── db.js
│   │   └── redis.js
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   └── book.controller.js
│   ├── middlewares/
│   │   ├── auth.middleware.js
│   │   ├── error.middleware.js
│   │   └── validate.middleware.js
│   ├── models/
│   │   ├── book.model.js
│   │   └── user.model.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── book.routes.js
│   ├── services/
│   │   ├── book-cache.service.js
│   │   └── email.service.js
│   ├── utils/
│   │   └── api-error.js
│   ├── validators/
│   │   ├── auth.validator.js
│   │   └── book.validator.js
│   └── app.js
├── server.js
├── .env
├── .env.example
├── .gitignore
├── package.json
└── package-lock.json
```

| Method aur endpoint | Access | Result |
|---|---|---|
| `GET /` | Public | API naam as text |
| `GET /api/health` | Public | Health JSON |
| `POST /api/auth/register` | Public | User create aur welcome email attempt |
| `POST /api/auth/login` | Public | JWT aur safe user data |
| `GET /api/books` | User, team, admin | Cached list, search, filters, sorting aur pages |
| `GET /api/books/:id` | User, team, admin | Single book |
| `POST /api/books` | Team, admin | Create book |
| `PATCH /api/books/:id` | Team, admin | Update book |
| `DELETE /api/books/:id` | Admin | Delete book |

### Final `.env.example`

```dotenv
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/book_management
JWT_SECRET=
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM=
REDIS_URL=redis://localhost:6379
```

- `PORT` app ka port hai, `MONGO_URI` database URL hai aur `JWT_SECRET` token signing secret hai. Redis optional hai. SMTP values welcome email bhejne ke liye chahiye.
- Project root mein MongoDB, JWT aur optional services ki settings `.env` mein set karein. Local Redis container stopped ho to `docker start redis-server` use karein.

```bash
npm install express@5 mongoose@9 dotenv zod@4 bcrypt jsonwebtoken nodemailer redis@5
npm install -D nodemon
npm run dev
```

- Dependencies aur scripts pehle se `package.json` mein hain to `npm ci` se lockfile wali versions install karein. Normal run ke liye `npm start` use karein.
- Quick revision mein ek Book request trace karein. Express route method aur path match karti hai, middleware token aur input check karti hai, controller Mongoose query chalata hai, aur status ke saath JSON return hota hai. Listing par Redis hit query ka kaam bacha sakta hai.
