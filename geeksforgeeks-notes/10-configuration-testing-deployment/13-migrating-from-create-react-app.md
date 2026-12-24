# Migrating from Create React App
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**Create React App (CRA)** was a common way to start a React project. It is not recommended any more. **Migrating** means moving that project to Next.js.

> **The rule:** first make the old app run **unchanged** inside Next.js. Improve it page by page after that.

## What takes the place of what

| Create React App | Next.js |
|---|---|
| `react-scripts start` / `build` | `next dev` / `next build` |
| `public/index.html` | `src/app/layout.js` |
| `src/index.js` | `src/app/page.js` |
| React Router `<Route path="/about">` | The folder `src/app/about/page.js` |
| `<Link to="/about">` | `<Link href="/about">` from `next/link` |
| `REACT_APP_API_URL` | `NEXT_PUBLIC_API_URL` |
| `"proxy"` in `package.json` | `rewrites` in `next.config.mjs` |
| `"homepage"` in `package.json` | `basePath` in `next.config.mjs` |
| `<img src={logo} />` | `<img src={logo.src} />` or `<Image src={logo} />` |
| The `build` folder | The `.next` folder |

## The small CRA app
A counter that remembers its value in `localStorage`:

```js no-run
// src/index.js (old)
import React from "react";
import ReactDOM from "react-dom/client";
import "./index.css";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")).render(<App />);
```

```js no-run
// src/App.js (old)
import { useState } from "react";
import logo from "./logo.svg";

export default function App() {
  const [count, setCount] = useState(Number(localStorage.getItem("count")));

  function add() {
    localStorage.setItem("count", count + 1);
    setCount(count + 1);
  }

  return (
    <main>
      <img src={logo} alt="logo" width="60" />
      <h1>{process.env.REACT_APP_TITLE}</h1>
      <button onClick={add}>Count: {count}</button>
    </main>
  );
}
```

## Part 1: make it run

**Step 1. Change the packages**

```bash
npm uninstall react-scripts
npm install next@latest react@latest react-dom@latest
```

```json no-run
// package.json (only this part)
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

**Step 2. Make the layout.** It takes the place of `public/index.html`. The title and description go into `metadata`.

```css
/* src/index.css */
body { font-family: sans-serif; margin: 2rem; }
```

```js
// src/app/layout.js
import "../index.css";

