# Dynamic API Routes
> Part of **API and Backend** (GeeksforGeeks Next.js tutorial, section 7). Notes are in my own words.

A **dynamic API route** is one `route.js` that answers many URLs, because a part of the path can change.

> **The rule:** put the changing part in square brackets as a folder name (`[id]`), and read it with `await params`.

## A small example

```js
// src/lib/books.js
export const books = [
  { id: 1, title: "Clean Room", lang: "en", authorId: 10 },
  { id: 2, title: "Desert Rain", lang: "hi", authorId: 11 },
  { id: 3, title: "Second Moon", lang: "en", authorId: 10 },
];
```

```js
// src/app/api/books/[id]/route.js
import { books } from "@/lib/books";

export async function GET(request, { params }) {
  const { id } = await params; // "2", always a string
  const book = books.find((b) => b.id === Number(id));
  if (!book) {
    return Response.json({ error: "Book not found" }, { status: 404 });
  }
  return Response.json(book);
}
```

```bash
curl http://localhost:3000/api/books/2
# {"id":2,"title":"Desert Rain","lang":"hi","authorId":11}

curl -i http://localhost:3000/api/books/50
# HTTP/1.1 404 Not Found
# {"error":"Book not found"}
```

The handler gets two arguments: the `request`, and an object with `params`. `params` is a **promise**, so it needs `await`.

## The types

| Folder | Matches | `params` |
|---|---|---|
| `api/books/[id]` | `/api/books/2` | `{ id: "2" }` |
| `api/authors/[authorId]/books/[bookId]` | `/api/authors/10/books/3` | `{ authorId: "10", bookId: "3" }` |
| `api/files/[...path]` | `/api/files/a/b/c`, but not `/api/files` | `{ path: ["a", "b", "c"] }` |
| `api/docs/[[...path]]` | `/api/docs/a/b` **and** `/api/docs` | `{ path: ["a", "b"] }` or `{}` |

These are the same bracket rules as for pages: see [Dynamic Route Segments](../02-routing/04-dynamic-route-segments.md) and [Catch-all Routes](../02-routing/05-catch-all-routes.md).

### Two dynamic parts

```js
// src/app/api/authors/[authorId]/books/[bookId]/route.js
import { books } from "@/lib/books";

export async function GET(request, { params }) {
  const { authorId, bookId } = await params;
  const book = books.find(
    (b) => b.id === Number(bookId) && b.authorId === Number(authorId)
  );
  if (!book) return Response.json({ error: "Not found" }, { status: 404 });
  return Response.json(book);
}
```

```bash
curl http://localhost:3000/api/authors/10/books/3
# {"id":3,"title":"Second Moon","lang":"en","authorId":10}

curl http://localhost:3000/api/authors/11/books/3
# {"error":"Not found"}      <- book 3 belongs to author 10
```

Check **both** values. If you only look at `bookId`, `/authors/11/books/3` would show another author's book.

### Catch-all: any number of parts

```js
// src/app/api/files/[...path]/route.js
export async function GET(request, { params }) {
  const { path } = await params;
  return Response.json({ parts: path, depth: path.length });
}
```

```bash
curl http://localhost:3000/api/files/photos/2026/trip.png
# {"parts":["photos","2026","trip.png"],"depth":3}

curl -i http://localhost:3000/api/files
# HTTP/1.1 404 Not Found
```

### Optional catch-all: also the empty path

```js
// src/app/api/docs/[[...path]]/route.js
export async function GET(request, { params }) {
  const { path = [] } = await params; // missing on /api/docs
  return Response.json({ page: path.join("/") || "home" });
}
```

```bash
curl http://localhost:3000/api/docs
# {"page":"home"}
curl http://localhost:3000/api/docs/setup/mac
# {"page":"setup/mac"}
```

## Path or query?

| Use | For | Example |
|---|---|---|
| **Path** (`[id]`) | Which thing | `/api/books/2` |
| **Query** (`?lang=`) | How to filter, sort or page a list | `/api/books?lang=en&sort=title` |

The query needs no special folder:

```js
// src/app/api/books/route.js
import { books } from "@/lib/books";

export async function GET(request) {
  const lang = request.nextUrl.searchParams.get("lang");
  const list = lang ? books.filter((b) => b.lang === lang) : books;
  return Response.json({ count: list.length, titles: list.map((b) => b.title) });
}
```

```bash
curl "http://localhost:3000/api/books?lang=en"
# {"count":2,"titles":["Clean Room","Second Moon"]}
```

## A fixed folder wins
If you have both `api/books/[id]` and `api/books/top`, the URL `/api/books/top` goes to the **fixed** folder.

```js
// src/app/api/books/top/route.js
import { books } from "@/lib/books";

export async function GET() {
  return Response.json({ top: books[0].title });
}
```

```bash
curl http://localhost:3000/api/books/top
# {"top":"Clean Room"}
```

## Check the value
A dynamic part can be **anything** the user types. Test it before you use it:

```js
// src/app/api/books/[id]/pages/route.js
export async function GET(request, { params }) {
  const { id } = await params;
  const number = Number(id);
  if (!Number.isInteger(number) || number < 1) {
    return Response.json({ error: "id must be a positive whole number" }, { status: 400 });
  }
  return Response.json({ id: number, pages: number * 100 });
}
```

```bash
curl http://localhost:3000/api/books/abc/pages
# {"error":"id must be a positive whole number"}
```

## Build some answers early
If you know the values already, `generateStaticParams` lets Next.js make those answers during the build. Other values still work, at request time.

```js
// src/app/api/countries/[code]/route.js
const names = { in: "India", jp: "Japan", br: "Brazil" };

export function generateStaticParams() {
  return [{ code: "in" }, { code: "jp" }];
}

export async function GET(request, { params }) {
  const { code } = await params;
  const name = names[code];
  if (!name) return Response.json({ error: "Unknown code" }, { status: 404 });
  return Response.json({ code, name });
}
```

```bash
curl http://localhost:3000/api/countries/br
# {"code":"br","name":"Brazil"}
```

More: [generateStaticParams](../04-rendering/05-generate-static-params.md).

## Older way
**Next.js 14 and before:** `params` was a plain object, so you see code without `await`:

```js no-run
// Next 14 style: do not write this now
export async function GET(request, { params }) {
  const { id } = params; // now undefined, because params is a promise
}
```

**Pages Router:** the file was `pages/api/books/[id].js`, and the value was in `req.query.id`.

## Common mistakes
- Forgetting `await params`. Then `id` is `undefined`.
- Comparing `b.id === id`. The URL value is a string: use `Number(id)`.
- Naming the folder `[id]` but reading `params.bookId`. The names must match.
- Using `path` from an optional catch-all without a default. On the empty path it is missing.
- Trusting the id. Also check that **this user** may see that item.

## Quick practice
1. Which folder gives you `/api/users/5/orders`?
2. What is `params` for `/api/files/x/y` with the folder `[...path]`?
3. Should "only cheap products" be in the path or in the query?

<details><summary>Answers</summary>

1. `src/app/api/users/[id]/orders/route.js`.
2. `{ path: ["x", "y"] }` (after `await`).
3. In the query, for example `/api/products?maxPrice=100`. It filters a list; it does not name one thing.

</details>

**One line to remember:** brackets in the folder name, `await params` in the code, and the value is always a string.

---
← [Building and Managing API Routes](02-building-and-managing-api-routes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Middleware (now Proxy)](04-middleware.md) →
