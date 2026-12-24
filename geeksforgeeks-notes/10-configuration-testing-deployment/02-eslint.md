# ESLint
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**ESLint** reads your code without running it and points at likely mistakes. This is called **linting**.

> **The rule:** run `npm run lint` yourself. In Next.js 16, `next build` does **not** run ESLint.

## See it work
This page has several mistakes on purpose:

```js no-run
// src/app/bad/page.js
"use client";
import { useEffect, useState } from "react";

export default function BadPage() {
  const [count] = useState(5);

  if (count > 3) {
    useEffect(() => {}, []); // wrong: a hook inside an if
  }

  return (
    <main>
      <a href="/">Home</a>
      <img src="/next.svg" />
    </main>
  );
}
```

`npx eslint .` prints (long messages cut):

```
src/app/bad/page.js
   9:5  error    React Hook "useEffect" is called conditionally. ...          react-hooks/rules-of-hooks
  14:7  error    Do not use an `<a>` element to navigate to `/`. ...          @next/next/no-html-link-for-pages
  15:7  warning  Using `<img>` could result in slower LCP ...                 @next/next/no-img-element
  15:7  warning  img elements must have an alt prop ...                       jsx-a11y/alt-text

✖ 4 problems (2 errors, 2 warnings)
```

Read it as: `line:column`, level, message, **rule name**. The rule name is what you search for or change in the config.

The correct page:

```js
// src/app/bad/page.js
import Image from "next/image";
import Link from "next/link";

export default function GoodPage() {
  return (
    <main>
      <Link href="/">Home</Link>
      <Image src="/next.svg" alt="Next.js logo" width={120} height={24} />
    </main>
  );
}
```

Now `npx eslint .` prints nothing. No output means no problems.

## Set it up
A new app from `create-next-app` can have it already. To add it by hand:

```bash
npm install -D eslint eslint-config-next
```

```js
// eslint.config.mjs
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";

const eslintConfig = defineConfig([
  ...nextVitals,
  globalIgnores([".next/**", "out/**", "build/**", "next-env.d.ts"]),
]);

export default eslintConfig;
```

```json no-run
// package.json (only this part)
{
  "scripts": {
    "lint": "eslint"
  }
}
```

## Which config to use

| Import | What it has | Use it? |
|---|---|---|
| `eslint-config-next` | Next.js, React and Hooks rules | Rarely alone |
| `eslint-config-next/core-web-vitals` | The same, and rules about page speed become errors | **Yes, for most apps** |
| `eslint-config-next/typescript` | Extra TypeScript rules | Add it too in a TypeScript app |

## Error, warning, off

| Level | Shown? | Makes the command fail? |
|---|---|---|
| `"error"` | Yes | **Yes** (exit code 1) |
| `"warn"` | Yes | No (exit code 0) |
| `"off"` | No | No |

## Change a rule
Put your own object **after** `...nextVitals`. The later one wins.

```js
// eslint.config.mjs
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";

const eslintConfig = defineConfig([
  ...nextVitals,
  {
    rules: {
      "react/no-unescaped-entities": "off", // allow It's in JSX text
      "no-unused-vars": "warn",
    },
  },
  globalIgnores([".next/**", "out/**", "build/**", "next-env.d.ts"]),
]);

export default eslintConfig;
```

With this config, `const unused = 1;` gives:

```
  1:36  warning  'unused' is assigned a value but never used  no-unused-vars

✖ 1 problem (0 errors, 1 warning)
```

To allow **one line** only, write a comment above it with the reason:

```js
// eslint-disable-next-line no-console -- shown once at start
console.log("started");
```

## Useful commands

| Command | What it does |
|---|---|
| `npx eslint .` | Check the whole project |
| `npx eslint src/app` | Check one folder |
| `npx eslint . --fix` | Repair what ESLint can repair safely |
| `npx eslint . --max-warnings=0` | Warnings fail too. Good for CI (the server that checks each push) |

ESLint is about **mistakes**. For spaces, quotes and line breaks, use a formatter such as Prettier.

## Older way
- **Next 15 and before:** you ran `next lint`, and `next build` also ran the linter. In 16, `next lint` is **removed**: use the `eslint` command. The `eslint` option in `next.config` is not needed any more.
- **Old config file:** `.eslintrc.json` with `"extends": "next/core-web-vitals"`. Now it is `eslint.config.mjs` (the **flat config**).
- There is a helper that changes an old project (not run here): `npx @next/codemod@canary next-lint-to-eslint-cli .`
- After the upgrade you can see new errors such as `react-hooks/set-state-in-effect`, because the React Hooks rules became stricter.

## Common mistakes
- Thinking a green `next build` means lint is clean. The bad page above **builds without any complaint**.
- Turning a rule off for the whole project because of one line.
- Forgetting the ignore list, so ESLint reads the built files in `.next`.
- Mixing up ESLint and TypeScript: ESLint looks at code patterns, TypeScript looks at types. Use both.

## Quick practice
1. Your CI only runs `npm run build`. Will it find a hook inside an `if`?
2. What is the difference between `"warn"` and `"error"`?
3. What replaced `next lint`?

<details><summary>Answers</summary>

1. No. Add `npm run lint` as its own step.
2. Both are shown, but only `"error"` makes the command fail.
3. The ESLint command: `eslint` (or `npx eslint .`).

</details>

**One line to remember:** the build does not lint for you, so run `eslint` yourself and in CI.

---
← [TypeScript](01-typescript.md) | [Section overview](README.md) · [Quick view](notes.md) | [src Directory](03-src-directory.md) →
