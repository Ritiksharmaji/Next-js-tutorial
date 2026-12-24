# Custom Error Page
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

An **error page** is what the user sees when something goes wrong. Next.js has simple ones. You replace them with your own by adding files with **special names**.

> **The rule:** `not-found.js` = the page does not exist. `error.js` = the code crashed. `global-error.js` = the root layout itself crashed.

## The three files

| File | Shown when | Type | Has `<html>`? |
|---|---|---|---|
| `src/app/not-found.js` | Unknown URL, or you call `notFound()` | Server Component is fine | No |
| `src/app/error.js` | A page or component throws an error | **Client Component** | No |
| `src/app/global-error.js` | The root layout throws an error | **Client Component** | **Yes** |

## Example 1: page not found (404)
```js
// src/app/not-found.js
import Link from "next/link";
import styles from "./message.module.css";

export const metadata = { title: "Page not found" };

export default function NotFound() {
  return (
    <main className={styles.box}>
      <p className={styles.code}>404</p>
      <h1>We cannot find this page</h1>
      <p>The link may be old, or the address has a typing mistake.</p>
      <Link href="/">Go to the home page</Link>
    </main>
  );
}
```

```css
/* src/app/message.module.css */
.box { max-width: 480px; margin: 80px auto; padding: 24px; text-align: center; }
.code { font-size: 64px; font-weight: bold; color: #7c3aed; }
.box a, .box button { display: inline-block; margin: 16px 8px 0; padding: 10px 16px; border: 1px solid #7c3aed; border-radius: 8px; }
```

**Try it:** open `/no-such-page`. You see your page, inside your normal layout. The server answers with status **404**.

### Not found inside a page
The URL is right, but the product does not exist. Call `notFound()`.

```js
// src/app/shop/[id]/page.js
import { notFound } from "next/navigation";

const products = { 1: "Tea", 2: "Coffee" };

export function generateStaticParams() {
  return [{ id: "1" }, { id: "2" }];
}

export default async function ProductPage({ params }) {
  const { id } = await params;
  const name = products[id];
  if (!name) notFound();
  return <h1>{name}</h1>;
}
```

```js
// src/app/shop/[id]/not-found.js
import Link from "next/link";

export default function ProductNotFound() {
  return (
    <main>
      <h1>This product is gone</h1>
      <Link href="/shop/1">See our tea</Link>
    </main>
  );
}
```

`/shop/2` shows Coffee. `/shop/99` shows "This product is gone". Next.js uses the **nearest** `not-found.js`.

**About the status code:** `/no-such-page` always gives 404. For `/shop/99` I got status **200** on the first visit and 404 after that. On the first visit Next.js has already started to send the page when it finds out that the product is missing. It adds a `noindex` tag, so search engines still do not save the page.

## Example 2: something crashed
```js
// src/app/error.js
"use client";

import { useEffect } from "react";
import Link from "next/link";
import styles from "./message.module.css";

export default function ErrorPage({ error, retry }) {
  useEffect(() => {
    // Send it to your error service here
    console.error(error);
  }, [error]);

  return (
    <main className={styles.box} role="alert">
      <h1>Something went wrong</h1>
      <p>It is our mistake, not yours. Please try again.</p>
      {error?.digest && <p>Error number: {error.digest}</p>}
      <button type="button" onClick={() => retry()}>Try again</button>
      <Link href="/">Home page</Link>
    </main>
  );
}
```

To see it, we need a page that breaks on purpose:

```js
// src/app/break/page.js
"use client";

import { useState } from "react";

export default function BreakPage() {
  const [broken, setBroken] = useState(false);
  if (broken) throw new Error("Test error");
  return (
    <button type="button" onClick={() => setBroken(true)}>
      Break this page
    </button>
  );
}
```

**Try it** with `npm run build` and `npm start`: open `/break` and click. Your error page appears. Click **Try again** and the button comes back. In `npm run dev` you also see a developer window on top of it.

| Prop | What it is |
|---|---|
| `error` | The thing that was thrown |
| `error.message` | In production, errors from the **server** have a general text here, so secrets do not leak |
| `error.digest` | A code for a server error. Find the same code in your server log |
| `retry()` | Loads the data again and renders again |

### Where does `error.js` work?
It catches errors in the pages **below** it, not in the `layout.js` of the same folder.

```text
src/app/
├── layout.js          ← error here → global-error.js
├── error.js
└── shop/
    ├── layout.js      ← error here → src/app/error.js
    ├── error.js
    └── page.js        ← error here → src/app/shop/error.js
```

With `shop/error.js`, only the shop part changes. The menu from the layouts above stays usable.

**Not caught:** errors in a click handler such as `onClick`. They happen after rendering. Use `try / catch` and state there.

## Example 3: the last safety net
```js
// src/app/global-error.js
"use client";

export default function GlobalError({ retry }) {
  return (
    <html lang="en">
      <body style={{ fontFamily: "sans-serif", textAlign: "center", padding: 80 }}>
        <title>Something went wrong</title>
        <h1>The site has a problem</h1>
        <button type="button" onClick={() => retry()}>Try again</button>
      </body>
    </html>
  );
}
```

It replaces the root layout, so it needs its own `<html>` and `<body>`. Your `globals.css` is not there, so keep the style simple.

## Is it an error page or a message?

| Situation | Use |
|---|---|
| Wrong password, empty field | A message in the form. See [Form Validation](04-form-validation.md) |
| Product does not exist | `notFound()` |
| Database is down, bug in the code | `error.js` |

## Older way

| Older code | Now |
|---|---|
| `pages/404.js` | `src/app/not-found.js` |
| `pages/500.js` and `pages/_error.js` | `error.js` and `global-error.js` |
| `error.js` with the prop `reset` | `retry` (stable since 16.3) |

**In Next 15,** `retry` does not exist. Use `reset`:

```js no-run
// src/app/error.js  (Next 15)
"use client";
export default function ErrorPage({ error, reset }) {
  return <button onClick={() => reset()}>Try again</button>;
}
```

`reset()` renders again but does **not** load the data again. That is why `retry()` is better for server errors.

## Common mistakes
- Forgetting `"use client"` in `error.js`. The build stops.
- Naming the file `404.js` or `notfound.js` in `app/`. The name must be `not-found.js`.
- Showing `error.message` to users. It is for developers.
- Putting `notFound()` inside `try / catch`. It works by throwing, so your `catch` stops it.
- No link or button on the page. Always give the user a next step.

## Quick practice
1. The user opens `/shp` and not `/shop`. Which file is shown?
2. Why does `global-error.js` need `<html>`?
3. An `onClick` function throws an error. Does `error.js` appear?

<details><summary>Answers</summary>

1. `src/app/not-found.js`.
2. It replaces the root layout, which normally writes `<html>`.
3. No. Event handlers run after rendering. Use `try / catch`.

</details>

**One line to remember:** missing page → `not-found.js`; crash → `error.js`; crash in the root layout → `global-error.js`.

---
← [Form Validation](04-form-validation.md) | [Section overview](README.md) · [Quick view](notes.md) | [Skeleton Loading](06-skeleton-loading.md) →
