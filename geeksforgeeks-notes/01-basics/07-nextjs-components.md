# Next.js Built-in Components
> Part of **Basics** (GeeksforGeeks Next.js tutorial, section 1). Notes are in my own words.

Next.js has ready components that replace some plain HTML tags and do **extra work** for you.

> **The rule:** use the Next.js version when it helps: `Link` for `<a>`, `Image` for `<img>`, `Script` for `<script>`, `Form` for a search `<form>`.

| Component | Import | In place of | Extra work it does |
|---|---|---|---|
| **Link** | `next/link` | `<a>` | Moves without a full reload, loads the next page early |
| **Image** | `next/image` | `<img>` | Smaller files, loads when needed, no layout jump |
| **Script** | `next/script` | `<script>` | You choose **when** it loads |
| **Form** | `next/form` | `<form>` for search | Puts the inputs in the URL without a full reload |
| **Font** | `next/font` | Font `<link>` tags | Hosts the font with your site |

`next/font` is a **function**, not a component, but it belongs to the same family.

## 1. Link

```js
// src/app/page.js
import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Pet Shop</h1>
      <Link href="/pets">See all pets</Link>
    </main>
  );
}
```

It becomes a normal `<a href="/pets">` in the HTML, so it works even without JavaScript.

| Link goes to | Use |
|---|---|
| A page of your app | **`Link`** |
| Another website | `<a>` |
| A file to download, or an API URL | `<a>` |

All its options are in [Linking Between Pages](../02-routing/07-linking-between-pages.md).

## 2. Image

```js
// src/app/pets/page.js
import Image from "next/image";

export default function PetsPage() {
  return (
    <main>
      <h1>Pets</h1>
      <Image src="/next.svg" alt="Shop logo" width={180} height={38} />
    </main>
  );
}
```

- `src="/next.svg"` is the file `public/next.svg`. A new project already has it.
- **`alt`** is needed. It describes the picture for people who cannot see it.
- **`width` and `height`** are needed for a path like this one. They keep the space free, so the text does not jump when the picture arrives.

| Your picture | What to write |
|---|---|
| In `public/` | `src="/cat.jpg"` + `width` + `height` |
| Imported in the file | `import cat from "./cat.jpg"`, then `src={cat}`. The size is found for you |
| Must fill its box | `fill`, and the parent needs `position: relative` |
| From another website | Allow the site in `next.config.mjs` first (`images.remotePatterns`) |

More: [Image Optimization](../09-performance-and-seo/01-image-optimization.md).

## 3. Script
For code from other companies: analytics, chat boxes, maps.

```js
// public/hello.js
console.log("Chat box is ready");
```

```js
// src/app/help/page.js
import Script from "next/script";

export default function HelpPage() {
  return (
    <main>
      <h1>Help</h1>
      <Script src="/hello.js" strategy="lazyOnload" />
    </main>
  );
}
```

Open `/help` and look at the browser console: **Chat box is ready**.

| `strategy` | When it loads | Example |
|---|---|---|
| `afterInteractive` (default) | Early, after the page starts to work | Analytics |
| `lazyOnload` | Later, when the browser is free | Chat box |
| `beforeInteractive` | Before the Next.js code. Only in the root layout | Cookie consent |

To run code **after** the script loads, use `onLoad` or `onReady`. Those are functions, so the file needs `"use client"`.

## 4. Form
For a search or filter. The inputs go into the URL.

```js
// src/app/find/page.js
import Form from "next/form";
import { Suspense } from "react";

async function Result({ searchParams }) {
  const { pet } = await searchParams;
  return <p>{pet ? `You searched for: ${pet}` : "Type a pet name"}</p>;
}

export default function FindPage({ searchParams }) {
  return (
    <main>
      <Form action="/find">
        <input name="pet" placeholder="Pet name" />
        <button type="submit">Search</button>
      </Form>
      <Suspense fallback={<p>Loading...</p>}>
        <Result searchParams={searchParams} />
      </Suspense>
    </main>
  );
}
```

Type `cat` and press Search. The URL becomes `/find?pet=cat` and the page says **You searched for: cat**. The `name` of the input is the name in the URL.

| You want to | Use |
|---|---|
| Search or filter (only read) | `Form` with a path in `action` |
| Save data | A form with a [Server Action](../05-data-fetching/04-server-actions.md) |

`Suspense` is there because the search text is known only when a visitor comes. See [Pages](../02-routing/02-pages.md).

## 5. Font

```js
// src/app/layout.js
import { Poppins } from "next/font/google";
import "./globals.css";

const poppins = Poppins({
  weight: ["400", "700"],
  subsets: ["latin"],
});

export const metadata = { title: "Pet Shop" };

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={poppins.className}>
      <body>{children}</body>
    </html>
  );
}
```

The font files come from **your own site**. The visitor's browser does not call Google.

| | `next/font/google` | `next/font/local` |
|---|---|---|
| Font from | Google Fonts, by name | A file in your project |
| Need `weight`? | Yes, unless it is a variable font | Depends on your files |

A **variable font** has all the weights in one file, for example `Geist` or `Inter`. Note: `globals.css` of a new app sets `font-family` on `body`. Remove that line, or it wins over your font. More: [Fonts](../06-styling-and-assets/08-fonts.md).

## Do I need them?
Plain `<a>`, `<img>` and `<form>` still **work**. You only lose the extra work.

## Older way

| Older code | Now |
|---|---|
| `<Link href="/x"><a>Text</a></Link>` | `<Link href="/x">Text</Link>` |
| `<Image priority />` | `preload`, or `loading="eager"` (`priority` is deprecated since Next 16) |
| `images.domains` in the config | `images.remotePatterns` |
| `import Head from "next/head"` | `export const metadata` in a page or layout |
| `@next/font/google` | `next/font/google` |

"Deprecated" means it still works for now but will go away.

## Common mistakes
- `src="/public/cat.jpg"`. The right path is `/cat.jpg`.
- `<Image>` from a path without `width` and `height` (or `fill`). `npm run dev` says: missing required "width" property.
- Using `Link` for a logout or download URL. Next.js may open the URL early.
- Forgetting `name` on an input in `Form`. Then nothing goes into the URL.
- Calling `Poppins({...})` inside a component. Call it at the top of the file.

## Quick practice
1. Which component for a chat box from another company, and which `strategy`?
2. Why does `Image` want `width` and `height`?
3. An input has `name="city"`, the `Form` has `action="/find"`, and you type `Pune`. What is the URL?

<details><summary>Answers</summary>

1. `Script` with `strategy="lazyOnload"`.
2. To keep the space free, so the page does not jump.
3. `/find?city=Pune`.

</details>

**One line to remember:** same job as the HTML tag, plus speed: Link, Image, Script, Form, Font.

---
← [Next.js vs React](06-nextjs-vs-reactjs.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
