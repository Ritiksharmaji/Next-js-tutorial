# generateMetadata
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

**Metadata** is information *about* a page: its title, its description, the picture shown when someone shares the link. **`generateMetadata`** is a function that makes it from your data.

> **The rule:** same for everyone → export a `metadata` object. Depends on the URL or on data → export `generateMetadata`.

You never write the `<head>` yourself. Next.js does it.

## A small example

```js
// src/lib/books.js
const books = [
  { id: "1", title: "Tea for Beginners", about: "How to make good tea." },
  { id: "2", title: "The Clay Cup", about: "A short story about a potter." },
];

export async function getBook(id) {
  "use cache";
  return books.find((book) => book.id === id) ?? null;
}
```

```js
// src/app/books/[id]/page.js
import { notFound } from "next/navigation";
import { getBook } from "@/lib/books";

export function generateStaticParams() {
  return [{ id: "1" }, { id: "2" }];
}

export async function generateMetadata({ params }) {
  const { id } = await params;
  const book = await getBook(id);
  if (!book) notFound();
  return { title: book.title, description: book.about };
}

export default async function BookPage({ params }) {
  const { id } = await params;
  const book = await getBook(id);
  if (!book) notFound();
  return <h1>{book.title}</h1>;
}
```

The HTML of `/books/1` has:

```html
<title>Tea for Beginners | Book Corner</title>
<meta name="description" content="How to make good tea."/>
```

`getBook` is called twice but it is cached, so the data is read once.

## Object or function?

| | `metadata` object | `generateMetadata` function |
|---|---|---|
| Use for | Home, About, Contact | Product, blog post, profile |
| Can read `params`? | No | Yes |
| Can read a database? | No | Yes |
| Where | `page.js` or `layout.js` | `page.js` or `layout.js` |

- Only in **Server Components**. A file with `"use client"` can't export them.
- Not **both** in the same file.

```js
// src/app/about/page.js
export const metadata = {
  title: "About us",
  description: "Who we are and why we love tea.",
};

export default function About() {
  return <h1>About us</h1>;
}
```

## What the function receives

| Argument | Meaning |
|---|---|
| `params` | A promise with the parts of the URL, such as `{ id: "1" }` |
| `searchParams` | A promise with the `?sort=new` part. Only in `page.js` |
| `parent` (second argument) | A promise with the metadata of the layouts above |

## Titles with a pattern
Write the site name once, in the root layout:

```js
// src/app/layout.js
export const metadata = {
  metadataBase: new URL("https://books.example.com"),
  title: {
    default: "Book Corner",
    template: "%s | Book Corner",
  },
  description: "Small books for slow evenings.",
  openGraph: { siteName: "Book Corner", images: "/share.png" },
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

| Page | Its `title` | Result |
|---|---|---|
| `/about` | `"About us"` | `About us \| Book Corner` |
| A page without a title | none | `Book Corner` |
| A page that wants no pattern | `{ absolute: "Sale!" }` | `Sale!` |

The pattern works for pages **below** the layout. A `page.js` in the same folder as the layout does not get it.

**`metadataBase`** is your site address. With it you can write short paths such as `/share.png`, and Next.js makes the full address. Social sites need the full address.

## How layouts and pages mix
Next.js starts from the root layout and goes down to the page. For each field, the **last one wins**.

> **Watch out:** the whole field is replaced. Objects are not mixed.

```js
// src/app/offer/page.js
export const metadata = {
  title: { absolute: "Sale!" },
  openGraph: { title: "Big book sale" },
};

export default function Offer() {
  return <h1>Sale</h1>;
}
```

| Page | `og:site_name` | `og:image` | Why |
|---|---|---|---|
| `/about` | Yes | Yes | It has no `openGraph`, so it inherits all of it |
| `/offer` | **No** | **No** | Its own `openGraph` replaced the parent's |

To keep the parent's values, read `parent`:

```js
// src/app/gift/page.js
export async function generateMetadata(props, parent) {
  const { openGraph } = await parent;
  return {
    title: "Gift cards",
    openGraph: { siteName: openGraph.siteName, images: openGraph.images, title: "Give a book" },
  };
}

export default function Gift() {
  return <h1>Gift cards</h1>;
}
```

## Fields you will use most

| Field | Makes | Used by |
|---|---|---|
| `title` | `<title>` | Browser tab, Google |
| `description` | `<meta name="description">` | Text under the Google result |
| `alternates.canonical` | `<link rel="canonical">` | Tells Google the main address of a page |
| `openGraph` | `og:...` tags | WhatsApp, Facebook, LinkedIn |
| `twitter` | `twitter:...` tags | X (Twitter) |
| `robots` | `<meta name="robots">` | Hide a page from Google |
| `icons` | Icon links | Browser tab. Files are easier: `src/app/icon.png` |

A complete blog setup with these fields is in [Dynamic Metadata for SEO](11-dynamic-metadata-for-seo.md).

Colour of the browser bar and zoom are **not** here. They go in a separate export:

```js
export const viewport = { themeColor: "#7c3aed" };
```

## When the metadata is slow
If the metadata needs work for each request, Next.js can send the page first and add the tags a moment later. This is **streaming metadata**.

| Visitor | Gets |
|---|---|
| Browser, Googlebot | The page at once, the tags a little later |
| WhatsApp, Facebook, X, Slack and similar bots | Next.js waits, and the tags are in the `<head>` |

You don't have to do anything. Next.js looks at the visitor's User-Agent.

With `cacheComponents: true` there is one more rule. If the page is fully static but `generateMetadata` reads uncached data, the build stops and asks you to choose. The usual answer is `"use cache"` in the data function, as in `getBook` above.

## Older way

| Older | Now |
|---|---|
| `const { id } = params` (Next 14) | `const { id } = await params` |
| `<Head>` from `next/head` (Pages Router) | `metadata` or `generateMetadata` |
| `themeColor` and `viewport` inside `metadata` | `export const viewport` |

## Common mistakes
- Exporting `metadata` from a `"use client"` file. Keep `page.js` on the server and move the clicks to a small component.
- Forgetting `await` before `params`.
- Setting `openGraph: { title }` on a page and losing the shared image.
- The same title on every page.
- Forgetting `metadataBase`. Then the share picture can have a wrong address.

## Quick practice
1. The root layout has `template: "%s | Shop"`. A page has `title: "Cart"`. What is in the tab?
2. `/profile/[name]` needs the name in its title. Object or function?
3. Your page sets `openGraph: { title: "Hi" }` and the share picture is gone. Why?

<details><summary>Answers</summary>

1. `Cart | Shop`
2. Function, because it needs `params`.
3. The page's `openGraph` replaced the whole object of the layout. Add the picture again.

</details>

**One line to remember:** static page, `metadata`; page with data, `generateMetadata`; the deepest one wins.

---
← [Resetting the Development Cache](08-reset-development-cache.md) | [Section overview](README.md) · [Quick view](notes.md) | [generateImageMetadata](10-generate-image-metadata.md) →
