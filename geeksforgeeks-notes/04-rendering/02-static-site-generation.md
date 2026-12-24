# Static Site Generation (SSG)
> Part of **Rendering** (GeeksforGeeks Next.js tutorial, section 4). Notes are in my own words.

**Static Site Generation** means: the HTML is made **once, at build time**, and the same HTML is given to every visitor.

> **The rule:** if a page does not need anything from the visitor and has no uncached data, Next.js makes it static by itself.

Everyday example: a printed menu. It is printed once and everyone reads the same copy.

## Example: a static page
```js
// src/app/about/page.js
export default function AboutPage() {
  return <h1>About our tea shop</h1>;
}
```

Run `npx next build`. The last part of the output is the **route table** (shortened here):

```
Route (app)           Revalidate  Expire
├ ○ /about

○  (Static)  prerendered as static content
```

The sign **○** means static. You did not write any setting for it.

## Read the signs
**This table is the only sure way to know how a page is made.** Look at it after every build.

| Sign | Name | Meaning |
|---|---|---|
| `○` | Static | The whole page was made at build time |
| `◐` | Partial Prerender | A static part, plus parts made for each request |
| `ƒ` | Dynamic | Made on the server for each request |
| `●` | SSG | Older model only: static page from `generateStaticParams` or `getStaticProps` |

`next dev` makes pages again on each request, so you cannot judge this in dev.

## What stays static?

| The page uses... | Static? | Why |
|---|---|---|
| Plain text, imported data | Yes | Same result every time |
| `fs.readFileSync(...)` | Yes | It finishes while building |
| `await` on a slow function or `fetch` | **No** | It is uncached data: cache it or stream it |
| The same `await` inside `"use cache"` | Yes | The result is saved at build time |
| `cookies()`, `headers()`, `searchParams` | **No** | They exist only when a visitor comes |
| `new Date()`, `Math.random()` | **No** | A new value each time. Next.js asks you to choose |

## Static page with data: `"use cache"`
Most real pages read data. Put `"use cache"` in the function that reads it, and the page stays static.

```js
// src/lib/menu.js
import { cacheLife } from "next/cache";

export async function getMenu() {
  "use cache";
  cacheLife("hours");
  await new Promise((r) => setTimeout(r, 500)); // pretend database
  return {
    items: ["Masala tea", "Ginger tea", "Lemon tea"],
    madeAt: new Date().toISOString(),
  };
}
```

```js
// src/app/menu/page.js
import { getMenu } from "@/lib/menu";

export default async function MenuPage() {
  const menu = await getMenu();
  return (
    <main>
      <h1>Menu</h1>
      <ul>
        {menu.items.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
      <p>Made at {menu.madeAt}</p>
    </main>
  );
}
```

The build table now shows a time:

```
Route (app)           Revalidate  Expire
└ ○ /menu                     1h      1d
```

Refresh the page many times with `next start`. **"Made at" does not change.** It is the saved copy.

## How a static page gets new data
`cacheLife` says how long the copy is good.

| `cacheLife(...)` | Refresh after | Thrown away after |
|---|---|---|
| `"minutes"` | 1 minute | 1 hour |
| `"hours"` | 1 hour | 1 day |
| `"days"` | 1 day | 1 week |
| `"max"` | 30 days | 1 year |

- **Refresh after** (`revalidate`): the next visitor still gets the old copy, and a new one is made in the background.
- **Thrown away after** (`expire`): if nobody came for this long, the next visitor waits for a new copy.

This "static, but updated later" idea is called **ISR** (Incremental Static Regeneration). To refresh right after a change, use a tag: see [Server Actions](../05-data-fetching/04-server-actions.md).

## A page can be partly static
In the current model you do not have to choose for the whole page. The static part is called the **static shell**. A personal part can wait inside `<Suspense>`. This is **Partial Prerendering**, sign `◐`. See [Server-Side Rendering](03-server-side-rendering.md).

For many pages of one shape, like `/blog/[slug]`, see [generateStaticParams](05-generate-static-params.md).

## When to use it

| Page | Static? | Why |
|---|---|---|
| About, help, landing page | Yes | Same for everyone |
| Blog post, product page | Yes, with `"use cache"` | Changes sometimes |
| Cart, dashboard | Only the shell | Different for each person |

Good things: very fast, little server work, and search engines get ready HTML.

## Older way
**1. Next 13-15, or Cache Components off.** (An app made with Next 15 works like this.) A page with an uncached `await` but no `cookies()` is still static, and you set the refresh time with an export:

```js old
// src/app/menu/page.js
export const revalidate = 60; // seconds

export default function MenuPage() {
  return <p>Made at {new Date().toISOString()}</p>;
}
```

The table shows `○ /menu` with `1m`. With Cache Components on, this export is a build error. **Write now:** `"use cache"` + `cacheLife`.

**2. Pages Router.** The data came from `getStaticProps`:

```js old
// src/pages/old-menu.js
export async function getStaticProps() {
  return { props: { items: ["Tea", "Coffee"] }, revalidate: 60 };
}

export default function OldMenu({ items }) {
  return <p>{items.join(", ")}</p>;
}
```

**Write now:** an `async` page that calls a cached function.

## SSG is not "static export"
SSG = pages made at build time, still served by the Next.js server. **Static export** (`output: "export"`) = only files, with no Next.js server at all. See [Static HTML Export](../10-configuration-testing-deployment/12-static-html-export.md).

## Common mistakes
- Checking static or dynamic in `next dev`. Use `next build` and read the table.
- Reading `cookies()` in a page and expecting `○`.
- Forgetting `cacheLife`. Then the default is used (refresh after 15 minutes), and readers of your code cannot see it.
- Thinking static means "never changes". It can refresh.

## Quick practice
1. A page only shows text and an image. Which sign will it have?
2. A page awaits a database call without `"use cache"` and without `<Suspense>`. What does the build do?
3. `cacheLife("hours")`: a visitor comes after 2 hours. Old or new copy?

<details><summary>Answers</summary>

1. `○` Static.
2. It fails. Next.js asks you to cache the data or wrap the part in `<Suspense>`.
3. The old copy, very fast. A new copy is made in the background for the next visitor.

</details>

**One line to remember:** SSG = made once at build, same HTML for all; `"use cache"` keeps pages with data static.

---
← [Server Components](01-server-components.md) | [Section overview](README.md) · [Quick view](notes.md) | [Server-Side Rendering (SSR)](03-server-side-rendering.md) →
