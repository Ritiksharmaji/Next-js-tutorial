# Data Fetching Methods
> Part of **Data Fetching** (GeeksforGeeks Next.js tutorial, section 5). Notes are in my own words.

**Data fetching** means: getting data from a database, a file or an API, so that the page can show it.

> **The rule:** read data in a **Server Component** with `await`. Then decide one thing: **save** it with `"use cache"`, or read it **fresh** inside `<Suspense>`.

This page compares the ways. The details are on the next pages.

## Example: the same list, two ways

```js
// src/lib/products.js
import { cacheLife } from "next/cache";

async function readProducts() {
  await new Promise((r) => setTimeout(r, 1000)); // pretend slow database
  return [
    { id: 1, name: "Green tea", stock: 14 },
    { id: 2, name: "Black tea", stock: 3 },
  ];
}

// way 1: saved for everyone
export async function getSavedProducts() {
  "use cache";
  cacheLife("hours");
  return readProducts();
}

// way 2: new at each visit
export async function getFreshProducts() {
  return readProducts();
}
```

**Way 1: saved.** The visitor does not wait.

```js
// src/app/products/page.js
import { getSavedProducts } from "@/lib/products";

export default async function ProductsPage() {
  const products = await getSavedProducts();
  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

**Way 2: fresh.** The visitor sees the heading at once and the list after 1 second.

```js
// src/app/stock/page.js
import { Suspense } from "react";
import { getFreshProducts } from "@/lib/products";

async function StockList() {
  const products = await getFreshProducts();
  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>{p.name}: {p.stock}</li>
      ))}
    </ul>
  );
}

export default function StockPage() {
  return (
    <main>
      <h1>Stock now</h1>
      <Suspense fallback={<p>Counting...</p>}>
        <StockList />
      </Suspense>
    </main>
  );
}
```

`next build` shows the difference:

```
├ ○ /products            1h      1d
└ ◐ /stock
```

`○` = made once and saved. `◐` = a ready frame, with a part that is made at each visit.

## All methods in one table

| Method | Runs | When | Good for |
|---|---|---|---|
| Server Component + `"use cache"` | Server | At build, then refreshed after some time | Blog, products, prices |
| Server Component in `<Suspense>` | Server | At each visit | Cart, orders, live stock |
| [Client Component fetch](03-client-side-data-fetching.md) | Browser | After the page is open | Search while typing, live updates |
| [Server Action](04-server-actions.md) | Server | When the user sends a form or clicks | **Changing** data |
| [`route.js`](../03-file-conventions/08-route-js.md) | Server | When someone calls the URL | Mobile app, other sites |

The first three **read**. A Server Action **writes**.

## How to choose

```
Do you change data?                      yes -> Server Action
  | no
Does it depend on typing or clicking?    yes -> Client Component fetch
  | no
Is it the same for all visitors?         yes -> Server Component + "use cache"
  | no
Server Component inside <Suspense>
```

| Page | Choice | Why |
|---|---|---|
| Blog post | `"use cache"` | Same for all, changes rarely |
| "Hello Ravi" | `<Suspense>` + `cookies()` | One visitor only |
| Search box with suggestions | Client | A new request for each word |
| Chat messages | Client | New data while the page is open |
| Contact form | Server Action | It sends data |

## Why the server first?
- The page arrives with the data in the HTML. No empty screen.
- Passwords and API keys stay on the server.
- The browser gets less JavaScript.
- No extra `/api` address is needed for your own pages.

## What if I do neither?
An `await` without `"use cache"` and without `<Suspense>` stops the build:

```
Error: Route "/stock": Next.js encountered uncached or runtime data during prerendering.
```

This is a helpful error. It asks: save it or show it fresh?

## Older way
You will see these a lot, also in GeeksforGeeks pages.

### Pages Router: special functions
The page component could not be `async`. You exported a function next to it, and its `props` came into the page.

**`getStaticProps`** = at build time (SSG). With `revalidate` it is refreshed later (ISR).

```js old
// src/pages/old-products.js
export async function getStaticProps() {
  const products = [{ id: 1, name: "Green tea" }];
  return { props: { products }, revalidate: 60 };
}

export default function OldProducts({ products }) {
  return <p>{products[0].name}</p>;
}
```

**`getServerSideProps`** = at each request (SSR).

```js old
// src/pages/old-cart.js
export async function getServerSideProps(context) {
  const name = context.req.cookies.name ?? "guest";
  return { props: { name } };
}

export default function OldCart({ name }) {
  return <p>Cart of {name}</p>;
}
```

These functions work **only** in `src/pages`. In `src/app` they are a build error.

### App Router in Next 13-15 (Cache Components off)

```js old
// src/app/products/page.js
export const revalidate = 3600; // refresh after 1 hour

export default async function ProductsPage() {
  const products = [{ id: 1, name: "Green tea" }];
  return <p>{products[0].name}</p>;
}
```

### Old to new

| Old name | Old code | Write now |
|---|---|---|
| SSG | `getStaticProps` | `async` component + `"use cache"` |
| ISR | `getStaticProps` + `revalidate: 60` | `"use cache"` + `cacheLife("minutes")` |
| SSR | `getServerSideProps` | `async` component in `<Suspense>` |
| List of pages | `getStaticPaths` | [`generateStaticParams`](../04-rendering/05-generate-static-params.md) |
| CSR | `useEffect` + `fetch` | Same, or a library like SWR |
| `export const revalidate = 60` | App Router, older model | `cacheLife` |
| `fetch(url, { cache: "force-cache" })` | App Router, older model | `"use cache"` around the fetch |

## Common mistakes
- Writing `getServerSideProps` in `src/app`. The build stops: it is not supported there.
- Fetching in `useEffect` for data that the server could read.
- `fetch("http://localhost:3000/api/products")` from your own Server Component. Call `getSavedProducts()` directly.
- Putting `"use cache"` on personal data like a cart.

## Quick practice
Which method?

1. A page "Our team" from a database, changed once a month.
2. The bank balance of the user.
3. A "Delete" button.

<details><summary>Answers</summary>

1. Server Component with `"use cache"` and a long life like `cacheLife("weeks")`.
2. Server Component in `<Suspense>`, not cached.
3. Server Action.

</details>

**One line to remember:** read on the server, save it or stream it; use the client only for typing and live data.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Fetching Data from an API](02-fetching-data-from-an-api.md) →
