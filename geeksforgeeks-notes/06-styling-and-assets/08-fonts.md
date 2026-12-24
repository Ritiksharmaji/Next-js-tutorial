# Fonts
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

`next/font` adds a web font to your app. It puts the font file **on your own site**, so the visitor's browser never asks Google for it.

> **The rule:** call the font function **once, at the top of a file**, then put its `className` on `<html>`.

## First example
```js
// src/app/layout.js
import { Inter } from "next/font/google";

const inter = Inter({ subsets: ["latin"] });

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
```

```js
// src/app/page.js
export default function HomePage() {
  return <h1>Every page now uses Inter</h1>;
}
```

**In the browser:** all text is in Inter. There is no `<link>` to Google and no CSS to write.

What happened:
1. During the build, Next.js downloaded Inter from Google.
2. It saved the files in your build, under `/_next/static/media/`.
3. It wrote the `@font-face` CSS for you, and told the browser to load the file early.

So the **build** needs internet, but your visitors do not contact Google.

## Two sources

| | `next/font/google` | `next/font/local` |
|---|---|---|
| Font comes from | Google Fonts | A file in your project |
| Import | `import { Inter } from "next/font/google"` | `import localFont from "next/font/local"` |
| You must give | `subsets` | `src` |
| Use it for | Any Google font | A company font, or a build without internet |

Local fonts have their own page: [Custom Local Fonts](../11-practice-examples/01-custom-local-fonts.md).

## Weights: variable or fixed?
A **variable font** has all weights (thin to black) in one file. A fixed font has one file for each weight.

| Font | Type | Code |
|---|---|---|
| Inter, Geist, Montserrat | Variable | `Inter({ subsets: ["latin"] })` |
| Poppins, Lato | Fixed | `Poppins({ weight: ["400", "700"], subsets: ["latin"] })` |

For a fixed font you **must** write `weight`, or the build stops with `Missing weight for Poppins`. Ask only for weights you use; each one is another file.

The name has `_` for a space: "Playfair Display" is `Playfair_Display`.

## Two fonts: use CSS variables
Common case: one font for text and one for headings. Use `variable` instead of `className`.

```js
// src/app/layout.js
import { Inter, Playfair_Display } from "next/font/google";
import "./globals.css";

const inter = Inter({ subsets: ["latin"], variable: "--font-text" });
const playfair = Playfair_Display({ subsets: ["latin"], variable: "--font-title" });

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${inter.variable} ${playfair.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

```css
/* src/app/globals.css */
body { font-family: var(--font-text), sans-serif; }
h1, h2 { font-family: var(--font-title), serif; }
```

| Property | What it does |
|---|---|
| `inter.className` | Uses the font on this element and everything inside |
| `inter.variable` | Only creates the CSS variable; your CSS must use it |
| `inter.style` | An object for the `style` prop |

**With Tailwind 4,** connect the variable in your CSS file. Then `font-title` is a class:

```css
@theme inline {
  --font-title: var(--font-title-file);
}
```

Here the font was made with `variable: "--font-title-file"`. Use a different name on each side.

## A font on one page only
```js
// src/app/quote/page.js
import { Poppins } from "next/font/google";

const poppins = Poppins({ weight: "400", subsets: ["latin"] });

export default function QuotePage() {
  return <blockquote className={poppins.className}>Read every day.</blockquote>;
}
```

Only this page loads Poppins early. Other pages do not.

If many files need the same font, call it once in a file such as `src/app/fonts.js`, export it, and import it from there. Calling the function in five places can load the font five times.

## The options

| Option | Meaning | Default |
|---|---|---|
| `subsets` | Which letters to load early, such as `"latin"` | none (a warning if missing) |
| `weight` | `"400"` or `["400", "700"]` | all weights, for a variable font |
| `style` | `"normal"`, `"italic"` or both | `"normal"` |
| `variable` | Name of a CSS variable | none |
| `display` | What to show while the font loads | `"swap"` |
| `preload` | Load the file early | `true` |

`swap` means: show the text at once in a normal font, then change to the new font.

**Why does the text not jump when it changes?** Next.js makes a second font called, for example, `Inter Fallback`. It is Arial, changed to take almost the same space as Inter.

## Older way

| Older code | Problem | Now |
|---|---|---|
| `<link href="https://fonts.googleapis.com/...">` | Extra requests to Google; text jumps | `next/font/google` |
| `@import url("https://fonts...")` in CSS | Slow, one request waits for another | `next/font/google` |
| `import { Inter } from "@next/font/google"` | The old package | `next/font/google` |
| `pages/_app.js` + `<main className>` | Pages Router | Root layout |

`next/font` works the same way in Next 15.

## Common mistakes
- Calling `Inter()` **inside** a component. The build stops: `Font loaders must be called and assigned to a const in the module scope`.
- Using a variable inside the options, like `Inter({ subsets: mySubsets })`. The values must be written directly.
- Using `inter.variable` and forgetting the CSS line with `var(--font-text)`.
- Leaving `font-family: Arial` on `body` in `globals.css`. It beats the font you put on `<html>`.
- Loading four fonts. One or two are enough.

## Quick practice
1. Who contacts Google: the build or the visitor?
2. When must you write `weight`?
3. You set `variable: "--font-text"` but nothing changes. What is missing?

<details><summary>Answers</summary>

1. The build only.
2. When the font is not a variable font, such as Poppins.
3. The CSS that uses it: `font-family: var(--font-text)`. Also check that `inter.variable` is on `<html>`.

</details>

**One line to remember:** call the font once at the top, put its class on `<html>`, and Next.js serves the file from your own site.

---
← [Importing Images](07-import-image.md) | [Section overview](README.md) · [Quick view](notes.md) | [Static File Serving](09-static-file-serving.md) →
