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
