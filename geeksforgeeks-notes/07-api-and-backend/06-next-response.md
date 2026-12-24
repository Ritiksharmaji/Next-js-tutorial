# NextResponse
> Part of **API and Backend** (GeeksforGeeks Next.js tutorial, section 7). Notes are in my own words.

**`NextResponse`** is a helper for building the answer you send back to the client.

> **The rule:** it is the browser's normal `Response` **plus** easy cookies, `redirect`, `rewrite` and `next`.

## A small example

```js
// src/app/api/theme/route.js
import { NextResponse } from "next/server";

export async function POST(request) {
  const { theme } = await request.json();
  if (!["light", "dark"].includes(theme)) {
    return NextResponse.json({ error: "Use light or dark" }, { status: 400 });
  }
  const response = NextResponse.json({ saved: theme });
  response.cookies.set("theme", theme, { path: "/", maxAge: 60 * 60 * 24 * 30 });
  return response;
}
```

```bash
curl -i -X POST http://localhost:3000/api/theme \
  -H "Content-Type: application/json" -d '{"theme":"dark"}'
# HTTP/1.1 200 OK
# set-cookie: theme=dark; Path=/; Expires=Sat, 23 Jan 2027 10:48:04 GMT; Max-Age=2592000
# {"saved":"dark"}
```

The `set-cookie` header tells the browser to store the cookie and to send it with later requests.

## The methods

| Method | Meaning | In a route handler? | In Proxy? |
|---|---|---|---|
| `NextResponse.json(data, init)` | Send JSON | Yes | Yes |
| `NextResponse.redirect(url, status)` | Send the client to another address | Yes | Yes |
| `NextResponse.rewrite(url)` | Show another page, same address | No | Yes |
| `NextResponse.next()` | Carry on to the page | **No** | Yes |
| `new NextResponse(body, init)` | Any other body | Yes | Yes |

`rewrite` and `next` belong in Proxy: see [Middleware (now Proxy)](04-middleware.md).

## `Response` or `NextResponse`?
Both work in a route handler.

| You need | Use |
|---|---|
| Only JSON, text or a status | `Response.json(...)`: built in, no import |
| To set a cookie on the answer | `NextResponse`: `response.cookies.set(...)` |
| `next()` or `rewrite()` in Proxy | `NextResponse` |

## Status and headers
The second argument holds the status and the headers.

```js
// src/app/api/export/route.js
import { NextResponse } from "next/server";

export async function GET(request) {
  const format = request.nextUrl.searchParams.get("format");
  if (format !== "csv") {
    return NextResponse.json({ error: "Only csv" }, { status: 400 });
  }
  return new NextResponse("name,price\npen,10\nbook,60\n", {
    status: 200,
    headers: {
      "Content-Type": "text/csv",
      "Content-Disposition": 'attachment; filename="items.csv"',
    },
  });
}
```

```bash
curl -i "http://localhost:3000/api/export?format=csv"
# HTTP/1.1 200 OK
# content-disposition: attachment; filename="items.csv"
# content-type: text/csv
#
# name,price
# pen,10
# book,60
```

In a browser, `Content-Disposition: attachment` starts a **download** instead of showing the text.

## Cookies on the answer

```js
// src/app/api/logout/route.js
import { NextResponse } from "next/server";

export async function POST() {
  const response = NextResponse.json({ ok: true });
  response.cookies.delete("theme");
  return response;
}
```

| Option | Meaning | Example |
|---|---|---|
| `maxAge` | Lifetime in **seconds** | `60 * 60` = one hour |
| `path` | Which addresses get the cookie | `"/"` = the whole site |
| `httpOnly` | Browser JavaScript can't read it | `true` for login cookies |
| `secure` | Send only over HTTPS | `true` in production |
| `sameSite` | Send when coming from other sites? | `"lax"` is a good default |

Without `maxAge` or `expires`, the cookie ends when the browser closes.

## Redirect

```js
// src/app/go/[code]/route.js
import { NextResponse } from "next/server";

const links = { docs: "/api/export?format=csv", home: "/" };

export async function GET(request, { params }) {
  const { code } = await params;
  const target = Object.hasOwn(links, code) ? links[code] : "/";
  return NextResponse.redirect(new URL(target, request.url), 302);
}
```

```bash
curl -i http://localhost:3000/go/docs
# HTTP/1.1 302 Found
# location: http://localhost:3000/api/export?format=csv
```

| Status | Meaning |
|---|---|
| 307 (default) | Temporary; keeps the method (`POST` stays `POST`) |
| 308 | Permanent; keeps the method |
| 303 | Go and `GET` the other page: right after a form `POST` |
| 302, 301 | Older temporary and permanent codes |

The address must be **complete**. That is why we write `new URL(target, request.url)`.

**Never redirect to an address taken straight from the user**, such as `?next=https://bad-site.com`. Attackers use this for fake login pages. Use a fixed list, as above.

`redirect()` from `next/navigation` also works in route handlers and Server Components. See [Redirects](../02-routing/10-redirects.md).

## Sending data bit by bit
A response body can also be a **stream**: pieces are sent as soon as they are ready.

```js
// src/app/api/count/route.js
import { connection } from "next/server";

const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

export async function GET() {
  await connection(); // run per request, not at build time
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    async start(controller) {
      for (let i = 1; i <= 3; i++) {
        controller.enqueue(encoder.encode(`step ${i}\n`));
        await wait(500);
      }
      controller.close();
    },
  });
  return new Response(stream, { headers: { "Content-Type": "text/plain" } });
}
```

```bash
curl -N http://localhost:3000/api/count
# step 1      (at once)
# step 2      (half a second later)
# step 3
```

## Older way
In the Pages Router you **changed** a `res` object. Now you **return** a new one.

| `pages/api` | Route handler |
|---|---|
| `res.status(201).json(data)` | `return NextResponse.json(data, { status: 201 })` |
| `res.redirect(307, "/login")` | `return NextResponse.redirect(new URL("/login", request.url))` |
| `res.setHeader("X-A", "1")` | `response.headers.set("X-A", "1")` |

## Common mistakes
- Building the response but not returning it.
- `NextResponse.redirect("/login")`. A relative address throws an error.
- `NextResponse.json(data, 404)`. The status goes in an object: `{ status: 404 }`.
- Using `NextResponse.next()` in a route handler. There is nothing "next": return a real answer.
- Setting `maxAge` in milliseconds. It counts seconds.

## Quick practice
1. When is plain `Response.json()` enough?
2. After a form `POST`, you want the browser to open `/thanks`. Which status fits?
3. How do you make a cookie last seven days?

<details><summary>Answers</summary>

1. When you only send JSON with a status or headers and set no cookies through the helper.
2. 303: the browser then opens the page with `GET`.
3. `response.cookies.set("name", "value", { maxAge: 60 * 60 * 24 * 7 })`.

</details>

**One line to remember:** `NextResponse` = normal `Response` + cookies + `redirect`, `rewrite` and `next`.

---
← [NextRequest](05-next-request.md) | [Section overview](README.md) · [Quick view](notes.md) | [Integrating MongoDB](07-integrate-mongodb.md) →
