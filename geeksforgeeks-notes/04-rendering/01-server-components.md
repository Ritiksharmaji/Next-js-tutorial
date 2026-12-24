# Server Components
> Part of **Rendering** (GeeksforGeeks Next.js tutorial, section 4). Notes are in my own words.

A **Server Component** is a React component that runs **only on the server**. The browser gets its result, not its code.

> **The rule:** every component in `src/app` is a Server Component, until a file starts with `"use client"`.

- **Server Component** = can read data, files and secrets. Cannot react to clicks.
- **Client Component** = a file with `"use client"` on top. Can use state, effects and clicks.

Everyday example: a restaurant kitchen (server) cooks the plate. The table (browser) gets the plate, not the recipe.

## Example: a page with one button
The page reads the recipe on the server. Only the like button needs the browser.

```js
// src/lib/recipes.js
const recipes = [
  { id: 1, name: "Masala Dosa", minutes: 30, costNote: "margin-62-percent" },
  { id: 2, name: "Poha", minutes: 15, costNote: "margin-70-percent" },
];

export function getRecipes() {
  return recipes;
}
```

```js
// src/app/recipes/like-button.js
"use client";
import { useState } from "react";

export default function LikeButton({ name }) {
  const [likes, setLikes] = useState(0);
  return (
    <button onClick={() => setLikes(likes + 1)}>
      Like {name}: {likes}
    </button>
  );
}
```

```js
// src/app/recipes/page.js
import { getRecipes } from "@/lib/recipes";
import LikeButton from "./like-button";

export default function RecipesPage() {
  const recipes = getRecipes();
  return (
    <ul>
      {recipes.map((r) => (
        <li key={r.id}>
          {r.name} ({r.minutes} min) <LikeButton name={r.name} />
        </li>
      ))}
    </ul>
  );
}
```

Open `/recipes`. You see two recipes, each with a button that counts.

Where did the code go?

| Code | Sent to the browser? | Why |
|---|---|---|
| `page.js` | No | Server Component. Only its HTML/result is sent |
| `recipes.js` with `costNote` | No | Only the server imports it |
| `like-button.js` | **Yes** | It is a Client Component |

I searched the built browser files for `margin-62-percent` and found nothing. The secret note stayed on the server.

## Which one do I need?

| I want to... | Server | Client | Why |
|---|---|---|---|
| Read a database or a file | Yes | No | The browser cannot reach them |
| Use a secret key | Yes | No | Client code can be read by anyone |
| `async` component with `await` | Yes | No | Client Components cannot be `async` |
| `useState`, `useEffect` | No | Yes | They need a living page |
| `onClick`, `onChange` | No | Yes | Clicks happen in the browser |
| `window`, `localStorage` | No | Yes | They exist only in the browser |
| Show plain text and links | Yes | Works | Server is better: less JavaScript |

**Start with server. Add `"use client"` only to the small part that needs it.**

## Client does not mean "browser only"
A Client Component also runs once on the server, to make the first HTML. Then the browser runs it again and connects the clicks. That second step is called **hydration**.

So the first HTML of `/recipes` already contains `Like Masala Dosa: 0`. The button starts to work after hydration.

## How the two work together

### 1. Server gives data to client: props
`<LikeButton name={r.name} />` sends `name` to the browser. Send only what is needed. **Every prop is visible in the browser**, so never pass `costNote`.

Props must be plain data:

| Prop | Allowed? | Why |
|---|---|---|
| Text, number, array, plain object | Yes | Can be turned into text and sent |
| `Date`, a promise | Yes | React knows how to send them |
| A normal function | **No** | A function cannot be sent to the browser |
| A Server Action (`"use server"`) | Yes | Only a reference is sent |

### 2. Server inside client: `children`
A client file cannot import a Server Component and keep it on the server. But it can **receive** one as `children`.

```js
// src/app/recipes/toggle.js
"use client";
import { useState } from "react";

export default function Toggle({ children }) {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button onClick={() => setOpen(!open)}>{open ? "Hide" : "Show"}</button>
      {open && children}
    </div>
  );
}
```

```js
// src/app/recipes/tips/page.js
import { getRecipes } from "@/lib/recipes";
import Toggle from "../toggle";

function Tips() {
  return <p>We have {getRecipes().length} recipes to try.</p>;
}

export default function TipsPage() {
  return (
    <Toggle>
      <Tips />
    </Toggle>
  );
}
```

`Toggle` runs in the browser. `Tips` still runs only on the server.

## `"use client"` marks a border
You write it once, at the top of the first client file. Every file that this file **imports** also becomes client code. So put it low in the tree, on the button and not on the page.

## What happens when you mix them up
This is wrong (not built):

```js no-run
// src/app/bad/page.js
import { useState } from "react";

export default function BadPage() {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n + 1)}>{n}</button>;
}
```

`next build` stops with this message (shortened):

```
You're importing a module that depends on `useState` into a React Server
Component module. This API is only available in Client Components.
```

**Fix:** move the button to its own file with `"use client"`.

If you forget it and only use `onClick`, the message is `Event handlers cannot be passed to Client Component props.` The fix is the same.

## Keep server code out of the browser
Add `import "server-only";` at the top of a file with secrets. If a client file imports it by mistake, the build fails. Next.js handles this import itself, so installing the package is optional.

```js
// src/lib/prices.js
import "server-only";

export function getCostPrice(id) {
  return id * 40;
}
```

## Older way
- **Pages Router** (`src/pages`): there were no Server Components. The code of every page component went to the browser. Server work was done in `getServerSideProps` or `getStaticProps`.
- **Now:** read the data right inside the component in `src/app`.

## Common mistakes
- Putting `"use client"` on the whole page for one button.
- Thinking a Client Component is never run on the server. Its first HTML is made there.
- Using `window` directly while rendering a Client Component. Use it in `useEffect` or in a click.
- Passing a full database row as a prop. All of it reaches the browser.

## Quick practice
1. A page shows 50 products and one search box that filters while typing. Which part is a Client Component?
2. Can a Server Component use `useEffect`?
3. You pass `onDelete={() => ...}` from a page to a client button. What happens?

<details><summary>Answers</summary>

1. The search box and the list it filters. The heading, footer and the data reading stay on the server.
2. No. Effects run only in the browser.
3. An error: a normal function cannot be sent to the browser. Define it inside the client file, or use a Server Action.

</details>

**One line to remember:** server by default, `"use client"` only where there is a click or state.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Static Site Generation (SSG)](02-static-site-generation.md) →
