# API and Backend — quick view

One page for revision: how to build and guard an API in Next.js 16. The details are in the topic pages.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [API Routes](01-api-routes.md) | `route.js` + a function named after the HTTP method = an endpoint. |
| 02 | [Building and Managing API Routes](02-building-and-managing-api-routes.md) | Check the input, do the work, answer with the right status code. |
| 03 | [Dynamic API Routes](03-dynamic-api-routes.md) | `[id]` in the folder name, `await params` in the code. |
| 04 | [Middleware (now Proxy)](04-middleware.md) | `src/proxy.js` runs before the page: redirect, rewrite, headers. |
| 05 | [NextRequest](05-next-request.md) | Normal `Request` + `nextUrl` + `cookies`. |
| 06 | [NextResponse](06-next-response.md) | Normal `Response` + cookies + `redirect`, `rewrite`, `next`. |
| 07 | [Integrating MongoDB](07-integrate-mongodb.md) | One shared client, server only, ids turned into text. |

## The smallest useful API

```js
// src/app/api/notes/[id]/route.js
const notes = { 1: "Buy milk" };

export async function GET(request, { params }) {
  const { id } = await params;
  const text = notes[id];
  if (!text) return Response.json({ error: "Not found" }, { status: 404 });
  return Response.json({ id, text });
}
```

## Read the request

| Need | Code |
|---|---|
| `/api/x/7` | `(await params).id` |
| `?page=2` | `request.nextUrl.searchParams.get("page")` |
| JSON body | `await request.json()` |
| Form body | `await request.formData()` |
| Cookie | `request.cookies.get("theme")?.value` |
| Header | `request.headers.get("x-api-key")` |

All values from the path and the query are **text**.

## Status codes to know

| Good | Client's fault | Server's fault |
|---|---|---|
| 200 OK, 201 Created, 204 No Content | 400 unreadable, 401 not logged in, 403 not allowed, 404 not found, 409 conflict, 422 wrong values | 500 |

## When does a GET run?

| Handler | Runs |
|---|---|
| Only a `GET`, fixed data | Once, at build (`○`) |
| Reads the request, or has `await connection()` | Per request (`ƒ`) |

## Proxy in four lines

| Want | Return |
|---|---|
| Carry on | `NextResponse.next()` |
| New address | `NextResponse.redirect(new URL("/login", request.url))` |
| Same address, other page | `NextResponse.rewrite(new URL("/b", request.url))` |
| Stop here | `Response.json({ error }, { status: 401 })` |

`matcher: ["/account/:path*"]` = `/account` and everything below it.

## Old name, new name

| Older | Now |
|---|---|
| `pages/api/x.js`, one default function | `app/api/x/route.js`, one function per method |
| `middleware.js`, `middleware()` | `proxy.js`, `proxy()` |
| `params.id` | `(await params).id` |
| `dynamic = "force-dynamic"` | `await connection()` |

## Mistakes to avoid
- Trusting the body, the id, a cookie or a header without checking it.
- Status 200 with an error inside.
- Calling your own API from a Server Component.
- Proxy as the only login check.
- A relative address in `NextResponse.redirect`.
- `new MongoClient()` in every request.

## Practice questions

**Q1.** Which file answers `DELETE /api/cart/5`?
<details><summary>Answer</summary>

`src/app/api/cart/[id]/route.js`, with an exported `DELETE` function.
</details>

**Q2.** A client sends `PUT`, but the file has only `GET` and `POST`. What comes back?
<details><summary>Answer</summary>

405 Method Not Allowed. Next.js does it for you.
</details>

**Q3.** 400, 401, 403 or 422? (a) broken JSON (b) price is `-5` (c) not logged in (d) logged in, but not an admin
<details><summary>Answer</summary>

(a) 400, (b) 422, (c) 401, (d) 403.
</details>

**Q4.** Why is `task.id === id` false for `/api/tasks/1`, when `task.id` is `1`?
<details><summary>Answer</summary>

`id` is the text `"1"`. Use `Number(id)`.
</details>

**Q5.** What is the difference between `[...path]` and `[[...path]]`?
<details><summary>Answer</summary>

The second one also matches the address without any part, such as `/api/docs`.
</details>

**Q6.** Redirect or rewrite: the address bar must keep `/sale`.
<details><summary>Answer</summary>

Rewrite.
</details>

**Q7.** You put `proxy.js` in `src/app`. What happens?
<details><summary>Answer</summary>

Nothing: it is ignored. It belongs in `src`, next to `app`.
</details>

**Q8.** How do you delete a cookie in a route handler?
<details><summary>Answer</summary>

`const res = NextResponse.json({ ok: true }); res.cookies.delete("name"); return res;`
</details>

**Q9.** Why do we call `_id.toString()` for a MongoDB document?
<details><summary>Answer</summary>

`_id` is an `ObjectId` object. A Client Component and the URL need plain text.
</details>
