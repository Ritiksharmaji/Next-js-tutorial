# Styling and Assets — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 6. Notes are in my own words.

One page to revise how a Next.js app gets its CSS, images, fonts and other files.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Adding a Stylesheet](01-add-stylesheet.md) | Import site-wide CSS once, in the root layout. |
| 02 | [CSS Modules and Specificity](02-css-modules-specificity.md) | Modules make names unique; strength and order still decide who wins. |
| 03 | [Tailwind CSS](03-tailwind-css.md) | Small ready classes; CSS is made only for full names found in your files. |
| 04 | [Sass](04-sass.md) | Install `sass`, use `.module.scss`, share values with `@use`. |
| 05 | [CSS-in-JS](05-css-in-js.md) | CSS in the component file; needs a client file and a registry. |
| 06 | [Material UI](06-material-ui.md) | Ready components; wrap the root layout once. |
| 07 | [Importing Images](07-import-image.md) | An import is an object that knows its size; a path is only text. |
| 08 | [Fonts](08-fonts.md) | `next/font` serves the font from your own site. |
| 09 | [Static File Serving](09-static-file-serving.md) | `public/x` opens at `/x`, for everyone. |

## Which styling way?

| Way | Extra setup | JavaScript for the user | Good for |
|---|---|---|---|
| Global CSS | None | No | Reset, `body`, CSS variables |
| CSS Modules | None | No | One component |
| Tailwind | Package + config | No | Fast work, one design system |
| Sass | Package | No | Mixins, loops, older projects |
| CSS-in-JS | Package + registry | Yes | Styles from props, older projects |
| Material UI | Packages + provider | Yes | Dashboards and forms |

## Who wins in CSS?
1. `!important`, then inline style.
2. More ids, then more classes, then more tags.
3. Same strength: the later rule. Order follows your **imports**.
4. CSS inside a layer (Tailwind) loses to normal CSS outside a layer.

## Where does a file go?

| File | Place | Caching |
|---|---|---|
| Design image | `src/`, then `import` | One year, the name changes with the content |
| PDF, sound, CSV | `public/` | `max-age=0`: the browser asks each time |
| Font file | `src/fonts/` + `next/font/local` | One year |
| Favicon, robots, sitemap | `src/app/` | – |
| User uploads | Storage such as S3 | – |
| Private files | Outside `public/`, sent by a route handler | – |

## Code reminders
```js
import "./globals.css";                          // global, in the root layout
import styles from "./card.module.css";          // styles.title, styles["big-text"]
import hill from "@/images/hill.jpg";            // <Image src={hill} alt="..." />

const inter = Inter({ subsets: ["latin"] });     // top of the file, once
<html lang="en" className={inter.className}>
```

```css
@import "tailwindcss";
@theme { --color-brand: #0f766e; }  /* gives text-brand, bg-brand */
```

## Old and new

| Older | Now |
|---|---|
| Global CSS in `pages/_app.js` | Root layout |
| `@tailwind base;` and `tailwind.config.js` | `@import "tailwindcss";` and `@theme` |
| Tailwind with `@tailwindcss/postcss` | Still fine; new Turbopack apps use `@tailwindcss/turbopack` |
| Sass `@import`, `darken()`, `~` | `@use`, `color.adjust()`, no `~` |
| `<Image priority>` | `preload` or `loading="eager"` (Next 16) |
| `images.domains` | `images.remotePatterns` |
| Google Fonts `<link>`, `@next/font` | `next/font/google` |

## Mistakes to avoid
- Global CSS in one page. It stays loaded after the user leaves the page.
- `h1 { }` alone in a CSS Module. The build stops.
- `` `bg-${color}-600` `` in Tailwind.
- An old `* { margin: 0; padding: 0 }` next to Tailwind 4.
- `:export` from Sass with Turbopack: the value was empty in my test.
- Passing `onClick` or `component={Link}` to MUI from a Server Component.
- `<img src={hill}>` with an imported image. Use `hill.src`.
- `/public/...` in a URL.
- Secrets in `public/`.

## Practice questions

**Q1.** Why does `.title` in two CSS Modules not clash?
<details><summary>Answer</summary>

The build adds a different code to each name.
</details>

**Q2.** `.button` and `.danger` are both one class. Which one wins?
<details><summary>Answer</summary>

The one that comes later in the final CSS. That follows the import order. A `variant` prop is safer.
</details>

**Q3.** What do you write in `globals.css` to start Tailwind 4?
<details><summary>Answer</summary>

`@import "tailwindcss";`
</details>

**Q4.** What is the difference between a Sass variable and a CSS variable?
<details><summary>Answer</summary>

A Sass variable is gone after the build. A CSS variable lives in the browser and can change, for example for dark mode.
</details>

**Q5.** What goes wrong without a registry for styled-components?
<details><summary>Answer</summary>

The first HTML has no CSS from Client Components, so the user sees plain text for a moment.
</details>

**Q6.** Can you use an MUI `<Button>` in a Server Component?
<details><summary>Answer</summary>

Yes, with plain values. Not with a function such as `onClick`.
</details>

**Q7.** Why does an imported image need no `width`?
<details><summary>Answer</summary>

Next.js reads the file during the build and puts the size in the imported object.
</details>

**Q8.** Does a visitor's browser contact Google when you use `next/font/google`?
<details><summary>Answer</summary>

No. The build downloads the font, and your own site serves it.
</details>

**Q9.** You copy a file into `public/` while `npm start` is running. Can you open it?
<details><summary>Answer</summary>

Not until the server is restarted. I got 404 before and 200 after.
</details>

**Q10.** Which class works from 768px up: `flex` or `md:flex`?
<details><summary>Answer</summary>

`flex` works at every size. `md:flex` starts at 768px.
</details>

**One line to remember:** global CSS in the layout, modules for components, import what belongs to the design, and `public/` for files with a fixed URL.
