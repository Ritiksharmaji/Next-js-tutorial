# File Conventions Overview
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

A **file convention** is a file name with a special meaning. You make the file, and Next.js knows what to do with it.

> **The rule:** in `src/app`, the **folder** gives the URL, and the **file name** gives the job.

Everyday example: in a school, the door sign says "Library" or "Office". You do not explain the room. The name does.

## Example: one folder, four jobs

```
src/app/shop/
├── layout.js      frame around the page
├── loading.js     shown while the page waits
├── not-found.js   shown when an item does not exist
└── page.js        the page at /shop
```

```js
// src/app/shop/layout.js
export default function ShopLayout({ children }) {
  return (
    <section>
      <h2>Tea Shop</h2>
      {children}
    </section>
  );
}
```

```js
// src/app/shop/loading.js
export default function Loading() {
  return <p>Loading the shop...</p>;
}
```

```js
// src/app/shop/not-found.js
export default function NotFound() {
  return <p>We do not have this.</p>;
}
```

```js
// src/app/shop/page.js
async function getItems() {
  await new Promise((r) => setTimeout(r, 1000)); // pretend database
  return ["Green tea", "Black tea"];
}

export default async function ShopPage() {
  const items = await getItems();
  return <p>{items.join(", ")}</p>;
}
```

Open `/shop`. You see "Tea Shop" and "Loading the shop..." at once. After one second the items replace the loading text. **You never imported `layout.js` or `loading.js`.** Next.js connected them by name.

## The special files

| File | Job | Learn more |
|---|---|---|
| `page.js` | The page of this URL | [Pages](../02-routing/02-pages.md) |
| `layout.js` | Frame around pages. Stays when you move | [Layouts](02-layouts.md) |
| `template.js` | Like a layout, but new on each move | [template.js](04-template-js.md) |
| `loading.js` | Shown while the page waits | [loading.js](05-loading-js.md) |
| `error.js` | Shown when the page crashes | example below |
| `not-found.js` | The 404 screen | [not-found.js](06-not-found-js.md) |
| `default.js` | Backup screen for a slot (`@folder`) | [default.js](07-default-js.md) |
| `route.js` | An API address, no screen | [route.js](08-route-js.md) |
| `sitemap.js`, `icon.png`, ... | Files for search engines and browser tabs | [Metadata Files](09-metadata-files.md) |

Two special files live **outside** `app`, directly in `src/`:

| File | Job |
|---|---|
| `src/proxy.js` | Runs before a request reaches the page. Old name: `middleware.js` |
| `src/instrumentation.js` | Runs once when the server starts, for logging and monitoring |

**Any other file name is a normal file.** `src/app/shop/price-box.js` does not make a URL. So you can safely keep small components next to the page.

## Which file wraps which?
When all files are in one folder, Next.js nests them like this:

```
layout
└── template
    └── error
        └── loading
            └── not-found
                └── page   (or the layout of the next folder)
```

Read it from outside to inside. It answers many questions:

| Question | Answer | Why |
|---|---|---|
| Does `loading.js` cover a slow `page.js`? | Yes | The page is inside |
| Does it cover a slow `layout.js` in the same folder? | **No** | The layout is outside |
| Does `error.js` catch a crash in the page? | Yes | The page is inside |
| Does it catch a crash in the `layout.js` of the same folder? | **No** | Put `error.js` in the folder above |

## Folder names with a meaning

| Folder | Example | URL | Meaning |
|---|---|---|---|
| `name` | `shop/page.js` | `/shop` | Normal part of the URL |
| `[name]` | `shop/[id]/page.js` | `/shop/5` | Any value |
| `[...name]` | `docs/[...path]/page.js` | `/docs/a/b` | One or more values |
| `[[...name]]` | `docs/[[...path]]/page.js` | `/docs` and `/docs/a` | Zero or more values |
| `(name)` | `(info)/about/page.js` | `/about` | Group. Not in the URL |
| `_name` | `_parts/box.js` | none | Private. Never a URL |
| `@name` | `@chart/page.js` | none | Slot, given to the layout as a prop |

A folder becomes a URL only when it has a `page.js` or a `route.js`.

## error.js in short
It must be a Client Component. It gets the `error`, and `retry` to try again.

```js
// src/app/shop/error.js
"use client";

export default function ShopError({ retry }) {
  return (
    <div>
      <p>The shop has a problem.</p>
      <button onClick={() => retry()}>Try again</button>
    </div>
  );
}
```

A crash in the page now shows this box, and "Tea Shop" stays on the screen. `retry` is stable since Next.js 16.3. Older code uses `reset`, which still exists, but it does not read the data again. For a crash in the root layout there is `global-error.js`. More: [Custom Error Page](../11-practice-examples/05-custom-error-page.md).

## Older way

| Pages Router (`src/pages`) | App Router (`src/app`) |
|---|---|
| `pages/about.js` = `/about` (the file is the URL) | `app/about/page.js` (the folder is the URL) |
| `_app.js`, `_document.js` | Root `layout.js` |
| `404.js` | `not-found.js` |
| `500.js`, `_error.js` | `error.js`, `global-error.js` |
| `pages/api/hello.js` | `app/api/hello/route.js` |
| Nothing | `loading.js`, `template.js`, `default.js` |

## Common mistakes
- Writing `Page.js` or `pages.js`. The name must be exactly `page.js`, small letters.
- `src/app/about.js`. This makes no URL. You need `src/app/about/page.js`.
- Forgetting `"use client"` in `error.js`.
- `page.js` and `route.js` in the same folder. The build fails.

## Quick practice
1. Which file makes `/contact`?
2. `src/app/(shop)/cart/page.js`: what is the URL?
3. The root layout crashes. Does `src/app/error.js` show?

<details><summary>Answers</summary>

1. `src/app/contact/page.js`
2. `/cart`. The group `(shop)` is not in the URL.
3. No. The layout is outside of it. You need `global-error.js`.

</details>

**One line to remember:** folder = URL, file name = job.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Layouts (layout.js)](02-layouts.md) →
