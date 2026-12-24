# NextRequest
> Part of **API and Backend** (GeeksforGeeks Next.js tutorial, section 7). Notes are in my own words.

**`NextRequest`** is the object that holds everything the client sent: address, headers, cookies and body.

> **The rule:** it is the browser's normal `Request` object **plus two helpers**: `nextUrl` and `cookies`.

You do not create it. Next.js gives it to your route handler and to `proxy` as the **first argument**.

## A small example

```js
// src/app/api/inspect/route.js
export async function GET(request) {
  return Response.json({
    method: request.method,
    path: request.nextUrl.pathname,
    q: request.nextUrl.searchParams.get("q"),
    theme: request.cookies.get("theme")?.value ?? "none",
    agent: request.headers.get("user-agent"),
  });
}
```

```bash
curl "http://localhost:3000/api/inspect?q=tea" -H "Cookie: theme=dark" -A "my-test"
# {"method":"GET","path":"/api/inspect","q":"tea","theme":"dark","agent":"my-test"}
```

No import is needed in JavaScript. In TypeScript you import the type: `import type { NextRequest } from "next/server"`.

## What comes from where

| Part | From | Gives you |
|---|---|---|
| `request.method` | `Request` | `"GET"`, `"POST"`... |
| `request.url` | `Request` | The full address as **text** |
| `request.headers` | `Request` | `Headers`, read with `.get(name)` |
| `request.json()`, `.formData()`, `.text()` | `Request` | The body (a promise) |
| `request.nextUrl` | **NextRequest** | The address already split into parts |
| `request.cookies` | **NextRequest** | Cookies as name and value |

## `nextUrl`: the address in parts
For `http://localhost:3000/api/items?tag=red&tag=blue&page=2`:

| Code | Value |
|---|---|
| `nextUrl.pathname` | `"/api/items"` |
| `nextUrl.searchParams.get("page")` | `"2"` (text) |
| `nextUrl.searchParams.get("sort")` | `null` (not sent) |
| `nextUrl.searchParams.getAll("tag")` | `["red", "blue"]` |
| `nextUrl.searchParams.has("tag")` | `true` |

A safe way to read numbers, with a default and limits:

```js
// src/app/api/items/route.js
export async function GET(request) {
  const params = request.nextUrl.searchParams;
  const page = Math.max(1, Number(params.get("page")) || 1);
  const limit = Math.min(50, Math.max(1, Number(params.get("limit")) || 10));
  return Response.json({ page, limit, tags: params.getAll("tag") });
}
```

```bash
curl "http://localhost:3000/api/items?tag=red&tag=blue&page=2&limit=9999"
# {"page":2,"limit":50,"tags":["red","blue"]}
curl "http://localhost:3000/api/items?page=abc"
# {"page":1,"limit":10,"tags":[]}
```

## `cookies`

| Code | Gives you |
|---|---|
| `request.cookies.get("theme")` | `{ name: "theme", value: "dark" }`, or `undefined` |
| `request.cookies.getAll()` | A list of all of them |
| `request.cookies.has("theme")` | `true` or `false` |

`get` returns an **object**, so write `.value`. Use `?.value` because the cookie may be missing.

`request.cookies.set(...)` changes only your copy of the request. To store a cookie in the browser, set it on the **response**: see [NextResponse](06-next-response.md).

## The body
Pick the reader that fits what the client sends:

```js
// src/app/api/contact/route.js
export async function POST(request) {
  const type = request.headers.get("content-type") ?? "";

  if (type.includes("application/json")) {
    const data = await request.json();
    return Response.json({ from: "json", name: data.name });
  }
  if (type.includes("form")) {
    const form = await request.formData();
    return Response.json({ from: "form", name: form.get("name") });
  }
  return Response.json({ error: "Send JSON or a form" }, { status: 415 });
}
```

```bash
curl -X POST http://localhost:3000/api/contact \
  -H "Content-Type: application/json" -d '{"name":"Meera"}'
# {"from":"json","name":"Meera"}

curl -X POST http://localhost:3000/api/contact -F "name=Meera"
# {"from":"form","name":"Meera"}

curl -X POST http://localhost:3000/api/contact -H "Content-Type: text/plain" -d "hi"
# {"error":"Send JSON or a form"}
```

- The body can be read **once**. A second `request.json()` throws an error.
- Need it twice? Read a copy first: `await request.clone().text()`.
- Broken JSON makes `request.json()` throw. Catch it, as in [Building and Managing API Routes](02-building-and-managing-api-routes.md).

## `request` or `cookies()` / `headers()`?
`next/headers` also has functions for cookies and headers.

| Where | Use |
|---|---|
| Route handler, Proxy | `request.cookies`, `request.headers` (or the functions) |
| Server Component, Server Action | `await cookies()`, `await headers()`: there is **no** `request` there |

```js
// src/app/api/theme/route.js
import { cookies } from "next/headers";

export async function GET(request) {
  const store = await cookies();
  return Response.json({
    fromRequest: request.cookies.get("theme")?.value ?? null,
    fromFunction: store.get("theme")?.value ?? null,
  });
}
```

```bash
curl http://localhost:3000/api/theme -H "Cookie: theme=light"
# {"fromRequest":"light","fromFunction":"light"}
```

## Reading the request makes a GET dynamic
With Cache Components on, a `GET` that reads `request.nextUrl`, `request.headers` or `request.cookies` runs for every request. That makes sense: the answer depends on who asks.

## Older way
- **Next.js 14 and before:** `request.ip` and `request.geo` existed. They were removed in Next.js 15. Now your host sends such data in headers. Many hosts use `x-forwarded-for` for the address, but trust it only if your own host sets it, because a client can fake it.
- **Pages Router:** `req.query`, `req.cookies` and `req.body` were already read for you. With `NextRequest` you read the body yourself with `await`.

## Common mistakes
- `request.query`. It does not exist here. Use `request.nextUrl.searchParams`.
- Using `request.cookies.get("theme")` as the value. It is an object: add `?.value`.
- Forgetting `await` on `request.json()`.
- Trusting headers or cookies. The client can send any value.
- Looking for `request` inside a page. Pages get `params` and `searchParams` instead.

## Quick practice
1. How do you read all values of `?size=S&size=M`?
2. Why does `request.cookies.get("cart").value` sometimes crash?
3. Which two parts does `NextRequest` add to a normal `Request`?

<details><summary>Answers</summary>

1. `request.nextUrl.searchParams.getAll("size")`, which gives `["S", "M"]`.
2. If there is no `cart` cookie, `get` returns `undefined`. Write `?.value`.
3. `nextUrl` and `cookies`.

</details>

**One line to remember:** `NextRequest` = normal `Request` + `nextUrl` + `cookies`.

---
← [Middleware (now Proxy)](04-middleware.md) | [Section overview](README.md) · [Quick view](notes.md) | [NextResponse](06-next-response.md) →
