# generateStaticParams
> Part of **Rendering** (GeeksforGeeks Next.js tutorial, section 4). Notes are in my own words.

`generateStaticParams` tells Next.js **which pages of a dynamic route to make at build time**.

> **The rule:** return an array of objects. Each object is one page. Its keys are the folder names in `[brackets]`.

`/blog/[slug]` is one file, but it can be thousands of pages. Next.js cannot guess the slugs, so you give the list.

## Example: a blog
```js
// src/lib/posts.js
const posts = [
  { slug: "first-trip", title: "My first trip" },
  { slug: "best-tea", title: "The best tea" },
  { slug: "rainy-day", title: "A rainy day" },
];

export function getPosts() {
  return posts;
}

export function getPost(slug) {
  return posts.find((p) => p.slug === slug);
}
```

```js
// src/app/blog/[slug]/page.js
import { Suspense } from "react";
import { notFound } from "next/navigation";
import { getPost, getPosts } from "@/lib/posts";

export function generateStaticParams() {
  // only the first two posts at build time
  return getPosts()
    .slice(0, 2)
    .map((post) => ({ slug: post.slug }));
}

async function Post({ params }) {
  const { slug } = await params;
  const post = getPost(slug);
  if (!post) notFound();
  return <h1>{post.title}</h1>;
}

export default function BlogPostPage({ params }) {
  return (
    <Suspense fallback={<p>Loading post...</p>}>
      <Post params={params} />
    </Suspense>
  );
}
```

The build table:

```
├   /blog/[slug]
│ ├ ◐ /blog/[slug]
│ ├ ○ /blog/first-trip
│ └ ○ /blog/best-tea
```

- `○ /blog/first-trip` and `○ /blog/best-tea`: finished pages.
- `◐ /blog/[slug]`: a general shell for all other slugs. It shows the fallback first.

## What happens to a slug that is not in the list?
`rainy-day` is a real post, but not in the list. `xyz` does not exist. I opened each one twice:

| URL | First visit | Second visit |
|---|---|---|
| `/blog/first-trip` (in the list) | Ready page | Ready page |
| `/blog/rainy-day` (not in the list) | "Loading post...", then the title | Ready page, saved after the first visit |
| `/blog/xyz` (no such post) | Not-found page, status **200** | Not-found page, status **404** |

So the list does not need to be complete. Put the popular pages in it. The others are made at the first visit.

Why status 200 for `xyz` the first time? The shell was already sent before the check ran. Next.js adds a `noindex` tag, so search engines skip the page.

## The shape of the array

| Folder | Return | Pages |
|---|---|---|
| `blog/[slug]` | `[{ slug: "a" }]` | `/blog/a` |
| `shop/[category]/[item]` | `[{ category: "tea", item: "green" }]` | `/shop/tea/green` |
| `docs/[...path]` | `[{ path: ["setup", "mac"] }]` | `/docs/setup/mac` |

All values must be **strings** (or an array of strings for `[...path]`). For a number id, write `String(id)`.

### Two dynamic folders

```js
// src/app/shop/[category]/[item]/page.js
export function generateStaticParams() {
  return [
    { category: "tea", item: "green" },
    { category: "tea", item: "black" },
    { category: "cups", item: "glass" },
  ];
}

export default async function ItemPage({ params }) {
  const { category, item } = await params;
  return <h1>{category} / {item}</h1>;
}
```

### Catch-all folder

```js
// src/app/docs/[...path]/page.js
export function generateStaticParams() {
  return [{ path: ["setup"] }, { path: ["setup", "mac"] }];
}

export default async function DocsPage({ params }) {
  const { path } = await params;
  return <h1>Docs: {path.join(" > ")}</h1>;
}
```

These two pages `await params` directly, without `<Suspense>`. That builds, because the listed values are known. But for a value that is **not** in the list there is no loading text to show. With `<Suspense>` you get one.

## It must return at least one page
With Cache Components on, an empty array is a build error:

```
Error: When using Cache Components, all `generateStaticParams` functions
must return at least one result.
```

Next.js needs one real page to check your code. If you have no list at all, leave the function out and read `params` inside `<Suspense>`. Then every visit is made on request, and the page is not saved for the next visitor.

## With and without the function

| | With `generateStaticParams` | Without |
|---|---|---|
| Listed pages | `○` at build | - |
| Other pages | Made at first visit, then saved | Made at every visit |
| `params` outside `<Suspense>` | Builds | Build error |

## Good to know
- The function can be `async`. You can read the slugs from a database.
- It runs at `next build`. In `next dev` it runs when you open the route.
- It also works in a `route.js` file and in a `layout.js`.
- It does not run again when a saved page is refreshed.

## When to use it
- Yes: blog posts, products, docs, city pages. Public pages with a known list.
- No: `/orders/[id]` of one user. Personal pages should not be made at build time.
- Thousands of pages: list only the most visited ones, so that the build stays short.

## Older way
**1. Next 13-15, or Cache Components off.** The listed pages have the sign `●` (SSG). `dynamicParams` decides about the others:

```js old
// src/app/blog/[slug]/page.js
export const dynamicParams = false; // not in the list = 404

export function generateStaticParams() {
  return [{ slug: "first-trip" }, { slug: "best-tea" }];
}

export default async function BlogPostPage({ params }) {
  const { slug } = await params;
  return <h1>{slug}</h1>;
}
```

With Cache Components on, `dynamicParams` is not allowed. **Write now:** check in the page and call `notFound()`. In the older model an empty array was allowed too.

In Next 14 and before, `params` was a plain object (`params.slug`). Now it is a promise: `await params`.

**2. Pages Router.** The function was `getStaticPaths`:

```js old
// src/pages/old-blog/[slug].js
export async function getStaticPaths() {
  return { paths: [{ params: { slug: "first-trip" } }], fallback: "blocking" };
}

export async function getStaticProps({ params }) {
  return { props: { slug: params.slug } };
}

export default function OldPost({ slug }) {
  return <h1>{slug}</h1>;
}
```

The new array is simpler: no `paths`, no `params` wrapper, no `fallback`.

## Common mistakes
- A key that does not match the folder: folder `[slug]`, but `{ id: "a" }`.
- Returning numbers: `{ id: 1 }`. Write `{ id: "1" }`.
- Forgetting `await` before `params`.
- Thinking the list is a permission list. Other slugs still open the page, so check them.

## Quick practice
1. Folder `city/[name]`. Write the return value for Pune and Delhi.
2. You have 50,000 products. Do you list all?
3. `/blog/rainy-day` is not in the list. Does the visitor get a 404?

<details><summary>Answers</summary>

1. `[{ name: "pune" }, { name: "delhi" }]`
2. No. List the popular ones. The others are made at the first visit and saved.
3. No. The page is made at the first visit. A not-found page comes only if your code calls `notFound()`.

</details>

**One line to remember:** one object per page, keys = folder names, and unlisted pages are made at the first visit.

---
← [Fetching Data Faster with SSG and SSR](04-ssg-and-ssr-data-fetching.md) | [Section overview](README.md) · [Quick view](notes.md) | [Edge Functions and Middleware](06-edge-functions-and-middleware.md) →
