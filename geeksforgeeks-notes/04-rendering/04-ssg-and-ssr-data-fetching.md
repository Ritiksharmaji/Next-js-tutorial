# Fetching Data Faster with SSG and SSR
> Part of **Rendering** (GeeksforGeeks Next.js tutorial, section 4). Notes are in my own words.

A page feels fast when the visitor **waits for as little data as possible**. SSG removes the wait, and SSR can hide or shorten it.

> **The rule:** cache what is the same for everyone, stream what is personal, and never wait for two things one after the other without need.

What SSG and SSR are is explained in [SSG](02-static-site-generation.md) and [SSR](03-server-side-rendering.md). This page is only about **speed**.

## The example: a shop dashboard
Three slow functions, 1 second each. They are pretend databases.

```js
// src/lib/shop.js
const wait = (ms) => new Promise((r) => setTimeout(r, ms));

export async function getSales() {
  await wait(1000);
  return 120;
}

export async function getOrders() {
  await wait(1000);
  return 8;
}

export async function getReviews() {
  await wait(1000);
  return 45;
}
```

## Slow version: one after the other

```js
// src/app/slow/page.js
import { Suspense } from "react";
import { getSales, getOrders, getReviews } from "@/lib/shop";

async function Report() {
  const sales = await getSales();
  const orders = await getOrders();
  const reviews = await getReviews();
  return <p>{sales} sales, {orders} orders, {reviews} reviews</p>;
}

export default function SlowPage() {
  return (
    <Suspense fallback={<p>Loading report...</p>}>
      <Report />
    </Suspense>
  );
}
```

Each `await` starts only after the one before it is finished. 1 + 1 + 1 = **about 3 seconds**. This is called a **waterfall**.

## Four ways to make it faster

### 1. Start together: `Promise.all`

```js
// src/app/together/page.js
import { Suspense } from "react";
import { getSales, getOrders, getReviews } from "@/lib/shop";

async function Report() {
  const [sales, orders, reviews] = await Promise.all([
    getSales(),
    getOrders(),
    getReviews(),
  ]);
  return <p>{sales} sales, {orders} orders, {reviews} reviews</p>;
}

export default function TogetherPage() {
  return (
    <Suspense fallback={<p>Loading report...</p>}>
      <Report />
    </Suspense>
  );
}
```

All three start at the same moment. **About 1 second.** If one fails, all fail. Use `Promise.allSettled` if you want the others anyway.

### 2. Show each part when it is ready: one `<Suspense>` per part

```js
// src/app/parts/page.js
import { Suspense } from "react";
import { getSales, getOrders } from "@/lib/shop";

async function Sales() {
  return <p>{await getSales()} sales</p>;
}

async function Orders() {
  return <p>{await getOrders()} orders</p>;
}

export default function PartsPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Suspense fallback={<p>Loading sales...</p>}>
        <Sales />
      </Suspense>
      <Suspense fallback={<p>Loading orders...</p>}>
        <Orders />
      </Suspense>
    </main>
  );
}
```

The heading comes at once. A slow part does not hold back a quick part. The two parts also run at the same time.

### 3. Do not wait at all: `"use cache"`

```js
// src/app/saved/page.js
import { cacheLife } from "next/cache";
import { getReviews } from "@/lib/shop";

async function getSavedReviews() {
  "use cache";
  cacheLife("hours");
  return getReviews();
}

export default async function SavedPage() {
  return <p>{await getSavedReviews()} reviews</p>;
}
```

The 1 second was spent during the build. The visitor waits **almost nothing**.

### 4. Ask once, use twice: React `cache`
The header and the page both need the user. Wrap the function in React's `cache`, and inside **one render** it runs only once.

```js
// src/lib/user.js
import { cache } from "react";

export const getUser = cache(async (id) => {
  console.log("reading user", id);
  await new Promise((r) => setTimeout(r, 1000));
  return { id, name: "Asha" };
});
```

