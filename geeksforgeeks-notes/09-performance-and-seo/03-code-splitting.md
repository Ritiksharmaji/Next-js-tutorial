# Code Splitting
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

**Code splitting** means cutting the JavaScript of your site into small files, so a visitor downloads only the files the open page needs.

> **The rule:** every route gets its own JavaScript, and Server Components send none.

Next.js does this **by itself**. There is nothing to switch on. This page shows what it does for you. To delay code *inside* one page, see [Lazy Loading](04-lazy-loading.md).

## A small example
Two pages, each with its own Client Component:

```js
// src/components/Calculator.js
"use client";
import { useState } from "react";

export default function Calculator() {
  const [n, setN] = useState(1);
  return (
    <button onClick={() => setN(n * 2)}>CALCULATOR-CODE: {n}</button>
  );
}
```

```js
// src/components/NoteBox.js
"use client";
import { useState } from "react";

export default function NoteBox() {
  const [text, setText] = useState("");
  return (
    <label>
      NOTEBOX-CODE
      <input value={text} onChange={(e) => setText(e.target.value)} />
    </label>
  );
}
```

```js
// src/app/calculator/page.js
import Calculator from "@/components/Calculator";

export default function Page() {
  return <Calculator />;
}
```

```js
// src/app/notes/page.js
import NoteBox from "@/components/NoteBox";

export default function Page() {
  return <NoteBox />;
}
```

And one page with no Client Component at all:

```js
// src/app/about/page.js
const team = ["Asha", "Ravi", "Neha"];

export default function Page() {
  const names = team.map((name) => name.toUpperCase()).join(", ");
  return <p>SERVER-ONLY-CODE: {names}</p>;
}
```

I built this app and looked inside every JavaScript file that each page loads:

| Page | Has CALCULATOR-CODE? | Has NOTEBOX-CODE? | Has SERVER-ONLY-CODE? | Its own file |
|---|---|---|---|---|
| `/calculator` | Yes | No | No | 307 bytes |
| `/notes` | No | Yes | No | 340 bytes |
| `/about` | No | No | No | None |

All three also load the same 6 shared files (React and the Next.js router).


- `/calculator` does not download the notes code, and `/notes` does not download the calculator code.
- `/about` ran on the server. The browser got the finished text `ASHA, RAVI, NEHA`, but not the code that made it.

## What is split, and how

| Part of the app | Split? | What the browser downloads |
|---|---|---|
| Two different routes | Yes | Only the code of the open route |
| Server Component | Not sent at all | Its HTML result, no JavaScript |
| Client Component | Yes, by route | Its code, on the routes that use it |
| `layout.js` with Client Components | Shared | Its code, on every page inside the layout |
| React and the Next.js router | Shared | One set of files, used by all pages and kept in the browser cache |
| `import()` and `next/dynamic` | Yes, inside a route | A separate file, when it is needed |
| CSS Modules | Yes, by route | The styles of the open route |

## What happens when you click a link
1. You open `/calculator`. The browser gets the shared files and the calculator code.
2. A `<Link href="/notes">` appears on the screen. In production, Next.js starts to load what that page needs in the background.
3. You click. React and the router are already there, so only the small new part is used.

This is why the second page of a Next.js site opens faster than the first.

## The `"use client"` border decides the size
A file with `"use client"` pulls **everything it imports** into the browser code. So put the line low, on the small part that needs clicks.

| Where is `"use client"`? | Code sent to the browser |
|---|---|
| On the whole page | The page, its text, and every import |
| Only on `LikeButton.js` | Just the button |

**Too high** (works, but sends too much. Not run here):

```js no-run
// src/app/article/page.js
"use client";
import { useState } from "react";

export default function Page() {
  const [likes, setLikes] = useState(0);
  return (
    <article>
      <h1>Tea in ten steps</h1>
      <p>A very long text...</p>
      <button onClick={() => setLikes(likes + 1)}>Like {likes}</button>
    </article>
  );
}
```

**Better:** the page stays on the server, and only the button is a Client Component.

```js
// src/components/LikeButton.js
"use client";
import { useState } from "react";

export default function LikeButton() {
  const [likes, setLikes] = useState(0);
  return <button onClick={() => setLikes(likes + 1)}>Like {likes}</button>;
}
```

```js
// src/app/article/page.js
import LikeButton from "@/components/LikeButton";

export default function Page() {
  return (
    <article>
      <h1>Tea in ten steps</h1>
      <p>A very long text...</p>
      <LikeButton />
    </article>
  );
}
```

## See it yourself
1. Run `npm run build`, then `npm start`.
2. Open DevTools → **Network** → **JS**.
3. Open `/calculator` and look at the files. Then open `/notes` in a new tab and compare.

Use the built app. `next dev` sends extra code for debugging, so its numbers are not real.

## Older way
- In plain React with one bundle, you split routes by hand with `React.lazy`. In Next.js you don't need that for pages.
- Next 15 and before printed *Size* and *First Load JS* for each route after `next build`. Version 16 does not print them. To see sizes, use the analyzer in [Bundle Optimization](06-bundle-optimization.md).
- In the Pages Router (`pages/` folder) every page is also split by itself, but the code of the page component always goes to the browser. Server Components are the big change.

## Common mistakes
- Adding `next/dynamic` to every page "to split it". Pages are already split.
- Importing a big library in the root layout. Then **every** page pays for it.
- Putting `"use client"` at the top of a page for one small button.
- Hiding a secret in a Client Component. Its code is sent to the browser, so anyone can read it.

## Quick practice
1. `/shop` uses a chart component and `/help` does not. Does a visitor of `/help` download the chart code?
2. A Server Component imports a 200 KB library to format dates. How much of it goes to the browser?
3. You import a chat widget in `src/app/layout.js`. Which pages load it?

<details><summary>Answers</summary>

1. No. Each route has its own code.
2. Nothing. Only the finished text is sent.
3. All pages, because the root layout wraps them all.

</details>

**One line to remember:** Next.js splits by route for you; your job is to keep `"use client"` small.

---
← [Image Optimization Best Practices](02-image-optimization-best-practices.md) | [Section overview](README.md) · [Quick view](notes.md) | [Lazy Loading](04-lazy-loading.md) →
