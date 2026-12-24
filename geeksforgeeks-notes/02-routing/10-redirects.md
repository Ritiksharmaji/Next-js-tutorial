# Redirects
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

A **redirect** sends a visitor from one URL to **another URL**. The address in the browser changes.

> **The rule:** old URL that you know now → **`next.config.mjs`**. A decision about this user → **`redirect()`** in code.

## A small example
Your page `/about-us` is now `/about`. Old links must still work:

```js
// next.config.mjs
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  async redirects() {
    return [
      { source: "/about-us", destination: "/about", permanent: true },
      { source: "/sale", destination: "/offers/summer", permanent: false },
      { source: "/blog/:slug", destination: "/news/:slug", permanent: true },
    ];
  },
};

export default nextConfig;
```

```js
// src/app/about/page.js
export default function AboutPage() {
  return <h1>About</h1>;
}
```

| Open | You land on | Status |
|---|---|---|
| `/about-us` | `/about` | 308 |
| `/sale` | `/offers/summer` | 307 |
| `/blog/rain` | `/news/rain` | 308 |
| `/sale?ref=mail` | `/offers/summer?ref=mail` | 307, the `?` part is kept |

Restart `npm run dev` after a change in this file if you do not see it.

## Temporary or permanent?

| | Temporary (**307**) | Permanent (**308**) |
|---|---|---|
| Meaning | "For now, go there" | "It moved for good" |
| Browser remembers it | No | **Yes** |
| Search engines | Keep the old URL | Move to the new URL |
| Example | A sale, a login check | A page got a new name |

**Not sure? Use temporary.** A wrong permanent redirect stays in the visitors' browsers, and you cannot delete it there.

You may know 301 and 302. 308 and 307 are the same ideas, but they also keep the request type: a `POST` stays a `POST`.

## The five ways

| Way | Where | Status | Use for |
|---|---|---|---|
| `redirects` | `next.config.mjs` | 307 / 308 | Known old → new URLs |
| `redirect()` | Page, Server Action, `route.js` | 307 (303 for a form) | After saving, no access |
| `permanentRedirect()` | The same places | 308 | The item has a new URL |
| `NextResponse.redirect` | `proxy.js` | Your choice, 307 by default | A check before many pages |
| `router.push` / `replace` | Client Component | None | Clicks. See [Navigating in Code](08-navigate-between-pages.md) |

### 1. `redirects` in the config
Patterns for `source`:

| Pattern | Matches | Does not match |
|---|---|---|
| `/blog/:slug` | `/blog/rain` | `/blog/a/b`, `/blog` |
| `/blog/:slug*` | `/blog`, `/blog/a`, `/blog/a/b` | `/my/blog/a` |
| `/post/:id(\\d+)` | `/post/12` | `/post/abc` |

Capital letters do not matter here: `/About-Us` matches too.

### 2. `redirect()` in a page
Send people without a name cookie to the login:

```js
// src/app/account/page.js
import { Suspense } from "react";
import { cookies } from "next/headers";
import { redirect } from "next/navigation";

async function Account() {
  const user = (await cookies()).get("user");
  if (!user) redirect("/login");
  return <h1>Hello {user.value}</h1>;
}

export default function AccountPage() {
  return (
    <Suspense fallback={<p>Checking...</p>}>
      <Account />
    </Suspense>
  );
}
```

```js
// src/app/login/page.js
export default function LoginPage() {
  return <h1>Please log in</h1>;
}
```

Without the cookie, "Checking..." shows for a moment and then `/login` opens.

Here the status is **200**, not 307. The page had already started with "Checking...", so the redirect is done in the browser. For a real 307 before anything is shown, use way 4.

(A cookie with a name is only an example. Real login checks are in [JWT and Sessions](../08-authentication-and-security/02-jwt-and-sessions.md).)

### 3. `permanentRedirect()`
The page is only a sign to the new place:

```js
// src/app/team/page.js
import { permanentRedirect } from "next/navigation";

export default function TeamPage() {
  permanentRedirect("/about");
}
```

`/team` answers with **308** and goes to `/about`.

### 4. `NextResponse.redirect` in `proxy.js`
**Proxy** is code that runs **before** the page. Good for one check in front of many pages:

```js
// src/proxy.js
import { NextResponse } from "next/server";

export function proxy(request) {
  if (!request.cookies.has("user")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
}

export const config = { matcher: "/admin/:path*" };
```

```js
// src/app/admin/page.js
export default function AdminPage() {
  return <h1>Admin</h1>;
}
```

`/admin` without the cookie → **307** to `/login`. The URL must be complete, so we write `new URL("/login", request.url)`. More: [Middleware (now Proxy)](../07-api-and-backend/04-middleware.md).

**The order:** config redirects → proxy → page.

### 5. In the browser
`redirect()` does not work in `onClick`. Use `router.push`.

## Redirect or rewrite?

| | Redirect | Rewrite |
|---|---|---|
| Address bar | **Changes** | Stays the same |
| Visitor knows | Yes | No |
| Example | `/about-us` → `/about` | Show `/shop-v2` under `/shop` |

## Older way

| Older | Now |
|---|---|
| `return { redirect: { destination: "/login", permanent: false } }` in `getServerSideProps` | `redirect("/login")` |
| `middleware.js` with `export function middleware` | `proxy.js` with `export function proxy` |
| `res.redirect("/login")` in an API route | `redirect("/login")` in `route.js` |

With Cache Components off, and no `loading.js`, `redirect()` in a page usually gives a real 307, because nothing was sent before.

## Common mistakes
- `redirect()` inside `try`. It works by throwing an error, and `catch` stops it.
- A loop: `/a` → `/b` and `/b` → `/a`. The browser says "too many redirects".
- A proxy that also guards `/login` itself. That is a loop too.
- `permanent: true` for a test.
- Forgetting `permanent` in the config. It is needed.

## Quick practice
1. `/contact-us` is now `/contact`, forever. Which way, and which status?
2. Which status for a one-week sale page?
3. After a Server Action saves an order, how do you open `/orders`?

<details><summary>Answers</summary>

1. `redirects` in `next.config.mjs` with `permanent: true`: 308.
2. 307, temporary.
3. `redirect("/orders")`, after the `try/catch`.

</details>

**One line to remember:** known move → config; decision in code → `redirect()`; 307 is for now, 308 is forever.

---
← [Getting the Current Route](09-get-current-route.md) | [Section overview](README.md) · [Quick view](notes.md) | [Internationalization (i18n) Routing](11-internationalization.md) →