export const metadata = {
  title: "My counter",
  description: "Moved from Create React App",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

**Step 3. Rename the variables** in `.env`: `REACT_APP_` becomes `NEXT_PUBLIC_`.

```bash
# .env
NEXT_PUBLIC_TITLE=Counter
```

**Step 4. Change `App.js`** in two places: the variable name, and `logo.src`. In Next.js an imported picture is an **object** (address, width, height), not a text.

```xml
<!-- src/logo.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="60" height="60"><circle cx="30" cy="30" r="28" fill="teal"/></svg>
```

```js
// src/App.js
import { useState } from "react";
import logo from "./logo.svg";

export default function App() {
  const [count, setCount] = useState(Number(localStorage.getItem("count")));

  function add() {
    localStorage.setItem("count", count + 1);
    setCount(count + 1);
  }

  return (
    <main>
      <img src={logo.src} alt="logo" width="60" />
      <h1>{process.env.NEXT_PUBLIC_TITLE}</h1>
      <button onClick={add}>Count: {count}</button>
    </main>
  );
}
```

**Step 5. Load the app only in the browser.** Next.js also runs Client Components on the **server** to make HTML, and there is no `localStorage` there. `ssr: false` turns that off for the old app.

```js
// src/app/client-app.js
"use client";
import dynamic from "next/dynamic";

const App = dynamic(() => import("../App"), {
  ssr: false,
  loading: () => <p>Loading...</p>,
});

export default function ClientApp() {
  return <App />;
}
```

```js
// src/app/page.js
import ClientApp from "./client-app";

export default function Page() {
  return <ClientApp />;
}
```

**Step 6. Delete the old files:** `public/index.html`, `src/index.js`, `reportWebVitals.js`, `setupTests.js`. Add `.next` to `.gitignore`.

Now `npm run dev` shows the same counter. The HTML from the server has only **Loading...**, and the counter appears in the browser, just as in CRA.

### If the app uses React Router
Then every address must reach the old app. Use a **catch-all** page in place of `src/app/page.js`:

```js no-run
// src/app/[[...slug]]/page.js
import ClientApp from "../client-app";

export function generateStaticParams() {
  return [{ slug: [""] }];
}

export default function Page() {
  return <ClientApp />;
}
```

`/`, `/about` and `/anything` now all open the old app, and React Router chooses the screen. (Built separately by me, because a project cannot have both this file and `src/app/page.js`.)

## Part 2: make it better, one page at a time
Give one route a real folder. A real folder wins over the catch-all, so old and new pages can live together.

Here the counter becomes a normal Client Component. It starts at 0 on the server and reads `localStorage` in the browser:

```js
// src/components/Counter.js
"use client";
import { useSyncExternalStore } from "react";

function subscribe(callback) {
  window.addEventListener("storage", callback);
  return () => window.removeEventListener("storage", callback);
}

export default function Counter() {
  const count = useSyncExternalStore(
    subscribe,
    () => Number(localStorage.getItem("count")), // in the browser
    () => 0, // on the server
  );

  function add() {
    localStorage.setItem("count", count + 1);
    window.dispatchEvent(new Event("storage"));
  }

  return <button onClick={add}>Count: {count}</button>;
}
```

```js
// src/app/page.js
import Image from "next/image";
import Counter from "@/components/Counter";
import logo from "../logo.svg";

export default function Page() {
  return (
    <main>
      <Image src={logo} alt="logo" />
      <h1>{process.env.NEXT_PUBLIC_TITLE}</h1>
      <Counter />
    </main>
  );
}
```

Now the title and the button are already in the server's HTML, so the page shows something at once and search engines can read it.

A good order for the rest:

| Order | Change | Why |
|---|---|---|
| 1 | React Router pages → folders | Each page loads only its own code |
| 2 | `useEffect` + `fetch` → an async Server Component | No loading flash, no API key in the browser |
| 3 | `<img>` → `<Image>` | Smaller pictures |
| 4 | `react-helmet` → `metadata` | Titles for each page |

## Which files need "use client"?

| The component uses | `"use client"`? |
|---|---|
| `useState`, `useEffect`, `onClick` | Yes |
| `window`, `localStorage` | Yes, and only in an effect or an event |
| Only props and HTML | No |

In Part 1 only `client-app.js` needs it. Everything it imports is in the browser part too.

## Older way
- Older guides put the old app into `pages/index.js` or `pages/[[...slug]].js` (Pages Router). For a new move, go to the `app` folder directly.
- Some guides start with `output: "export"` to get plain files, as CRA did. That also works, but then Server Components run only at build time: see [Static HTML Export](12-static-html-export.md).

## Common mistakes
- Rewriting everything at once. If it breaks, you do not know why.
- `<img src={logo} />` after the move: the address becomes `[object Object]`. Use `logo.src`.
- `localStorage is not defined`: the code ran on the server. Use `ssr: false`, or read it in the browser only.
- Using `ssr: false` in a **Server** Component. It is allowed only in a file with `"use client"`.
- Forgetting to rename `REACT_APP_` variables. They become `undefined` in the browser.

## Quick practice
1. Which Next.js file does the job of `public/index.html`?
2. Why does the first version use `ssr: false`?
3. `process.env.REACT_APP_KEY` is `undefined` after the move. What do you change?

<details><summary>Answers</summary>

1. `src/app/layout.js`.
2. The old app reads `localStorage` while rendering, and that exists only in the browser.
3. Rename it to `NEXT_PUBLIC_KEY`, in `.env` and in the code, and start again.

</details>

**One line to remember:** first run the old app inside Next.js, then turn it into real pages one at a time.

---
← [Static HTML Export](12-static-html-export.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