```js
// src/app/account/page.js
import { Suspense } from "react";
import { getUser } from "@/lib/user";

async function Hello() {
  const user = await getUser(1);
  return <p>Hello {user.name}</p>;
}

async function Profile() {
  const user = await getUser(1);
  return <p>User number {user.id}</p>;
}

export default function AccountPage() {
  return (
    <Suspense fallback={<p>Loading account...</p>}>
      <Hello />
      <Profile />
    </Suspense>
  );
}
```

Two components ask, but each render reads the user **once**. (Same `fetch` calls are joined like this automatically.)

If you count the lines in the terminal, you may see `reading user 1` two times for one visit. Next.js can render the page a second time, to prepare its shell for links. In my test it was 2 lines with `cache` and 4 lines without it.

## What I measured
`next start`, total time of one `curl` request:

| Page | Sign | Total time | First HTML |
|---|---|---|---|
| `/slow` | `◐` | about 3 s | at once (fallback) |
| `/together` | `◐` | about 1 s | at once (fallback) |
| `/parts` | `◐` | about 1 s | at once (heading) |
| `/saved` | `○` | a few milliseconds | at once (complete) |

## Which one should I use?

| Situation | Use |
|---|---|
| Same for all users, may be a little old | `"use cache"` |
| Personal or always fresh | `<Suspense>` around that part |
| Several requests that do not need each other | `Promise.all` or one component each |
| Request 2 needs the answer of request 1 | Await in order. It cannot be avoided |
| Same data in many components | React `cache` |

Two "caches", easy to mix up:

| | React `cache` | `"use cache"` |
|---|---|---|
| Lives for | One render of a page | Minutes, hours, days |
| Shared between visitors | No | Yes |
| Good for | Not asking twice | Not waiting at all |

## When request 2 needs request 1
Show the first answer, and stream the second:

```js
// src/app/artist/page.js
import { Suspense } from "react";

const wait = (ms) => new Promise((r) => setTimeout(r, ms));

async function Songs({ artistId }) {
  await wait(1000);
  return <p>Songs of artist {artistId}: Raag, Taal</p>;
}

async function Artist() {
  await wait(300);
  const artist = { id: 7, name: "Meera" };
  return (
    <section>
      <h2>{artist.name}</h2>
      <Suspense fallback={<p>Loading songs...</p>}>
        <Songs artistId={artist.id} />
      </Suspense>
    </section>
  );
}

export default function ArtistPage() {
  return (
    <Suspense fallback={<p>Loading artist...</p>}>
      <Artist />
    </Suspense>
  );
}
```

The name appears after 0.3 s, the songs 1 s later.

## Older way
- **Next 13-15 / Cache Components off:** `fetch(url, { next: { revalidate: 60 } })` or `export const revalidate = 60` for SSG with refresh. `loading.js`, `<Suspense>`, `Promise.all` and React `cache` worked the same as now.
- **Pages Router:** all data of a page came from one `getStaticProps` (SSG) or one `getServerSideProps` (SSR). With `getServerSideProps` the visitor waited for **all** of it before seeing anything.

## Common mistakes
- Three `await` lines for three things that do not need each other.
- One big `<Suspense>` around everything. The slowest part decides.
- Caching personal data without the user id as an argument. The arguments are the cache key.
- Calling your own `/api/...` route from a Server Component. Call the function directly. It saves one trip.

## Quick practice
1. A takes 2 s, B takes 3 s, and they do not need each other. How long in order, and how long with `Promise.all`?
2. Weather for the city page is the same for all. Which way?
3. Does React `cache` make the second **visitor** faster?

<details><summary>Answers</summary>

1. 5 s in order. 3 s together (the slowest one).
2. `"use cache"` with a short life like `cacheLife("minutes")`.
3. No. It lives only while one page is rendered.

</details>

**One line to remember:** cache the shared, stream the personal, and start requests together.

---
← [Server-Side Rendering (SSR)](03-server-side-rendering.md) | [Section overview](README.md) · [Quick view](notes.md) | [generateStaticParams](05-generate-static-params.md) →
