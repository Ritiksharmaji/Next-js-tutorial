# API Routes
> Part of **API and Backend** (GeeksforGeeks Next.js tutorial, section 7). Notes are in my own words.

An **API route** is a URL in your Next.js app that sends back **data** (usually JSON) instead of a web page.

> **The rule:** put a file named `route.js` in a folder inside `src/app`, and export a function named after the HTTP method: `GET`, `POST`, `PUT`, `PATCH` or `DELETE`.

In the App Router this file is called a **Route Handler**. "API route" is the older name, and people still use it.

## A small example

```js
// src/app/api/hello/route.js
export async function GET(request) {
  const name = request.nextUrl.searchParams.get("name") ?? "friend";
  return Response.json({ message: `Hello, ${name}!` });
}

export async function POST(request) {
  const body = await request.json();
  return Response.json({ received: body }, { status: 201 });
}
```

Start the app with `npm run dev` and call the URL from a second terminal. `curl` is a small program that sends a request; `-i` also shows the status and headers.

```bash
curl "http://localhost:3000/api/hello?name=Asha"
# {"message":"Hello, Asha!"}

curl -i -X POST http://localhost:3000/api/hello \
  -H "Content-Type: application/json" -d '{"city":"Pune"}'
# HTTP/1.1 201 Created
# {"received":{"city":"Pune"}}
```

You can also open the first URL in the browser, because typing a URL always sends a `GET`.

## How the folder becomes the URL

| File | URL |
|---|---|
| `src/app/api/hello/route.js` | `/api/hello` |
| `src/app/api/shop/items/route.js` | `/api/shop/items` |
| `src/app/health/route.js` | `/health` |

- The folder name `api` is only a habit. The file name `route.js` is what matters.
- One folder can't have both `page.js` and `route.js`: they would both answer the same URL.

More about the file itself: [route.js](../03-file-conventions/08-route-js.md).

## The HTTP methods

| Method | Meaning | Example | Has a body? |
|---|---|---|---|
| `GET` | Read | List the tasks | No |
| `POST` | Create | Add a task | Yes |
| `PUT` | Replace the whole thing | Send a full new task | Yes |
| `PATCH` | Change a part | Mark a task as done | Yes |
| `DELETE` | Remove | Delete a task | Usually no |

Two more are filled in for you:

- `OPTIONS`: Next.js answers it with the list of allowed methods.
- `HEAD`: like `GET`, but only the headers come back.

A method you did not export gives **405 Method Not Allowed**:

```bash
curl -i -X DELETE http://localhost:3000/api/hello
# HTTP/1.1 405 Method Not Allowed

curl -i -X OPTIONS http://localhost:3000/api/hello
# HTTP/1.1 204 No Content
# allow: GET, HEAD, OPTIONS, POST
```

## Reading what the client sent

| Part of the request | How to read it |
|---|---|
| Query (`?name=Asha`) | `request.nextUrl.searchParams.get("name")` |
| JSON body | `await request.json()` |
| Form body | `(await request.formData()).get("name")` |
| Plain text | `await request.text()` |
| Header | `request.headers.get("user-agent")` |
| Part of the path (`/tasks/7`) | `await params`, see [Dynamic API Routes](03-dynamic-api-routes.md) |

The body can be read **only once**.

## Is a GET answer built once or on every request?
With Cache Components on (the default in new apps), it depends on what the function touches.

```js
// src/app/api/about/route.js
// Nothing from the request, no database: made once, during the build
export async function GET() {
  return Response.json({ app: "Notes", version: 1 });
}
```

| The GET handler... | When it runs |
|---|---|
| Returns fixed data only | Once, at build time |
| Reads the request, cookies, headers, the current time, a random number or uncached data | On every request |
| Is in a file that also exports `POST` (I tested this on 16.5.3) | On every request |

`next build` prints this. `○` means built once (static), `ƒ` means it runs per request:

```text
├ ○ /api/about
├ ƒ /api/hello
```

`POST`, `PUT`, `PATCH` and `DELETE` always run per request.

## Calling the API from a page
A Client Component calls it with `fetch`:

```js
// src/app/greet/page.js
"use client";
import { useState } from "react";

export default function GreetPage() {
  const [text, setText] = useState("");

  async function load() {
    const res = await fetch("/api/hello?name=Ravi");
    if (!res.ok) return setText("Something went wrong");
    const data = await res.json();
    setText(data.message);
  }

  return (
    <main>
      <button onClick={load}>Say hello</button>
      <p>{text}</p>
    </main>
  );
}
```

Click the button and the page shows `Hello, Ravi!`.

## Do you need an API route?

| Situation | API route? | Why |
|---|---|---|
| A mobile app needs your data | Yes | It can only talk to a URL |
| Another service calls you (webhook) | Yes | It needs a URL |
| Browser code loads data while the user types | Yes | It runs after the page has loaded |
| A Server Component needs data | **No** | It is already on the server: call the function or database directly |
| A form in your own app saves data | Usually no | A [Server Action](../05-data-fetching/04-server-actions.md) is shorter |

## Older way: `pages/api`
Older tutorials use the **Pages Router**. There, every file in `pages/api` is an endpoint, with **one** default function for all methods and Express-like `req` and `res`:

```js
// src/pages/api/old-hello.js
export default function handler(req, res) {
  if (req.method !== "GET") {
    return res.status(405).json({ error: "Only GET is allowed" });
  }
  res.status(200).json({ message: "Hello from pages/api" });
}
```

This still works in Next.js 16, even in the same app as `src/app`. For new code, write a Route Handler.

| | `pages/api/x.js` | `app/api/x/route.js` |
|---|---|---|
| Function | One default export | One export per method |
| Send JSON | `res.status(200).json(data)` | `return Response.json(data)` |
| Read the body | `req.body` | `await request.json()` |
| Query | `req.query.name` | `request.nextUrl.searchParams.get("name")` |
| Wrong method | You write the 405 | Automatic 405 |

In Next.js 14 a `GET` handler was cached by default. From Next.js 15 it is not, unless you ask for it.

## Common mistakes
- Using `export default` in `route.js`. It needs named exports such as `GET`.
- Forgetting `return`. The handler must return a `Response`.
- Writing `request.body` to get the JSON. Use `await request.json()`.
- Calling your own API route from a Server Component. Call the data function directly.
- Thinking an API route is private. Anyone who knows the URL can call it, so check the user inside.

## Quick practice
1. Which file answers `GET /api/weather`?
2. Your `route.js` exports only `GET`. What does a `POST` request get back?
3. How do you read `?page=2`, and what type is the value?

<details><summary>Answers</summary>

1. `src/app/api/weather/route.js`, with an exported `GET` function.
2. Status 405 Method Not Allowed.
3. `request.nextUrl.searchParams.get("page")`. It is the string `"2"`, so use `Number(...)` if you need a number.

</details>

**One line to remember:** `route.js` + a function named after the HTTP method = an API endpoint.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Building and Managing API Routes](02-building-and-managing-api-routes.md) →
