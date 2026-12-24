# Getting the Current Route
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

The **current route** is the page the user is on now. You need it to mark the active menu item, show breadcrumbs, or read a filter.

> **The rule:** in a **Client Component** use **`usePathname()`**. In a **server page** use the props `params` and `searchParams`.

## A small example: the active menu item

```js
// src/app/menu.js
"use client";
import Link from "next/link";
import { usePathname } from "next/navigation";

const items = [
  { href: "/", label: "Home" },
  { href: "/songs", label: "Songs" },
  { href: "/artists", label: "Artists" },
];

export default function Menu() {
  const pathname = usePathname();
  return (
    <nav>
      {items.map((item) => (
        <Link
          key={item.href}
          href={item.href}
          aria-current={pathname === item.href ? "page" : undefined}
          style={{ marginRight: 12, fontWeight: pathname === item.href ? "bold" : "normal" }}
        >
          {item.label}
        </Link>
      ))}
    </nav>
  );
}
```

```js
// src/app/layout.js
import { Suspense } from "react";
import Menu from "./menu";
import "./globals.css";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Suspense fallback={<nav>Loading menu...</nav>}>
          <Menu />
        </Suspense>
        {children}
      </body>
    </html>
  );
}
```

```js
// src/app/songs/page.js
export default function SongsPage() {
  return <h1>Songs</h1>;
}
```

At `/songs` the word **Songs** is bold. `aria-current="page"` tells screen readers the same thing.

## The hooks
All come from `next/navigation` and need `"use client"`.
Take the file `app/songs/[id]/page.js` and the URL `/songs/7?lang=hi`:

| Hook | Gives | Here |
|---|---|---|
| **`usePathname()`** | The path, without `?` | `"/songs/7"` |
| **`useParams()`** | The `[ ]` values | `{ id: "7" }` |
| **`useSearchParams()`** | The part after `?` | `.get("lang")` → `"hi"` |
| **`useSelectedLayoutSegment()`** | The next folder below **this layout** | in `app/layout.js`: `"songs"` |
| **`useSelectedLayoutSegments()`** | All folders below this layout | in `app/layout.js`: `["songs", "7"]` |

See them all on one page:

```js
// src/app/songs/[id]/where-am-i.js
"use client";
import { useParams, usePathname, useSearchParams } from "next/navigation";

export default function WhereAmI() {
  const pathname = usePathname();
  const params = useParams();
  const search = useSearchParams();
  return (
    <ul>
      <li>Path: {pathname}</li>
      <li>Id: {params.id}</li>
      <li>Lang: {search.get("lang") ?? "none"}</li>
    </ul>
  );
}
```

```js
// src/app/songs/[id]/page.js
import { Suspense } from "react";
import WhereAmI from "./where-am-i";

export default function SongPage() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <WhereAmI />
    </Suspense>
  );
}
```

`/songs/7?lang=hi` shows: Path: /songs/7, Id: 7, Lang: hi.

## Exact match or "starts with"?
At `/songs/7`, should "Songs" be bold in the menu? Usually yes.

| Test | At `/songs` | At `/songs/7` | Good for |
|---|---|---|---|
| `pathname === "/songs"` | true | **false** | Home |
| `pathname.startsWith("/songs")` | true | true | Be careful: also true for `/songs-old` |
| `pathname === href \|\| pathname.startsWith(href + "/")` | true | true | Most menu items |

Do not use "starts with" for Home: **every** path starts with `/`.

## When is `Suspense` needed?
During the build Next.js draws your components without a visitor. Some values are not known yet.

| Hook | On a fixed page like `/songs` | On `/songs/[id]` |
|---|---|---|
| `usePathname`, `useParams` | Not needed | **Needed** |
| `useSearchParams` | **Needed** | **Needed** |

("Needed" for `[id]` is true when the ids are not listed with `generateStaticParams`.)

A menu in the root layout is on **every** page, also on `/songs/[id]`. So it needs `Suspense` as soon as the app has one such page. Without it:

```
Error: Route "/songs/[id]": Next.js encountered URL data `usePathname()` in a
Client Component outside of `<Suspense>`.
```

**Tip:** the visitor sees the fallback for a moment. A fallback with the plain links looks better than "Loading menu...".

## On the server

| Place | Path parts | `?` part | Full path |
|---|---|---|---|
| `page.js` | `await params` | `await searchParams` | You know it: you wrote the folder |
| `layout.js` | `await params` | **No** | **No** |
| Other Server Component | Pass it as a prop | Pass it as a prop | No |
| `route.js`, `proxy.js` | | `request.nextUrl.searchParams` | `request.nextUrl.pathname` |

Why is there no `usePathname` on the server? A layout is **not drawn again** when you move between its pages. A path read there would soon be wrong.

## Run code when the route changes
For example, to count page views:

```js
// src/app/page-counter.js
"use client";
import { useEffect } from "react";
import { usePathname } from "next/navigation";

export default function PageCounter() {
  const pathname = usePathname();
  useEffect(() => {
    console.log("Page opened:", pathname);
  }, [pathname]);
  return null;
}
```

Put `<PageCounter />` in the layout, inside `Suspense`.

## Only in a click?
If you need the URL just once, in an event, you need no hook: read `window.location.pathname` in the event function.

## Older way

| Older (`next/router`) | Now |
|---|---|
| `useRouter().pathname` → `"/songs/[id]"` | No exact copy. Use `usePathname()` → `"/songs/7"` |
| `useRouter().asPath` → `"/songs/7?lang=hi"` | `usePathname()` + `useSearchParams()` |
| `useRouter().query` | `useParams()` + `useSearchParams()` |

In Next 15 `usePathname` did not need `Suspense`. `useSearchParams` on a static page already did.

## Common mistakes
- Using a hook in a file without `"use client"`.
- Expecting `?lang=hi` in `usePathname()`. It is never there.
- `useSearchParams().lang`. It is not a plain object: use `.get("lang")`.
- Making the **whole layout** a Client Component for one menu. Move only the menu to its own file.

## Quick practice
At `/shop/bags?page=2`:

1. What does `usePathname()` give?
2. How do you read the `2` in a Client Component?
3. Why must "Home" use `===`?

<details><summary>Answers</summary>

1. `"/shop/bags"`.
2. `useSearchParams().get("page")`. It is the text `"2"`.
3. Every path starts with `/`, so Home would always be active.

</details>

**One line to remember:** `usePathname` for the path, `useParams` for `[ ]`, `useSearchParams` for `?`, and all of them only in Client Components.

---
← [Navigating Between Pages in Code](08-navigate-between-pages.md) | [Section overview](README.md) · [Quick view](notes.md) | [Redirects](10-redirects.md) →
