# Introduction to Next.js
> Part of **Basics** (GeeksforGeeks Next.js tutorial, section 1). Notes are in my own words.

**Next.js** is a **framework built on top of React**. React draws the UI. Next.js adds the rest of a website: pages, a server, a build, and speed.

> **The rule:** you write React components. **Folders become URLs**, and the **server** makes the HTML.

These notes use **Next.js 16.5.3**, **React 19.3** and the **App Router** (the `app` folder).

## A small example
One file is one page. This file is the home page, `/`:

```js
// src/app/page.js
const menu = [
  { id: 1, name: "Masala chai", price: 20 },
  { id: 2, name: "Ginger chai", price: 25 },
];

export default function HomePage() {
  return (
    <main>
      <h1>Chai Corner</h1>
      <ul>
        {menu.map((item) => (
          <li key={item.id}>
            {item.name}: Rs {item.price}
          </li>
        ))}
      </ul>
    </main>
  );
}
```

**In the browser** at `/`:

```
Chai Corner
• Masala chai: Rs 20
• Ginger chai: Rs 25
```

There is no router to set up and no `index.html` to write. Next.js sends the finished HTML, so the list is already there **before** any JavaScript runs.

## What Next.js gives you

| Feature | Meaning in one line | Example |
|---|---|---|
| **File-based routing** | A folder with `page.js` is a URL | `src/app/about/page.js` → `/about` |
| **Server Components** | Components run on the server by default | read data with `await` inside the component |
| **Client Components** | Components that also run in the browser | a button with `onClick` |
| **Prerendering** | HTML is made at build time | an "About" page |
| **Streaming** | Slow parts are sent later | show "Loading..." first, then the price |
| **Backend code** | Write an API in the same project | `src/app/api/menu/route.js` |
| **Built-in components** | Ready tools for common jobs | `Link`, `Image`, `Script`, `Form` |
| **Build tool** | Turbopack is the default | nothing to set up |

### Server or client component?
This is the biggest new idea for a React learner.

| Question | Server Component | Client Component |
|---|---|---|
| Is it the default? | **Yes** | No, write `"use client"` on line 1 |
| Can it use `useState`, `onClick`? | **No** | Yes |
| Can it be `async` and read a database? | **Yes** | No |
| Is its code sent to the browser? | **No** | Yes |

A page can use both. Here the page stays on the server, and only the button goes to the browser:

```js
// src/app/like-button.js
"use client";
import { useState } from "react";

export default function LikeButton() {
  const [likes, setLikes] = useState(0);
  return <button onClick={() => setLikes(likes + 1)}>Likes: {likes}</button>;
}
```

```js
// src/app/page.js
import LikeButton from "./like-button";

export default function HomePage() {
  return (
    <main>
      <h1>Chai Corner</h1>
      <LikeButton />
    </main>
  );
}
```

You see `Likes: 0`. Each click adds one. More on this in [Server Components](../04-rendering/01-server-components.md).

### An API in the same project
A `route.js` file answers with data in place of a page:

```js
// src/app/api/menu/route.js
export function GET() {
  return Response.json([{ id: 1, name: "Masala chai", price: 20 }]);
}
```

Opening `/api/menu` shows `[{"id":1,"name":"Masala chai","price":20}]`.

## When to use Next.js

| Project | Good choice? | Why |
|---|---|---|
| Blog, shop, company site | **Yes** | Search engines and users get ready HTML |
| App with login and data | **Yes** | Pages and backend in one project |
| Learning React for the first time | Not yet | Learn components, props and state first |
| Small widget inside another site | **No** | Plain React is enough |

## Older way
Next.js has **two routers**. Many tutorials still show the old one.

| | Pages Router (older) | App Router (use this) |
|---|---|---|
| Folder | `pages/` | `app/` |
| About page | `pages/about.js` | `app/about/page.js` |
| Getting data | `getServerSideProps`, `getStaticProps` | `await` inside the component |
| Components | All of them also run in the browser | Server by default |

The Pages Router still works, but start new apps with the App Router. If a tutorial shows `getServerSideProps`, it is teaching the older way.

Another change: in new apps **Cache Components** is on (`cacheComponents: true`). It means each part of a page is either ready early or shown later behind a "loading" placeholder. Apps from Next 15 do not have it. You will meet it in [Dynamic Route Segments](../02-routing/04-dynamic-route-segments.md).

## Common mistakes
- Thinking Next.js **replaces** React. You still write React.
- Using `useState` or `onClick` without `"use client"` at the top of the file.
- Adding `"use client"` to every file. Then you lose the benefit of the server.
- Mixing old `pages/` code into an `app/` project.

## Quick practice
1. Which file makes the URL `/contact`?
2. A component needs `onClick`. What must you add?
3. A page only shows a list from a database. Server or Client Component?

<details><summary>Answers</summary>

1. `src/app/contact/page.js`.
2. `"use client"` as the first line of that component's file.
3. Server Component. It needs data, not clicks.

</details>

**One line to remember:** React draws the UI; Next.js adds the pages, the server and the build.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Getting Started with Next.js](02-getting-started.md) →
