# route.js
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

`route.js` makes an address that gives **data, not a screen**. It is called a **Route Handler**.

> **The rule:** export a function with the name of the HTTP method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. It returns a `Response`.

## Example: a small notes API

```js
// src/lib/notes-store.js
export const notes = [{ id: 1, text: "Buy tea" }];
```

```js
// src/app/api/notes/route.js
import { connection } from "next/server";
import { notes } from "@/lib/notes-store";

export async function GET() {
  await connection(); // answer at each request, not at build time
  return Response.json(notes);
}

export async function POST(request) {
  const body = await request.json();
  if (!body.text) {
    return Response.json({ error: "text is missing" }, { status: 400 });
  }
  const note = { id: notes.length + 1, text: body.text };
  notes.push(note);
  return Response.json(note, { status: 201 });
}
```

Try it in the terminal while `next start` runs:

```bash
curl http://localhost:3000/api/notes
# [{"id":1,"text":"Buy tea"}]

curl -X POST http://localhost:3000/api/notes -d '{"text":"Call Ravi"}'
# {"id":2,"text":"Call Ravi"}

curl -X POST http://localhost:3000/api/notes -d '{}'
# {"error":"text is missing"}

curl -i -X DELETE http://localhost:3000/api/notes
# HTTP/1.1 405 Method Not Allowed
```

The last one is **405**, because the file has no `DELETE` function. (The list lives in memory only for this demo. A real app uses a database.)

## Where does the file go?
The folder gives the URL, as with pages. The folder name `api` is only a habit, not a rule.

| File | URL |
|---|---|
| `src/app/api/notes/route.js` | `/api/notes` |
| `src/app/api/notes/[id]/route.js` | `/api/notes/1` |
| `src/app/feed.xml/route.js` | `/feed.xml` |

`page.js` and `route.js` cannot be in the **same** folder, because one URL cannot be a screen and data together:

| Files | OK? |
|---|---|
| `app/shop/page.js` + `app/shop/route.js` | **No**, build error |
| `app/shop/page.js` + `app/api/shop/route.js` | Yes |

## What the function gets

```js
// src/app/api/notes/[id]/route.js
import { notes } from "@/lib/notes-store";

export async function GET(request, { params }) {
  const { id } = await params;
  const upper = request.nextUrl.searchParams.get("upper");
  const note = notes.find((n) => n.id === Number(id));
  if (!note) {
    return Response.json({ error: "not found" }, { status: 404 });
  }
  return Response.json(upper ? { ...note, text: note.text.toUpperCase() } : note);
}
```

| You need | Code | Example |
|---|---|---|
| Value from `[id]` | `(await params).id` | `/api/notes/1` → `"1"` |
| Search text | `request.nextUrl.searchParams.get("upper")` | `?upper=1` → `"1"` |
| JSON body | `await request.json()` | POST data |
| Form body | `await request.formData()` | An HTML form |
| Header | `request.headers.get("authorization")` | |
| Cookie | `request.cookies.get("name")?.value` | |

`/api/notes/1?upper=1` gives `{"id":1,"text":"BUY TEA"}`.

## What it can return

| Answer | Code |
|---|---|
| JSON | `Response.json(data)` |
| JSON with a status | `Response.json(data, { status: 201 })` |
| Text or XML | `new Response(text, { headers: { "Content-Type": "text/xml" } })` |
| Go to another URL | `redirect("/login")` from `next/navigation` |

## Is the answer made at build time?
A `GET` works like a page: if it needs nothing from the request, the answer is **made once at build time**.

| `GET` contains | Table sign | Why |
|---|---|---|
| Only fixed data | `○` | Same answer each time, so it is saved |
| `request...`, `params`, `cookies()` | `ƒ` | Needs the visitor |
| `Date.now()`, uncached `await` | `ƒ` | New at each request |
| `await connection()` | `ƒ` | You asked for it |

That is why the notes example has `await connection()`. **Without it, `GET` would give the old list forever**, also after a POST. `POST`, `PUT`, `PATCH` and `DELETE` are never saved.

To save slow data for some time, call a helper with `"use cache"`. You cannot write `"use cache"` directly in `GET`:

```js
// src/app/api/prices/route.js
import { cacheLife } from "next/cache";

async function getPrices() {
  "use cache";
  cacheLife("hours");
  await new Promise((r) => setTimeout(r, 500)); // pretend database
  return { green: 120, black: 90 };
}

export async function GET() {
  return Response.json(await getPrices());
}
```

## When do I need a route.js?

| Case | Use | Why |
|---|---|---|
| A mobile app or another site needs your data | `route.js` | They need a URL |
| Webhook (another service calls you) | `route.js` | Same |
| File, RSS feed, XML | `route.js` | Not a screen |
| My own page needs data | **Server Component** | Read the data directly. No API needed |
| My own form saves data | **[Server Action](../05-data-fetching/04-server-actions.md)** | Less code |

Bigger APIs, errors and structure: [API Routes](../07-api-and-backend/01-api-routes.md).

## Older way
**1. Pages Router:** one function for all methods, in `pages/api`:

```js old
// src/pages/api/hello.js
export default function handler(req, res) {
  if (req.method !== "GET") return res.status(405).end();
  res.status(200).json({ message: "Hello" });
}
```

**2. App Router with Cache Components off:** in Next 15 and later, `GET` runs at each request. To save the answer you exported a setting:

```js old
// src/app/api/shop-info/route.js
export const dynamic = "force-static";

export async function GET() {
  return Response.json({ name: "Tea Shop" });
}
```

In Next 13 and 14, `GET` was saved by default. With Cache Components on, `dynamic` is a build error.

## Common mistakes
- `export default function handler`. In `route.js` there is no default export. Use `GET`, `POST`.
- Small letters: `export function get()`. The name must be `GET`.
- Forgetting `await` on `params` or `request.json()`.
- No login check. Everybody who knows the URL can call it.

## Quick practice
1. Which file and function answer `DELETE /api/notes/3`?
2. `GET` returns `{ time: Date.now() }`. Saved at build time?
3. Your page shows a list from your database. Do you write a `route.js` for it?

<details><summary>Answers</summary>

1. `src/app/api/notes/[id]/route.js`, function `DELETE`.
2. No. The current time stops that. The table shows `ƒ`.
3. No. Read the database in the Server Component.

</details>

**One line to remember:** `page.js` gives a screen, `route.js` gives data, one function per HTTP method.

---
← [default.js](07-default-js.md) | [Section overview](README.md) · [Quick view](notes.md) | [Metadata Files](09-metadata-files.md) →
