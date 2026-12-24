# not-found.js
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

`not-found.js` is your own **404 screen**: the page a visitor sees when something does not exist.

> **The rule:** `src/app/not-found.js` is used for every unknown URL. In other folders the file is used when your code calls `notFound()`.

## Example 1: unknown URLs

```js
// src/app/not-found.js
import Link from "next/link";

export const metadata = { title: "Page not found" };

export default function NotFound() {
  return (
    <main>
      <h1>We could not find this page</h1>
      <Link href="/">Go to the home page</Link>
    </main>
  );
}
```

Open `/abc`. You see this screen, inside your root layout. The status is **404**. Without the file, Next.js shows its own simple 404 page.

## Example 2: the URL is right, the item is missing
`/books/[id]` is a real route, but book 99 does not exist. Only your code can know that. So you call `notFound()`.

```js
// src/lib/books.js
const books = { 1: "Malgudi Days", 2: "The Guide" };

export function getBook(id) {
  return books[id];
}
```

```js
// src/app/books/[id]/page.js
import { Suspense } from "react";
import { notFound } from "next/navigation";
import { getBook } from "@/lib/books";

async function Book({ params }) {
  const { id } = await params;
  const book = getBook(id);
  if (!book) notFound();
  return <h1>{book}</h1>;
}

export default function BookPage({ params }) {
  return (
    <Suspense fallback={<p>Looking for the book...</p>}>
      <Book params={params} />
    </Suspense>
  );
}
```

```js
// src/app/books/not-found.js
import Link from "next/link";

export default function BookNotFound() {
  return (
    <p>
      We do not have this book. <Link href="/">Back</Link>
    </p>
  );
}
```

| URL | What you see | Which file |
|---|---|---|
| `/books/1` | Malgudi Days | `books/[id]/page.js` |
| `/books/99` | We do not have this book | `books/not-found.js` |
| `/abc` | We could not find this page | `app/not-found.js` |
| `/books/1/xyz` | We could not find this page | `app/not-found.js` |

**Look at the last row.** A URL that matches no route always gets the **root** file, even if it starts with `/books`.

## How `notFound()` works
- It **stops** the function. Code after it does not run, so no `return` is needed.
- Next.js looks for the nearest `not-found.js`: same folder, then the folder above, up to the root.

| Where can I call it? | OK? |
|---|---|
| Server Component (page, part of a page) | Yes |
| `route.js` | Yes, the answer is an empty 404 |
| Inside `try { }` with a `catch` that hides everything | **No**: it works by throwing, and your `catch` eats it |

## The status code: 404 or 200?

| Case | Status | Why |
|---|---|---|
| Unknown URL `/abc` | 404 | Known before the page starts |
| `/books/99` in the example | **200** | The loading text was already sent. The status cannot change any more |

In the second case the visitor still sees the right screen, and Next.js adds `<meta name="robots" content="noindex">`, so search engines do not save the page.

If you must have a real 404 status, check the id in [`proxy.js`](../04-rendering/06-edge-functions-and-middleware.md) before the page starts. Keep that check quick.

## not-found or error?

| Situation | File |
|---|---|
| The thing does not exist | `not-found.js` |
| The code crashed, or the database is down | `error.js` |
| The user must log in | Redirect to the login page |

Do not show 404 when the database is down. The visitor would think the book is gone.

## What the file gets
No props: no `params`, no `error`. If you need the wrong path on the screen, use a small Client Component with `usePathname()`.

The root `not-found.js` is sent along with every route of your app. Keep it small: text and links.

## global-not-found.js (experimental)
Some apps have several root layouts and no single one for the 404 page. For them there is `src/app/global-not-found.js`. It writes its own `<html>` and `<body>`. You must switch on `experimental.globalNotFound` in `next.config.mjs`. Most apps do not need it.

## Older way
- **Pages Router:** the file was `pages/404.js`, and `getStaticProps` returned `{ notFound: true }`.
- **Cache Components off (Next 13-15):** if there is no `loading.js` and no `<Suspense>` before it, `/books/99` gets a real 404 status:

```js old
// src/app/books/[id]/page.js
import { notFound } from "next/navigation";

export default async function BookPage({ params }) {
  const { id } = await params;
  if (id === "99") notFound();
  return <h1>Book {id}</h1>;
}
```

## Common mistakes
- File name `notfound.js` or `404.js`. In `src/app` it must be `not-found.js`.
- Expecting `books/not-found.js` for `/books/1/xyz`.
- Calling `notFound()` inside `try/catch`.
- A 404 screen without any link. Give a way back.

## Quick practice
1. `/shop/xyz` matches no route. `src/app/shop/not-found.js` exists. Which screen comes?
2. Do you write `return notFound()`?
3. Why can the status be 200 on a not-found screen?

<details><summary>Answers</summary>

1. The root `not-found.js`. The folder file needs a call of `notFound()`.
2. Not needed. The function stops the code by itself.
3. The first part of the page was already sent with status 200.

</details>

**One line to remember:** unknown URL → root file; missing item → call `notFound()`, nearest file.

---
← [loading.js](05-loading-js.md) | [Section overview](README.md) · [Quick view](notes.md) | [default.js](07-default-js.md) →
