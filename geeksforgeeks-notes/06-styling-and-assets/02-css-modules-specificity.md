# CSS Modules and Specificity
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

A **CSS Module** is a CSS file whose class names are made **unique** for you. **Specificity** is how strong a CSS selector is. When two rules want the same element, the stronger one wins.

> **The rule:** CSS Modules stop **name clashes**. They do **not** change specificity. A `.title` in a module is still just one class.

## First example
Two components both use the name `.title`. They do not clash.

```css
/* src/app/_ui/book.module.css */
.title { color: darkgreen; }
```

```css
/* src/app/_ui/author.module.css */
.title { color: purple; }
```

```js
// src/app/_ui/cards.js
import book from "./book.module.css";
import author from "./author.module.css";

export function BookCard() {
  return <h2 className={book.title}>Clean Rooms</h2>;
}

export function AuthorCard() {
  return <h2 className={author.title}>Meera Rao</h2>;
}
```

```js
// src/app/page.js
import { BookCard, AuthorCard } from "./_ui/cards";

export default function HomePage() {
  return (
    <main>
      <BookCard />
      <AuthorCard />
    </main>
  );
}
```

**In the browser:** a green heading and a purple heading. The HTML looks like this (your codes will be different):

```html
<h2 class="HMDpOq_title">Clean Rooms</h2>
<h2 class="BrEc9W_title">Meera Rao</h2>
```

The build added a different code to each name. `book.title` is simply that long string.

## How strong is a selector?
Count three numbers: **ids, classes, tags**. Compare from left to right.

| Selector | Ids | Classes | Tags | Strength |
|---|---|---|---|---|
| `h2` | 0 | 0 | 1 | weakest |
| `.title` | 0 | 1 | 0 | beats any number of tags |
| `.card .title` | 0 | 2 | 0 | beats one class |
| `.title:hover` | 0 | 2 | 0 | `:hover` counts as a class |
| `#main` | 1 | 0 | 0 | beats any number of classes |
| `style={{ }}` | – | – | – | beats all of the above |
| `!important` | – | – | – | beats even inline style |

**Same strength?** The rule that comes **later** in the final CSS wins.

## The problem you will meet
You have a `Button` and want to change its colour from outside.

```css
/* src/app/_ui/button.module.css */
.button { background: navy; color: white; padding: 8px 16px; }
```

```js
// src/app/_ui/button.js
import styles from "./button.module.css";

export function Button({ className = "", ...props }) {
  return <button className={`${styles.button} ${className}`} {...props} />;
}
```

```css
/* src/app/delete/delete.module.css */
.danger { background: crimson; }
```

```js
// src/app/delete/page.js
import { Button } from "../_ui/button";
import styles from "./delete.module.css";

export default function DeletePage() {
  return <Button className={styles.danger}>Delete</Button>;
}
```

`.button` and `.danger` are both **one class**. They are equal, so order decides. Here `button.js` is imported **before** `delete.module.css`, so `.danger` comes later and the button is red.

Now swap the two import lines and build again. The button turns navy. The CSS did not change, only the order did. That is fragile.

**Note:** the order of names inside `className="a b"` never matters.

## Safe ways to change a style

| Way | Depends on import order? | When |
|---|---|---|
| 1. A `variant` prop | No | You own the component (best) |
| 2. A stronger selector | No | You cannot change the component |
| 3. `:where()` in the base style | No | A shared component many people override |
| 4. `!important` | No | Last choice; hard to undo later |

### 1. A variant prop
```css
/* src/app/_ui/pill.module.css */
.pill { background: navy; color: white; }
.pill[data-variant="danger"] { background: crimson; }
```

```js
// src/app/_ui/pill.js
import styles from "./pill.module.css";

export function Pill({ variant = "normal", children }) {
  return (
    <span className={styles.pill} data-variant={variant}>
      {children}
    </span>
  );
}
```

`.pill[data-variant="danger"]` counts as two classes, so it always wins over `.pill`.

### 2. A stronger selector
```css
/* src/app/_ui/toolbar.module.css */
.toolbar .danger { background: crimson; }
```

Two classes beat one class.

### 3. `:where()` makes a rule weak
```css
/* src/app/_ui/tag.module.css */
:where(.tag) { background: navy; color: white; }
```

Everything inside `:where()` counts as **zero**. Any single class from outside now wins.

## Three more module features
```css
/* src/app/features/features.module.css */
.base { padding: 8px; border-radius: 6px; }

/* composes: reuse another class */
.notice { composes: base; background: lightyellow; }

/* a tag inside a local class is allowed */
.notice a { color: teal; }

/* :global() keeps the name as it is */
.notice :global(.external) { text-decoration: underline; }

/* a name with a dash needs brackets in JS */
.big-text { font-size: 20px; }
```

```js
// src/app/features/page.js
import styles from "./features.module.css";

export default function FeaturesPage() {
  return (
    <div className={styles.notice}>
      <p className={styles["big-text"]}>Shop closes at 6.</p>
      <a className="external" href="https://example.com">Map</a>
    </div>
  );
}
```

`composes` puts **two** class names on the element: `.notice` and `.base`.

## A tag alone is an error
A module selector must contain at least one local class or id. This is **wrong** (not built here):

```css no-run
/* src/app/wrong.module.css */
h1 { color: red; }
```

The build stops with: `Selector "h1" is not pure. Pure selectors must contain at least one local class or id.`

Write `.page h1 { }` instead, or move the rule to `globals.css`.

## Common mistakes
- Thinking modules make a style stronger. They only make the name unique.
- Writing `className="title"` instead of `className={styles.title}`.
- A typing error such as `styles.titel`. There is no error message; the value is `undefined`.
- Naming the file `card.css` and expecting module behaviour. It must be `card.module.css`.
- Fixing every problem with `!important`. Use a variant prop.

## Quick practice
1. Which wins: `.card .title` or `.title` written later?
2. Both selectors are one class. What decides?
3. How do you read the class `.main-menu` in JavaScript?

<details><summary>Answers</summary>

1. `.card .title`. Two classes beat one, so order is not checked.
2. The order in the final CSS, which follows the order of imports.
3. `styles["main-menu"]`.

</details>

**One line to remember:** modules make names unique, strength still decides who wins, and import order breaks a tie.

---
← [Adding a Stylesheet](01-add-stylesheet.md) | [Section overview](README.md) · [Quick view](notes.md) | [Tailwind CSS](03-tailwind-css.md) →
