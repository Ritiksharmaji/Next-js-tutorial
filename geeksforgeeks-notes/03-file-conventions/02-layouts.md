# Layouts (layout.js)
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

A **layout** is the part of the screen that stays the same while the page inside it changes.

> **The rule:** `layout.js` wraps every page in its folder and in all folders below it. The page arrives as `children`.

Everyday example: a photo frame. You change the photo, and the frame stays.

## Example: a root layout and one more

```js
// src/app/layout.js
export const metadata = {
  title: "Tea Shop",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <header>Tea Shop</header>
        {children}
      </body>
    </html>
  );
}
```

```js
// src/app/account/layout.js
import Link from "next/link";
import Notepad from "./notepad";

export default function AccountLayout({ children }) {
  return (
    <section>
      <nav>
        <Link href="/account">Profile</Link> <Link href="/account/orders">Orders</Link>
      </nav>
      <Notepad />
      {children}
    </section>
  );
}
```

```js
// src/app/account/notepad.js
"use client";
import { useState } from "react";

export default function Notepad() {
  const [text, setText] = useState("");
  return <input placeholder="Quick note" value={text} onChange={(e) => setText(e.target.value)} />;
}
```

```js
// src/app/account/page.js
export default function ProfilePage() {
  return <h1>Profile</h1>;
}
```

```js
// src/app/account/orders/page.js
export default function OrdersPage() {
  return <h1>Orders</h1>;
}
```

Open `/account`, type something in the note, and click **Orders**. The heading changes. **Your text is still there**, because the layout was not made again.

Which layouts are used?

| URL | Root layout | Account layout | Page |
|---|---|---|---|
| `/` | Yes | No | `app/page.js` |
| `/account` | Yes | Yes | `account/page.js` |
| `/account/orders` | Yes | Yes | `account/orders/page.js` |

```
RootLayout
└── AccountLayout
    └── OrdersPage
```

## The root layout is special

| Rule | Why |
|---|---|
| It must exist | Every page needs one |
| It must have `<html>` and `<body>` | No other file writes them |
| No `<title>` or `<meta>` by hand | Use `export const metadata`. Next.js fills the `<head>` |

A layout in a lower folder must **not** have `<html>` again.

## What a layout gets, and what it does not

| Thing | In a layout? | Why / what to do |
|---|---|---|
| `children` | Yes | The page, or the next layout |
| `params` | Yes, a promise | Values of `[folders]` down to this layout |
| Slots (`@team`) | Yes | As props with the same name. See [default.js](07-default-js.md) |
| `searchParams` | **No** | The layout is not made again, so the value would be old. Read it in the page |
| Current path | **No** | Same reason. Use `usePathname()` in a Client Component |
| Data from the page | **No** | Read it again in the layout. The same `fetch` is joined |

### `params` in a layout
```js
// src/app/team/[name]/layout.js
import { Suspense } from "react";

async function TeamTitle({ params }) {
  const { name } = await params;
  return <h2>Team {name}</h2>;
}

export default function TeamLayout({ children, params }) {
  return (
    <section>
      <Suspense fallback={<h2>Team ...</h2>}>
        <TeamTitle params={params} />
      </Suspense>
      {children}
    </section>
  );
}
```

```js
// src/app/team/[name]/page.js
export default function TeamPage() {
  return <p>Members will be here.</p>;
}
```

`/team/red` shows "Team red". The layout does not `await` by itself. The small part inside `<Suspense>` waits, so the rest of the frame can be sent at once.

### Cookies or slow data in a layout
Do the same: put the waiting part in its own component inside `<Suspense>`. If the layout itself waits, the build fails. A `loading.js` in the same folder does **not** help, because it is inside the layout.

## Title for each page
A layout can give a pattern for all titles below it:

```js
// src/app/team/layout.js
export const metadata = {
  title: { template: "%s | Teams", default: "Teams" },
};

export default function TeamsLayout({ children }) {
  return children;
}
```

If a page below sets `title: "Red"`, the tab shows `Red | Teams`.

## Different frames without changing the URL
Put pages in **groups**. The brackets are not in the URL.

```
src/app/
├── layout.js
├── (site)/
│   ├── layout.js        menu and footer
│   └── about/page.js    -> /about
└── (auth)/
    ├── layout.js        only a small box
    └── login/page.js    -> /login
```

You can also remove `src/app/layout.js` and give each group its own root layout with `<html>` and `<body>`. Then a click from one group to the other loads the **full page** again.

## Layout or template?
A layout keeps its state when you move between pages. A [template](04-template-js.md) starts new. Use a layout unless you need the reset.

How to build a good header, footer and sidebar for a layout is in [Building a Layout Component](03-layout-component.md).

## Older way
- **Pages Router:** no `layout.js`. A shared frame went into `pages/_app.js`, and `<html>` into `pages/_document.js`.
- **Next 14 and before:** `params` was a plain object (`params.name`). Now write `await params`.
- **Cache Components off (Next 15 default):** a layout could `await cookies()` directly. Then every page below it was dynamic.

## Common mistakes
- Forgetting `{children}`. Then every page is empty.
- Expecting the layout to run again on each click. It does not.
- Checking the login only in a layout. Check it where the data is read, too.
- `"use client"` on the root layout for one small menu. Make only the menu a Client Component.

## Quick practice
1. Which layouts wrap `/account/orders`?
2. You need `?sort=price` in the frame. Can the layout read it?
3. A video plays in the layout. You click another link in the same section. Does it stop?

<details><summary>Answers</summary>

1. The root layout, then the account layout.
2. Not from props. Use `useSearchParams()` in a Client Component, inside `<Suspense>`.
3. No. The layout stays, so the video continues.

</details>

**One line to remember:** a layout wraps everything below it and stays while the pages change.

---
← [File Conventions Overview](01-file-conventions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Building a Layout Component](03-layout-component.md) →
