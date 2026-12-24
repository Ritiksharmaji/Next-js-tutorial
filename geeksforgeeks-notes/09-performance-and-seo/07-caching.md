# Caching
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

**Caching** means: keep a finished result and use it again, instead of doing the work again.

> **The rule:** nothing is cached until you write `"use cache"`. Then `cacheLife` says how long, and `cacheTag` gives it a name so you can refresh it.

This page teaches the **current** model (`cacheComponents: true`, the default in new apps). If your app is Next 15, go to [Older way](#older-way-next-15-and-cachecomponents-off).

## A small example
A café menu that may be a little old, and a clock that must be live.

```js
// src/lib/menu.js
import { cacheLife, cacheTag } from "next/cache";

export async function getMenu() {
  "use cache";
  cacheLife("hours");
  cacheTag("menu");
  // a real app would read a database here
  return { items: ["Tea", "Coffee"], madeAt: new Date().toISOString() };
}
```

```js
// src/app/page.js
import { Suspense } from "react";
import { connection } from "next/server";
import { getMenu } from "@/lib/menu";

async function Clock() {
  await connection(); // wait for a real visitor
  return <p>Live: {new Date().toISOString()}</p>;
}

export default async function Home() {
  const menu = await getMenu();
  return (
    <main>
      <h1>{menu.items.join(", ")}</h1>
      <p>Menu made at: {menu.madeAt}</p>
      <Suspense fallback={<p>Loading the clock...</p>}>
        <Clock />
      </Suspense>
    </main>
  );
}
```

Run `npm run build` and `npm start`, then open the page twice:

| | Menu made at | Live |
|---|---|---|
| First visit | 10:51:30 | 10:51:34 |
| Second visit | 10:51:30 (same) | 10:51:35 (new) |

The menu time is the **build** time. The clock is new each time.

## Cached or not?
With this model every part of a page is one of three kinds:

| Kind | How you write it | When it runs |
|---|---|---|
| **Static** | Plain text and JSX | At build |
| **Cached** | `"use cache"` | At build, then again when it gets old |
| **Live** | Inside `<Suspense>`, no `"use cache"` | For every visitor |

If you read a database, `cookies()` or the time and choose **neither** `"use cache"` nor `<Suspense>`, the build stops with an error. So you can't forget to decide.

## `"use cache"`: where to put it

| Place | What is cached |
|---|---|
| First line of an async function | The value it returns |
| First line of a component or page | Its finished output |
| First line of a file | Every function the file exports (all must be async) |

**Arguments make separate copies.** Each different value has its own cached result:

```js
// src/lib/prices.js
import { cacheLife } from "next/cache";

export async function getPrice(item, currency) {
  "use cache";
  cacheLife("days");
  const rupees = { tea: 20, coffee: 60 }[item];
  return currency === "INR" ? rupees : rupees / 80;
}
```

| Call | Result |
|---|---|
| `getPrice("tea", "INR")` | Runs, saved |
| `getPrice("tea", "INR")` again | From the cache |
| `getPrice("tea", "USD")` | Runs, a second copy |

**Not allowed inside:** `cookies()`, `headers()` and `searchParams`, because the result is shared by all visitors. Read them outside and pass the value as an argument.

## `cacheLife`: how long
Three clocks decide the life of a result:

| Clock | Who uses it | Meaning |
|---|---|---|
| `stale` | Browser | For this long, a click shows the saved page without asking the server |
| `revalidate` | Server | After this, the next visitor still gets the old result, and a new one is made in the background |
| `expire` | Server | If nobody came for this long, the next visitor **waits** for a new one |

| Name | `stale` | `revalidate` | `expire` | Good for |
|---|---|---|---|---|
| `"seconds"` | 30 s | 1 s | 1 min | Scores |
| `"minutes"` | 5 min | 1 min | 1 hour | News |
| `"hours"` | 5 min | 1 hour | 1 day | Stock, weather |
| `"days"` | 5 min | 1 day | 1 week | Blog posts |
| `"weeks"` | 5 min | 1 week | 30 days | Newsletters |
| `"max"` | 5 min | 30 days | 1 year | Legal pages |
| none written | 5 min | 15 min | never | (the `default` profile) |

Your own numbers, in seconds: `cacheLife({ stale: 60, revalidate: 300, expire: 3600 })`.

`"seconds"` is so short that the result is not put in the built page. Treat it as live and wrap it in `<Suspense>`.

## Refresh it now
The owner changes the menu. You don't want to wait an hour.

| Function | Where you can call it | What happens |
|---|---|---|
| `updateTag("menu")` | Server Action only | Old result is thrown away. The next read waits for the new one |
| `revalidateTag("menu", "max")` | Server Action or Route Handler | Next visitor still sees the old one; the new one is made in the background |
| `revalidatePath("/")` | Server Action or Route Handler | Everything cached for that page is refreshed |
| `refresh()` | Server Action only | Live parts of the open page run again. **Cached results stay** |

How to choose:

| Situation | Use |
|---|---|
| A user saves a form and must see the change | `updateTag` |
| A CMS calls your site after an edit | `revalidateTag(tag, "max")` in a Route Handler |
| You don't know which tags a page uses | `revalidatePath` |
| Only a live number on the page changed | `refresh` |

```js
// src/app/actions.js
"use server";
import { refresh, revalidatePath, updateTag } from "next/cache";

export async function saveMenu() {
  // 1. save to the database, 2. refresh the cached copy
  updateTag("menu");
}

export async function refreshPage() {
  revalidatePath("/");
}

export async function refreshLiveParts() {
  refresh();
}
```

```js
// src/app/admin/page.js
import { refreshLiveParts, refreshPage, saveMenu } from "@/app/actions";
import { getMenu } from "@/lib/menu";

export default async function Admin() {
  const { madeAt } = await getMenu();
  return (
    <form action={saveMenu}>
      <p>Menu made at: {madeAt}</p>
      <button>updateTag</button>
      <button formAction={refreshPage}>revalidatePath</button>
      <button formAction={refreshLiveParts}>refresh</button>
    </form>
  );
}
```

```js
// src/app/api/menu-changed/route.js
import { revalidateTag } from "next/cache";

export async function POST(request) {
  // MENU_SECRET lives in .env.local
  const secret = process.env.MENU_SECRET;
  if (!secret || request.headers.get("x-secret") !== secret) {
    return new Response("No", { status: 401 });
  }
  revalidateTag("menu", "max");
  return Response.json({ ok: true });
}
```

What I saw on the built app:

| Action | First visit to `/` after it | Second visit |
|---|---|---|
| `updateTag` button | New time | |
| `revalidatePath` button | New time | |
| `refresh` button | **Old** time, live clock new | |
| POST to `/api/menu-changed` with the secret | **Old** time | New time |

The last row is what "made in the background" means: the first visitor gets the old menu quickly, and the next one gets the new menu.

## The cache in the browser
Next.js also keeps visited and prefetched pages in the browser's memory, so a click on `<Link>` can be instant.

- How long: the `stale` clock, and never less than 30 seconds.
- Live parts are not kept for a new click. They are asked again.
- The Back button shows the kept page.
- A full reload (F5) empties this memory.
- `updateTag` and `revalidatePath` in a Server Action clear it. `revalidateTag(tag, "max")` does not.

## Where are the results kept?
Results from the build are files on the server. Results made later are in the **memory** of the server, so a restart or a new deploy loses them. On serverless hosting, memory is often lost between visits. For that case there is `"use cache: remote"`, which uses a shared store set up by you or your host.

## Older way (Next 15, and `cacheComponents` off)
There is no `"use cache"` here. You cache with options on `fetch` and on the page.

```js old
// src/app/page.js
export const revalidate = 10; // make this page again after 10 seconds

export default function Home() {
  return <p>Page made at: {new Date().toISOString()}</p>;
}
```

```js old
// src/lib/menu.js
import { unstable_cache } from "next/cache";

// for a database, where there is no fetch
export const getMenu = unstable_cache(
  async () => ({ items: ["Tea", "Coffee"], madeAt: new Date().toISOString() }),
  ["menu"], // the key
  { tags: ["menu"], revalidate: 3600 }
);
```

```js old
// src/app/menu/page.js
import { getMenu } from "@/lib/menu";

export default async function Menu() {
  const menu = await getMenu();
  return <p>{menu.items.join(", ")} (made at {menu.madeAt})</p>;
}
```

| Older code | Meaning | Now |
|---|---|---|
| `fetch(url, { cache: "force-cache" })` | Keep the answer | `"use cache"` in the function |
| `fetch(url, { next: { revalidate: 60 } })` | Keep it 60 seconds | `"use cache"` + `cacheLife({ revalidate: 60 })` |
| `fetch(url, { next: { tags: ["menu"] } })` | Give it a name | `cacheTag("menu")` |
| `fetch(url, { cache: "no-store" })` | Never keep it | Plain `fetch` inside `<Suspense>` |
| `export const revalidate = 60` | Life of the whole page | `"use cache"` + `cacheLife` in the page |
| `export const dynamic = "force-dynamic"` | Always live | Not needed: live is the default |
| `unstable_cache(fn, key, options)` | Cache a function | `"use cache"` |
| `revalidateTag("menu")` | Refresh | A second argument is needed: `revalidateTag("menu", "max")` |

**One big trap:** in Next **14**, `fetch` was cached by default. Since Next **15** it is not. Many tutorials still describe version 14.

Older articles also list four caches:

| Old name | What it is |
|---|---|
| Request Memoization | Same `fetch` twice in one render runs once. Still true |
| Data Cache | Saved `fetch` answers |
| Full Route Cache | Saved HTML of static pages |
| Router Cache | Pages kept in the browser |

## Common mistakes
- Testing in `next dev` with "Disable cache" ticked in DevTools. Then the server caches are skipped too.
- Caching something personal, such as a cart, without the user id as an argument.
- Calling `updateTag` in a Route Handler. It throws an error. Use `revalidateTag`.
- Expecting `refresh()` to renew cached data.
- Tag names that don't match: `cacheTag("menu")` but `updateTag("Menu")`. Capital letters count.

## Quick practice
1. A blog post changes about once a day. Which `cacheLife`?
2. A user edits their name and must see it at once. Which function?
3. Why can't you call `cookies()` inside `"use cache"`?

<details><summary>Answers</summary>

1. `cacheLife("days")`, plus a `cacheTag` so an edit shows at once.
2. `updateTag`, in the Server Action that saves the name.
3. The result is shared by all visitors, but cookies belong to one visitor.

</details>

**One line to remember:** `"use cache"` keeps it, `cacheLife` times it, `cacheTag` names it, `updateTag` renews it.

---
← [Bundle Optimization](06-bundle-optimization.md) | [Section overview](README.md) · [Quick view](notes.md) | [Resetting the Development Cache](08-reset-development-cache.md) →
