# Integrating MongoDB
> Part of **API and Backend** (GeeksforGeeks Next.js tutorial, section 7). Notes are in my own words.

**MongoDB** is a database that stores **documents**, which look like JSON objects. A Next.js app talks to it only from **server code**.

> **The rule:** keep the address in `.env.local`, share **one** client in the whole app, and never use it in a Client Component.

| MongoDB word | Like in SQL | Example |
|---|---|---|
| Database | Database | `library` |
| Collection | Table | `books` |
| Document | Row | `{ title: "Desert Rain", year: 2021 }` |
| `_id` | Primary key | `ObjectId("...")`, made for you |

## Step 1: install and set the address

```bash
npm install mongodb
```

```bash
# .env.local
MONGODB_URI=mongodb://127.0.0.1:27017
MONGODB_DB=library
```

For a database in the cloud (MongoDB Atlas), copy the address from its website. It looks like `mongodb+srv://USER:PASSWORD@CLUSTER.mongodb.net`. Never write it in code and never give it a `NEXT_PUBLIC_` name: see [Environment Variables](../08-authentication-and-security/03-environment-variables.md).

## Step 2: one shared connection

```js
// src/lib/mongodb.js
import "server-only"; // build error if a Client Component imports this file
import { MongoClient } from "mongodb";

export function getDb() {
  if (!globalThis.mongoClient) {
    const uri = process.env.MONGODB_URI;
    if (!uri) throw new Error("MONGODB_URI is missing in .env.local");
    globalThis.mongoClient = new MongoClient(uri);
  }
  return globalThis.mongoClient.db(process.env.MONGODB_DB);
}
```

**Why `globalThis`?** Opening a connection is slow. In development, Next.js reloads your files after every save. A normal variable would be reset, and each save would open new connections until the database refuses more. `globalThis` survives the reload.

You do not call `connect()`: the client connects at the first query. It also manages a **pool** (several open connections) for you.

## Step 3: the queries in one file

```js
// src/lib/books.js
import "server-only";
import { ObjectId } from "mongodb";
import { getDb } from "@/lib/mongodb";

const books = () => getDb().collection("books");

// _id is an ObjectId, not text: turn it into text before it leaves the server
const toBook = ({ _id, title, year }) => ({ id: _id.toString(), title, year });

export async function listBooks() {
  const docs = await books().find().sort({ year: -1 }).limit(50).toArray();
  return docs.map(toBook);
}

export async function createBook({ title, year }) {
  const { insertedId } = await books().insertOne({ title, year });
  return { id: insertedId.toString(), title, year };
}

export async function findBook(id) {
  if (!ObjectId.isValid(id)) return null;
  const doc = await books().findOne({ _id: new ObjectId(id) });
  return doc && toBook(doc);
}

export async function deleteBook(id) {
  if (!ObjectId.isValid(id)) return false;
  const { deletedCount } = await books().deleteOne({ _id: new ObjectId(id) });
  return deletedCount === 1;
}
```

## Step 4: the API

```js
// src/app/api/books/route.js
import { connection } from "next/server";
import { listBooks, createBook } from "@/lib/books";

export async function GET() {
  await connection(); // ask the database per request, not during the build
  return Response.json({ books: await listBooks() });
}

export async function POST(request) {
  const body = await request.json().catch(() => null);
  const title = typeof body?.title === "string" ? body.title.trim() : "";
  if (!title || !Number.isInteger(body.year)) {
    return Response.json({ error: "Send a title and a whole year" }, { status: 422 });
  }
  const book = await createBook({ title, year: body.year });
  return Response.json({ book }, { status: 201 });
}
```

```js
// src/app/api/books/[id]/route.js
import { findBook, deleteBook } from "@/lib/books";

export async function GET(request, { params }) {
  const { id } = await params;
  const book = await findBook(id);
  if (!book) return Response.json({ error: "Book not found" }, { status: 404 });
  return Response.json({ book });
}

export async function DELETE(request, { params }) {
  const { id } = await params;
  if (!(await deleteBook(id))) {
    return Response.json({ error: "Book not found" }, { status: 404 });
  }
  return new Response(null, { status: 204 });
}
```

Real answers (your ids will be different):

```bash
curl -i -X POST http://localhost:3000/api/books \
  -H "Content-Type: application/json" -d '{"title":"Desert Rain","year":2021}'
# HTTP/1.1 201 Created
# {"book":{"id":"6b2cf8725635b20481964533","title":"Desert Rain","year":2021}}

curl -i -X POST http://localhost:3000/api/books \
  -H "Content-Type: application/json" -d '{"title":"No year"}'
# HTTP/1.1 422 Unprocessable Entity
# {"error":"Send a title and a whole year"}

curl http://localhost:3000/api/books/6b2cf8725635b20481964533
# {"book":{"id":"6b2cf8725635b20481964533","title":"Desert Rain","year":2021}}

curl -i http://localhost:3000/api/books/abc
# HTTP/1.1 404 Not Found
# {"error":"Book not found"}

curl -i -X DELETE http://localhost:3000/api/books/6b2cf8725635b20481964533
# HTTP/1.1 204 No Content
```

