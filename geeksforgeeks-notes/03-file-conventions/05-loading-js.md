# loading.js
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

`loading.js` is the screen a visitor sees **while the page is still waiting for data**.

> **The rule:** put `loading.js` next to `page.js`. Next.js shows it at once and replaces it when the page is ready.

Everyday example: the sign "Your order is being prepared" at a food counter.

## Example: a slow news page

```js
// src/app/news/loading.js
export default function Loading() {
  return <p role="status">Loading news...</p>;
}
```

```js
// src/app/news/page.js
async function getNews() {
  await new Promise((r) => setTimeout(r, 2000)); // pretend slow database
  return ["New tea arrived", "Shop open on Sunday"];
}

export default async function NewsPage() {
  const news = await getNews();
  return (
    <ul>
      {news.map((item) => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  );
}
```

Open `/news`:

| Time | Screen |
|---|---|
| 0 s | Loading news... |
| 2 s | The two news lines |

There is no `useState` and no `if (loading)`. Without `loading.js`, this page would not even build, because the waiting part must be inside a `<Suspense>`.

## How it works
Next.js puts your file around the page:

```js no-run
<Layout>
  <Suspense fallback={<Loading />}>
    <Page />
  </Suspense>
</Layout>
```

- `loading.js` is made at build time, so it is ready at once. The build table shows `◐ /news`.
- The server sends it first and then sends the page **in the same response**. This is called **streaming**.

The layout is outside, so the menu stays visible and works while the page loads.

## What does it cover?

| Slow thing | Covered? | Why |
|---|---|---|
| `page.js` in the same folder | Yes | It is inside |
| Pages in folders below | Yes | Also inside. A nearer `loading.js` wins |
| `layout.js` in the same folder | **No** | It is outside. Use `<Suspense>` in the layout |
| `fetch` in `useEffect` in the browser | **No** | Suspense does not see it. Use your own `loading` state |
| A click on a button | **No** | Use `useActionState` or `useTransition` |

## `loading.js` or `<Suspense>`?
`loading.js` hides the **whole** page. `<Suspense>` hides only the slow part, and the rest shows at once.

```js
// src/app/weather/page.js
import { Suspense } from "react";

async function Temperature() {
  await new Promise((r) => setTimeout(r, 1500));
  return <p>24 degrees</p>;
}

export default function WeatherPage() {
  return (
    <main>
      <h1>Weather in Pune</h1>
      <Suspense fallback={<p>Reading the temperature...</p>}>
        <Temperature />
      </Suspense>
    </main>
  );
}
```

| | `loading.js` | `<Suspense>` |
|---|---|---|
| Covers | The whole page | The part you choose |
| Work for you | One file | A small component for the slow part |
| Good for | Page where everything waits | Page with a ready heading and one slow box |

**If something can be shown at once, choose `<Suspense>`.**

## Make a good loading screen
Show grey boxes in the shape of the real page (a **skeleton**). Then the page does not jump.

```js
// src/app/gallery/loading.js
export default function Loading() {
  return (
    <div role="status" aria-label="Loading gallery">
      {[1, 2, 3].map((n) => (
        <div key={n} style={{ height: 80, margin: 8, background: "#ddd" }} />
      ))}
    </div>
  );
}
```

```js
// src/app/gallery/page.js
export default async function GalleryPage() {
  await new Promise((r) => setTimeout(r, 1000));
  return <p>Three photos</p>;
}
```

A nicer one with animation: [Skeleton Loading](../11-practice-examples/06-skeleton-loading.md).

## The status code is already 200
The first part of the answer is sent before the page is finished. So the status is already **200**. If the page calls `notFound()` later, the visitor sees the not-found screen, but the status stays 200. Next.js adds a `noindex` tag for search engines. More in [not-found.js](06-not-found-js.md).

## I do not see my loading screen
- The page is static or cached: nothing waits, so nothing is shown. That is good.
- The data is very quick. Add a wait of 2 seconds for a test.
- The slow code is in the layout, not in the page.

## Older way
- **Cache Components off (Next 13-15):** `loading.js` works the same. But without it a slow page still builds. The visitor just waits.
- **Pages Router:** no such file. People listened to `router.events` and showed a bar by hand.

## Common mistakes
- Fetching data inside `loading.js`. It must be ready at once.
- One `loading.js` at the root for all pages. Each section should have its own fitting one.
- Expecting props. `loading.js` gets none.
- Adding `loading.js` to a page that fetches in `useEffect`.

## Quick practice
1. `src/app/shop/loading.js` exists. `/shop/cart` is slow and has no `loading.js`. What is shown?
2. The heading is ready, only the price is slow. Which way is better?
3. The user name in the layout is slow. Does `loading.js` help?

<details><summary>Answers</summary>

1. The loading screen of `shop`. It covers the folders below.
2. `<Suspense>` around the price.
3. No. Put `<Suspense>` around the name in the layout.

</details>

**One line to remember:** `loading.js` = automatic `<Suspense>` around the whole page.

---
← [template.js](04-template-js.md) | [Section overview](README.md) · [Quick view](notes.md) | [not-found.js](06-not-found-js.md) →
