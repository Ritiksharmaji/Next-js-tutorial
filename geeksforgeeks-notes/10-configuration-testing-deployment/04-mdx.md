# MDX
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**Markdown** is simple text with marks, such as `# Title` and `**bold**`. **MDX** is Markdown where you can also use React components.

> **The rule:** three things are needed: the `@next/mdx` package, `mdx` in `pageExtensions`, and an `mdx-components.js` file.

## A first MDX page

**1. Install**

```bash
npm install @next/mdx @mdx-js/loader @mdx-js/react remark-gfm
```

**2. Tell Next.js that `.mdx` files can be pages**

```js
// next.config.mjs
import createMDX from "@next/mdx";

const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  pageExtensions: ["js", "jsx", "mdx"],
};

const withMDX = createMDX({
  options: {
    remarkPlugins: ["remark-gfm"], // tables, ~~strike~~, task lists
  },
});

export default withMDX(nextConfig);
```

**3. Add `mdx-components.js`** next to `app` (inside `src` if you use it). It can be almost empty, but it must exist:

```js
// src/mdx-components.js
const components = {
  h1: ({ children }) => <h1 style={{ color: "teal" }}>{children}</h1>,
};

export function useMDXComponents() {
  return components;
}
```

**4. Write a component and a page**

```js
// src/components/Counter.js
"use client";
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Clicked {count}</button>;
}
```

```mdx
{/* src/app/guide/page.mdx */}
import Counter from "@/components/Counter";

export const metadata = { title: "My guide" };

# My guide

This is **bold**, and 2 + 3 = {2 + 3}.

<Counter />

| Tool | Use |
|---|---|
| Next.js | websites |
```

Open `/guide`. You see a teal title, "This is **bold**, and 2 + 3 = 5.", a working button and a table. The browser tab says **My guide**.

Restart the dev server after you change `next.config.mjs`.

## What you can write in MDX

| You write | You get | Works? |
|---|---|---|
| `# Title`, `**bold**`, lists, links | Normal HTML tags | Yes |
| `<Counter />` | The React component | Yes, after an `import` |
| `{2 + 3}` | `5` | Yes |
| `export const metadata = {...}` | Page title and description | Yes, in a `page.mdx` |
| A table with `\|` | A `<table>` | Only with the `remark-gfm` plugin |
| `title: Hello` between `---` lines (**frontmatter**) | | **No**, not by default. Use `export const` |

Without `remark-gfm`, my table came out as plain text: `| Tool | Use | |---|---| ...`.

## Three ways to use an MDX file

**1. As a page:** `src/app/guide/page.mdx`, as above.

**2. As a component:** keep the text elsewhere and import it.

```mdx
{/* src/content/hello.mdx */}
export const info = { title: "Hello", date: "2026-01-10" };

# Hello

My first post.
```

```mdx
{/* src/content/second.mdx */}
export const info = { title: "Second", date: "2026-02-15" };

# Second

Another post.
```

```js
// src/app/hello/page.js
import Hello, { info } from "@/content/hello.mdx";

export default function HelloPage() {
  return (
    <article>
      <p>{info.date}</p>
      <Hello />
    </article>
  );
}
```

**3. A small blog:** one dynamic route loads the right file.

```js
// src/app/blog/[slug]/page.js
import { notFound } from "next/navigation";

const slugs = ["hello", "second"];

export function generateStaticParams() {
  return slugs.map((slug) => ({ slug }));
}

export default async function BlogPost({ params }) {
  const { slug } = await params;
  if (!slugs.includes(slug)) notFound();

  const { default: Post } = await import(`@/content/${slug}.mdx`);
  return <Post />;
}
```

The build makes `/blog/hello` and `/blog/second`. Keep the list check: only known names should reach `import()`.

## Change how tags look

| Where | Changes |
|---|---|
| `mdx-components.js` | Every MDX file in the app |
| `<Hello components={{ h1: MyTitle }} />` | Only this one use |
| A `layout.js` around the pages | The frame around the text (width, menu) |

## When to use it

| Case | MDX? | Why |
|---|---|---|
| Docs, notes, a developer blog | Yes | Text lives in Git, with live examples inside |
| Editors who do not use Git | No | Use a CMS (a website for editing content) |
| Text written by visitors | **No** | MDX is code. It would run on your server |

## Older way
- With **webpack**, plugins were passed as imported functions: `remarkPlugins: [remarkGfm]`. **Turbopack**, the default in Next 16, needs the plugin **name as text**: `"remark-gfm"`.
- To use plain `.md` files too, add `"md"` to `pageExtensions` **and** `extension: /\.(md|mdx)$/` to `createMDX`. I tried it without the second part, and the build crashed.

## Common mistakes
- No `mdx-components.js`. My build then failed with `createContext is not a function`, which does not name the real cause.
- Forgetting `mdx` in `pageExtensions`, so the page is a 404.
- Writing `<br>` or `<img ...>` without closing it. MDX follows JSX rules: `<br />`.

## Quick practice
1. Which file must exist even if you change no styles?
2. Your table shows as text with `|` marks. What is missing?
3. How do you set the page title in `page.mdx`?

<details><summary>Answers</summary>

1. `mdx-components.js`, next to `app`.
2. The `remark-gfm` plugin.
3. `export const metadata = { title: "..." }` in the MDX file.

</details>

**One line to remember:** MDX is Markdown plus React components, and it needs the plugin, the page extension and `mdx-components.js`.

---
← [src Directory](03-src-directory.md) | [Section overview](README.md) · [Quick view](notes.md) | [Draft Mode](05-draft-mode.md) →
