# src Directory
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

The **`src` folder** is an optional place for all your application code, so it is not mixed with config files.

> **The rule:** your code goes inside `src/`. Config files, `public/` and `.env` files stay outside, in the project root.

`src` never appears in a URL. `src/app/about/page.js` is still `/about`.

## With and without src
```
without src                 with src
my-app/                     my-app/
├── app/                    ├── src/
├── components/             │   ├── app/
├── lib/                    │   ├── components/
├── public/                 │   └── lib/
├── next.config.mjs         ├── public/
└── package.json            ├── next.config.mjs
                            └── package.json
```

Both work the same way. `src` only keeps the root tidy.

```js
// src/lib/site.js
export const siteName = "Book Shop";
```

```js
// src/app/about/page.js
import { siteName } from "@/lib/site";

export default function AboutPage() {
  return <h1>About {siteName}</h1>;
}
```

Open `/about` and you see **About Book Shop**.

## What goes where

| File or folder | Inside `src`? | What happens in the wrong place |
|---|---|---|
| `app/` | **Yes** | See the next part |
| `components/`, `lib/`, `hooks/` | **Yes** | Nothing breaks, it is only untidy |
| `proxy.js` | **Yes**, next to `app` | In the root it is **ignored** |
| `mdx-components.js` | **Yes**, next to `app` | |
| `public/` | No | `src/public/a.txt` gives a **404** |
| `.env`, `.env.local` | No | A variable in `src/.env.local` is `undefined` |
| `next.config.mjs`, `package.json`, `jsconfig.json` | No | They must be in the root |

I checked the "wrong place" results for `proxy.js`, `public` and `.env.local` with a real build. There was **no error message**. The file is simply not used, so this is hard to notice.

## Only one app folder counts
If both `app/` and `src/app/` exist, Next.js uses the **root** one and ignores `src/app`.

I made `app/hello/page.js` and `src/app/about/page.js` in one project. The build listed only:

```
Route (app)
┌ ○ /_not-found
└ ○ /hello
```

`/about` is gone, again without a warning. If your pages suddenly disappear, look for a second `app` folder.

## The @ alias must match
`@/lib/site` is a short name for `src/lib/site`. The setting is in `jsconfig.json` (or `tsconfig.json`):

```json
// jsconfig.json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

| Project | Value for `@/*` |
|---|---|
| With `src` | `"./src/*"` |
| Without `src` | `"./*"` |

## Move an existing app into src
1. Stop the dev server.
2. Make `src` and move your code: `app`, `components`, `lib`, `proxy.js`.
3. Leave `public`, `.env*` and the config files where they are.
4. Change `@/*` to `"./src/*"`.
5. Start `npm run dev` again and open a few pages.

```bash
mkdir src
mv app components lib src/
```

## When to use it

| Case | Use `src`? | Why |
|---|---|---|
| Medium or large app | Yes | Many config files in the root, code is easy to find |
| Your team already uses `src` | Yes | Same shape in every project |
| Very small app | Your choice | It works the same |

With `create-next-app`, the flag is `--src-dir`. The recommended defaults do **not** use `src`; these notes do.

## Older way
- The Pages Router works the same: `pages/` or `src/pages/`.
- Before Next 16 the proxy file was called `middleware.js`. It also had to be inside `src`. See [Middleware (now Proxy)](../07-api-and-backend/04-middleware.md).

For the meaning of each folder, see [Folder Structure](../01-basics/05-folder-structure.md).

## Common mistakes
- Moving `public` or `.env.local` into `src`.
- Leaving an old empty-looking `app` folder in the root.
- Leaving `proxy.js` in the root after the move.
- Forgetting to change the `@/*` path.

## Quick practice
1. What is the URL of `src/app/shop/page.js`?
2. You moved the code into `src`, and now the login check in `proxy.js` does nothing. Why?
3. Where does `.env.local` go in a project with `src`?

<details><summary>Answers</summary>

1. `/shop`. `src` and `app` are not in the URL.
2. `proxy.js` is still in the root. Move it to `src/proxy.js`.
3. In the project root, next to `package.json`.

</details>

**One line to remember:** code inside `src`, config, `public` and `.env` outside.

---
← [ESLint](02-eslint.md) | [Section overview](README.md) · [Quick view](notes.md) | [MDX](04-mdx.md) →
