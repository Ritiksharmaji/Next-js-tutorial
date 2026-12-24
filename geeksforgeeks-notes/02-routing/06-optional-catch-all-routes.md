# Optional Catch-all Routes
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

An **optional catch-all route** is a catch-all that also matches the URL with **nothing after it**.

> **The rule:** **double** brackets, `[[...slug]]`, match **zero or more** parts. With zero parts the value is **`undefined`**.

First read [Catch-all Routes](05-catch-all-routes.md). This page is about the one difference.

## A small example
A recipe site with filters in the path:

```js
// src/app/recipes/[[...filter]]/page.js
import { Suspense } from "react";

async function Heading({ params }) {
  const { filter = [] } = await params;
  if (filter.length === 0) return <h1>All recipes</h1>;
  return <h1>Recipes: {filter.join(" + ")}</h1>;
}

export default function RecipesPage({ params }) {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Heading params={params} />
    </Suspense>
  );
}
```

| URL | `filter` in `params` | You see |
|---|---|---|
| `/recipes` | `undefined` | All recipes |
| `/recipes/veg` | `["veg"]` | Recipes: veg |
| `/recipes/veg/quick` | `["veg", "quick"]` | Recipes: veg + quick |

**`filter = []`** is the important part. It gives an empty array when there is no value. Without it, `filter.length` breaks on `/recipes`.

## One bracket or two?

| Question | `[...slug]` | `[[...slug]]` |
|---|---|---|
| Matches `/recipes`? | **No**, 404 | **Yes** |
| Matches `/recipes/veg`? | Yes | Yes |
| Matches `/recipes/veg/quick`? | Yes | Yes |
| Value for `/recipes` | no page | `undefined` |
| Can `recipes/page.js` exist too? | **Yes** | **No**, the build stops |

The last row in practice:

```
src/app/recipes/page.js               both want /recipes
src/app/recipes/[[...filter]]/page.js
```

```
Error: You cannot define a route with the same specificity as an optional catch-all route
("/recipes" and "/recipes/[[...filter]]").
```

Remove one of the two files.

## The same result in two ways

| Way | Files | Choose it when |
|---|---|---|
| **A** | `recipes/page.js` + `recipes/[...filter]/page.js` | The first page looks **different** |
| **B** | `recipes/[[...filter]]/page.js` | All of them look **the same** |

Example: a shop's start page with big pictures, and simple category lists → way A. A documentation site where every page has the same shape → way B.

## With `generateStaticParams`
To make pages during the build, use an **empty array** for the parent URL:

```js
// src/app/manual/[[...slug]]/page.js
import { notFound } from "next/navigation";

const pages = {
  "": "Manual: start here",
  "battery": "Charging the battery",
  "battery/safety": "Battery safety",
};

export function generateStaticParams() {
  return [
    { slug: [] },                     // /manual
    { slug: ["battery"] },            // /manual/battery
    { slug: ["battery", "safety"] },  // /manual/battery/safety
  ];
}

export default async function ManualPage({ params }) {
  const { slug = [] } = await params;
  const title = pages[slug.join("/")];
  if (!title) notFound();
  return <h1>{title}</h1>;
}
```

| URL | Key used | You see |
|---|---|---|
| `/manual` | `""` | Manual: start here |
| `/manual/battery` | `"battery"` | Charging the battery |
| `/manual/battery/safety` | `"battery/safety"` | Battery safety |

An empty array joined gives `""`, so the start page needs no special `if`.

## When to use it

| Case | Good? | Why |
|---|---|---|
| Docs or help centre | **Yes** | The start page and the inner pages share one design |
| Filters in the path | **Yes** | No filter = show all |
| Moving an old React app with its own router | **Yes** | One file can take every URL of the old app |
| Search filters with many choices | Not the best | `?type=veg&time=20` is easier. See [Pages](02-pages.md) |
| Product page `/product/5` | **No** | Use `[id]` |

## Older way
The Pages Router has the same idea: `pages/recipes/[[...filter]].js`. There `useRouter().query` was an empty object `{}` for `/recipes`. In the App Router you `await params`.

## Common mistakes
- No default value: `const { filter } = await params` and then `filter.join()`. It fails on `/recipes`.
- Testing only the deep URLs. Always open the parent URL too.
- Keeping an old `page.js` next to the `[[...filter]]` folder.
- `[[filter]]` without dots. The dots are needed.

## Quick practice
For `src/app/help/[[...topic]]/page.js`:

1. What is `topic` for `/help`?
2. What is `topic` for `/help/login/password`?
3. Can you also have `src/app/help/page.js`?

<details><summary>Answers</summary>

1. `undefined`. Use a default: `const { topic = [] } = await params`.
2. `["login", "password"]`.
3. No. Both would answer `/help`, and the build stops.

</details>

**One line to remember:** `[...x]` needs one part or more; `[[...x]]` is happy with none.

---
← [Catch-all Routes](05-catch-all-routes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Linking Between Pages](07-linking-between-pages.md) →
