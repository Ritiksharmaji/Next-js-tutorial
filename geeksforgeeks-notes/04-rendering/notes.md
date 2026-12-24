# Rendering — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 4. Notes are in my own words.

Rendering = turning components into HTML. The two questions are always: **where** (server or browser) and **when** (at build or at the visit).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Server Components](01-server-components.md) | Default in `src/app`: run on the server, send no code to the browser |
| 02 | [Static Site Generation](02-static-site-generation.md) | HTML made once at build, same for everyone |
| 03 | [Server-Side Rendering](03-server-side-rendering.md) | HTML made at each request, inside `<Suspense>` |
| 04 | [Fetching Data Faster](04-ssg-and-ssr-data-fetching.md) | Cache the shared, stream the personal, start together |
| 05 | [generateStaticParams](05-generate-static-params.md) | The list of pages of a dynamic route to make at build |
| 06 | [Edge Functions and Middleware](06-edge-functions-and-middleware.md) | Edge is deprecated; middleware is now `proxy.js` on Node.js |

## Server or client component?

| Need | Use |
|---|---|
| Database, files, secret keys, `await` | Server (no directive) |
| `useState`, `useEffect`, `onClick`, `window` | Client (`"use client"`) |
| A server part inside a client part | Pass it as `children` |

## Read the build table

| Sign | Meaning | How you get it |
|---|---|---|
| `○` | Static | No visitor data, no uncached data |
| `◐` | Shell + parts per request | Such a part inside `<Suspense>` |
| `ƒ` | All at request | `export const instant = false` on a blocking page; most `route.js` files that read the request |
| `●` | Static from a list | Older model and Pages Router |

## Decide in three questions

```
Does it need the visitor (cookies, search text)?  -- yes -->  <Suspense>
        | no
Must it be new at every visit?                    -- yes -->  <Suspense> (+ await io() for time/random)
        | no
Does it await data?                               -- yes -->  "use cache" + cacheLife
        | no
Nothing to do. It is static.
```

## Small code reminders

```js
// cached data (shared by all)
async function getMenu() {
  "use cache";
  cacheLife("hours");
  return db.menu();
}

// per request
<Suspense fallback={<p>Loading...</p>}>
  <Greeting />   {/* reads await cookies() */}
</Suspense>

// pages of /blog/[slug]
export function generateStaticParams() {
  return [{ slug: "first-trip" }];
}
```

## Old model and new model

| Older (Next 13-15, or Cache Components off) | Now |
|---|---|
| `export const revalidate = 60` | `"use cache"` + `cacheLife(...)` |
| `export const dynamic = "force-dynamic"` | `<Suspense>` around the part |
| `export const dynamicParams = false` | `notFound()` in the page |
| One `cookies()` makes the whole page dynamic | Only that part is per request |
| `export const runtime = "edge"` | Delete the line |
| `middleware.js` | `proxy.js` |

| Pages Router | App Router now |
|---|---|
| `getStaticProps` | Cached function in an `async` component |
| `getServerSideProps` | Read `cookies()` or fresh data in `<Suspense>` |
| `getStaticPaths` | `generateStaticParams` |

The left exports are **build errors** when Cache Components is on.

## Mistakes to avoid
- `"use client"` on a whole page.
- `<Suspense>` inside the waiting component instead of around it.
- Judging static or dynamic in `next dev`.
- Three `await` lines for three independent requests.
- `generateStaticParams` returning `[]` or numbers.
- Trusting the proxy as the only login check.

## Practice questions

**Q1.** What is sent to the browser from a Server Component?
<details><summary>Answer</summary>

Its result, not its code.
</details>

**Q2.** Does a Client Component ever run on the server?
<details><summary>Answer</summary>

Yes, once for the first HTML. Then the browser makes it live (hydration).
</details>

**Q3.** What does `◐` mean?
<details><summary>Answer</summary>

A static shell made at build, with parts that are made at each request.
</details>

**Q4.** A page has `new Date()` and nothing else. What does the build do?
<details><summary>Answer</summary>

It fails. Choose: `"use cache"` to save the value, or `await io()` inside `<Suspense>` for a new value each time.
</details>

**Q5.** `cacheLife("days")`. When is the data refreshed?
<details><summary>Answer</summary>

After 1 day. The first visitor after that gets the old copy, and a new one is made in the background.
</details>

**Q6.** Three independent calls of 1 s, 2 s and 3 s. Time in order, and time with `Promise.all`?
<details><summary>Answer</summary>

6 s in order, 3 s together.
</details>

**Q7.** Difference between React `cache` and `"use cache"`?
<details><summary>Answer</summary>

React `cache` avoids asking twice while one page is rendered. `"use cache"` saves the result for many visitors.
</details>

**Q8.** A slug is not in `generateStaticParams`. What happens?
<details><summary>Answer</summary>

The page is made at the first visit and saved. If the code calls `notFound()`, the not-found page is shown.
</details>

**Q9.** Can `proxy.js` run on the edge runtime?
<details><summary>Answer</summary>

No. It always runs on Node.js, and a `runtime` line in it is an error.
</details>

**Q10.** Why do we no longer need `getServerSideProps`?
<details><summary>Answer</summary>

A Server Component can be `async` and read the data itself.
</details>
