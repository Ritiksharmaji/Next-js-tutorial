# Catch-all Routes
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

A **catch-all route** matches **one or more** parts of the URL with a single file.

> **The rule:** three dots in the brackets, `[...path]`, take **all** the parts that follow. The value is an **array**.

Normal `[id]` takes exactly one part. `[...path]` takes one, two, ten.

## A small example
A file browser, where folders can be as deep as you like:

```js
// src/app/files/[...path]/page.js
import { Suspense } from "react";

async function Location({ params }) {
  const { path } = await params;
  return (
    <div>
      <p>You are in: {path.join(" > ")}</p>
      <p>Depth: {path.length}</p>
    </div>
  );
}

export default function FilesPage({ params }) {
  return (
    <main>
      <h1>My files</h1>
      <Suspense fallback={<p>Loading...</p>}>
        <Location params={params} />
      </Suspense>
    </main>
  );
}
```

| URL | `path` | You see |
|---|---|---|
| `/files/photos` | `["photos"]` | photos, depth 1 |
| `/files/photos/goa` | `["photos", "goa"]` | photos > goa, depth 2 |
| `/files/photos/goa/2025` | `["photos", "goa", "2025"]` | photos > goa > 2025, depth 3 |
| `/files` | no match | **404** |

The last row is important: a catch-all needs **at least one** part. To match `/files` too, use an [optional catch-all](06-optional-catch-all-routes.md).

## Compare the types

| Folder | `/files` | `/files/a` | `/files/a/b` | Value for the last one |
|---|---|---|---|---|
| `files/[name]` | No | **Yes** | No | |
| `files/[...path]` | No | **Yes** | **Yes** | `["a", "b"]` |
| `files/[[...path]]` | **Yes** | **Yes** | **Yes** | `["a", "b"]` |

## Working with the array
It is a normal array of text.

| You need | Write | For `/files/photos/goa/2025` |
|---|---|---|
| The first part | `path[0]` | `"photos"` |
| The last part | `path.at(-1)` | `"2025"` |
| The parents | `path.slice(0, -1)` | `["photos", "goa"]` |
| One text for a lookup | `path.join("/")` | `"photos/goa/2025"` |

### Example: find a document by its full path
This is the most common use. The joined path is the key:

```js
// src/lib/docs.js
export const docs = {
  "start": "Welcome",
  "start/install": "How to install",
  "guide/theme/colors": "Changing colors",
};
```

```js
// src/app/docs/[...path]/page.js
import { notFound } from "next/navigation";
import { docs } from "@/lib/docs";

export function generateStaticParams() {
  return Object.keys(docs).map((key) => ({ path: key.split("/") }));
}

export default async function DocPage({ params }) {
  const { path } = await params;
  const title = docs[path.join("/")];
  if (!title) notFound();
  return <h1>{title}</h1>;
}
```

| URL | You see |
|---|---|
| `/docs/start` | Welcome |
| `/docs/guide/theme/colors` | Changing colors |
| `/docs/guide` | Not found: the key `"guide"` is not in the list |

In `generateStaticParams` the value must be an **array** too: `{ path: ["start", "install"] }`. All pages are made during the build, so no `Suspense` is needed.

### Example: breadcrumbs
**Breadcrumbs** are the small links "photos > goa > 2025" that show where you are:

```js
// src/app/files/[...path]/crumbs.js
import Link from "next/link";

export default function Crumbs({ path }) {
  return (
    <nav>
      {path.map((part, i) => (
        <span key={i}>
          {" / "}
          <Link href={"/files/" + path.slice(0, i + 1).join("/")}>{part}</Link>
        </span>
      ))}
    </nav>
  );
}
```

For `["photos", "goa"]` it makes two links: `/files/photos` and `/files/photos/goa`. To show it, put `<Crumbs path={path} />` inside `Location`.

## Who wins?
An exact folder and a `[id]` folder both win over a catch-all.

| Files | URL | Opens |
|---|---|---|
| `files/trash` and `files/[...path]` | `/files/trash` | `files/trash` |
| the same | `/files/trash/old` | `files/[...path]` |

## When to use it

| Case | Catch-all? | Why |
|---|---|---|
| Documentation with folders in folders | **Yes** | Depth is not fixed |
| Shop categories: `/c/men/shoes/sport` | **Yes** | Depth is not fixed |
| `/users/5` | **No** | Always one part, use `[id]` |
| `/users/5/orders/9` | **No** | Fixed shape, use `[id]/orders/[orderId]` |

If you know the shape, use named folders. `params.orderId` is easier to read than `path[2]`.

## Older way
The name is the same in the Pages Router: `pages/files/[...path].js`. You read it with `useRouter().query.path`. In Next 14 you wrote `params.path` without `await`.

## Common mistakes
- Treating the value as text: `path.toUpperCase()` fails, because it is an array.
- Putting a folder after it: `[...path]/edit`. A catch-all must be the **last** part, and the build stops.
- Expecting it to match the parent URL `/files`.
- Using one catch-all for the whole site. Then a typing mistake opens your page, not the 404. Call `notFound()` for unknown paths.

## Quick practice
For `src/app/shop/[...cat]/page.js`:

1. What is `cat` for `/shop/men/shoes`?
2. Does `/shop` open?
3. How do you get only `"shoes"`?

<details><summary>Answers</summary>

1. `["men", "shoes"]`.
2. No. A catch-all needs at least one part.
3. `cat.at(-1)`, or `cat[1]`.

</details>

**One line to remember:** `[...path]` = one or more parts, given to you as an array.

---
← [Dynamic Route Segments](04-dynamic-route-segments.md) | [Section overview](README.md) · [Quick view](notes.md) | [Optional Catch-all Routes](06-optional-catch-all-routes.md) →
