# Server-Side Rendering (SSR)
> Part of **Rendering** (GeeksforGeeks Next.js tutorial, section 4). Notes are in my own words.

**Server-Side Rendering** means: the HTML is made on the server **when the visitor asks for it**, new for each request.

> **The rule:** use it for the parts that need the visitor (cookies, search text) or must be fresh every time. Put those parts inside `<Suspense>`.

Everyday example: a dosa made after you order. It is fresh and made for you, but you wait a little.

## Example: say hello to the visitor
The name comes from a cookie. No cookie exists at build time, so this part must wait for the request.

```js
// src/app/home/page.js
import { Suspense } from "react";
import { cookies } from "next/headers";

async function Greeting() {
  const store = await cookies();
  const name = store.get("name")?.value ?? "guest";
  return <p>Hello, {name}</p>;
}

export default function HomePage() {
  return (
    <main>
      <h1>Tea shop</h1>
      <Suspense fallback={<p>Loading your name...</p>}>
        <Greeting />
      </Suspense>
    </main>
  );
}
```

Test it in the terminal after `next build` and `next start`:

```bash
curl -s http://localhost:3000/home                      # ... Hello, guest
curl -s --cookie "name=Ravi" http://localhost:3000/home  # ... Hello, Ravi
```

Same URL, two answers. That is SSR.

The build table shows `◐ /home`.

## What `◐` means: shell + holes

```
build time     <h1>Tea shop</h1>  +  "Loading your name..."     = static shell
each request                          Hello, Ravi                = fills the hole
```

- The **static shell** (heading and fallback) is made at build time and sent at once.
- The server then runs `Greeting` and sends its HTML **in the same response**. This is called **streaming**.

So one page is SSG and SSR together. The name is **Partial Prerendering (PPR)**. It is the normal way when Cache Components is on.

## What makes a part "per request"?

| Used in the component | Per request? | Why |
|---|---|---|
| `cookies()`, `headers()` | Yes | They belong to one visitor |
| `searchParams` | Yes | It comes from the URL of this visit |
| `params` of an unknown page | Yes | The value is known only at the visit |
| Uncached `fetch` or database call | Yes | You asked for fresh data |
| `await io()` or `await connection()` | Yes | You say "wait for the request" |
| Only `<Suspense>`, nothing else | **No** | Suspense alone does not make a part dynamic |

## Fresh time or random value: `io()`
`new Date()` alone fails the build, because Next.js cannot know if you want the build time or the visit time. Write `await io()` first to say "at the visit".

```js
// src/app/clock/page.js
import { Suspense } from "react";
import { io } from "next/cache";

async function Now() {
  await io();
  return <p>Server time: {new Date().toISOString()}</p>;
}

export default function ClockPage() {
  return (
    <Suspense fallback={<p>Reading the clock...</p>}>
      <Now />
    </Suspense>
  );
}
```

Refresh `/clock`: the time changes each time.

## What if I forget `<Suspense>`?
This is wrong (not built):

```js no-run
// src/app/orders/page.js
import { cookies } from "next/headers";

export default async function OrdersPage() {
  const store = await cookies();
  return <p>Orders of {store.get("name")?.value}</p>;
}
```

The build stops:

```
Error: Route "/orders": Next.js encountered uncached or runtime data during prerendering.
```

There are three ways out:

| Fix | Use when | Result |
|---|---|---|
| Wrap the part in `<Suspense>` | It needs the visitor or fresh data | `◐` |
| Add `"use cache"` | Same data for everybody. **Not for cookies** | `○` |
| `export const instant = false` | You accept that the visitor waits | `ƒ` |

## Whole page per request
The third fix gives the classic SSR: nothing is sent until the page is ready.

```js
// src/app/invoice/page.js
import { cookies } from "next/headers";

export const instant = false;

export default async function InvoicePage() {
  const store = await cookies();
  return <h1>Invoice for {store.get("name")?.value ?? "guest"}</h1>;
}
```

The table shows `ƒ /invoice`. Use it rarely. A slow query here means an empty screen.

## SSG or SSR?

| Question | SSG | SSR |
|---|---|---|
| When is the HTML made? | At build | At each request |
| Same for everyone? | Yes | Can differ |
| Speed | Fastest | Depends on your data |
| Data | As old as the cache | Fresh |
| Example | Blog post | Cart, orders |

Now the choice is per **part**, not per page.

SSR is also not client-side rendering. In SSR the HTML arrives with the data. In client-side fetching the browser asks for the data later: see [Client-Side Data Fetching](../05-data-fetching/03-client-side-data-fetching.md).

## Older way
**1. Next 13-15, or Cache Components off.** One `cookies()` call turned the **whole page** dynamic (`ƒ`), no `<Suspense>` needed. You could also force it:

```js old
// src/app/clock/page.js
export const dynamic = "force-dynamic";

export default function ClockPage() {
  return <p>Server time: {new Date().toISOString()}</p>;
}
```

With Cache Components on, `dynamic` is a build error. **Write now:** `<Suspense>` around the part, with `io()` if it has no other request data.

**2. Pages Router.** The function `getServerSideProps` ran on each request:

```js old
// src/pages/old-home.js
export async function getServerSideProps({ req }) {
  return { props: { name: req.cookies.name ?? "guest" } };
}

export default function OldHome({ name }) {
  return <p>Hello, {name}</p>;
}
```

## Common mistakes
- Putting `<Suspense>` **inside** the async component that waits. It must be **around** it, in the parent.
- Wrapping the full page in one `<Suspense>`. Then the shell is only a loading text. Wrap small parts.
- Calling `cookies()` without `await`. It returns a promise.
- Using SSR for data that is the same for everybody. Cache it.

## Quick practice
1. Which sign has a page with a static heading and a cart count from a cookie in `<Suspense>`?
2. Why does `new Date()` alone fail the build?
3. The page shows today's top 10 books, same for all users. SSR or cache?

<details><summary>Answers</summary>

1. `◐`: a static shell with one part per request.
2. Next.js does not know if you want the time of the build or of the visit. Use `"use cache"` or `await io()`.
3. Cache it, for example with `cacheLife("hours")`.

</details>

**One line to remember:** SSR = made at each request; today you do it for one part of the page, inside `<Suspense>`.

---
← [Static Site Generation (SSG)](02-static-site-generation.md) | [Section overview](README.md) · [Quick view](notes.md) | [Fetching Data Faster with SSG and SSR](04-ssg-and-ssr-data-fetching.md) →
