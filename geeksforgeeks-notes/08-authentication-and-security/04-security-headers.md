# Security Headers
> Part of **Authentication and Security** (GeeksforGeeks Next.js tutorial, section 8). Notes are in my own words.

**Security headers** are short instructions your server sends with a page. They tell the browser what this page is **not** allowed to do.

> **The rule:** set them once for the whole site in `next.config.mjs`, then check them with `curl -I`.

## A small example

```js
// next.config.mjs
const securityHeaders = [
  { key: "X-Content-Type-Options", value: "nosniff" },
  { key: "X-Frame-Options", value: "DENY" },
  { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
  { key: "Permissions-Policy", value: "camera=(), microphone=(), geolocation=()" },
];

export default {
  cacheComponents: true,
  partialPrefetching: true,
  poweredByHeader: false, // do not tell the world which framework you use
  async headers() {
    return [{ source: "/:path*", headers: securityHeaders }];
  },
};
```

`source` says which addresses get the headers. `/:path*` means all of them. Restart the server after a change.

```bash
curl -I http://localhost:3000/
# HTTP/1.1 200 OK
# X-Content-Type-Options: nosniff
# X-Frame-Options: DENY
# Referrer-Policy: strict-origin-when-cross-origin
# Permissions-Policy: camera=(), microphone=(), geolocation=()
```

(`curl -I` asks only for the headers. Other lines are left out here.)

## What each header does

| Header | Protects against | Good value |
|---|---|---|
| `X-Content-Type-Options` | The browser guessing that an uploaded text file is a script | `nosniff` |
| `X-Frame-Options` | Another site showing your page in a hidden frame to steal clicks (**clickjacking**) | `DENY` or `SAMEORIGIN` |
| `Referrer-Policy` | Leaking your full page address to other sites | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Scripts using camera, microphone or location | `camera=(), microphone=()` |
| `Strict-Transport-Security` (HSTS) | Visits over unsafe HTTP | `max-age=31536000` |
| `Content-Security-Policy` (CSP) | Foreign scripts running on your page (**XSS**) | See below |

**Be careful with HSTS.** The browser remembers it for the whole `max-age`. Add it only when the site works on HTTPS. Add `includeSubDomains` only if **all** your subdomains do too. Browsers ignore this header on plain HTTP.

## Content Security Policy (CSP)
A CSP is a **guest list**: from where may this page load scripts, styles, images and so on? Everything else is blocked.

| Directive | Controls | Example |
|---|---|---|
| `default-src` | Everything without its own rule | `'self'` = only my site |
| `script-src` | JavaScript | `'self' 'unsafe-inline'` |
| `style-src` | CSS | `'self' 'unsafe-inline'` |
| `img-src` | Images | `'self' data: https://images.example.com` |
| `connect-src` | `fetch` from the browser | `'self' https://api.example.com` |
| `frame-ancestors` | Who may show my page in a frame | `'none'` |
| `object-src`, `base-uri`, `form-action` | Old plugins, base address, where forms go | `'none'`, `'self'`, `'self'` |

### The simple CSP
It works with pages that are built once, so it fits Cache Components:

```js
// next.config.mjs
const isDev = process.env.NODE_ENV === "development";

const csp = [
  "default-src 'self'",
  // React needs eval in development only
  `script-src 'self' 'unsafe-inline'${isDev ? " 'unsafe-eval'" : ""}`,
  "style-src 'self' 'unsafe-inline'",
  "img-src 'self' data: blob:",
  "font-src 'self'",
  "object-src 'none'",
  "base-uri 'self'",
  "form-action 'self'",
  "frame-ancestors 'none'",
].join("; ");

export default {
  cacheComponents: true,
  partialPrefetching: true,
  poweredByHeader: false,
  async headers() {
    return [
      {
        source: "/:path*",
        headers: [
          { key: "Content-Security-Policy", value: csp },
          { key: "X-Content-Type-Options", value: "nosniff" },
          { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
        ],
      },
      // One more header, only for the admin pages
      { source: "/admin/:path*", headers: [{ key: "Cache-Control", value: "private, no-store" }] },
    ];
  },
};
```

```js
// src/app/admin/page.js
export default function AdminPage() {
  return <h1>Admin</h1>;
}
```

```bash
curl -I http://localhost:3000/
# Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; ...
# X-Content-Type-Options: nosniff
# Referrer-Policy: strict-origin-when-cross-origin

curl -I http://localhost:3000/admin
# Cache-Control: private, no-store      (and the headers above)
```

