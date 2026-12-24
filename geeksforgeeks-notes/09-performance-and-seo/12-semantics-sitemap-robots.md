# Semantics, Sitemap and robots.txt
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

Three simple things help a search engine:

| Thing | Question it answers |
|---|---|
| **Semantic HTML** | What does each part of the page mean? |
| **Sitemap** (`/sitemap.xml`) | Which pages do I have? |
| **robots.txt** (`/robots.txt`) | Where may a bot go? |

> **The rule:** use the HTML tag that says what the part **is**, list your good pages in the sitemap, and close only the doors that bots don't need.

## 1. Semantic HTML
**Semantic** means "with meaning". A `<div>` says nothing. A `<nav>` says "this is the menu".

```js
// src/app/layout.js
import Link from "next/link";

export const metadata = { title: "Garden Notes" };

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <header>
          <nav aria-label="Main menu">
            <Link href="/">Home</Link> <Link href="/plants/basil">Basil</Link>
          </nav>
        </header>
        <main>{children}</main>
        <footer>
          <small>Garden Notes</small>
        </footer>
      </body>
    </html>
  );
}
```

```js
// src/lib/plants.js
export const plants = [
  { slug: "basil", name: "Basil", updated: "2026-05-01", tip: "Needs a lot of sun." },
  { slug: "mint", name: "Mint", updated: "2026-06-12", tip: "Grows fast. Keep it in a pot." },
];
```

```js
// src/app/plants/[slug]/page.js
import { notFound } from "next/navigation";
import { plants } from "@/lib/plants";

export function generateStaticParams() {
  return plants.map(({ slug }) => ({ slug }));
}

export default async function PlantPage({ params }) {
  const { slug } = await params;
  const plant = plants.find((p) => p.slug === slug);
  if (!plant) notFound();

  return (
    <article>
      <h1>{plant.name}</h1>
      <p>
        Updated <time dateTime={plant.updated}>{plant.updated}</time>
      </p>
      <section>
        <h2>Care</h2>
        <p>{plant.tip}</p>
      </section>
    </article>
  );
}
```

| Part | Tag | Not |
|---|---|---|
| Menu | `<nav>` | `<div class="menu">` |
| The main content (once per page) | `<main>` | `<div id="content">` |
| A post, a product, a news item | `<article>` | `<div>` |
| A part with its own heading | `<section>` | `<div>` |
| Goes to another page | `<Link>` | `<div onClick>` |
| Does something here | `<button>` | `<div onClick>` or `<a href="#">` |
| Headings | `<h1>`, then `<h2>`, then `<h3>` | Big bold text |

**Why `<Link>` matters for SEO:** it makes a real `<a href>`. Bots follow `href`. They don't press a `<div>`.

A `<div>` is still fine when you need a box only for styling.

## 2. The sitemap
Make a file named `sitemap.js` in `src/app`. It returns a list, and Next.js writes the XML.

```js
// src/app/sitemap.js
import { plants } from "@/lib/plants";

const site = "https://garden.example.com";

export default function sitemap() {
  return [
    { url: site, lastModified: "2026-06-12" },
    ...plants.map((plant) => ({
      url: `${site}/plants/${plant.slug}`,
      lastModified: plant.updated,
    })),
  ];
}
```

Open `/sitemap.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
<url>
<loc>https://garden.example.com</loc>
<lastmod>2026-06-12</lastmod>
</url>
<url>
<loc>https://garden.example.com/plants/basil</loc>
<lastmod>2026-05-01</lastmod>
</url>
<url>
<loc>https://garden.example.com/plants/mint</loc>
<lastmod>2026-06-12</lastmod>
</url>
</urlset>
```

| Field | Needed? | Note |
|---|---|---|
| `url` | **Yes** | Full address with `https://` |
| `lastModified` | No, but useful | Use the real date of the last change |
| `changeFrequency`, `priority` | No | Google ignores them |
| `alternates.languages` | No | Other languages of the same page |
| `images` | No | Pictures on the page |

**Use real dates.** `lastModified: new Date()` says "everything changed today", which is not true. It also makes Next.js build the sitemap again for each request.

