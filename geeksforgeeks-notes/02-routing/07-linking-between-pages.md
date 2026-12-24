# Linking Between Pages
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

**`<Link>`** is the Next.js component for a clickable link to another page of your app.

> **The rule:** pages of **your own app** → `<Link href="/path">`. Other websites and files → plain `<a>`.

## A small example

```js
// src/app/page.js
import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Travel Diary</h1>
      <Link href="/trips">My trips</Link>
    </main>
  );
}
```

```js
// src/app/trips/page.js
import Link from "next/link";

const trips = [
  { slug: "goa", name: "Goa beach" },
  { slug: "ooty", name: "Ooty hills" },
];

export default function TripsPage() {
  return (
    <ul>
      {trips.map((t) => (
        <li key={t.slug}>
          <Link href={`/trips/${t.slug}`}>{t.name}</Link>
        </li>
      ))}
    </ul>
  );
}
```

In the HTML you find normal links: `<a href="/trips/goa">Goa beach</a>`. For a dynamic page, build the path with a template string, as above.

The page behind these links:

```js
// src/app/trips/[slug]/page.js
export function generateStaticParams() {
  return [{ slug: "goa" }, { slug: "ooty" }];
}

export default async function TripPage({ params }) {
  const { slug } = await params;
  return <h1 id="top">Trip: {slug}</h1>;
}
```

## `<Link>` or `<a>`?

| | `<a href="/trips">` | `<Link href="/trips">` |
|---|---|---|
| Whole page loads again | **Yes** | No |
| Layout (menu, music player) starts again | **Yes** | No, it stays |
| Next page is loaded early | No | **Yes** |
| Works without JavaScript | Yes | Yes |

| Target | Use | Why |
|---|---|---|
| `/trips` | **`Link`** | A page of your app |
| `https://example.com` | `<a>` | Another website |
| `/files/map.pdf` | `<a>` | A file, not a page |
| `/api/export` | `<a>` | An API URL. `Link` may call it early |
| `mailto:me@example.com` | `<a>` | Not a page |

## Why it feels fast: prefetch
**Prefetch** means loading the next page **before** the click, when the link comes into view.

- It works only in the final version (`npm run build`, `npm start`), **not** in `npm run dev`.
- In new apps the default loads the **frame** of the next page: the part that is ready early. Data for that one visitor comes after the click.

| `prefetch` | Loads early | Use for |
|---|---|---|
| not written | The ready frame of the page | Almost always |
| `true` | More: also ready content that depends on the URL | A link most users click |
| `false` | Nothing | A list with hundreds of links |

```js
// src/app/archive/page.js
import Link from "next/link";

export default function ArchivePage() {
  return (
    <main>
      <Link href="/trips" prefetch={false}>All trips</Link>
    </main>
  );
}
```

## What you can write in `href`

| Kind | Example | Goes to |
|---|---|---|
| Path | `href="/trips"` | `/trips` |
| With a query | `href="/trips?year=2025"` | same page, with `year` |
| Object | `href={{ pathname: "/trips", query: { year: 2025 } }}` | `/trips?year=2025` |
| Part of a page | `href="/trips/goa#top"` | the element with `id="top"` |

The object form is useful when the values come from variables: special characters are handled for you.

## Other props

| Prop | Default | What it does | When |
|---|---|---|---|
| `replace` | off | Does not add a step to the Back button | Tabs, filters |
| `scroll={false}` | `true` | Keeps the scroll position | A "sort" link in a long list |
| `className`, `style`, `target` | | Same as on `<a>` | Styling, new tab |
| `onNavigate` | | Runs before moving. Can stop it | "You have unsaved text" |

**Example of `replace`.** You go Home → Trips → `?view=map`, then press Back:

| Link | Back goes to |
|---|---|
| normal | Trips |
| with `replace` | Home. The Trips step was replaced |

**Example of `onNavigate`.** It is a function, so the file needs `"use client"`:

```js
// src/app/write/page.js
"use client";
import Link from "next/link";
import { useState } from "react";

export default function WritePage() {
  const [text, setText] = useState("");

  function check(event) {
    if (text && !window.confirm("Leave without saving?")) {
      event.preventDefault(); // stay here
    }
  }

  return (
    <main>
      <textarea value={text} onChange={(e) => setText(e.target.value)} />
      <Link href="/trips" onNavigate={check}>Back to trips</Link>
    </main>
  );
}
```

This guards only this link. It does not catch the browser's Back button.

## A menu for the whole site
Put it in the layout. It stays on the screen while the pages change:

```js
// src/app/layout.js
import Link from "next/link";
import "./globals.css";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <nav>
          <Link href="/">Home</Link> <Link href="/trips">Trips</Link>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

To mark the menu item of the current page, see [Getting the Current Route](09-get-current-route.md).

## Coming back to a page
With Cache Components on, Next.js **hides** the old page and does not throw it away. Typed text and opened sections are still there when you return. It keeps up to 3 pages. In older apps this state was lost, unless it was in the layout.

## Older way

| Older code | Now |
|---|---|
| `<Link href="/trips"><a>Trips</a></Link>` | `<Link href="/trips">Trips</Link>` |
| `<Link href="/trips/[slug]" as="/trips/goa">` | `<Link href="/trips/goa">` |
| `<Link to="/trips">` (React Router) | `<Link href="/trips">` |
| Next 15: a static page was prefetched **completely** | New apps prefetch the ready frame first |

## Common mistakes
- `<Link to="...">`. The prop is `href`.
- `href="trips"` without the first `/`. Then the result depends on the current page.
- `<Link>` for "Log out" or "Download" URLs. Prefetch may open them before the click.
- Testing prefetch in `npm run dev`.
- `<button>` inside `<Link>`. Style the link itself.

## Quick practice
1. `Link` or `<a>`: `/contact`? `https://wikipedia.org`? `/files/bill.pdf`?
2. Which prop keeps the filter clicks out of the Back button?
3. Write a link to the trip whose slug is in the variable `s`.

<details><summary>Answers</summary>

1. `Link`, `<a>`, `<a>`.
2. `replace`.
3. ``<Link href={`/trips/${s}`}>Open</Link>``

</details>

**One line to remember:** `<Link href>` for your own pages: no reload, and the next page is loaded early.

---
← [Optional Catch-all Routes](06-optional-catch-all-routes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Navigating Between Pages in Code](08-navigate-between-pages.md) →
