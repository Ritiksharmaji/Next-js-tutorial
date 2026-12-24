# Dynamic Import
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

A **dynamic import** is an `import` that runs while the app is running, not at the top of the file.

> **The rule:** use `import()` for functions and data, and `dynamic(() => import())` for components.

This page explains the tools. To decide **when** to use them, read [Lazy Loading](04-lazy-loading.md) first.

## Normal and dynamic, side by side

| | Normal import | Dynamic import |
|---|---|---|
| Looks like | `import x from "./x"` | `await import("./x")` |
| Where | Top of the file | Anywhere, for example in a click |
| Gives you | The value | A **promise** of the whole file |
| Browser code | Inside the page's files | In its own file |

## `next/dynamic`: a small example

```js
// src/components/Greeting.js
"use client";

export default function Greeting({ name }) {
  return <p>Hello, {name}!</p>;
}
```

```js
// src/components/Welcome.js
"use client";
import { useState } from "react";
import dynamic from "next/dynamic";

const Greeting = dynamic(() => import("./Greeting"), {
  loading: () => <p>Loading...</p>,
});

export default function Welcome() {
  const [show, setShow] = useState(false);
  return (
    <>
      <button onClick={() => setShow(true)}>Say hello</button>
      {show && <Greeting name="Asha" />}
    </>
  );
}
```

```js
// src/app/page.js
import Welcome from "@/components/Welcome";

export default function Home() {
  return <Welcome />;
}
```

Click the button: *Loading...* can show for a moment, then **Hello, Asha!** You use `<Greeting>` like any component and pass props as usual.

## The options

| Option | Default | Meaning |
|---|---|---|
| `loading` | nothing | What to show while the file loads |
| `ssr` | `true` | `false` = do not run it on the server, only in the browser |

### `ssr: false`, for browser-only code
Some code reads `window` as soon as it is imported. The server has no `window`, so the build fails. `ssr: false` keeps that file away from the server.

```js
// src/components/ScreenSize.js
"use client";

const startWidth = window.innerWidth; // would crash on the server

export default function ScreenSize() {
  return <p>Your window was {startWidth}px wide.</p>;
}
```

```js
// src/components/ScreenSizeLoader.js
"use client";
import dynamic from "next/dynamic";

const ScreenSize = dynamic(() => import("./ScreenSize"), {
  ssr: false,
  loading: () => <p>Measuring...</p>,
});

export default function ScreenSizeLoader() {
  return <ScreenSize />;
}
```

```js
// src/app/screen/page.js
import ScreenSizeLoader from "@/components/ScreenSizeLoader";

export default function Page() {
  return <ScreenSizeLoader />;
}
```

The HTML from the server says *Measuring...* The real text appears in the browser.

**`ssr: false` works only inside a Client Component.** This is why there is a small loader file. In a Server Component the build stops:

```js no-run
// src/app/screen/page.js   (wrong: this is a Server Component)
import dynamic from "next/dynamic";
const ScreenSize = dynamic(() => import("@/components/ScreenSize"), { ssr: false });
```

```
Error: `ssr: false` is not allowed with `next/dynamic` in Server Components.
Please move it into a Client Component.
```

If only the **component** needs the browser, but its imports are safe, React 19.3 has another way: `use(browser())` from `react-dom` inside `<Suspense>`. It skips the server but does not make a separate file.

## Named exports
`dynamic` expects a **default** export. For a named one, pick it with `.then`:

```js
// src/components/shapes.js
"use client";

export function Circle() {
  return <svg width="40" height="40"><circle cx="20" cy="20" r="18" /></svg>;
}
```

```js
// src/components/LazyCircle.js
"use client";
import dynamic from "next/dynamic";

const Circle = dynamic(() => import("./shapes").then((file) => file.Circle));

export default function LazyCircle() {
  return <Circle />;
}
```

## `import()` for functions and data

```js
// src/lib/math.js
export const add = (a, b) => a + b;
export default function multiply(a, b) {
  return a * b;
}
```

```js
// src/components/Sum.js
"use client";
import { useState } from "react";

export default function Sum() {
  const [text, setText] = useState("");

  async function run() {
    const math = await import("@/lib/math");
    setText(`${math.add(2, 3)} and ${math.default(2, 3)}`);
  }

  return <button onClick={run}>Calculate {text}</button>;
}
```

```js
// src/app/tools/page.js
import LazyCircle from "@/components/LazyCircle";
import Sum from "@/components/Sum";

export default function Page() {
  return (
    <>
      <LazyCircle />
      <Sum />
    </>
  );
}
```

After a click the button says **5 and 6**.

| You exported | You read |
|---|---|
| `export const add` | `math.add` |
| `export default` | `math.default` |

## Which one do I use?

| Need | Tool |
|---|---|
| A component, later | `next/dynamic` |
| A function, a library or JSON, later | `import()` |
| A component that must skip the server | `next/dynamic` with `ssr: false` |
| Plain React, your own `<Suspense>` | `React.lazy` (works in Next.js too, but has no `ssr` option) |

`next/dynamic` is `React.lazy` and `<Suspense>` in one package. When you give `loading` or `ssr: false`, it adds the `<Suspense>` for you.

## Three rules for the path and the place

| Code | OK? | Why |
|---|---|---|
| `dynamic(() => import("./Chart"))` at the top of the file | Yes | Next.js can see the file at build time |
| `import(userPath)` with any text in it | **No** | Next.js can't know which file to prepare |
| `dynamic(...)` inside the component function | **No** | A new component is made on each render, and its state is lost |

If you have a few choices, write each one:

```js
const charts = {
  bar: dynamic(() => import("./BarChart")),
  line: dynamic(() => import("./LineChart")),
};
```

## In a Server Component
You may call `dynamic()` in a Server Component, but it does not help much:

- a Server Component sends no JavaScript, so there is nothing to delay
- a Client Component imported this way is **not** split into a file that loads later

So put `dynamic()` in a Client Component.

## Older way
In Next 14 and before, people wrote `ssr: false` directly in `page.js`. Since Next 15 this is an error in Server Components. Move it to a small file with `"use client"`, like `ScreenSizeLoader.js`.

Very old code has `dynamic(import("./X"))` or `{ suspense: true }`. Write a function: `dynamic(() => import("./X"))`.

## Common mistakes
- Forgetting the arrow function: `dynamic(import("./X"))`.
- Using `ssr: false` for content that Google should read. It is missing from the HTML.
- Forgetting `.then((file) => file.Name)` for a named export.
- Forgetting `.default` after `await import()`.

## Quick practice
1. `Map.js` reads `window` when it is imported. How do you load it?
2. `icons.js` has `export function Star()`. Write the dynamic import.
3. Why is `dynamic(() => import(name))` a problem?

<details><summary>Answers</summary>

1. In a Client Component: `dynamic(() => import("./Map"), { ssr: false })`.
2. `dynamic(() => import("./icons").then((file) => file.Star))`
3. The path is not written out, so Next.js does not know which file to build.

</details>

**One line to remember:** `import()` brings a file later; `dynamic()` turns that file into a component.

---
← [Lazy Loading](04-lazy-loading.md) | [Section overview](README.md) · [Quick view](notes.md) | [Bundle Optimization](06-bundle-optimization.md) →
