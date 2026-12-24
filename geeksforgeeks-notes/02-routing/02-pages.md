# Pages
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

A **page** is the content of one URL. It is a React component in a file named **`page.js`**.

> **The rule:** `page.js` must **export default** a component. Next.js gives it two props: **`params`** and **`searchParams`**. Both are promises, so you **`await`** them.

## The smallest page

```js
// src/app/contact/page.js
export const metadata = { title: "Contact us" };

export default function ContactPage() {
  return <p>Call 100-200-300</p>;
}
```

`/contact` shows the text. `metadata` sets the title in the browser tab.

| Point | Must it be so? |
|---|---|
| The file name is `page.js` | **Yes** (`.jsx` and `.tsx` also work) |
| `export default` | **Yes** |
| The function is called `Page` | No, any name |
| It runs on the server | Yes, unless line 1 is `"use client"` |
| It can be `async` | Yes, on the server |

## The two props

Take the file `src/app/shop/[category]/page.js` and this URL:

```
/shop/shoes?sort=price&size=8
      └─┬─┘ └──────┬────────┘
     params    searchParams
```

| Prop | Comes from | Value here |
|---|---|---|
| **`params`** | The `[ ]` folder names | `{ category: "shoes" }` |
| **`searchParams`** | The part after `?` | `{ sort: "price", size: "8" }` |

```js
// src/app/shop/[category]/page.js
import { Suspense } from "react";

async function Products({ params, searchParams }) {
  const { category } = await params;
  const { sort = "name", size } = await searchParams;

  return (
    <ul>
      <li>Category: {category}</li>
      <li>Sort by: {sort}</li>
      <li>Size: {size ?? "all"}</li>
    </ul>
  );
}

export default function ShopPage(props) {
  return (
    <main>
      <h1>Shop</h1>
      <Suspense fallback={<p>Loading products...</p>}>
        <Products {...props} />
      </Suspense>
    </main>
  );
}
```

| URL | Category | Sort by | Size |
|---|---|---|---|
| `/shop/shoes?sort=price&size=8` | shoes | price | 8 |
| `/shop/bags` | bags | name | all |

`sort = "name"` is the default, used when the URL has no `sort`.

## Why is `Suspense` there?
At **build time** nobody has typed a URL yet, so Next.js cannot know the values.

- The heading "Shop" does not need them. It is ready early.
- The part inside `Suspense` does. The visitor first gets "Loading products...", and then the real list.

**The easy way to remember it:** the component that awaits goes **inside** `Suspense`, and `page.js` only passes the props down.

Without `Suspense` the build stops:

```js no-run
// src/app/wrong/page.js
export default async function Page({ searchParams }) {
  const { sort } = await searchParams; // wrong: nothing around it to show first
  return <p>{sort}</p>;
}
```

```
Error: Route "/wrong": Next.js encountered uncached or runtime data during prerendering.
```

There are other ways: a `loading.js` file in the folder wraps the whole page for you. For `params` you can also list the values early, see [Dynamic Route Segments](04-dynamic-route-segments.md).

## What can `searchParams` contain?
The user can type anything, so check it.

| URL | `await searchParams` | Note |
|---|---|---|
| `/shop/bags` | `{}` | No `?`, so an empty object |
| `?size=8` | `{ size: "8" }` | **Text**, not a number |
| `?size=` | `{ size: "" }` | Empty text |
| `?size=8&size=9` | `{ size: ["8", "9"] }` | The same name twice gives an **array** |

Turn it into a number when you need one, for example a page number:

```js
// src/app/orders/page.js
import { Suspense } from "react";

const orders = ["Pen", "Ink", "Bag", "Cup", "Mat"];
const PER_PAGE = 2;

async function OrderList({ searchParams }) {
  const { page } = await searchParams;
  const n = Math.max(1, Number(page) || 1);
  const start = (n - 1) * PER_PAGE;
  return <p>Page {n}: {orders.slice(start, start + PER_PAGE).join(", ")}</p>;
}

export default function OrdersPage({ searchParams }) {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <OrderList searchParams={searchParams} />
    </Suspense>
  );
}
```

| URL | You see |
|---|---|
| `/orders` | Page 1: Pen, Ink |
| `/orders?page=2` | Page 2: Bag, Cup |
| `/orders?page=abc` | Page 1: Pen, Ink |

## In a Client Component page
A Client Component cannot be `async`. Use React's **`use()`** in place of `await`:

```js
// src/app/colors/page.js
"use client";
import { Suspense, use } from "react";

function Color({ searchParams }) {
  const { name } = use(searchParams);
  return <p>Color: {name ?? "none"}</p>;
}

export default function ColorsPage({ searchParams }) {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Color searchParams={searchParams} />
    </Suspense>
  );
}
```

`/colors?name=red` shows **Color: red**.

## `params` or `searchParams`?

| Use | For | Example |
|---|---|---|
| **`params`** | **Which** thing | `/shop/shoes` |
| **`searchParams`** | **How** to show it: filter, sort, page number | `?sort=price` |

A `layout.js` gets `params` but **not** `searchParams`.

## Older way

| Version | How |
|---|---|
| Next 14 and before | `params.category`, no `await` |
| Next 15 | `await params`. Without `await` it still works, with a warning |
| Next 16 | `await` is a must. Without it you get `undefined` |

In Next 15, or with Cache Components off, you can `await` directly in the page, without `Suspense`:

```js old
// src/app/shop/page.js
export default async function ShopPage({ searchParams }) {
  const { sort = "name" } = await searchParams;
  return <p>Sort by: {sort}</p>;
}
```

In the Pages Router, a page was `pages/shop.js`, and the values came from `useRouter().query`.

## Common mistakes
- Forgetting `await`. Then `category` is `undefined`.
- Awaiting at the top of the page with no `Suspense` (new apps).
- `size === 8`. It is text: use `Number(size) === 8`.
- Trusting the URL. Always have a default value.

## Quick practice
For `src/app/shop/[category]/page.js` and `/shop/hats?color=red&color=blue`:

1. What is `params`?
2. What is `searchParams.color`?
3. Where does the component with `await searchParams` go?

<details><summary>Answers</summary>

1. `{ category: "hats" }`.
2. `["red", "blue"]`, an array.
3. Inside `<Suspense>`.

</details>

**One line to remember:** `params` says which page, `searchParams` says how to show it, and both need `await`.

---
← [Routing in Next.js](01-routing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Nested Routes](03-nested-routes.md) →
