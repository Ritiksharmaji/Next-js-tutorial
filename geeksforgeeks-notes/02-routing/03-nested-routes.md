# Nested Routes
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

A **nested route** is a URL with more than one part, such as `/school/teachers`.

> **The rule:** a folder **inside** a folder adds one more part to the URL.

## A small example

```
src/app/school/
├─ page.js              /school
├─ layout.js            the frame around both pages
└─ teachers/
   └─ page.js           /school/teachers
```

```js
// src/app/school/page.js
export default function SchoolPage() {
  return <p>Welcome to our school</p>;
}
```

```js
// src/app/school/teachers/page.js
export default function TeachersPage() {
  return <p>Meera teaches maths</p>;
}
```

| URL | You see |
|---|---|
| `/school` | Welcome to our school |
| `/school/teachers` | Meera teaches maths |

The two pages are **separate**. `/school/teachers` does **not** show the text of `/school`.

## Sharing something: a nested layout
To show the same menu on both, add a `layout.js` in the `school` folder:

```js
// src/app/school/layout.js
import Link from "next/link";

export default function SchoolLayout({ children }) {
  return (
    <section>
      <h1>Green School</h1>
      <Link href="/school">Home</Link> | <Link href="/school/teachers">Teachers</Link>
      {children}
    </section>
  );
}
```

`children` is the page of the current URL. The layouts go inside each other like boxes:

```
┌ app/layout.js (whole site) ───────────┐
│ ┌ app/school/layout.js ─────────────┐ │
│ │  Green School   Home | Teachers   │ │
│ │ ┌ school/teachers/page.js ──────┐ │ │
│ │ │  Meera teaches maths          │ │ │
│ │ └───────────────────────────────┘ │ │
│ └───────────────────────────────────┘ │
└───────────────────────────────────────┘
```

When you click from one school page to the other, only the inner box changes.

## Does a parent folder need a page?

| Folders | `/office` | `/office/team` |
|---|---|---|
| `office/page.js` and `office/team/page.js` | Opens | Opens |
| Only `office/team/page.js` | **404** | Opens |

So a folder can be **only a piece of the URL**:

```js
// src/app/office/team/page.js
export default function TeamPage() {
  return <p>Our team</p>;
}
```

`/office/team` works, and `/office` is a 404. That is fine if you do not need that page. But users sometimes cut the end off a URL, so a small page there is kind.

## Ways to nest

| Type | Folder | URL |
|---|---|---|
| Static in static | `school/teachers` | `/school/teachers` |
| Dynamic in static | `school/[class]` | `/school/5` |
| Static in dynamic | `school/[class]/exams` | `/school/5/exams` |
| Dynamic in dynamic | `school/[class]/[student]` | `/school/5/asha` |
| With a group | `school/(help)/fees` | `/school/fees` |

**Example with two values:**

```js
// src/app/school/[class]/[student]/page.js
import { Suspense } from "react";

async function Student({ params }) {
  const values = await params;
  return <p>{values.student} is in class {values.class}</p>;
}

export default function StudentPage({ params }) {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Student params={params} />
    </Suspense>
  );
}
```

`/school/5/asha` shows **asha is in class 5**. The page gets **both** values, its own and the parent's.

Here we write `values.class`, not `const { class } = ...`, because `class` is a reserved word in JavaScript. A name like `[grade]` is easier.

## Groups: a different frame, the same URL level
You want a menu on the "help" pages, but not on `/school`. Put them in a group with its own layout:

```js
// src/app/school/(help)/layout.js
export default function HelpLayout({ children }) {
  return (
    <div>
      <p>Office hours: 9 to 4</p>
      {children}
    </div>
  );
}
```

```js
// src/app/school/(help)/fees/page.js
export default function FeesPage() {
  return <p>Fees are due in June</p>;
}
```

| URL | "Office hours" shown? |
|---|---|
| `/school/fees` | **Yes**, it is in the group |
| `/school/teachers` | No |

## When to nest
- The URL has a natural order: `/school/5/asha` goes from big to small.
- Some pages share a menu or a frame.
- **Not too deep.** `/a/b/c/d/e/f` is hard to read, for users and for you. Two or three levels are usually enough.

## Older way

| Pages Router | App Router |
|---|---|
| `pages/school/index.js` | `app/school/page.js` |
| `pages/school/teachers.js` | `app/school/teachers/page.js` |
| Shared frame: extra code (`getLayout`) in every page | One `layout.js` in the folder |

In React Router, nested routes used `<Outlet />`. In Next.js that place is `{children}`.

## Common mistakes
- Expecting the parent **page** to stay on the screen. Only the parent **layout** stays.
- Forgetting `{children}` in the layout. Then the page is not shown.
- Writing `<html>` and `<body>` again in a nested layout. They belong only in the root layout.
- `href="teachers"` without the first `/`. Write the full path, `/school/teachers`.

## Quick practice
1. Which file makes `/shop/cart/address`?
2. Only `blog/drafts/page.js` exists. Does `/blog` open?
3. Where do you put a menu for all `/school/...` pages?

<details><summary>Answers</summary>

1. `src/app/shop/cart/address/page.js`.
2. No, it gives 404. `blog` has no `page.js`.
3. In `src/app/school/layout.js`.

</details>

**One line to remember:** folders inside folders make longer URLs; layouts stay, pages change.

---
← [Pages](02-pages.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dynamic Route Segments](04-dynamic-route-segments.md) →
