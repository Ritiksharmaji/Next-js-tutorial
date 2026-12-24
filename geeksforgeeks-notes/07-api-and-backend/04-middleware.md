# Middleware (now Proxy)
> Part of **API and Backend** (GeeksforGeeks Next.js tutorial, section 7). Notes are in my own words.

**Proxy** is code that runs on the server **before** a request reaches your page or API route. Until Next.js 15 it was called **Middleware**.

> **The rule:** one file `src/proxy.js`, one function `proxy(request)`, and a `matcher` that says which URLs it runs for.

Think of a guard at the door: he can let you in, send you to another door, or stop you.

## A small example
Visitors without a `user` cookie may not open `/account`.

```js
// src/proxy.js
import { NextResponse } from "next/server";

export function proxy(request) {
  if (!request.cookies.has("user")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next(); // carry on to the page
}

export const config = {
  matcher: ["/account/:path*"],
};
```

```js
// src/app/account/page.js
export default function AccountPage() {
  return <h1>Your account</h1>;
}
```

```js
// src/app/login/page.js
export default function LoginPage() {
  return <h1>Please log in</h1>;
}
```

```bash
curl -i http://localhost:3000/account
# HTTP/1.1 307 Temporary Redirect
# location: /login

curl -i http://localhost:3000/account -H "Cookie: user=asha"
# HTTP/1.1 200 OK
```

**This cookie is not safe login.** Anyone can write `user=asha` by hand. It only shows how Proxy works. Real checks are in [JWT and Sessions](../08-authentication-and-security/02-jwt-and-sessions.md).

## Where the file goes

| Project | File |
|---|---|
| With a `src` folder | `src/proxy.js` (next to `app`) |
| Without `src` | `proxy.js` in the project root |

Only **one** Proxy file is used. If the code grows, put parts in other files and import them.

## What Proxy can do

| Action | Code | What the browser sees |
|---|---|---|
| **Continue** | `NextResponse.next()` | The normal page |
| **Redirect** | `NextResponse.redirect(url)` | The address changes |
| **Rewrite** | `NextResponse.rewrite(url)` | Same address, content from another page |
| **Answer now** | `Response.json(data, { status })` | Your answer; the route never runs |
| **Add headers or cookies** | `res.headers.set(...)`, `res.cookies.set(...)` | Extra headers |

This longer Proxy shows all of them:

```js
// src/proxy.js
import { NextResponse } from "next/server";

export function proxy(request) {
  const { pathname } = request.nextUrl;

  // 1. Redirect: the old address moved
  if (pathname === "/old-shop") {
    return NextResponse.redirect(new URL("/shop", request.url));
  }

  // 2. Rewrite: show /shop/summer, but keep /sale in the address bar
  if (pathname === "/sale") {
    return NextResponse.rewrite(new URL("/shop/summer", request.url));
  }

  // 3. Answer now: no key, no API
  if (pathname.startsWith("/api/private")) {
    if (request.headers.get("x-api-key") !== process.env.DEMO_API_KEY) {
      return Response.json({ error: "Wrong or missing key" }, { status: 401 });
    }
  }

  // 4. Headers: one for the route, one for the browser
  const headers = new Headers(request.headers);
  headers.set("x-path", pathname);
  const response = NextResponse.next({ request: { headers } });
  response.headers.set("x-served-by", "proxy");
  return response;
}

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
};
```

```bash
# .env.local
DEMO_API_KEY=put-your-own-key-here
```

```js
// src/app/shop/page.js
export default function ShopPage() {
  return <h1>Shop</h1>;
}
```

```js
// src/app/shop/summer/page.js
export default function SummerPage() {
  return <h1>Summer offers</h1>;
}
```

```js
// src/app/api/private/route.js
export async function GET(request) {
  return Response.json({ ok: true, path: request.headers.get("x-path") });
}
```

```bash
curl -i http://localhost:3000/old-shop
# HTTP/1.1 307 Temporary Redirect
# location: /shop

curl -i http://localhost:3000/sale
# HTTP/1.1 200 OK
# x-served-by header is missing: the rewrite answered before step 4
# ...<h1>Summer offers</h1>...

curl -i http://localhost:3000/api/private
# HTTP/1.1 401 Unauthorized
# {"error":"Wrong or missing key"}

curl -i http://localhost:3000/api/private -H "x-api-key: put-your-own-key-here"
# HTTP/1.1 200 OK
# x-served-by: proxy
# {"ok":true,"path":"/api/private"}
```

