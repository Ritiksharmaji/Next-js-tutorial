# Tailwind CSS
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

**Tailwind CSS** gives you many small ready-made classes. One class does one thing: `p-4` adds padding, `font-bold` makes text bold.

> **The rule:** you write styles as class names in your JSX, and Tailwind creates CSS **only for the class names it finds in your files**.

## Setup
A new app can have it from the start: answer **Yes** to Tailwind in `create-next-app`. To add it to an existing app, follow three steps.

**Step 1.** Install two packages.

```bash
npm install -D tailwindcss @tailwindcss/turbopack
```

**Step 2.** Tell Turbopack (the Next.js build tool) to pass CSS files through Tailwind.

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  turbopack: {
    rules: {
      "*.css": { loaders: ["@tailwindcss/turbopack"] },
    },
  },
};

export default nextConfig;
```

**Step 3.** Import Tailwind in the global CSS file, and import that file in the root layout.

```css
/* src/app/globals.css */
@import "tailwindcss";
```

```js
// src/app/layout.js
import "./globals.css";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

There is no `tailwind.config.js` in Tailwind 4. You do not need one.

## First example
```js
// src/app/page.js
export default function HomePage() {
  return (
    <div className="m-6 max-w-sm rounded-lg border border-gray-300 bg-white p-4">
      <h1 className="text-xl font-bold text-gray-900">Desk Lamp</h1>
      <p className="mt-2 text-gray-600">Warm light, USB cable.</p>
      <button className="mt-4 rounded bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
        Add to cart
      </button>
    </div>
  );
}
```

**In the browser:** a bordered card with a bold title and a blue button that gets darker when the mouse is over it. We wrote no CSS rules.

## Reading the class names

| Class | Meaning | CSS |
|---|---|---|
| `p-4` | padding, 4 steps | `padding: 1rem` |
| `px-4` / `py-2` | left-right / top-bottom padding | one step is `0.25rem` |
| `mt-2` | margin on top | `margin-top: 0.5rem` |
| `text-xl` | text size | larger font |
| `bg-blue-600` | background colour, shade 600 | blue |
| `flex` `gap-3` | flex row with space between | `display: flex` … |
| `w-[137px]` | your own exact value | `width: 137px` |

### Prefixes add a condition
Put a word and `:` before a class.

| Prefix | Active when | Example |
|---|---|---|
| `hover:` | Mouse is over it | `hover:underline` |
| `focus-visible:` | Reached with the keyboard | `focus-visible:outline-2` |
| `md:` | Screen is 48rem (768px) **or wider** | `md:grid-cols-3` |
| `dark:` | The computer is in dark mode | `dark:bg-gray-900` |

```js
// src/app/products/page.js
const products = ["Lamp", "Chair", "Shelf"];

export default function ProductsPage() {
  return (
    <ul className="grid grid-cols-1 gap-4 p-6 md:grid-cols-3">
      {products.map((name) => (
        <li key={name} className="rounded border p-4 dark:bg-gray-900 dark:text-white">
          {name}
        </li>
      ))}
    </ul>
  );
}
```

Tailwind is **mobile first**: `grid-cols-1` is for all sizes, and `md:grid-cols-3` changes it from 768px up.

## Your own colours and fonts
Add them in CSS with `@theme`. The name creates the classes.

```css
/* src/app/globals.css */
@import "tailwindcss";

@theme {
  --color-brand: #0f766e;
  --font-heading: Georgia, serif;
}
```

```js
// src/app/about/page.js
export default function AboutPage() {
  return <h1 className="font-heading text-3xl text-brand">About us</h1>;
}
```

`--color-brand` gives you `text-brand`, `bg-brand` and `border-brand`.

## Do not build class names from pieces
Tailwind reads your files as plain text. It does not run your code.

| Code | Works? | Why |
|---|---|---|
| `"bg-red-600"` | Yes | The full name is in the file |
| `ok ? "bg-green-600" : "bg-red-600"` | Yes | Both full names are in the file |
| `` `bg-${color}-600` `` | **No** | The full name is never written |

Use an object with full names:

```js
// src/app/badge/page.js
const colors = {
  paid: "bg-green-600",
  late: "bg-red-600",
};

export default function BadgePage() {
  const status = "late";
  return <span className={`rounded px-2 text-white ${colors[status]}`}>{status}</span>;
}
```

## When to use it
- **Good:** you want to style fast, keep one set of sizes and colours, and never invent class names.
- **Less good:** long class lists are hard to read. Move a repeated button or card into a **React component**, not into copied class lists.
- You can mix it with CSS Modules for special cases.

## Older way

| Older setup | Now (Tailwind 4) |
|---|---|
| `@tailwind base; @tailwind components; @tailwind utilities;` | `@import "tailwindcss";` |
| `tailwind.config.js` with a `content` list | Files are found automatically; use `@theme` in CSS |
| `postcss.config.js` with `tailwindcss` + `autoprefixer` | `@tailwindcss/turbopack`, or `@tailwindcss/postcss` |

**Next 15, or a build with webpack:** use the PostCSS plugin. PostCSS is a tool that changes CSS files. Install `tailwindcss @tailwindcss/postcss`, leave `next.config.mjs` alone, and add this file:

```js old
// postcss.config.mjs
export default {
  plugins: { "@tailwindcss/postcss": {} },
};
```

```css old
/* src/app/globals.css */
@import "tailwindcss";
```

This way still works in Next 16, so do not worry if a project uses it. Use **one** of the two, not both.

## Common mistakes
- Forgetting to import `globals.css` in the root layout. No class works.
- Keeping an old reset such as `* { margin: 0; padding: 0; }` in `globals.css`. Tailwind 4 puts its classes in a CSS **layer**, and normal CSS outside a layer beats a layer. So `p-4` does nothing. Delete the reset: Tailwind has its own.
- Building names like `` `text-${size}` ``.
- Reading `md:` as "only on medium screens". It means medium **and wider**.
- Using `@apply` in a CSS Module without a first line such as `@reference "../globals.css";`. The build stops.

## Quick practice
1. What does `md:flex` do on a phone?
2. Why does `` `bg-${color}-500` `` give no colour?
3. Where do you add your own brand colour in Tailwind 4?

<details><summary>Answers</summary>

1. Nothing. It starts at 768px wide.
2. Tailwind only sees the text in the file, and the full class name is not there.
3. In the CSS file, inside `@theme`, as `--color-<name>`.

</details>

**One line to remember:** write full class names, and Tailwind makes the CSS for exactly those.

---
← [CSS Modules and Specificity](02-css-modules-specificity.md) | [Section overview](README.md) · [Quick view](notes.md) | [Sass](04-sass.md) →
