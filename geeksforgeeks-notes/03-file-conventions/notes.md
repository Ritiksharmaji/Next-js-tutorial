# File Conventions — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 3. Notes are in my own words.

In `src/app`, the folder gives the URL and the file name gives the job.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [File Conventions Overview](01-file-conventions.md) | All special names and how they nest |
| 02 | [Layouts](02-layouts.md) | Frame around pages, stays when you move |
| 03 | [Building a Layout Component](03-layout-component.md) | Header, footer, sidebar as reusable components |
| 04 | [template.js](04-template-js.md) | Like a layout, but new on each move |
| 05 | [loading.js](05-loading-js.md) | Shown while the page waits |
| 06 | [not-found.js](06-not-found-js.md) | Your 404 screen |
| 07 | [default.js](07-default-js.md) | Backup for a slot (`@folder`) after a refresh |
| 08 | [route.js](08-route-js.md) | Data instead of a screen |
| 09 | [Metadata Files](09-metadata-files.md) | Icons, preview pictures, robots, sitemap |

## The nesting order

```
layout > template > error > loading > not-found > page
```

A file covers only what is **inside** it. So `loading.js` and `error.js` do not cover the `layout.js` of the same folder.

## What each file gets

| File | Props | Must be a Client Component? |
|---|---|---|
| `page.js` | `params`, `searchParams` (promises) | No |
| `layout.js` | `children`, `params` (promise), slots | No |
| `template.js` | `children` | No |
| `loading.js`, `not-found.js` | none | No |
| `error.js` | `error`, `retry`, `reset` | **Yes** |
| `default.js` | `params` (promise) | No |
| `route.js` | `request`, `{ params }` | Not a component |

## Folder names

| Folder | In the URL? | Meaning |
|---|---|---|
| `shop` | Yes | Fixed |
| `[id]` | Yes | Any value |
| `[...path]` | Yes | One or more values |
| `(group)` | No | Only for order |
| `_private` | No | Never a page |
| `@slot` | No | Prop for the layout |

## Easy to mix up

| Pair | Difference |
|---|---|
| layout / template | Keeps state / resets state |
| `loading.js` / `<Suspense>` | Whole page / one part |
| `not-found.js` / `error.js` | Does not exist / crashed |
| `page.js` / `route.js` | Screen / data. Never in the same folder |
| root `not-found.js` / folder `not-found.js` | Unknown URLs too / only for `notFound()` |
| `default.js` / `export default` | A file for slots / JavaScript export |

## Small code reminders

```js
// layout.js
export default function Layout({ children }) {
  return <section>{children}</section>;
}

// missing item
if (!book) notFound();

// route.js
export async function GET(request, { params }) {
  const { id } = await params;
  return Response.json({ id });
}
```

## Old to new

| Pages Router | App Router |
|---|---|
| `_app.js`, `_document.js` | root `layout.js` |
| `404.js` | `not-found.js` |
| `pages/api/x.js` | `app/api/x/route.js` |
| `middleware.js` | `src/proxy.js` |

## Mistakes to avoid
- `src/app/about.js` instead of `src/app/about/page.js`.
- Forgetting `{children}` in a layout.
- Waiting for data in the layout itself, without `<Suspense>`.
- A slot without `default.js`: the build fails.
- `new Date()` in `sitemap.js`: made at each request, and the date is not true.

## Practice questions

**Q1.** Which file must exist for `/cart`?
<details><summary>Answer</summary>

`src/app/cart/page.js`
</details>

**Q2.** Can a layout read `searchParams`?
<details><summary>Answer</summary>

No. Read them in the page, or with `useSearchParams()` in a Client Component.
</details>

**Q3.** An input in the layout keeps its text after a click. Why?
<details><summary>Answer</summary>

The layout is not made again when you move between its pages.
</details>

**Q4.** When does a template reset?
<details><summary>Answer</summary>

When the part of the URL at its own level changes. Not for `?search` changes.
</details>

**Q5.** The layout is slow. Does `loading.js` in the same folder help?
<details><summary>Answer</summary>

No. It is inside the layout. Put `<Suspense>` in the layout.
</details>

**Q6.** `/shop/zzz` matches no route. Which not-found file is used?
<details><summary>Answer</summary>

The root one: `src/app/not-found.js`.
</details>

**Q7.** Why can a not-found screen have status 200?
<details><summary>Answer</summary>

The first part of the page was already sent. The status cannot change after that.
</details>

**Q8.** What shows in a slot without a page after a refresh?
<details><summary>Answer</summary>

Its `default.js`.
</details>

**Q9.** A `GET` returns a fixed object. When is it made?
<details><summary>Answer</summary>

Once, at build time (`○`). Use `await connection()` if it must run at each request.
</details>

**Q10.** Does `robots.txt` protect a page?
<details><summary>Answer</summary>

No. It is only a request to robots. Use a login.
</details>
