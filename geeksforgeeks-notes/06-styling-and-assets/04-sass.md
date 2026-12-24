# Sass
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

**Sass** is CSS with extra features, such as variables, nesting and reusable blocks. The build turns it into normal CSS, because browsers cannot read Sass.

> **The rule:** run `npm install -D sass`, then use `.scss` files the same way as `.css` files. There is no other setup.

## First example
```bash
npm install -D sass
```

```scss
/* src/app/menu.module.scss */
$main: #7c3aed;
$gap: 12px;

.menu {
  display: flex;
  gap: $gap;
  padding: $gap * 2;

  a {
    color: $main;

    &:hover {
      text-decoration: underline;
    }
  }
}
```

```js
// src/app/page.js
import styles from "./menu.module.scss";

export default function HomePage() {
  return (
    <nav className={styles.menu}>
      <a href="#tea">Tea</a>
      <a href="#coffee">Coffee</a>
    </nav>
  );
}
```

**In the browser:** two purple links in a row, underlined on hover.

What the build made from it:
- `$main` became `#7c3aed` everywhere.
- `$gap * 2` became `24px`.
- `a` inside `.menu` became `.menu a`.
- `&` means "the selector I am inside", so `&:hover` became `.menu a:hover`.

## File types

| File | Syntax | Import |
|---|---|---|
| `x.module.scss` | Like CSS, with `{ }` and `;` | `import styles from "./x.module.scss"` |
| `x.scss` | Same | `import "./x.scss"` (global, in the layout) |
| `x.module.sass` / `x.sass` | No `{ }` and no `;`, only spaces | Same two ways |

Choose `.scss`. Every normal CSS file is already valid SCSS.

## The features you will use

| Feature | Meaning | Example |
|---|---|---|
| Variable | A named value | `$main: teal;` |
| Nesting | A rule inside a rule | `.menu { a { } }` |
| Partial | A file only for other Sass files; its name starts with `_` | `_tokens.scss` |
| `@use` | Load another Sass file | `@use "./tokens";` |
| `@mixin` / `@include` | A reusable block of CSS | see below |
| `@each` | A loop that writes rules | see below |

### Share values between files
```scss
/* src/styles/_tokens.scss */
$main: #7c3aed;
$danger: #dc2626;

@mixin tablet {
  @media (min-width: 768px) {
    @content;
  }
}
```

```scss
/* src/app/shop/shop.module.scss */
@use "sass:color";
@use "../../styles/tokens" as t;

.grid {
  display: grid;
  gap: 16px;

  @include t.tablet {
    grid-template-columns: 1fr 1fr;
  }
}

.buy {
  background: t.$main;
  color: white;

  &:hover {
    background: color.adjust(t.$main, $lightness: -10%);
  }
}

@each $name, $value in (info: t.$main, error: t.$danger) {
  .#{$name} {
    color: $value;
  }
}
```

```js
// src/app/shop/page.js
import styles from "./shop.module.scss";

export default function ShopPage() {
  return (
    <div className={styles.grid}>
      <button className={styles.buy}>Buy</button>
      <p className={styles.error}>Out of stock</p>
    </div>
  );
}
```

- `as t` gives the file a short name, so you write `t.$main`.
- `@content` is the place where your block goes.
- The loop creates two classes: `.info` and `.error`.
- `@use` lines must come **first** in the file.

### Use a Sass value in JavaScript
A Sass variable does not exist in the browser. Copy it into a **CSS variable**, then use `var()`. Inside a CSS variable, Sass needs `#{ }` around the value.

```scss
/* src/app/chart/chart.module.scss */
$main: #7c3aed;

.chart {
  --main: #{$main};
}
```

```js
// src/app/chart/page.js
import styles from "./chart.module.scss";

export default function ChartPage() {
  return (
    <svg className={styles.chart} width="120" height="60" role="img" aria-label="Sales: 80">
      <rect width="80" height="20" y="20" style={{ fill: "var(--main)" }} />
    </svg>
  );
}
```

**In the browser:** a purple bar.

Many tutorials use `:export { main: $main; }` and read `styles.main` in JavaScript. I tested it on Next 16.5.3: it works with `next build --webpack`, but with the default Turbopack build the value was **empty**, with no error. So use the CSS variable.

## Do I still need Sass?

| You want | Plain CSS today | Sass |
|---|---|---|
| Variables | Yes: `--main`, and they can change in the browser | Yes, but fixed after the build |
| Nesting | Yes | Yes |
| Mixins and loops | No | **Yes** |
| Colour maths at build time | Partly: `color-mix()` | **Yes** |

For dark mode, use CSS variables. A Sass variable is gone after the build, so it cannot change when the user switches theme.

Use Sass when a project already has it, or when you really need mixins and loops.

## Options
Settings go in `sassOptions` in `next.config.mjs`. For example, `additionalData` adds a line at the start of every Sass file:

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  sassOptions: {
    additionalData: "$site-width: 960px;",
  },
};

export default nextConfig;
```

Careful: `@use` must come first in a file, so an added variable line is fine but an added CSS rule is not.

## Older way

| Older code | Now | Why |
|---|---|---|
| `@import "tokens";` | `@use "tokens";` | `@import` is deprecated and will be removed from Sass |
| `darken($c, 10%)` | `color.adjust($c, $lightness: -10%)` | Same: the build prints a warning |
| `@import "~bootstrap/..."` | no `~` | Turbopack does not understand `~` |
| `:export { }` to JavaScript | a CSS variable | Empty in my Turbopack test |
| `node-sass` package | `sass` package | `node-sass` is no longer maintained |

Next 16 builds with Turbopack by default, so an old project with `~` can fail after an upgrade. Remove the `~`.

## Common mistakes
- Using `.scss` without installing `sass`. The build stops with: `To use Next.js' built-in Sass support, you first need to install sass`.
- Writing `$main` after `@use "./tokens"`. It is `tokens.$main`.
- Nesting five levels deep. The selector becomes long and very strong. Stay at two or three.
- Expecting a Sass variable to change in the browser.

## Quick practice
1. What does `&` mean?
2. Why does `_tokens.scss` start with `_`?
3. Which is right for a dark mode switch: `$bg` or `--bg`?

<details><summary>Answers</summary>

1. The parent selector, the one you are inside.
2. It marks a partial: a file for other Sass files, not for direct use.
3. `--bg`. A CSS variable still exists in the browser.

</details>

**One line to remember:** install `sass`, name the file `.module.scss`, and share values with `@use`.

---
← [Tailwind CSS](03-tailwind-css.md) | [Section overview](README.md) · [Quick view](notes.md) | [CSS-in-JS](05-css-in-js.md) →
