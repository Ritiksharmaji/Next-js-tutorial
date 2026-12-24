# Custom Local Fonts
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

A **local font** is a font file that you keep in your own project, for example a company font. You load it with `next/font/local`.

> **The rule:** put the font file in `src/`, call `localFont({ src })` once, and put the result's class on `<html>`.

## What we build
All text in "Brand Sans", and code in "Brand Mono". Four small steps.

```text
src/
├── fonts/
│   ├── BrandSans.woff2      ← you add this file
│   └── BrandMono.woff2      ← you add this file
└── app/
    ├── fonts.js
    ├── globals.css
    ├── layout.js
    └── page.js
```

**No font file yet?** Download a free one from Google Fonts, or from an npm package such as `geist`. Rename it to the names above. Read the licence first: some fonts may not be used on websites.

**Which format?** Use `.woff2`. It is the smallest, and all current browsers read it. `.ttf` and `.otf` work too, but they are bigger.

### Step 1. Load the files
```js
// src/app/fonts.js
import localFont from "next/font/local";

export const brandSans = localFont({
  src: "../fonts/BrandSans.woff2",
  weight: "100 900",
  variable: "--font-brand-sans",
});

export const brandMono = localFont({
  src: "../fonts/BrandMono.woff2",
  weight: "100 900",
  variable: "--font-brand-mono",
  preload: false,
});
```

- `src` is a path **from this file** (`src/app/fonts.js`) to the font. It is not a URL.
- `weight: "100 900"` means one **variable** file has every weight from 100 to 900.
- `preload: false` on the mono font: it is only used for code, so do not load it early on every page.

### Step 2. Add both to the layout
```js
// src/app/layout.js
import { brandSans, brandMono } from "./fonts";
import "./globals.css";

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${brandSans.variable} ${brandMono.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

### Step 3. Use the variables in CSS
```css
/* src/app/globals.css */
body {
  font-family: var(--font-brand-sans), sans-serif;
}

code {
  font-family: var(--font-brand-mono), monospace;
}
```

### Step 4. Try it
```js
// src/app/page.js
export default function HomePage() {
  return (
    <main>
      <h1 style={{ fontWeight: 800 }}>Extra bold title</h1>
      <p style={{ fontWeight: 300 }}>Light text in our own font.</p>
      <code>npm run dev</code>
    </main>
  );
}
```

**In the browser:** three different looks from two files.

**Check it:** open DevTools, choose the **Network** tab and the **Font** filter, and reload. The files come from `/_next/static/media/` on your own site.

## One file or many files?

| You have | `src` | `weight` |
|---|---|---|
| One **variable** file | A string | A range: `"100 900"` |
| One **fixed** file | A string | One value: `"400"` |
| Many fixed files (Regular, Bold …) | An **array** | One value in each item |

For many files, make **one** call with an array. Then normal CSS such as `font-weight: 700` picks the right file.

```js
// src/app/poster/page.js
import localFont from "next/font/local";

const poster = localFont({
  src: [
    { path: "../../fonts/BrandSans-Regular.woff2", weight: "400", style: "normal" },
    { path: "../../fonts/BrandSans-Bold.woff2", weight: "700", style: "normal" },
  ],
});

export default function PosterPage() {
  return (
    <div className={poster.className}>
      <p>Regular file</p>
      <strong>Bold file</strong>
    </div>
  );
}
```

Two things changed here:
- The font is used on one page only, so it is called in that page.
- `className` is enough. A variable is better when CSS chooses the font.

**What if a weight is missing?** The browser makes a fake bold or fake italic. It looks a bit wrong. Add the real file.

## Why not write `@font-face` myself?
You can, with the file in `public/`. But `next/font/local` does more:

| Job | Own `@font-face` | `next/font/local` |
|---|---|---|
| `@font-face` CSS | You write it | Written for you |
| Load the font early | You add a `<link>` | Automatic |
| Text does not jump | You calculate the sizes | A fitted Arial is made for you |
| New file name after a change | No | Yes |
| Wrong path | Silent, normal font shows | **Build error** |

If your font is a serif font (with small feet on the letters, like Times), add `adjustFontFallback: "Times New Roman"`. The default is Arial.

For Google fonts you do not need files at all. See [Fonts](../06-styling-and-assets/08-fonts.md).

## Older way
Old projects used `@next/font/local`. The package is now part of Next.js: `next/font/local`. In the Pages Router the call was in `pages/_app.js`. The options are the same in Next 15.

## Common mistakes
- Writing `src: "/fonts/BrandSans.woff2"`, like a URL. Use a path from the current file: `"../fonts/BrandSans.woff2"`.
- Calling `localFont` once for each weight. Then every weight is a different font family. Use one call with an array.
- Leaving out `weight` for a variable font, and getting only one thickness.
- Setting `variable` but not using `var(--font-brand-sans)` in CSS.
- Adding six weights "just in case". Every file costs time.

## Quick practice
1. `fonts.js` is in `src/app/`. The file is `src/fonts/A.woff2`. What is `src`?
2. You have `A-Regular.woff2` and `A-Bold.woff2`. One call or two?
3. How do you see which font files the browser loaded?

<details><summary>Answers</summary>

1. `"../fonts/A.woff2"`.
2. One call, with an array of two items.
3. DevTools → Network → Font.

</details>

**One line to remember:** the font file lives in `src/`, the path starts from the file that calls `localFont`, and one family is one call.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Image Carousel](02-image-carousel.md) →
