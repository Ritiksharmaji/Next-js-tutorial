# TypeScript
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**TypeScript** is JavaScript plus **types**: you write what kind of value something is, and a checker finds wrong values before the app runs.

> **The rule:** name a file `.ts` or `.tsx`, and `next build` checks its types. One type error stops the build.

- `.ts` = plain code. `.tsx` = code with JSX (components).
- Types are removed in the build. The browser still gets normal JavaScript.

## See it catch a mistake
`price` must be a number, but the code gives it text.

```tsx no-run
// src/app/page.tsx
type Course = { id: number; title: string; price: number };

const course: Course = { id: 1, title: "Next.js", price: "499" }; // wrong: text

export default function Home() {
  return <h1>{course.title}: {course.price}</h1>;
}
```

`npx next build` says:

```
  Running TypeScript ...
src/app/page.tsx(4,51): error TS2322: Type 'string' is not assignable to type 'number'.
Failed to type check.
```

Read it as: file, (line, column), what is wrong. Remove the quotes and it builds:

```tsx
// src/app/page.tsx
type Course = { id: number; title: string; price: number };

const course: Course = { id: 1, title: "Next.js", price: 499 };

export default function Home() {
  return <h1>{course.title}: {course.price}</h1>;
}
```

## Turn it on

| Project | What to do |
|---|---|
| New app | `npx create-next-app@latest my-app` (TypeScript is the default; `--js` gives JavaScript) |
| Existing JavaScript app | `npm install -D typescript @types/node @types/react @types/react-dom`, then rename one file to `.tsx` |

You can change files **one by one**. `.js` and `.tsx` files work together.

On the next `dev` or `build`, Next.js creates two files:

| File | Meaning | Edit it? |
|---|---|---|
| `tsconfig.json` | TypeScript settings | Yes |
| `next-env.d.ts` | Next.js types (images, CSS and so on) | **No**, it is made again each time. Keep it out of Git |

Two things to fix by hand in the created `tsconfig.json`: it has `"strict": false`, and it does **not** copy your `@/*` alias from `jsconfig.json`. Add both, then delete `jsconfig.json`:

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "incremental": true,
    "module": "esnext",
    "esModuleInterop": true,
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", ".next/types/**/*.ts", ".next/dev/types/**/*.ts", "**/*.mts", "**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules"]
}
```

## What to type in a Next.js app

| Thing | Type to use |
|---|---|
| Component props | Your own `type Props = { ... }` |
| `children` | `React.ReactNode` |
| A page's `params` and `searchParams` | `PageProps<"/the/route">` (no import) |
| A layout | `LayoutProps<"/the/route">` (no import) |
| A dynamic route handler | `RouteContext<"/the/route">` (no import) |
| `metadata` | `Metadata` from `next` |
| The config file | `NextConfig` from `next` |

**Props and events** (a Client Component; `?` means "may be missing"):

```tsx
// src/components/AddButton.tsx
"use client";
import { useState } from "react";

type Props = { label: string; onAdd?: (count: number) => void };

export default function AddButton({ label, onAdd }: Props) {
  const [count, setCount] = useState(0); // TypeScript knows: number

  function handleClick(event: React.MouseEvent<HTMLButtonElement>) {
    event.preventDefault();
    setCount(count + 1);
    onAdd?.(count + 1);
  }

  return <button onClick={handleClick}>{label} ({count})</button>;
}
```

**A dynamic page.** `PageProps` reads the folder name, so it knows that `id` exists:

```tsx
// src/app/courses/[id]/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = { title: "Course" };

export function generateStaticParams() {
  return [{ id: "1" }, { id: "2" }];
}

export default async function CoursePage({ params }: PageProps<"/courses/[id]">) {
  const { id } = await params; // id is a string
  return <h1>Course {id}</h1>;
}
```

If you write `const { nope } = await params`, the check says `Property 'nope' does not exist on type '{ id: string; }'`.

**A route handler:**

```ts
// src/app/api/courses/[id]/route.ts
export async function GET(_request: Request, { params }: RouteContext<"/api/courses/[id]">) {
  const { id } = await params;
  return Response.json({ id: Number(id) });
}
```

**The config, with checked links.** `typedRoutes` makes a wrong `<Link href>` a type error:

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  typedRoutes: true,
};

export default nextConfig;
```

## Check types without a build
```bash
npx next typegen   # makes the PageProps and route types
npx tsc --noEmit   # checks only, writes no files
```

(TypeScript 7 also works for the build, but `eslint-config-next` still needs the TypeScript 6 or 5 package. If ESLint fails to load after an upgrade, this is why.)

`next dev` does **not** stop for type errors. Your editor shows them, and the build stops on them.

## Older way
- **Next 14 and before:** `params` was a plain object, typed `{ params: { id: string } }`. Since Next 15 it is a **Promise**: use `PageProps`, or `{ params: Promise<{ id: string }> }`, and `await` it.
- **Pages Router:** pages used the types `NextPage` and `GetServerSideProps`. They are not used in the App Router.

## Common mistakes
- Using `any` everywhere. It turns the checks off for that value.
- Setting `typescript.ignoreBuildErrors: true` to "fix" a build. The bugs stay, only the warning goes.
- Forgetting the `@/*` path when `jsconfig.json` is replaced by `tsconfig.json`.
- Thinking types check real data. `fetch` results and form values can still be wrong at run time, so check them in code.

## Quick practice
1. Which ending do you use for a component file?
2. `next dev` runs fine, but `next build` fails with `TS2322`. Why?
3. How do you type `params` for `src/app/blog/[slug]/page.tsx`?

<details><summary>Answers</summary>

1. `.tsx`, because it has JSX.
2. The build checks all types and stops on an error. The dev server does not stop.
3. `{ params }: PageProps<"/blog/[slug]">`, then `const { slug } = await params`.

</details>

**One line to remember:** types find wrong values before the app runs, and one type error stops the build.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [ESLint](02-eslint.md) →
