# Folder Structure
> Part of **Basics** (GeeksforGeeks Next.js tutorial, section 1). Notes are in my own words.

The **folder structure** tells Next.js what each file is for. Some names are special. Everything else is up to you.

> **The rule:** inside `src/app`, a folder is a piece of the URL, but it becomes a page **only when it has a `page.js`**.

## A new project
This is what `create-next-app` makes (JavaScript, with `src/`):

```
my-app/
├─ public/               images and files, served as they are
├─ src/
│  └─ app/
│     ├─ layout.js       wraps every page
│     ├─ page.js         the home page /
│     ├─ globals.css     styles for the whole site
│     ├─ page.module.css styles for page.js only
│     └─ favicon.ico     the small icon in the browser tab
├─ next.config.mjs       Next.js settings
├─ jsconfig.json         the @/ short path
├─ eslint.config.mjs     linter rules
├─ package.json          packages and scripts
├─ AGENTS.md             notes for AI coding tools
├─ README.md
└─ .gitignore            what Git must skip
```

Two more folders appear later:

| Folder | Made by | Commit to Git? |
|---|---|---|
| `node_modules/` | `npm install` | **No**. It can be downloaded again |
| `.next/` | `npm run dev`, `npm run build` | **No**. It is output |

## Is it a page? Test yourself

| File | URL | Why |
|---|---|---|
| `src/app/page.js` | `/` | The top folder |
| `src/app/shop/page.js` | `/shop` | Folder + `page.js` |
| `src/app/shop/cart/page.js` | `/shop/cart` | Folders add up |
| `src/app/shop/price-tag.js` | **None** | Not named `page.js` |
| `src/app/team/` with no `page.js` | **None** (404) | A folder alone is not a page |

So you can safely keep a component next to the page that uses it:

```js
// src/app/shop/price-tag.js
export default function PriceTag({ price }) {
  return <strong>Rs {price}</strong>;
}
```

```js
// src/app/shop/page.js
import PriceTag from "./price-tag";

export default function ShopPage() {
  return (
    <main>
      <h1>Shop</h1>
      <p>Notebook: <PriceTag price={60} /></p>
    </main>
  );
}
```

`/shop` shows **Notebook: Rs 60**. `/shop/price-tag` shows a 404.

## Special files inside `app`

| File | Job |
|---|---|
| `page.js` | The page itself |
| `layout.js` | Shared frame around pages |
| `loading.js` | Shown while the page loads |
| `error.js` | Shown when something breaks |
| `not-found.js` | Shown for a 404 |
| `route.js` | An API answer in place of a page |
| `template.js`, `default.js` | Special cases of layouts |

Each one is explained in [File Conventions](../03-file-conventions/01-file-conventions.md).

## Special folder names inside `app`

| Name | In the URL? | Use | Example |
|---|---|---|---|
| `shop` | **Yes** | Normal part | `/shop` |
| `[id]` | Yes, any value | Many pages from one file | `/shop/7` |
| `(info)` | **No** | Group pages without changing the URL | `(info)/about` → `/about` |
| `_parts` | **No** | Private: never a page | helper components |
| `@side` | **No** | A named slot in a layout | dashboards |

**Example: a group.** The brackets are only for you, not for the visitor:

```js
// src/app/(info)/about/page.js
export default function AboutPage() {
  return <h1>About us</h1>;
}
```

The URL is `/about`. `/info/about` does not exist.

**Example: a private folder.** Even a `page.js` in it is ignored:

```js
// src/app/_parts/page.js
export default function Hidden() {
  return <p>Nobody can open me</p>;
}
```

`/_parts` gives a 404.

## The `public` folder
A file here gets a URL that starts at `/`. The word `public` is **not** in the URL.

| File | URL |
|---|---|
| `public/logo.png` | `/logo.png` |
| `public/docs/menu.pdf` | `/docs/menu.pdf` |

Never put secrets here. Anyone can open these files.

## Where to put your own files
Next.js does not force this. A simple plan that works:

```
src/
├─ app/          only routes, and parts used by one route
├─ components/   shared UI: Button, Card, Navbar
└─ lib/          helpers and data: format-price.js, db.js
```

```js
// src/lib/format-price.js
export function formatPrice(rupees) {
  return "Rs " + rupees.toFixed(2);
}
```

```js
// src/app/page.js
import { formatPrice } from "@/lib/format-price";

export default function HomePage() {
  return <p>Pen: {formatPrice(12)}</p>;
}
```

You see **Pen: Rs 12.00**. `@/` always means `src/`, so the import does not change when you move the page.

## Files you add in the project's top folder

| File | Why |
|---|---|
| `.env.local` | Secret values. Git skips it. See [Environment Variables](../08-authentication-and-security/03-environment-variables.md) |
| `src/proxy.js` | Code that runs before a request. It goes **next to** `app`, so inside `src/` |

## Older way

| Older | Now |
|---|---|
| `pages/about.js` → `/about` | `app/about/page.js` → `/about` |
| `pages/_app.js` and `pages/_document.js` | `app/layout.js` |
| `pages/api/menu.js` | `app/api/menu/route.js` |
| `styles/` folder | `globals.css` in `app/`, CSS modules near the component |
| `middleware.js` | `proxy.js` |

In `pages/`, **every file** was a page. In `app/`, only `page.js` is.

## Common mistakes
- Writing `src/app/about.js`. It must be `src/app/about/page.js`.
- Writing `/public/logo.png` in the code. The right path is `/logo.png`.
- Putting `public/` inside `src/`. It stays in the top folder.
- Having both `app/` and `src/app/`. Use one. If `app/` exists in the top folder, `src/app/` is ignored.
- Editing files in `.next/`. They are made again on every build.

## Quick practice
1. What is the URL of `src/app/(shop)/cart/page.js`?
2. Is `src/app/blog/card.js` a page?
3. Where do you put `logo.png`, and how do you write its path?

<details><summary>Answers</summary>

1. `/cart`. Names in round brackets are not in the URL.
2. No. It is not named `page.js`.
3. In `public/`. Its path is `/logo.png`.

</details>

**One line to remember:** folders make the URL, `page.js` makes it open, and all other names are free.

---
← [create-next-app and Your First Application](04-create-next-app-first-application.md) | [Section overview](README.md) · [Quick view](notes.md) | [Next.js vs React](06-nextjs-vs-reactjs.md) →
