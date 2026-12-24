# Adding a Stylesheet
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

A **stylesheet** is a `.css` file. In Next.js you add it with an **`import` line in JavaScript**, not with a `<link>` tag in an HTML file.

> **The rule:** import site-wide CSS **once**, in the root layout `src/app/layout.js`. For one component, use a CSS Module.

## First example
Three files. The CSS file holds the styles, the layout imports it, and any page can use the class names.

```css
/* src/app/globals.css */
body {
  margin: 0;
  padding: 24px;
  font-family: Arial, sans-serif;
  background: #f6f7fb;
}

.card {
  max-width: 320px;
  padding: 16px;
  border: 1px solid #d5d9e4;
  border-radius: 8px;
  background: white;
}
```

```js
// src/app/layout.js
import "./globals.css";

export const metadata = { title: "Book Shop" };

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

```js
// src/app/page.js
export default function HomePage() {
  return (
    <div className="card">
      <h1>Book Shop</h1>
      <p>Three new books today.</p>
    </div>
  );
}
```

**In the browser:** a white card with a thin border on a light grey page.

Two small things to notice:
- The `import` has no name. You only want the file to load.
- React uses `className`, not `class`.

## Ways to add CSS

| Way | Works for | Class names | Use it for |
|---|---|---|---|
| Global CSS file | Every page | Shared by the whole site | Reset, `body`, CSS variables |
| CSS Module (`.module.css`) | One component | Made unique for you | Cards, menus, buttons |
| CSS from an npm package | Every page that loads it | The package decides | Bootstrap, a calendar library |
| `<link>` to a file in `public/` | The page that renders it | Shared | A CSS file you cannot import |
| `style={{ }}` | One element | None | A value that changes, like a width |

### CSS Module
The file name must end in `.module.css`. You import an object and pick a class from it.

```css
/* src/app/books/books.module.css */
.title {
  color: darkgreen;
}
```

```js
// src/app/books/page.js
import styles from "./books.module.css";

export default function BooksPage() {
  return <h1 className={styles.title}>All books</h1>;
}
```

More in [CSS Modules and Specificity](02-css-modules-specificity.md).

### CSS from an npm package
Install it with `npm install bootstrap`, then import the file by its package path.

```js
// src/app/admin/layout.js
import "bootstrap/dist/css/bootstrap.min.css";

export default function AdminLayout({ children }) {
  return <div className="container">{children}</div>;
}
```

### A `<link>` tag
React 19 can handle a stylesheet link inside a component. With `precedence`, React moves the link into `<head>` and adds it only once.

```css
/* public/sale.css */
.sale { color: crimson; }
```

```js
// src/app/sale/page.js
export default function SalePage() {
  return (
    <>
      <link rel="stylesheet" href="/sale.css" precedence="default" />
      <h1 className="sale">Big sale</h1>
    </>
  );
}
```

Prefer `import` when you can. Imported CSS is made smaller by the build and gets a new file name when it changes. A file in `public/` gets neither.

### Inline style
```js
// src/app/progress/page.js
export default function ProgressPage() {
  const percent = 60;
  return (
    <div style={{ background: "#ddd" }}>
      <div style={{ width: `${percent}%`, height: 8, background: "green" }} />
    </div>
  );
}
```

Inline styles cannot do `:hover` or `@media`.

## Which style wins?
When two rules are equally strong, **the later one wins**, and the order comes from the order of your **imports**.

```js
import "./reset.css";    // first
import "./globals.css";  // second: wins over reset.css
```

So do not let an editor plugin sort CSS imports by name.

## Does global CSS go away when I leave a page?
**No.** You may import a global file in any layout or page. But when the user clicks a link to another page, the old stylesheet **stays loaded**.

Example: the user opens `/admin` (Bootstrap loads), then clicks to `/books`. Bootstrap still affects `/books`. After a refresh of `/books`, it does not. This gives confusing bugs, so keep global CSS in the root layout.

## Older way
| Older code | Now |
|---|---|
| `pages/_app.js` was the only place for global CSS | Root layout `src/app/layout.js` |
| `<link>` inside `<Head>` from `next/head` | `import`, or `<link>` directly in the component |

Next 15 with the App Router works the same way as this page.

## Common mistakes
- Forgetting `import "./globals.css"` in the layout. The file exists but nothing changes.
- Writing `import "globals.css"` without `./`. Next then looks for an npm package.
- Importing a normal file as an object: `import styles from "./globals.css"`. Only `.module.css` files give you class names.
- Importing global CSS in one page and expecting it to stay in that page.
- Checking CSS order only in `npm run dev`. Order can differ, so also check `npm run build` and `npm start`.

## Quick practice
1. Where do you import CSS for the whole site?
2. You need a red border on one component only. Which kind of file?
3. Two rules `.box { color: red }` and `.box { color: blue }` are in `a.css` and `b.css`. You import `a.css`, then `b.css`. Which colour?

<details><summary>Answers</summary>

1. In the root layout, `src/app/layout.js`.
2. A CSS Module, for example `box.module.css`.
3. Blue. Both rules are equally strong, so the later import wins.

</details>

**One line to remember:** site-wide CSS is one import in the root layout; everything else goes in CSS Modules.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [CSS Modules and Specificity](02-css-modules-specificity.md) →