If the list comes from a database, cache it:

```js
import { cacheLife } from "next/cache";

export default async function sitemap() {
  "use cache";
  cacheLife("hours");
  // read the posts and return the list
}
```

After `next build`, look at the route table. `○ /sitemap.xml` means it is ready-made. `ƒ` means it runs for each request.

### Very big sites
One sitemap can hold 50,000 addresses. For more, export `generateSitemaps`:

```js
// src/app/shop/sitemap.js
export function generateSitemaps() {
  return [{ id: 0 }, { id: 1 }];
}

export default async function sitemap({ id }) {
  const part = Number(await id); // a promise with text, so make it a number
  const first = part * 2 + 1; // 2 items per file, only for this demo
  return [first, first + 1].map((n) => ({
    url: `https://garden.example.com/shop/${n}`,
  }));
}
```

You get `/shop/sitemap/0.xml` and `/shop/sitemap/1.xml`. Next.js does not make one file that lists them, so name them all in `robots.js`.

## 3. robots.txt

```js
// src/app/robots.js
const site = "https://garden.example.com";

export default function robots() {
  return {
    rules: { userAgent: "*", allow: "/", disallow: ["/admin/", "/cart"] },
    sitemap: [
      `${site}/sitemap.xml`,
      `${site}/shop/sitemap/0.xml`,
      `${site}/shop/sitemap/1.xml`,
    ],
  };
}
```

Open `/robots.txt`:

```
User-Agent: *
Allow: /
Disallow: /admin/
Disallow: /cart

Sitemap: https://garden.example.com/sitemap.xml
Sitemap: https://garden.example.com/shop/sitemap/0.xml
Sitemap: https://garden.example.com/shop/sitemap/1.xml
```

If the text never changes, a plain file `src/app/robots.txt` works too.

## `robots.txt` or `noindex`?
People mix these up:

| | `robots.txt` with `Disallow` | `robots: { index: false }` in metadata |
|---|---|---|
| Says | Don't **visit** this page | Don't **show** this page in results |
| Can the page still appear in Google? | Yes, if other sites link to it | No |
| Use for | Endless filter pages, internal folders | Cart, thank-you page, search results |

**Don't use both on one page.** If the bot may not visit, it never sees the `noindex`.

```js
// src/app/thanks/page.js
export const metadata = { title: "Thank you", robots: { index: false } };

export default function Thanks() {
  return <h1>Thank you</h1>;
}
```

**`robots.txt` is not a lock.** Anyone can read it and open the pages. Protect private pages with a login.

## Tell Google
After the site is live, open Google Search Console and add the address of your sitemap. (This needs a real site, so I did not run it.)

## Older way
- Older projects use the package `next-sitemap` or write `public/sitemap.xml` by hand. The special files replace both.
- Next 15 gave `id` as a plain number in `sitemap({ id })`. Version 16 gives a promise with text.
- Without `cacheComponents`, `sitemap.js` with `new Date()` was made at build time. Now it runs on each request, unless you add `"use cache"`.

## Common mistakes
- Short addresses in the sitemap, such as `/plants/mint`. Write the full address.
- Pages in the sitemap that are `noindex` or closed in `robots.txt`.
- `disallow: "/"` left over from the test site. It closes the whole site.
- Closing `/_next/` in `robots.txt`. Google needs these files to see the page.
- More than one `<main>` on a page, or headings chosen for their size.

## Quick practice
1. Which tag do you use for a menu, and which for "Add to cart"?
2. You want `/thanks` out of Google. `robots.txt` or `noindex`?
3. Your sitemap shows today's date on all pages every day. What is wrong?

<details><summary>Answers</summary>

1. `<nav>` with links inside, and `<button>`.
2. `noindex`, and don't close the page in `robots.txt`.
3. It uses `new Date()`. Use the date each page really changed.

</details>

**One line to remember:** tags give meaning, the sitemap lists pages, `robots.txt` guides bots, `noindex` hides.

---
← [Dynamic Metadata for SEO](11-dynamic-metadata-for-seo.md) | [Section overview](README.md) · [Quick view](notes.md) | [Google Analytics](13-google-analytics.md) →