**Why `'unsafe-inline'`?** Next.js puts small scripts directly into the HTML. Without this word (or a nonce), the browser blocks them and the page stops working. The price: a script that an attacker manages to put into your HTML would run too. Scripts from **other sites** stay blocked.

### The strict CSP, with a nonce
A **nonce** is a random word, new for each request. Only scripts that carry today's word may run. Next.js adds it to its own scripts if it finds it in the CSP of the **request**, so we set it in `proxy.js`.

This needs a page made fresh for every request. The finished shell of Cache Components has no nonce in it, so the two do not fit together. This example is for an app with Cache Components **off**:

```js old
// src/proxy.js
import { NextResponse } from "next/server";

export function proxy(request) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const dev = process.env.NODE_ENV === "development" ? " 'unsafe-eval'" : "";
  const csp = [
    "default-src 'self'",
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'${dev}`,
    "style-src 'self' 'unsafe-inline'",
    "object-src 'none'",
    "base-uri 'self'",
    "frame-ancestors 'none'",
  ].join("; ");

  const headers = new Headers(request.headers);
  headers.set("Content-Security-Policy", csp); // Next.js reads the nonce here
  const response = NextResponse.next({ request: { headers } });
  response.headers.set("Content-Security-Policy", csp); // the browser obeys this
  return response;
}

export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"],
};
```

```js old
// src/app/page.js
import { connection } from "next/server";

export default async function HomePage() {
  await connection(); // fresh for every request, so the nonce can be added
  return <h1>Strict page</h1>;
}
```

```bash
curl -I http://localhost:3000/
# content-security-policy: default-src 'self'; script-src 'self' 'nonce-ZDE0YzY3...' 'strict-dynamic'; ...
```

In the HTML, every script tag now has `nonce="..."`. In the browser I then added an image with an inline script (`onerror="..."`) to the page. It did **not** run, and the console said: *Executing inline event handler violates the following Content Security Policy directive*.

| | Simple CSP | Nonce CSP |
|---|---|---|
| Set in | `next.config.mjs` | `proxy.js` |
| Pages built once, CDN cache | Yes | No, every page is made per request |
| Stops injected inline scripts | No | Yes |
| Choose it for | Most sites | Sites with very sensitive data |

## Try a CSP safely
Use the name `Content-Security-Policy-Report-Only` first. The browser then only **reports** problems in the console (F12) and blocks nothing. When the console is clean, use the real name.

## Headers for one route only
In a route handler you can set them on the response:

```js
// src/app/api/secret/route.js
export async function GET(request) {
  return Response.json(
    { path: request.nextUrl.pathname },
    { headers: { "Cache-Control": "private, no-store" } }
  );
}
```

For headers that depend on the request, use [Proxy](../07-api-and-backend/04-middleware.md).

## What headers can't do
They are a second wall, not the first. You still need to:
- check the login next to the data: [JWT and Sessions](02-jwt-and-sessions.md)
- check all input: [Building and Managing API Routes](../07-api-and-backend/02-building-and-managing-api-routes.md)
- avoid `dangerouslySetInnerHTML` with text from users. React makes normal `{text}` safe for you.

## Older way
- `X-XSS-Protection` is in many old lists. Browsers no longer use it. Skip it and use a CSP.
- `Feature-Policy` is the old name of `Permissions-Policy`.
- `X-Frame-Options` is replaced by `frame-ancestors` in the CSP. Sending both is fine for very old browsers.
- Nonce examples from Next.js 15 and before use `middleware.js`. Now the file is `proxy.js`.

## Common mistakes
- Copying a CSP and not opening the site. Check the console: maps, fonts or analytics may be blocked.
- Forgetting `connect-src` for an API on another address. Then `fetch` fails.
- Setting HSTS with `includeSubDomains` while one subdomain still uses HTTP.
- Leaving out `'unsafe-eval'` in development, which gives errors, or leaving it **in** for production.
- Testing only in the code. Look at the real answer with `curl -I https://your-site.com`.

## Quick practice
1. Which header stops another site from showing your page in a frame?
2. Your page loads images from `https://cdn.example.com`, but they are blocked. What do you change?
3. Why does a nonce not fit pages that are built once?

<details><summary>Answers</summary>

1. `Content-Security-Policy` with `frame-ancestors 'none'` (older: `X-Frame-Options: DENY`).
2. Add the address to `img-src`: `img-src 'self' https://cdn.example.com`.
3. The nonce must be new for every request, but such a page has the same HTML for everybody.

</details>

**One line to remember:** set the headers once in `next.config.mjs`, and trust only what `curl -I` shows.

---
← [Environment Variables](03-environment-variables.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
