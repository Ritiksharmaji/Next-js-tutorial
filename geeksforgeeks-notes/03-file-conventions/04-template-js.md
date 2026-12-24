# template.js
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

A **template** wraps pages like a layout, but it **starts new** each time you go to another page.

> **The rule:** layout = stays and remembers. Template = new copy, everything inside is reset.

Everyday example: a layout is a whiteboard that stays on the wall. A template is a fresh sheet of paper for each lesson.

## Example: see the difference
The same counter is placed in the layout and in the template.

```js
// src/app/quiz/counter.js
"use client";
import { useState } from "react";

export default function Counter({ label }) {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n + 1)}>{label}: {n}</button>;
}
```

```js
// src/app/quiz/layout.js
import Link from "next/link";
import Counter from "./counter";

export default function QuizLayout({ children }) {
  return (
    <section>
      <nav>
        <Link href="/quiz/one">Question 1</Link> <Link href="/quiz/two">Question 2</Link>
      </nav>
      <Counter label="Layout" />
      {children}
    </section>
  );
}
```

```js
// src/app/quiz/template.js
import Counter from "./counter";

export default function QuizTemplate({ children }) {
  return (
    <div>
      <Counter label="Template" />
      {children}
    </div>
  );
}
```

```js
// src/app/quiz/one/page.js
export default function One() {
  return <h1>Question 1</h1>;
}
```

```js
// src/app/quiz/two/page.js
export default function Two() {
  return <h1>Question 2</h1>;
}
```

Open `/quiz/one`, click both buttons 3 times, then click **Question 2**:

| Button | On Question 1 | After the move | Why |
|---|---|---|---|
| Layout | 3 | **3** | The layout was kept |
| Template | 3 | **0** | The template was made again |

## Where it sits

```
layout
└── template      new key for each page
    └── page
```

The template is **inside** the layout of the same folder. Next.js gives it a new `key` when you move, and React makes a new copy when the key changes. You can use both files together, or only one.

## What makes it new?
Only a change in **its own level** counts.

For `src/app/quiz/template.js`:

| Move | New template? | Why |
|---|---|---|
| `/quiz/one` → `/quiz/two` | Yes | The folder directly below `quiz` changed |
| `/quiz/one` → `/quiz/one?hint=1` | **No** | Only the search text changed |
| `/quiz/one/a` → `/quiz/one/b` | **No** | The change is deeper. Put a template in `one` for this |

## Layout or template?

| You want... | Use | Why |
|---|---|---|
| Menu, header, music player | Layout | It must stay |
| An empty form on each page | Template | The state must be reset |
| `useEffect` to run on each page (count a visit) | Template | The effect runs again |
| An entry animation on each page | Template | The elements are new |
| Not sure | **Layout** | Faster: less work on each move |

### Example: count page visits
```js
// src/app/quiz/visit-log.js
"use client";
import { useEffect } from "react";

export default function VisitLog() {
  useEffect(() => {
    console.log("page opened:", window.location.pathname);
  }, []);
  return null;
}
```

Put `<VisitLog />` in the template: one line in the browser console **for each page**. Put it in the layout: one line only, for the first page.

## Another way: your own `key`
To reset only **one** component, you do not need a template. Give it a `key`:

```js
// src/app/quiz/form-by-path.js
"use client";
import { usePathname } from "next/navigation";
import Counter from "./counter";

export default function FormByPath() {
  return <Counter key={usePathname()} label="Tries" />;
}
```

## Older way
The Pages Router has no `template.js`. People used `key={router.asPath}` on the page component in `_app.js`. The file `template.js` works the same way in Next 13, 14, 15 and 16.

## Common mistakes
- Using a template for the main menu. It is built again on each click for nothing.
- Expecting a reset when only `?page=2` changes.
- Forgetting `{children}`.
- Putting `<html>` in the root `template.js`. That belongs in the root layout.

## Quick practice
1. A search box in the layout keeps its text after a click. You want it empty. What can you do?
2. Folder has `layout.js` and `template.js`. Which one is outside?
3. `src/app/template.js`, and you go from `/blog/a` to `/blog/b`. New copy?

<details><summary>Answers</summary>

1. Move it to a `template.js`, or give it a `key` that changes with the path.
2. The layout.
3. No. For the root template only the first part (`blog`) counts, and it did not change.

</details>

**One line to remember:** a layout remembers, a template forgets.

---
← [Building a Layout Component](03-layout-component.md) | [Section overview](README.md) · [Quick view](notes.md) | [loading.js](05-loading-js.md) →
