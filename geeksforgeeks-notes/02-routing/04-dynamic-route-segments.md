# Dynamic Route Segments
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

A **dynamic segment** is a part of the URL that can be **any value**, such as the `7` in `/movies/7`.

> **The rule:** put the folder name in square brackets, `[id]`. The value arrives in **`params`** under the same name.

One file then serves 10 or 10,000 pages.

## The data
Used on the whole page:

```js
// src/lib/movies.js
const movies = [
  { id: "1", name: "Rain Song", year: 2021 },
  { id: "2", name: "The Last Bus", year: 2023 },
];

export async function getMovies() {
  return movies;
}

export async function getMovie(id) {
  return movies.find((m) => m.id === id);
}
```

## A small example

```js
// src/app/movies/[id]/page.js
import { Suspense } from "react";
import { notFound } from "next/navigation";
import { getMovie } from "@/lib/movies";

async function Movie({ params }) {
  const { id } = await params;
  const movie = await getMovie(id);
  if (!movie) notFound();
  return <h1>{movie.name} ({movie.year})</h1>;
}

export default function MoviePage({ params }) {
  return (
    <Suspense fallback={<p>Loading movie...</p>}>
      <Movie params={params} />
    </Suspense>
  );
}
```

| URL | `params` | You see |
|---|---|---|
| `/movies/1` | `{ id: "1" }` | Rain Song (2021) |
| `/movies/2` | `{ id: "2" }` | The Last Bus (2023) |
| `/movies/99` | `{ id: "99" }` | The "not found" page |
| `/movies` | no match | 404, `[id]` needs a value |
| `/movies/1/cast` | no match | 404, `[id]` takes only **one** part |

`notFound()` stops the component and shows the 404 screen. (The status code of `/movies/99` is still 200, because the answer had already started with "Loading movie...". `/movies` gives a real 404.)

## Folder name = key name

| Folder | URL | `await params` |
|---|---|---|
| `movies/[id]` | `/movies/1` | `{ id: "1" }` |
| `blog/[slug]` | `/blog/my-trip` | `{ slug: "my-trip" }` |
| `shop/[brand]/[item]` | `/shop/tata/tea` | `{ brand: "tata", item: "tea" }` |

A **slug** is a readable name in a URL: `my-trip`, not `My Trip!`.

## Two ways to handle the value
At build time Next.js does not know which ids people will open. You choose:

| | Way 1: `Suspense` | Way 2: `generateStaticParams` |
|---|---|---|
| You say | "Show a placeholder, then the page" | "Here is a list of ids, make these now" |
| Page is made | When someone opens it | During the build |
| Visitor first sees | "Loading movie..." | The finished page |
| Good for | Very many or unknown ids: orders, search | Known ids: movies, blog posts |

The example above is way 1. This is **way 2**. The function returns the list, and `Suspense` is not needed:

```js
// src/app/movies/[id]/page.js
import { notFound } from "next/navigation";
import { getMovie, getMovies } from "@/lib/movies";

export async function generateStaticParams() {
  const movies = await getMovies();
  return movies.map((m) => ({ id: m.id }));
}

export default async function MoviePage({ params }) {
  const { id } = await params;
  const movie = await getMovie(id);
  if (!movie) notFound();
  return <h1>{movie.name} ({movie.year})</h1>;
}
```

The build list now has `/movies/1` and `/movies/2` as ready pages.

| Question about way 2 | Answer |
|---|---|
| Does an id that is **not** in the list still open? | **Yes.** It is made on the first visit |
| May the list be empty? | **No**, in new apps the build stops. Give at least one |
| Must I list all ids? | No. The most visited ones are enough |

More: [generateStaticParams](../04-rendering/05-generate-static-params.md).

## With neither way
The build stops with this message:

```
Error: Route "/movies/[id]": Next.js encountered uncached or runtime data during prerendering.
```

It means: "you read `params`, but gave me nothing to show first." Use way 1 or way 2.

## The value is always text

| URL | `id` | Note |
|---|---|---|
| `/movies/1` | `"1"` | `id === 1` is **false**. Use `Number(id)` |
| `/movies/rain%20song` | `"rain%20song"` | A space comes as `%20`. Use `decodeURIComponent(id)` |

## In a Client Component
Use the `useParams` hook. It works in any component below the page:

```js
// src/app/theatres/[city]/city-name.js
"use client";
import { useParams } from "next/navigation";

export default function CityName() {
  const { city } = useParams();
  return <b>{city}</b>;
}
```

```js
// src/app/theatres/[city]/page.js
import { Suspense } from "react";
import CityName from "./city-name";

export default function TheatresPage() {
  return (
    <p>
      Theatres in <Suspense fallback="...">
        <CityName />
      </Suspense>
    </p>
  );
}
```

`/theatres/pune` shows **Theatres in pune**.

## Older way
In Next 15, or with Cache Components off, you `await params` in the page and need no `Suspense`. You could also close the list, so other ids give a 404:

```js old
// src/app/movies/[id]/page.js
export const dynamicParams = false; // only the ids below exist

export function generateStaticParams() {
  return [{ id: "1" }, { id: "2" }];
}

export default async function MoviePage({ params }) {
  const { id } = await params;
  return <h1>Movie {id}</h1>;
}
```

With Cache Components on, `dynamicParams` is **not allowed** and the build stops. Use `notFound()` for a wrong id.

| Older | Now |
|---|---|
| `getStaticPaths` in `pages/movies/[id].js` | `generateStaticParams` |
| `params.id` without `await` (Next 14) | `(await params).id` |

## Common mistakes
- A different name in the code: folder `[id]` but `const { slug } = await params`. You get `undefined`.
- Two names at the same place: `movies/[id]` and `movies/[slug]/cast`. The build can pass, but `next start` crashes: "You cannot use different slug names for the same dynamic path".
- Comparing text with a number. If your data has `id: 1`, compare with `Number(id)`.
- Forgetting the wrong-id case. Always have `notFound()`.

## Quick practice
1. Which folder serves `/users/asha` and `/users/ravi`?
2. What is `params` for `src/app/[lang]/news/[id]/page.js` at `/en/news/5`?
3. You have 2 million orders. Way 1 or way 2?

<details><summary>Answers</summary>

1. `src/app/users/[name]/page.js` (any name in the brackets).
2. `{ lang: "en", id: "5" }`.
3. Way 1, `Suspense`. You cannot build 2 million pages early.

</details>

**One line to remember:** `[id]` in the folder, `await params` in the code, and either `Suspense` or `generateStaticParams`.

---
← [Nested Routes](03-nested-routes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Catch-all Routes](05-catch-all-routes.md) →
