# Bundle Optimization
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

A **bundle** is the JavaScript that the build makes from your code and your libraries. **Bundle optimization** means finding what is big and making it smaller.

> **The rule:** measure first, fix the biggest thing, then measure again.

## A small example: remove one line, save a whole library
This component turns Markdown (simple text with `#` and `**`) into HTML. It uses the library `marked` (`npm install marked`).

**Before:**

```js
// src/components/Article.js
"use client";
import { marked } from "marked";

const text = "# Green tea\n\nUse **fresh** water.";

export default function Article() {
  return <article dangerouslySetInnerHTML={{ __html: marked.parse(text) }} />;
}
```

```js
// src/app/tea/page.js
import Article from "@/components/Article";

export default function Page() {
  return <Article />;
}
```

**After:** nothing here needs the browser. There is no click and no state. So remove `"use client"`:

```js
// src/components/Article.js
import { marked } from "marked";

const text = "# Green tea\n\nUse **fresh** water.";

export default function Article() {
  return <article dangerouslySetInnerHTML={{ __html: marked.parse(text) }} />;
}
```

I measured the page's own JavaScript in the built app:

| Version | JavaScript only for `/tea` | Same with gzip |
|---|---|---|
| Before | 64.7 KB | 20.5 KB |
| After | 0 | 0 |

The page looks the same. Now the server runs `marked`, and the browser gets only the HTML.

(`dangerouslySetInnerHTML` is safe here because the text is mine. Never do this with text from users without cleaning it.)

## Step 1: measure
Next.js 16 has its own analyzer. There is nothing to install:

```bash
npx next analyze
```

It studies the app and opens a page at `http://localhost:4000`. Bigger box = bigger file.

| In the analyzer | What it tells you |
|---|---|
| Route filter | Which page has the problem |
| Client / server switch | Look at **client**: that is what visitors download |
| Click on a box | Its size, and **who imported it** |

More commands:

| Command | Use |
|---|---|
| `npx next analyze --output` | Save the report in `.next/diagnostics/analyze`, without opening a server |
| `npx next analyze --output --snapshot before` | Save it with a name, to compare later |
| `npx next analyze --port 5000` | Use another port |

`next analyze` does not make a build that you can start. You still need `next build`.

A quick check without the analyzer: `npm run build`, `npm start`, then DevTools → **Network** → **JS**.

## Step 2: find the reason, then fix it

| What you find | Fix |
|---|---|
| A library that only makes HTML (Markdown, code colours, dates) | Use it in a Server Component |
| `"use client"` on a big page | Move it down to the small part that needs it |
| A big library used after a click | Load it with `import()`. See [Lazy Loading](04-lazy-loading.md) |
| A library with hundreds of exports (icons) | `optimizePackageImports` |
| A big library for one small job | Use a smaller one, or plain JavaScript |
| A big JSON file in a Client Component | Read it on the server and pass only the needed rows |
| Two libraries for the same job | Keep one |

### Plain JavaScript instead of a library
Browsers can already do many jobs:

| Job | You may not need a library |
|---|---|
| Format a date or a price | `Intl.DateTimeFormat`, `Intl.NumberFormat` |
| Copy an object | `structuredClone(obj)` |
| Group a list | `Object.groupBy(list, fn)` |
| Make a random id | `crypto.randomUUID()` |

### Send only the rows you need
Everything you pass from a Server Component to a Client Component is sent to the browser too.

```js
// src/lib/products.js
export const products = [
  { id: 1, name: "Cup", price: 250, supplierNotes: "long private text" },
  { id: 2, name: "Bowl", price: 400, supplierNotes: "long private text" },
];
```

```js
// src/components/Search.js
"use client";
import { useState } from "react";

export default function Search({ items }) {
  const [q, setQ] = useState("");
  const found = items.filter((item) => item.name.toLowerCase().includes(q.toLowerCase()));
  return (
    <>
      <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="Search" />
      <ul>
        {found.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </>
  );
}
```

```js
// src/app/search/page.js
import Search from "@/components/Search";
import { products } from "@/lib/products";

export default function Page() {
  const items = products.map(({ id, name }) => ({ id, name })); // only two fields
  return <Search items={items} />;
}
```

`supplierNotes` and `price` never leave the server.

### Libraries with many exports
Some libraries have one main file that exports hundreds of things. This option makes Next.js load only the ones you use:

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  experimental: {
    optimizePackageImports: ["my-icon-library"],
  },
};

export default nextConfig;
```

`my-icon-library` is a placeholder. Many popular ones are already on the built-in list, so you don't add them: `lucide-react`, `date-fns`, `lodash-es`, `@mui/material`, `@mui/icons-material`, `recharts`, `react-icons/*` and more.

## What Next.js already does

| Work | Meaning |
|---|---|
| Minifying | Removes spaces and shortens names |
| Tree shaking | Drops exports that nobody imports |
| Code splitting | One set of files per route. See [Code Splitting](03-code-splitting.md) |
| Compression | `next start` sends files with gzip |

## Server bundles
Big server code does not slow the visitor's download, but it can make the server start slower. If a Node.js library breaks when it is bundled, list it in `serverExternalPackages: ["package-name"]`. Next.js then loads it from `node_modules`.

## Older way

| Older | Now |
|---|---|
| Read *First Load JS* in the `next build` output | Version 16 does not print it. Use `next analyze` |
| `@next/bundle-analyzer` with `ANALYZE=true npm run build` | Works only with webpack (`next build --webpack`). For Turbopack, the default, use `next analyze` (from 16.1) |
| `import debounce from "lodash/debounce"` to save size | Still good for `lodash`. With `lodash-es` a normal named import is fine |

On your Next 15 app, install `@next/bundle-analyzer` and use the older way.

## Common mistakes
- Fixing small things first. Look at the biggest box.
- Measuring `next dev`. Its files are much bigger.
- Making a component `"use client"` "to be safe".
- Passing whole database rows to a Client Component.
- Looking at the server view and thinking visitors download it.

## Quick practice
1. The analyzer shows a Markdown library in the **client** view of `/blog`. What do you check first?
2. You need one price format, `₹1,200`. Library or not?
3. Which command saves a report called "after"?

<details><summary>Answers</summary>

1. Whether the component that uses it really needs `"use client"`. If not, remove the line.
2. No library: `new Intl.NumberFormat("en-IN", { style: "currency", currency: "INR", maximumFractionDigits: 0 }).format(1200)`.
3. `npx next analyze --output --snapshot after`

</details>

**One line to remember:** the fastest JavaScript is the JavaScript you never send.

---
← [Dynamic Import](05-dynamic-import.md) | [Section overview](README.md) · [Quick view](notes.md) | [Caching](07-caching.md) →
