# Getting Started with Next.js
> Part of **Basics** (GeeksforGeeks Next.js tutorial, section 1). Notes are in my own words.

This page is a **first tour**: open a new app, change it a few times, and see what each change does.

> **The rule:** edit a file, save it, look at the browser. The page updates by itself.

## Before you start
You need these basics:

| Topic | Must know? | Check yourself |
|---|---|---|
| HTML and CSS | **Yes** | Can you write a list and a link? |
| JavaScript | **Yes** | Do you know `map`, `import`, `async`/`await`? |
| React | **Yes** | Do you know components, props and `useState`? |
| Node.js | A little | Can you run `npm run dev`? |
| TypeScript | No | It is optional. These notes use JavaScript |

You also need **Node.js 20.9 or newer**. Check it with `node -v`.

## Step 1: get an app and start it

```bash
npx create-next-app@latest my-app --js --src-dir --no-tailwind
cd my-app
npm run dev
```

Open `http://localhost:3000`. The starter page says: **To get started, edit the page.js file.**

Leave the terminal open. `Ctrl + C` stops the app. Other ways to install are in [Installing Next.js](03-installation.md), and every option is explained in [create-next-app](04-create-next-app-first-application.md).

## Step 2: change the home page
Replace everything in this file and save:

```js
// src/app/page.js
export default function HomePage() {
  return (
    <main>
      <h1>Hello, I am Asha</h1>
      <p>This is my first Next.js page.</p>
    </main>
  );
}
```

You see the new heading without pressing refresh. This is **Fast Refresh**: only the changed part is swapped.

## Step 3: add a second page
Make a folder `notes` and put a `page.js` in it:

```js
// src/app/notes/page.js
export default function NotesPage() {
  return <h1>My notes</h1>;
}
```

Open `http://localhost:3000/notes`. **Folder name = URL.** You did not restart anything.

## Step 4: link the two pages

```js
// src/app/page.js
import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Hello, I am Asha</h1>
      <Link href="/notes">Read my notes</Link>
    </main>
  );
}
```

Click the link. The page changes **without a full reload**.

## Step 5: add a menu to every page
`layout.js` wraps all pages. `children` is the current page.

```js
// src/app/layout.js
import Link from "next/link";
import "./globals.css";

export const metadata = {
  title: "Asha's site",
  description: "My first Next.js app",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <nav>
          <Link href="/">Home</Link> | <Link href="/notes">Notes</Link>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

Now both `/` and `/notes` show the menu, and the browser tab says **Asha's site**.

## Step 6: add something to click
Clicks need the browser, so this file starts with `"use client"`:

```js
// src/app/notes/counter.js
"use client";
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Notes read: {count}</button>;
}
```

```js
// src/app/notes/page.js
import Counter from "./counter";

export default function NotesPage() {
  return (
    <main>
      <h1>My notes</h1>
      <Counter />
    </main>
  );
}
```

`counter.js` is in the `notes` folder, but there is **no** `/notes/counter` page. Only a file named `page.js` makes a page.

## Step 7: break it on purpose
Delete the line `"use client";` and save. An error appears on the screen. It says `useState` is only available in Client Components, and tells you to add `"use client"`. Put the line back, and the error goes away.

Read the first lines of an error. They name the file and the line.

## What you learned

| You did | Idea | Full page |
|---|---|---|
| Edited `page.js` | A page is a component | [Pages](../02-routing/02-pages.md) |
| Made the `notes` folder | Folders are URLs | [Routing](../02-routing/01-routing.md) |
| Used `Link` | Moving without a reload | [Linking Between Pages](../02-routing/07-linking-between-pages.md) |
| Edited `layout.js` | Shared UI | [Layouts](../03-file-conventions/02-layouts.md) |
| Added `"use client"` | Server and client parts | [Server Components](../04-rendering/01-server-components.md) |

**What to learn next, in order:** routing → layouts and loading files → server components → getting data → styling → deployment.

## The commands

| Command | When | What it does |
|---|---|---|
| `npm run dev` | While you write code | Starts the app and updates it on save |
| `npm run build` | Before going live | Makes the fast, final version |
| `npm start` | After `build` | Runs that final version |
| `npm run lint` | Any time | Looks for likely mistakes in the code |

## Older way
- Older guides edit `pages/index.js`. In the App Router the home page is `app/page.js`.
- Older guides put `<a>` inside `<Link>`. Now `<Link>` makes the `<a>` itself, so write only `<Link>`.
- Older guides say `next build` also runs the linter. Since Next 16 it does not. Run `npm run lint` yourself.

## Common mistakes
- Naming the file `notes.js`, not `notes/page.js`. Then `/notes` gives a 404.
- Running `npm run dev` outside the project folder.
- Running `npm start` before `npm run build`.
- Removing `<html>` or `<body>` from the root layout.

## Quick practice
1. You want `/about`. Which file do you create?
2. Which file puts a footer on all pages?
3. Does `src/app/notes/counter.js` make a URL?

<details><summary>Answers</summary>

1. `src/app/about/page.js`.
2. `src/app/layout.js`.
3. No. Only `page.js` (or `route.js`) makes a URL.

</details>

**One line to remember:** folder + `page.js` = a new URL, and saving the file is enough to see it.

---
← [Introduction to Next.js](01-next-js-introduction.md) | [Section overview](README.md) · [Quick view](notes.md) | [Installing Next.js](03-installation.md) →
