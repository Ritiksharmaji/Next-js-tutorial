# Routing in Next.js
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

**Routing** means deciding **which page to show for which URL**.

> **The rule:** in `src/app`, each **folder** is one part of the URL, and **`page.js`** makes it open. There is no router file to write.

## A small example
Two files, two pages:

```js
// src/app/page.js
export default function HomePage() {
  return <h1>City Library</h1>;
}
```

```js
// src/app/events/page.js
export default function EventsPage() {
  return <h1>Events this week</h1>;
}
```

| URL | You see |
|---|---|
| `/` | City Library |
| `/events` | Events this week |
| `/games` | 404, there is no such folder |

## Three words to know

```
https://library.com/events/music
                    └──┬─┘ └─┬─┘
                   segment  segment
                    └────path────┘
```

| Word | Meaning | Here |
|---|---|---|
| **Path** | The part after the domain | `/events/music` |
| **Segment** | One piece between slashes | `events`, `music` |
| **Route** | A path that the app can answer | folder `events/music` with a `page.js` |

## Types of routes

| Type | Folder | Opens | Full page |
|---|---|---|---|
| **Static** | `events` | `/events` only | this page |
| **Nested** | `events/music` | `/events/music` | [Nested Routes](03-nested-routes.md) |
| **Dynamic** | `books/[id]` | `/books/1`, `/books/abc` | [Dynamic](04-dynamic-route-segments.md) |
| **Catch-all** | `help/[...path]` | `/help/a`, `/help/a/b` | [Catch-all](05-catch-all-routes.md) |
| **Optional catch-all** | `help/[[...path]]` | The same, and also `/help` | [Optional](06-optional-catch-all-routes.md) |
| **Group** | `(info)/rules` | `/rules` | below |
| **API** | `api/time` with `route.js` | `/api/time` gives data | [route.js](../03-file-conventions/08-route-js.md) |

**Dynamic example.** One file serves every book:

```js
// src/app/books/[id]/page.js
import { Suspense } from "react";

async function Book({ params }) {
  const { id } = await params;
  return <h1>Book number {id}</h1>;
}

export default function BookPage({ params }) {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Book params={params} />
    </Suspense>
  );
}
```

`/books/7` shows **Book number 7**.

**Group example.** Round brackets sort your files, but do not show in the URL:

```js
// src/app/(info)/rules/page.js
export default function RulesPage() {
  return <h1>Please be quiet</h1>;
}
```

The URL is `/rules`, not `/info/rules`.

## Which route wins?
Two folders can fit one URL. The **most exact** one wins:

```
static   →   [dynamic]   →   [...catch-all]
 first         second           last
```

Add this file next to `books/[id]`:

```js
// src/app/books/new/page.js
export default function NewBooksPage() {
  return <h1>New books</h1>;
}
```

| URL | File used | Why |
|---|---|---|
| `/books/new` | `books/new` | Exact name |
| `/books/7` | `books/[id]` | No folder is called `7` |

## Small URL facts

| URL | Result | Why |
|---|---|---|
| `/events/` | Redirects to `/events` | The last slash is removed |
| `/Events` | 404 | Capital letters matter |
| `/events?day=friday` | Same page | `?...` is not part of the route |

## Which files do not make a route

| File | URL? | Why |
|---|---|---|
| `events/page.js` | **Yes** | The special name |
| `events/route.js` | **Yes** | Also special: gives data |
| `events/layout.js` | No | A frame, not a page |
| `events/card.js` | No | Your own component |
| `_drafts/page.js` | No | `_` means private |

## Moving between routes

| You want | Use |
|---|---|
| A link to click | `<Link>`: [Linking Between Pages](07-linking-between-pages.md) |
| Move after some code, such as a login | `useRouter`: [Navigating in Code](08-navigate-between-pages.md) |
| An old URL that moved | [Redirects](10-redirects.md) |
| Know where the user is | `usePathname`: [Current Route](09-get-current-route.md) |

## Why folders?
- You can **guess the file** from the URL, and the URL from the file.
- No list of routes to keep up to date.
- Each page loads only its own code.

## Older way

| | Pages Router (`pages/`) | App Router (`app/`) |
|---|---|---|
| `/events` | `pages/events.js` | `app/events/page.js` |
| `/books/7` | `pages/books/[id].js` | `app/books/[id]/page.js` |
| Read `7` | `useRouter().query.id` | `await params` |
| Is every file a page? | **Yes** | No, only `page.js` |

With React Router you wrote `<Route path="/events" element={<Events />} />`. In Next.js the folder does that job.

## Common mistakes
- `src/app/events.js` in place of `src/app/events/page.js`.
- Two pages for one URL: `about/page.js` **and** `(info)/about/page.js`. The build stops.
- `page.js` and `route.js` in the **same folder**. The build stops.
- Forgetting `export default` in `page.js`.

## Quick practice
1. Which file makes `/events/music`?
2. Files exist: `books/[id]` and `books/top`. Which one opens for `/books/top`?
3. What is the URL of `src/app/(staff)/login/page.js`?

<details><summary>Answers</summary>

1. `src/app/events/music/page.js`.
2. `books/top`. An exact name wins.
3. `/login`.

</details>

**One line to remember:** folder = piece of the URL, `page.js` = the door that opens it.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pages](02-pages.md) →