**Mind the two kinds of headers:**

| Code | Who gets the header |
|---|---|
| `NextResponse.next({ request: { headers } })` | Your page or route |
| `response.headers.set(...)` | The browser |

## The matcher
Without a matcher, Proxy runs for **every** request, also CSS, JavaScript and image files. That is slow, and a redirect could break your styles.

| Matcher | Runs for | Does not run for |
|---|---|---|
| `"/account"` | `/account` | `/account/orders` |
| `"/account/:path"` | `/account/orders` | `/account`, `/account/orders/5` |
| `"/account/:path*"` | `/account`, `/account/orders/5` | `/login` |
| `["/account/:path*", "/api/:path*"]` | Both groups | Everything else |
| `"/((?!_next/static\|_next/image\|favicon.ico).*)"` | All but the listed files | `/_next/static/...` |

`*` means "zero or more parts". The last one reads as "everything that does **not** start with these".

A matcher can also look at a header, cookie or query:

```js
export const config = {
  matcher: [{ source: "/account/:path*", missing: [{ type: "cookie", key: "user" }] }],
};
```

This runs only when the `user` cookie is **missing**. The matcher must be written as plain text in the file. Variables do not work there.

## Proxy or something else?

| Task | Use Proxy? | Why |
|---|---|---|
| Send logged-out visitors to `/login` | Yes | A quick look at the cookie |
| Show another page for a test group | Yes | Rewrite by cookie |
| One fixed redirect, `/a` to `/b` | No | `redirects` in `next.config.mjs` is simpler: see [Redirects](../02-routing/10-redirects.md) |
| Fixed headers on all pages | No | `headers` in `next.config.mjs`: see [Security Headers](../08-authentication-and-security/04-security-headers.md) |
| Slow database work | No | It would delay every request |
| The only security check | **No** | Check again where the data is read |

**Why check again?** If someone changes the matcher or moves a file, a URL can fall outside Proxy without any error. The check next to the data still protects you.

`next.config` redirects run **before** Proxy. Pages and routes run after it.

## Older way: `middleware.js`

| | Next.js 15 and before | Next.js 16 |
|---|---|---|
| File | `middleware.js` | `proxy.js` |
| Function | `middleware(request)` | `proxy(request)` |
| Runs on | Edge runtime by default | Node.js, always |
| `NextResponse`, `matcher` | Same | Same |

```js no-run
// src/middleware.js  (Next.js 15 and before)
import { NextResponse } from "next/server";

export function middleware(request) {
  return NextResponse.next();
}
```

The old name still works in Next.js 16 but is deprecated, which means it will go away later. To change it, rename the file and the function, or run:

```bash
npx @next/codemod@canary middleware-to-proxy .
```

If your practice app is on Next.js 15, keep the name `middleware`: version 15 does not know `proxy.js`. More on the Edge runtime: [Edge Functions and Middleware](../04-rendering/06-edge-functions-and-middleware.md).

## Common mistakes
- Putting `proxy.js` inside `src/app`. It belongs **next to** `app`, and in the wrong place it is silently ignored. When it is found, `next build` prints `ƒ Proxy (Middleware)`.
- Redirecting `/login` to `/login`. If the matcher also covers the login page, the browser loops forever.
- No matcher, so styles and images are blocked too.
- Using a relative address: `NextResponse.redirect("/login")` fails. Use `new URL("/login", request.url)`.
- Thinking a cookie that exists is a cookie that is valid.

## Quick practice
1. What is the difference between redirect and rewrite?
2. Does `"/blog/:path*"` run for `/blog`?
3. You upgrade from Next.js 15 to 16. What two names change?

<details><summary>Answers</summary>

1. Redirect: the browser goes to a new address. Rewrite: the address stays, but the content comes from another page.
2. Yes. `*` also allows zero parts.
3. The file `middleware.js` becomes `proxy.js`, and the function `middleware` becomes `proxy`.

</details>

**One line to remember:** Proxy is the guard at the door: quick checks only, and the real check stays next to the data.

---
← [Dynamic API Routes](03-dynamic-api-routes.md) | [Section overview](README.md) · [Quick view](notes.md) | [NextRequest](05-next-request.md) →
