# Edge Functions and Middleware
> Part of **Rendering** (GeeksforGeeks Next.js tutorial, section 4). Notes are in my own words.

**Middleware** is code that runs **before** a page is given to the visitor. An **edge function** is server code that runs in a small runtime, in many places close to the visitor.

> **What changed:** the Edge Runtime is **deprecated** (still works, but do not use it in new code). Middleware is now called **Proxy**, lives in `proxy.js`, and runs on **Node.js**.

Many tutorials teach these two together, because old middleware ran on the edge. Now you need only one of them: `proxy.js`.

## Old names and new names

| Older tutorials say | Write now | Status in Next.js 16.5 |
|---|---|---|
| `middleware.js` | `proxy.js` | Old name still builds, with a warning |
| `export function middleware()` | `export function proxy()` | Same |
| `export const runtime = "edge"` | Remove the line | Deprecated. Build **error** with Cache Components |
| Edge API route | Normal `route.js` on Node.js | Same code in most cases |

## Example: a proxy that does three small jobs
The file goes in `src/`, next to the `app` folder. Only one such file per project.

```js
// src/proxy.js
import { NextResponse } from "next/server";

export function proxy(request) {
  const { pathname } = request.nextUrl;

  // 1. old address -> new address
  if (pathname === "/old-shop") {
    return NextResponse.redirect(new URL("/shop", request.url));
  }

  // 2. no session cookie -> login page
  if (pathname.startsWith("/account") && !request.cookies.has("session")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  // 3. everything else: continue, and add a header
  const response = NextResponse.next();
  response.headers.set("x-shop", "tea");
  return response;
}

export const config = {
  matcher: ["/old-shop", "/account/:path*", "/shop"],
};
```

Three small pages to test it:

```js
// src/app/shop/page.js
export default function ShopPage() {
  return <h1>Shop</h1>;
}
```

```js
// src/app/login/page.js
export default function LoginPage() {
  return <h1>Please log in</h1>;
}
```

```js
// src/app/account/page.js
export default function AccountPage() {
  return <h1>Your account</h1>;
}
```

What you get:

| Request | Answer |
|---|---|
| `/old-shop` | 307, goes to `/shop` |
| `/account` without a cookie | 307, goes to `/login` |
| `/account` with a `session` cookie | 200, the page |
| `/shop` | 200, with the header `x-shop: tea` |
| `/login` | 200, no `x-shop` header: it is not in `matcher` |

At the end of `next build` you see `ƒ Proxy (Middleware)`. That means the file was found.

`/shop` is still a static page (`○`). **The proxy runs before it, without making the page dynamic.**

## The order

```
browser  ->  proxy.js  ->  page.js or route.js  ->  browser
              |
              └─ can stop here: redirect, or its own answer
```

## What a proxy can do

| Job | Code |
|---|---|
| Continue | `NextResponse.next()` |
| Send to another URL | `NextResponse.redirect(new URL("/x", request.url))` |
| Show another page, same URL | `NextResponse.rewrite(new URL("/x", request.url))` |
| Answer directly | `Response.json({ ok: false }, { status: 401 })` |

All options of `matcher` and more examples are in [Middleware (now Proxy)](../07-api-and-backend/04-middleware.md).

## What a proxy should not do

| Do not... | Why | Better |
|---|---|---|
| Read a slow database | It delays every matching request | Read it in the page |
| Do the only login check | A changed `matcher` can skip it | Check again in the page and in each Server Action |
| Cache with `"use cache"` | It has no effect in a proxy | Cache in a Server Component |

In the example, the proxy only looks if a cookie **exists**. It does not prove who the user is.

## What was the Edge Runtime?
A runtime is the program that runs your JavaScript. Next.js had two:

| | Node.js | Edge (deprecated) |
|---|---|---|
| Node APIs like `fs` | Yes | No |
| npm packages | Nearly all | Only some |
| Refreshing static pages (ISR) | Yes | No |
| Default | **Yes** | No |

**The idea of edge:** a small program starts fast and can run in a city near the visitor. **The problem:** many packages did not work, and the database was often far away, so the time was lost again.

**What gives the same speed now?** The [static shell](03-server-side-rendering.md). It is ready HTML that a CDN (servers in many cities) can send at once. The slow part streams after it.

## Older way
This is the code you will meet in Next 12-15 tutorials. It builds only with Cache Components off, and prints warnings.

```js old
// src/app/api/hello/route.js
export const runtime = "edge";

export function GET() {
  return new Response("Hello from the edge");
}
```

```js old
// src/middleware.js
import { NextResponse } from "next/server";

export function middleware(request) {
  return NextResponse.redirect(new URL("/", request.url));
}

export const config = { matcher: "/old-shop" };
```

The warnings:

```
⚠ The "middleware" file convention is deprecated. Please use "proxy" instead.
⚠ The Edge Runtime is deprecated. You can use the "nodejs" runtime instead.
```

**How to move:**
1. Rename `middleware.js` to `proxy.js` and the function to `proxy`. Or run `npx @next/codemod@canary middleware-to-proxy .`
2. Delete every `runtime` line. In `proxy.js` it is an error, even with `"nodejs"`.
3. Test your redirects again.

If your old middleware truly needs the edge runtime, keep the name `middleware.js` for now. `proxy.js` is always Node.js.

## Common mistakes
- Keeping both `middleware.js` and `proxy.js`. This is a build error.
- Putting `proxy.js` inside `src/app`. It is ignored, with no warning. It belongs in `src/`.
- No `matcher`. Then it runs for every request, also for CSS and images.
- Redirecting `/login` to `/login`. This is an endless loop. Leave the target page out of the check.

## Quick practice
1. A tutorial says `export const runtime = "edge"`. What do you do?
2. Which runtime does `proxy.js` use?
3. Is a cookie check in the proxy enough to protect the account page?

<details><summary>Answers</summary>

1. Delete the line. Node.js is the default.
2. Node.js, always. You cannot change it.
3. No. It is a quick first check. Check the user again where you read the data.

</details>

**One line to remember:** middleware is now `proxy.js` on Node.js, and `runtime = "edge"` is a line to delete.

---
← [generateStaticParams](05-generate-static-params.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
