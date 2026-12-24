# Performance and SEO — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 9. Notes are in my own words.

One page for revision. **Performance** = send less, send it later, reuse it. **SEO** = tell search engines clearly what each page is.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Image Optimization](01-image-optimization.md) | `<Image>` makes small WebP copies and loads them late. |
| 02 | [Image Best Practices](02-image-optimization-best-practices.md) | Preload one, lazy-load the rest, `sizes` must match the CSS. |
| 03 | [Code Splitting](03-code-splitting.md) | Each route gets its own JavaScript, by itself. |
| 04 | [Lazy Loading](04-lazy-loading.md) | Hidden or far away? Load it later. |
| 05 | [Dynamic Import](05-dynamic-import.md) | `import()` for functions, `dynamic()` for components. |
| 06 | [Bundle Optimization](06-bundle-optimization.md) | Measure with `next analyze`, fix the biggest box. |
| 07 | [Caching](07-caching.md) | `"use cache"` + `cacheLife` + `cacheTag`. |
| 08 | [Reset the Dev Cache](08-reset-development-cache.md) | Stop, delete `.next`, start. |
| 09 | [generateMetadata](09-generate-metadata.md) | Title and tags made from data. |
| 10 | [generateImageMetadata](10-generate-image-metadata.md) | Several icons or share pictures from one file. |
| 11 | [Dynamic Metadata for SEO](11-dynamic-metadata-for-seo.md) | A complete setup for a blog. |
| 12 | [Semantics, Sitemap, robots.txt](12-semantics-sitemap-robots.md) | Meaning, list of pages, rules for bots. |
| 13 | [Google Analytics](13-google-analytics.md) | One tag, root layout, after consent. |

## Images

| Need | Write |
|---|---|
| Known size | `width` + `height` |
| Fill a box | `fill` + `sizes`, and the parent has `position: relative` |
| The one main picture | `preload` (older: `priority`) |
| Another picture visible at once | `loading="eager"` |
| Picture from another site | `images.remotePatterns` |
| Another quality than 75 | `images.qualities` |

## Less JavaScript

| Problem | Fix |
|---|---|
| Whole page is `"use client"` | Move it to the small part with clicks |
| Library that only makes HTML | Use it in a Server Component |
| Popup, chat, export button | `dynamic()` or `import()` on click |
| Code that reads `window` when imported | `dynamic(..., { ssr: false })` in a Client Component |

```js
const Chart = dynamic(() => import("./Chart"), { loading: () => <p>Loading...</p> });
const { toCsv } = await import("@/lib/toCsv");
```

## Caching

```js
export async function getMenu() {
  "use cache";
  cacheLife("hours"); // how long
  cacheTag("menu");   // its name
  return db.menu();
}
```

| Function | Where | Next visitor sees |
|---|---|---|
| `updateTag("menu")` | Server Action | New data |
| `revalidateTag("menu", "max")` | Server Action, Route Handler | Old once, then new |
| `revalidatePath("/")` | Server Action, Route Handler | New data for that page |
| `refresh()` | Server Action | Live parts new, cached parts the same |

| Clock | Meaning |
|---|---|
| `stale` | Browser may reuse it without asking |
| `revalidate` | After this, renew in the background |
| `expire` | After this with no visitors, the next one waits |

**Older model (Next 15):** `fetch(url, { next: { revalidate: 60 } })`, `export const revalidate = 60`, `unstable_cache`.

## SEO

| Tag or file | Job |
|---|---|
| `title`, `description` | The Google result |
| `alternates.canonical` | The main address of a page |
| `openGraph`, `opengraph-image.js` | The share card |
| JSON-LD in a `<script>` | Facts for Google: author, dates |
| `robots: { index: false }` | Keep a page out of results |
| `src/app/sitemap.js` | `/sitemap.xml` |
| `src/app/robots.js` | `/robots.txt` |

- Same for everyone → `metadata` object. Needs `params` or data → `generateMetadata`.
- The deepest one wins, and a whole field such as `openGraph` is **replaced**, not mixed.
- `robots.txt` = don't visit. `noindex` = don't show. Don't use both on one page.

## Changed in version 16

| Before | Now |
|---|---|
| `priority` | `preload` |
| Any image `quality` | Only `[75]`, unless you add more |
| `revalidateTag("x")` | `revalidateTag("x", "max")` |
| `id` and `params` plain in image files | `await id`, `await params` |
| Sizes printed by `next build` | `npx next analyze` |
| `.next` for dev | `.next/dev` |

## Mistakes to avoid
- `fill` without `sizes` on small cards.
- `preload` on every picture.
- Lazy-loading what is visible first.
- `cookies()` inside `"use cache"`.
- `ssr: false` in a Server Component.
- A page `openGraph` that loses the shared picture.
- `lastModified: new Date()` in the sitemap.
- Measuring speed in `next dev`.

## Practice questions

**Q1.** Why does `<Image>` need `width` and `height`?
<details><summary>Answer</summary>

To know the shape and keep the space free, so the page does not jump.
</details>

**Q2.** A Server Component imports a 100 KB library. How much does the visitor download?
<details><summary>Answer</summary>

None of it. Only the finished HTML is sent.
</details>

**Q3.** Which is better for a popup that few people open: a normal import or `dynamic()`?
<details><summary>Answer</summary>

`dynamic()`, loaded on click.
</details>

**Q4.** A user saves a comment and must see it at once. `updateTag` or `revalidateTag(tag, "max")`?
<details><summary>Answer</summary>

`updateTag`. The other one shows the old list once more.
</details>

**Q5.** A CMS calls your Route Handler after an edit. Which function?
<details><summary>Answer</summary>

`revalidateTag(tag, "max")`. `updateTag` works only in Server Actions.
</details>

**Q6.** What happens at build time if a page reads `cookies()` without `<Suspense>`?
<details><summary>Answer</summary>

With `cacheComponents: true` the build stops with an error.
</details>

**Q7.** The layout has `template: "%s | Shop"` and the page has `title: { absolute: "Sale" }`. What is the title?
<details><summary>Answer</summary>

`Sale`. `absolute` ignores the pattern.
</details>

**Q8.** Is `Disallow: /admin/` enough to protect the admin page?
<details><summary>Answer</summary>

No. It only asks bots not to visit. Use a login.
</details>

**Q9.** Where do you see which library makes a page heavy?
<details><summary>Answer</summary>

`npx next analyze`, client view, with the route selected.
</details>

**Q10.** You see old code after a restart of `next dev`. What do you do?
<details><summary>Answer</summary>

Stop the server, delete `.next`, start again.
</details>
