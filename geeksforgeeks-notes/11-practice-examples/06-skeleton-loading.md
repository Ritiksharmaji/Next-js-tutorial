# Skeleton Loading
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

A **skeleton** is a grey copy of the page's shape. It is shown while the real content is loading.

> **The rule:** put the slow part in its own component, wrap it in `<Suspense>`, and give the skeleton as `fallback`. The skeleton must have the **same size** as the real content.

## What we build
A page with a title and three product cards. The title shows at once. The cards need two seconds, so we show three grey cards first.

### Step 1. The skeleton
```js
// src/app/_ui/skeleton.js
import styles from "./skeleton.module.css";

export function Skeleton({ width = "100%", height = 16, radius = 6 }) {
  return <span className={styles.skeleton} style={{ width, height, borderRadius: radius }} />;
}

export function CardsSkeleton({ count = 3 }) {
  return (
    <div role="status">
      <span className={styles.hiddenText}>Loading products</span>
      <ul className={styles.cards} aria-hidden="true">
        {Array.from({ length: count }, (_, i) => (
          <li key={i} className={styles.card}>
            <Skeleton height={120} />
            <Skeleton width="70%" height={20} />
            <Skeleton width="40%" />
          </li>
        ))}
      </ul>
    </div>
  );
}
```

```css
/* src/app/_ui/skeleton.module.css */
.cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 16px; padding: 0; list-style: none; }
.card { display: grid; gap: 8px; align-content: start; height: 200px; padding: 12px; border: 1px solid #ddd; border-radius: 10px; }

.skeleton {
  display: block;
  background: linear-gradient(90deg, #e2e2e2 25%, #f3f3f3 50%, #e2e2e2 75%);
  background-size: 200% 100%;
  animation: shine 1.5s linear infinite;
}

@keyframes shine {
  from { background-position: 200% 0; }
  to { background-position: 0 0; }
}

@media (prefers-reduced-motion: reduce) {
  .skeleton { animation: none; }
}

/* Read by screen readers, not seen on the screen */
.hiddenText { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }
```

### Step 2. The slow component
Here we only pretend to be slow. In a real app this is a database call or a `fetch`.

```js
// src/app/_ui/products.js
import { connection } from "next/server";
import styles from "./skeleton.module.css";

async function getProducts() {
  await connection(); // wait for a real visitor, do not run this in the build
  await new Promise((resolve) => setTimeout(resolve, 2000));
  return [
    { id: 1, name: "Lamp", price: 900 },
    { id: 2, name: "Chair", price: 2400 },
    { id: 3, name: "Shelf", price: 1500 },
  ];
}

export async function Products() {
  const products = await getProducts();
  return (
    <ul className={styles.cards}>
      {products.map((p) => (
        <li key={p.id} className={styles.card}>
          <div style={{ height: 120, background: "#cfe8e4", borderRadius: 6 }} />
          <strong>{p.name}</strong>
          <span>Rs {p.price}</span>
        </li>
      ))}
    </ul>
  );
}
```

### Step 3. Put them together
```js
// src/app/page.js
import { Suspense } from "react";
import { CardsSkeleton } from "./_ui/skeleton";
import { Products } from "./_ui/products";

export default function HomePage() {
  return (
    <main>
      <h1>Our products</h1>
      <Suspense fallback={<CardsSkeleton count={3} />}>
        <Products />
      </Suspense>
    </main>
  );
}
```

**In the browser:** the title and three shining grey cards appear at once. After about two seconds the real cards take their place, and nothing on the page moves.

**How it works:** Next.js sends the title and the skeleton first. The connection stays open. When the data is ready, the server sends the real cards in the same response and the browser swaps them.

## Skeleton, spinner or nothing?

| Waiting for | Use | Why |
|---|---|---|
| A list, card or article | **Skeleton** | You know the shape |
| A button action, like Save | [Spinner](08-spinner-loader.md) | There is no shape to show |
| Something very fast (below about 0.3 s) | Nothing | A flash of grey is worse than a short wait |
| Data that is already cached | Nothing | It is there at once |

## Two places for a skeleton

| | `<Suspense fallback>` | `loading.js` |
|---|---|---|
| Covers | One part of the page | The **whole** page |
| Title and menu of the page | Show at once | Wait too (only the layout shows) |
| Best for | Most pages | Pages where everything is slow |

`loading.js` needs only one file next to `page.js`:

```js
// src/app/offers/loading.js
import { CardsSkeleton } from "../_ui/skeleton";

export default function Loading() {
  return <CardsSkeleton count={3} />;
}
```

```js
// src/app/offers/page.js
import { Products } from "../_ui/products";

export default async function OffersPage() {
  return <Products />;
}
```

More about this file: [loading.js](../03-file-conventions/05-loading-js.md).

## Three rules for a good skeleton
1. **Same size.** Both lists use the same `.card` class with `height: 200px`. If the skeleton is smaller, the page jumps.
2. **Same number, if you know it.** Ten grey cards and then two real ones feels wrong.
3. **Quiet for screen readers.** The grey boxes are `aria-hidden`. One text, "Loading products", is enough.

## Data loaded in the browser
With `useEffect` or a library such as SWR there is no Suspense by default. Choose by hand:

```js
if (!products) return <CardsSkeleton count={3} />;
return <ProductList items={products} />;
```

## When to use a library
**react-loading-skeleton** gives ready-made lines and circles. Material UI has a `Skeleton` component. For a few boxes, the CSS above is enough.

## Older way
- Older pages started with `const [loading, setLoading] = useState(true)` and `useEffect`. It works, but the browser must load JavaScript first and only then ask for the data.
- In Next 15 without Cache Components, you can `await` slow data in a page with no Suspense. The build does not complain; the visitor just waits. With Cache Components, the build stops and asks for `<Suspense>` (or for `use cache`).

## Common mistakes
- Putting `<Suspense>` **inside** the slow component. It must be **around** it, in the parent.
- Doing the `await` in the page itself, above the Suspense. Then the whole page waits.
- A skeleton with another size than the content.
- Animation without `prefers-reduced-motion`.

## Quick practice
1. Where does `<Suspense>` go: in `Products` or in the page?
2. Why does the page not jump when the real cards arrive?
3. You have a slow list and a fast title. `loading.js` or `<Suspense>`?

<details><summary>Answers</summary>

1. In the page, around `<Products />`.
2. The grey cards and the real cards have the same height.
3. `<Suspense>` around the list, so the title shows at once.

</details>

**One line to remember:** wrap the slow part in `<Suspense>` and show a grey copy of the same size.

---
← [Custom Error Page](05-custom-error-page.md) | [Section overview](README.md) · [Quick view](notes.md) | [Popup](07-popup.md) →
