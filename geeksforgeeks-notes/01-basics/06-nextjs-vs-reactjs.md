# Next.js vs React
> Part of **Basics** (GeeksforGeeks Next.js tutorial, section 1). Notes are in my own words.

**React** is a **library** for drawing UI. **Next.js** is a **framework** that uses React and adds the rest of the website.

> **The rule:** React answers "how does this part look?". Next.js also answers "which page is this, where does it run, and how does it reach the user?".

A **library** is a tool you call. A **framework** gives you a structure, and you fill it in.

## The same page in both
**Plain React.** The browser gets an almost empty page, then JavaScript asks for the data. (Not run here: it needs a React-only project.)

```js no-run
// src/Products.jsx
import { useEffect, useState } from "react";

export default function Products() {
  const [items, setItems] = useState(null);

  useEffect(() => {
    fetch("/api/products")
      .then((res) => res.json())
      .then(setItems);
  }, []);

  if (!items) return <p>Loading...</p>;
  return <ul>{items.map((p) => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

**Next.js.** The server reads the data and sends the finished list:

```js
// src/lib/products.js
const rows = [
  { id: 1, name: "Pen" },
  { id: 2, name: "Notebook" },
];

export async function getProducts() {
  return rows; // later: read from a database
}
```

```js
// src/app/products/page.js
import { getProducts } from "@/lib/products";

export default async function ProductsPage() {
  const items = await getProducts();
  return (
    <ul>
      {items.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

No `useState`, no `useEffect`, no loading step in this case. And the URL `/products` works without a router.

## What arrives first in the browser
Use **View Page Source** in the browser to see the first HTML.

| | Plain React app | Next.js page above |
|---|---|---|
| First HTML | `<div id="root"></div>` | `<ul><li>Pen</li><li>Notebook</li></ul>` |
| User sees the list | After JavaScript loads and runs | As soon as the HTML arrives |
| JavaScript turned off | Empty page | The list is still there |

Plain React with this empty first page is called **CSR** (client-side rendering). Making the HTML on the server is **SSR**, or **prerendering** if it is done at build time.

## Point by point

| Point | React | Next.js |
|---|---|---|
| What it is | UI library | Framework built on React |
| Pages and URLs | Add a router, such as React Router | Built in: folders |
| Where the HTML is made | Usually in the browser | On the server or at build time, by default |
| Getting data | Usually `fetch` in the browser | `await` in a Server Component |
| Backend | A separate project | `route.js` and Server Actions in the same project |
| Search engines | Extra work | HTML is ready |
| Images, fonts, scripts | Your own work | `next/image`, `next/font`, `next/script` |
| Build tool | You choose, for example Vite | Turbopack, already set up |
| Hosting | Any static file host | A Node.js server, or static files for simple sites |
| Freedom | More choices, more setup | Fewer choices, less setup |

## What stays the same
Most of your React knowledge moves over without change:

| You know | In Next.js |
|---|---|
| Components, props, JSX | Same |
| `map` and `key` | Same |
| `useState`, `useEffect`, `onClick` | Same, but the file needs `"use client"` |
| `<a href>` or React Router's `<Link to>` | `<Link href>` from `next/link` |

Example: a React counter needs just one more line, the first one.

```js
// src/app/counter/page.js
"use client";
import { useState } from "react";

export default function CounterPage() {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n + 1)}>Clicked {n} times</button>;
}
```

## Which one to choose?

| Project | Choose | Why |
|---|---|---|
| Blog, news, shop | **Next.js** | Fast first view, search engines |
| Company site with a contact form | **Next.js** | Pages and backend together |
| Internal dashboard behind a login | **Either** | Search engines do not matter |
| Your backend is ready (Java, Python) | **Either** | Next.js can call it from the server |
| A widget inside an old website | **React** | No pages are needed |
| Mobile app | **React Native** | Next.js makes websites |

## Older way
The old comparison said: "React is client-side, Next.js is server-side." That is too simple today.

- React itself now has **Server Components**. They need a framework to run them, and Next.js is one.
- In older Next.js you chose per page with `getServerSideProps` or `getStaticProps`. In the App Router you `await` the data inside the component.
- `create-react-app` is retired. For React without a framework, people now start with a tool such as Vite.

## Common mistakes
- Asking "React **or** Next.js?" as if they were rivals. Next.js **contains** React.
- Copying a React component with `useState` and forgetting `"use client"`.
- Fetching in `useEffect` out of habit, when the server can do it.
- Thinking a Client Component is never drawn on the server. Its first HTML is also made there. It then becomes clickable in the browser.
- Saying "Next.js is always faster". A bad Next.js app can be slow too.

## Quick practice
1. Is Next.js a library or a framework?
2. Which one gives you routing without another package?
3. A React component uses `onClick`. What do you change to use it in the `app` folder?

<details><summary>Answers</summary>

1. A framework. React is the library inside it.
2. Next.js: folders in `app`.
3. Add `"use client"` as the first line of its file.

</details>

## Why React only builds components, and Next.js does the rest
React has **one job**: build components and update the screen. It leaves the rest to you on purpose, so the same React can be used on a website, in a mobile app, or in one small part of a page.

Next.js is made only for the web. So it can choose the other parts for you.

Think of a restaurant. React is the **cook** who makes the dishes. Next.js is the **whole restaurant**: the cook, the menu, the kitchen and the waiters.

| | A website needs | Only React | With Next.js |
|---|---|---|---|
| 1 | **Pages**: each URL opens a screen | Add a library, such as React Router | Create `app/about/page.js` and `/about` works |
| 2 | **A server**: code that does not run in the browser | Build a separate backend, such as Express | Read the database in a component, or make an API with `route.js` |
| 3 | **A build**: your code becomes small, ready files | Set up a tool, such as Vite | `npm run build` is already set up |
| 4 | **Speed**: the page appears quickly | You do most of the work | Ready HTML, smaller images, only the code each page needs |
| 5 | **Shared layout**: the same menu on every page | Set it up in your router | Create `layout.js` |
| 6 | **Getting data** | `useEffect` + `fetch`, or a library | `await` it in the component |
| 7 | **Cache**: keep data and use it again | Add a library, such as TanStack Query | `"use cache"` |
| 8 | **Google and share previews** | Usually added in the browser, so some bots miss it | `metadata`, already in the HTML |
| 9 | **Images and fonts** | Resize and prepare them yourself | `<Image>` and `next/font` |
| 10 | **Loading, error and 404 screens** | Write and connect each one | `loading.js`, `error.js`, `not-found.js` |
| 11 | **Saving a form** | Build an API, then call it | A Server Action: a function that runs on the server |

React **can** have all of these. But you must choose, install and connect a tool for each one.

**Example for row 5.** This menu is on every page, and it stays when you move between pages:

```js
// src/app/layout.js
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <nav>My Shop</nav>
        {children}
      </body>
    </html>
  );
}
```

**Example for row 8.** The title is in the HTML before any JavaScript runs:

```js
// src/app/about/page.js
export const metadata = { title: "About us" };

export default function AboutPage() {
  return <h1>We sell pens and notebooks</h1>;
}
```

**In an interview, say:** "React is a library for building UI components. Next.js is a framework built on React. It adds routing, server rendering, data fetching, caching and optimization."

**One line to remember:** React is the engine; Next.js is the whole car built around it.

---
← [Folder Structure](05-folder-structure.md) | [Section overview](README.md) · [Quick view](notes.md) | [Next.js Built-in Components](07-nextjs-components.md) →
