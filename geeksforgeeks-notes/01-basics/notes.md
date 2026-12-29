# Basics — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 1. Notes are in my own words.

One page for revision. Full notes with examples are in the topic files. Version: Next.js 16.5.3, App Router, JavaScript.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Introduction](01-next-js-introduction.md) | A framework on top of React: pages, server, build |
| 02 | [Getting Started](02-getting-started.md) | A first tour: edit, add a page, link, layout, click |
| 03 | [Installing](03-installation.md) | Node 20.9+, then the tool, or three packages by hand |
| 04 | [create-next-app](04-create-next-app-first-application.md) | The questions, the flags, and a small Book Shelf app |
| 05 | [Folder Structure](05-folder-structure.md) | Folders make URLs, only `page.js` opens them |
| 06 | [Next.js vs React](06-nextjs-vs-reactjs.md) | Library vs framework |
| 07 | [Built-in Components](07-nextjs-components.md) | Link, Image, Script, Form, Font |

## Start an app

```bash
npx create-next-app@latest my-app --js --src-dir --no-tailwind
cd my-app
npm run dev
```

| Command | Use |
|---|---|
| `npm run dev` | While writing code |
| `npm run build` | Make the final version |
| `npm start` | Run the final version (after `build`) |
| `npm run lint` | Check the code |

By hand: `npm install next react react-dom` + `src/app/layout.js` + `src/app/page.js`.

## Server or client?

| | Server Component | Client Component |
|---|---|---|
| Default | **Yes** | No: `"use client"` on line 1 |
| `useState`, `onClick` | No | **Yes** |
| `async`, database | **Yes** | No |

## Folder names

| Name | In the URL? |
|---|---|
| `shop` | Yes |
| `[id]` | Yes, any value |
| `(info)` | No, only a group |
| `_parts` | No, private |
| `public/logo.png` | `/logo.png` |

## Built-in components

| Use | In place of | Remember |
|---|---|---|
| `Link` | `<a>` | Only for pages of your app |
| `Image` | `<img>` | `alt`, `width`, `height` |
| `Script` | `<script>` | `strategy` says when it loads |
| `Form` | search `<form>` | Inputs go into the URL |
| `next/font` | font `<link>` | Font files come from your site |

## React or Next.js?
- Site with pages, search engines, data → **Next.js**.
- Widget in an old website → **React**.
- Next.js **contains** React. They are not rivals.

## Old → new

| Older | Now |
|---|---|
| `pages/about.js` | `app/about/page.js` |
| `getServerSideProps` | `await` in the component |
| `<Link><a>..</a></Link>` | `<Link>..</Link>` |
| `<Image priority>` | `preload` or `loading="eager"` |
| `next lint` | `eslint` |
| `middleware.js` | `proxy.js` |

## Mistakes to avoid
- `about.js` in place of `about/page.js`.
- `useState` without `"use client"`.
- `src="/public/logo.png"`.
- `npm start` before `npm run build`.
- No root layout, or a root layout without `<html>` and `<body>`.

## Practice
1. Which Node.js version is the minimum for Next 16?
2. Name the three packages of every Next.js app.
3. What is the URL of `src/app/(shop)/cart/page.js`?
4. Is `src/app/shop/card.js` a page?
5. Where does `public/cat.jpg` open?
6. A button needs `onClick`. What do you add?
7. Which flag gives JavaScript files?
8. `Link` or `<a>` for another website?
9. What does `○` mean in the build list?
10. Which file puts a menu on every page?

<details><summary>Answers</summary>

1. 20.9.
2. `next`, `react`, `react-dom`.
3. `/cart`.
4. No, only `page.js` is.
5. `/cat.jpg`.
6. `"use client"` on line 1 of its file.
7. `--js`.
8. `<a>`.
9. Static: the HTML was made during the build.
10. `src/app/layout.js`.

</details>

## Four ideas explained

### Fast Refresh
**When you save a file, the browser shows the change by itself, usually without losing what you typed or clicked.**

Example: your counter shows `5`. You change the button text from "Add" to "Plus" and save.

| | Counter after saving |
|---|---|
| Normal page reload | Back to `0` |
| Fast Refresh | Still `5`, with the new text |

- It works only with `npm run dev`, not on the live website.
- Some edits still reset the counter, such as adding a new `useState`.

### Short imports
**`@/` means "start from the `src` folder".**

```js
import { getMenu } from "../../../lib/menu"; // long: count the folders
import { getMenu } from "@/lib/menu";        // short: the same file
```

If you move your file to another folder, the long one breaks and the short one still works. The setting is in `jsconfig.json`. If the app has no `src` folder, `@/` starts from the main project folder. More: [Installing Next.js](03-installation.md).

### Prerendered as static content
**Next.js made the page's HTML during `npm run build`, before any visitor came.**

Think of a shop with sandwiches made in the morning. Customers get one straight away.

| Sign after a build | Meaning | Example |
|---|---|---|
| `○` | **Static**: made once at build, same for everyone | About page |
| `◐` | **Partly static**: a ready frame, and some parts made later | Shop page with your cart |
| `ƒ` | **Dynamic**: made for each request | An API that reads the login |

More: [Static Site Generation](../04-rendering/02-static-site-generation.md).

### cacheComponents
**It is a setting that makes you decide, for slow or changing data: keep it, or get it fresh?**

```js
// next.config.mjs
const nextConfig = { cacheComponents: true, partialPrefetching: true };
export default nextConfig;
```

| Part of the page | What you write | When it is made |
|---|---|---|
| Heading, menu | Nothing | At build |
| Product list, same for everyone | `"use cache"` | Made once, then used again for some time |
| Your cart, different for each person | `<Suspense>` around it | Fresh for each visitor |

```jsx
<h1>My Shop</h1>            {/* static */}
<Products />                {/* has "use cache" inside */}
<Suspense fallback={<p>Loading cart...</p>}>
  <Cart />                  {/* fresh for each visitor */}
</Suspense>
```

If you choose neither for that kind of data, the build stops with an error. New apps have this setting on. A Next.js 15 app such as `app1` does not. More: [Caching](../09-performance-and-seo/07-caching.md).

### How they fit together
- **Fast Refresh** and **short imports** help you while you write code.
- **Static content** and **cacheComponents** decide when a page is made.

### Quick check
Which one would you use for each of these?

1. A "Contact us" page.
2. A list of blog posts from a database.
3. "Hello Ritik" after login.

<details><summary>Answers</summary>

1. Static. Write nothing extra.
2. `"use cache"`. Everyone sees the same posts.
3. `<Suspense>`. It is different for each person.

</details>

**One line to remember:** static is made before the visitor comes, cached is made once and used again, and Suspense is for fresh parts.

## ======= noted by me 
1) cacheComponents 
2) fast Fast Refresh 
3) short imports
4) prerendered as static content
5) 