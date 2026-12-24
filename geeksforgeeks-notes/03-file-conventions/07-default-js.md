# default.js
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

`default.js` is the **backup screen for a slot** that has no page for the current URL.

> **The rule:** you need it only with slots (`@folder`). After a full page load, a slot without a matching page shows its `default.js`.

## First: what is a slot?
A **slot** is a folder that starts with `@`. The layout gets it as a prop. So one URL can show **several pages side by side**. This is called **parallel routes**.

Everyday example: a TV with two pictures. The big picture is `children`, the small one is `@stats`.

## Example: an office screen

```
src/app/office/
├── layout.js              gets children and stats
├── page.js                /office          (big part)
├── staff/page.js          /office/staff    (big part)
└── @stats/
    ├── page.js            /office          (small part)
    └── default.js         backup for the small part
```

```js
// src/app/office/layout.js
import Link from "next/link";

export default function OfficeLayout({ children, stats }) {
  return (
    <section>
      <nav>
        <Link href="/office">Office</Link> <Link href="/office/staff">Staff</Link>
      </nav>
      <div>{children}</div>
      <aside>{stats}</aside>
    </section>
  );
}
```

```js
// src/app/office/page.js
export default function OfficePage() {
  return <h1>Office</h1>;
}
```

```js
// src/app/office/staff/page.js
export default function StaffPage() {
  return <h1>Staff</h1>;
}
```

```js
// src/app/office/@stats/page.js
export default function Stats() {
  return <p>Stats: 12 orders today</p>;
}
```

```js
// src/app/office/@stats/default.js
export default function StatsDefault() {
  return <p>Open the office page to see the stats.</p>;
}
```

`@stats` has no page for `/office/staff`. What does the small part show?

| How you arrive at `/office/staff` | Big part | Small part | Why |
|---|---|---|---|
| Click on the link **Staff** | Staff | **Stats: 12 orders today** | Next.js remembers what the slot showed |
| Type the URL, or refresh | Staff | **Open the office page...** | Nothing to remember, so `default.js` |

This difference is the whole reason for the file.

- A click on `<Link>` is a **soft** navigation: only the changed part is replaced.
- Typing the URL or a refresh is a **hard** navigation: all starts new.

## `@stats` is not in the URL
`@stats/page.js` belongs to `/office`, not to `/office/stats`. The slot has the same address as the folder it is in.

## What can `default.js` show?

| You want | Code |
|---|---|
| Nothing | `return null` |
| A short text | as in the example |
| The same as the page | `export { default } from "./page";` |
| A 404 for this URL | call `notFound()` |

`return null` is the most common one, for example for a popup slot that is closed.

## It is required
If a named slot can be without a page, and `default.js` is missing, **`next build` fails**. This is new since Next.js 16. I removed the file from the example, and the build stopped with this message (shortened):

```
Error: Parallel route slots cannot render the same URLs
- /office/staff is missing a matching page or default.tsx in @stats
```

`children` is also a slot, only without a name. Example: a page exists **only in the slot**, like `@stats/week/page.js` for `/office/week`. Now the big part has no page for this URL, so it needs `src/app/office/default.js`. When I tried it without that file, this build failed too.

## Props
It gets `params` as a promise, like a page: `const { id } = await params`.

## When to use slots at all?

| Case | Slot? | Why |
|---|---|---|
| Popup with its own URL (photo, login) | Yes | The page behind stays |
| Dashboard parts that move on their own | Yes | Each part has its own pages, loading and error |
| Two boxes side by side, always the same | **No** | Two normal components are simpler |

## Older way
In Next 13-15, a missing `default.js` did not stop the build. The visitor got a 404 after a refresh. If you want that behaviour now, write it yourself:

```js no-run
// src/app/office/@stats/default.js
import { notFound } from "next/navigation";

export default function StatsDefault() {
  notFound();
}
```

The Pages Router has no slots.

## Common mistakes
- Testing only with clicks. Always press refresh on each URL.
- Forgetting to put the slot prop (`stats`) in the layout. Then it is never shown.
- Mixing up `default.js` and `export default`. They have nothing to do with each other.
- Creating `default.js` in a folder without any slot. It is not needed.

## Quick practice
1. You click to `/office/staff`, then press refresh. What changes on the screen?
2. A popup slot `@modal` must be empty on normal pages. What is in its `default.js`?
3. What is the URL of `src/app/office/@stats/page.js`?

<details><summary>Answers</summary>

1. The small part changes from the stats to the `default.js` text.
2. A component that returns `null`.
3. `/office`. The `@` folder is not in the URL.

</details>

**One line to remember:** a slot with no page for this URL shows `default.js` after a refresh.

---
← [not-found.js](06-not-found-js.md) | [Section overview](README.md) · [Quick view](notes.md) | [route.js](08-route-js.md) →