## Step 5: show the books on a page
A Server Component calls `listBooks()` **directly**. It does not need the API.

```js
// src/app/books/page.js
import { Suspense } from "react";
import { connection } from "next/server";
import { listBooks } from "@/lib/books";

async function BookList() {
  await connection();
  const books = await listBooks();
  if (books.length === 0) return <p>No books yet.</p>;
  return (
    <ul>
      {books.map((b) => (
        <li key={b.id}>{b.title} ({b.year})</li>
      ))}
    </ul>
  );
}

export default function BooksPage() {
  return (
    <main>
      <h1>Books</h1>
      <Suspense fallback={<p>Loading books...</p>}>
        <BookList />
      </Suspense>
    </main>
  );
}
```

The heading shows at once, and the list follows when the database answers. `connection()` keeps the build from asking the database: the build machine often can't reach it. If the list rarely changes, you can cache it instead: see [Caching](../09-performance-and-seo/07-caching.md).

## The common queries

| Task | Code |
|---|---|
| Find many | `books.find({ year: { $gte: 2020 } }).toArray()` |
| Find one | `books.findOne({ title: "Desert Rain" })` |
| Add | `books.insertOne({ title, year })` |
| Change some fields | `books.updateOne({ _id }, { $set: { year: 2022 } })` |
| Delete | `books.deleteOne({ _id })` |
| Fast search, no doubles | `books.createIndex({ title: 1 }, { unique: true })` |

Without `$set`, `updateOne` throws an error. To replace the whole document, use `replaceOne`.

## Driver or Mongoose?
The `mongodb` package is the **official driver**. **Mongoose** is a library on top of it. You describe the shape of a document once (a **schema**), and it checks every save.

| | `mongodb` driver | Mongoose |
|---|---|---|
| Fixed shape and checks | You write them | Built in |
| Setup | Less | A schema and a model per collection |
| Good for | Small APIs, full control | Bigger apps with many rules |

The same idea with Mongoose (`npm install mongoose`):

```js
// src/lib/mongoose.js
import "server-only";
import mongoose from "mongoose";

export async function connectMongoose() {
  globalThis.mongoosePromise ??= mongoose.connect(process.env.MONGODB_URI, {
    dbName: process.env.MONGODB_DB,
  });
  return globalThis.mongoosePromise;
}

const reviewSchema = new mongoose.Schema({
  book: { type: String, required: true },
  stars: { type: Number, required: true, min: 1, max: 5 },
});

// Reuse the model after a reload, or Mongoose says it already exists
export const Review =
  mongoose.models.Review || mongoose.model("Review", reviewSchema);
```

```js
// src/app/api/reviews/route.js
import { connectMongoose, Review } from "@/lib/mongoose";

export async function POST(request) {
  const { book, stars } = await request.json();
  await connectMongoose();
  try {
    const review = await Review.create({ book, stars });
    return Response.json({ id: review.id, book, stars }, { status: 201 });
  } catch (err) {
    if (err.name !== "ValidationError") throw err;
    return Response.json({ error: err.message }, { status: 422 });
  }
}
```

```bash
curl -i -X POST http://localhost:3000/api/reviews \
  -H "Content-Type: application/json" -d '{"book":"Second Moon","stars":9}'
# HTTP/1.1 422 Unprocessable Entity
# {"error":"Review validation failed: stars: Path `stars` (9) is more than maximum allowed value (5)."}
```

Choose **one** of the two for a project.

## Stay safe
- **Injection:** if you pass the body straight into a query, `{"email": {"$ne": null}}` matches **every** user. Check that the value is text first, as in Step 4.
- Return only the fields you need, never the whole document of a user.
- Give the database user only the rights your app needs.

## Older way
- **Next.js 14 and before:** many tutorials call the database in a `GET` handler and add `export const dynamic = "force-dynamic"`. With Cache Components that option is an error. Use `await connection()`.
- **Pages Router:** the queries were in `pages/api` or `getServerSideProps`. The `lib/mongodb.js` file stays almost the same.

## Common mistakes
- Creating `new MongoClient()` inside every handler. That opens new connections for each request.
- Calling `client.close()` at the end of a request. The next request then has to connect again.
- Searching with text: `findOne({ _id: id })` finds nothing. Use `new ObjectId(id)`.
- Calling `new ObjectId("abc")` without `ObjectId.isValid` first. It throws, and the client gets a 500.
- Passing a document with its `_id` object to a Client Component. Turn it into text first.

## Quick practice
1. Why is the client kept on `globalThis`?
2. What happens with `GET /api/books/abc` in this example?
3. Does a Server Component need `/api/books` to show the list?

<details><summary>Answers</summary>

1. Files reload in development. `globalThis` keeps one client, so connections do not pile up.
2. `ObjectId.isValid("abc")` is false, so `findBook` returns `null` and the client gets a 404.
3. No. It calls `listBooks()` directly on the server.

</details>

**One line to remember:** one shared client, queries in `src/lib`, ids turned into text, and never in the browser.

---
← [NextResponse](06-next-response.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
