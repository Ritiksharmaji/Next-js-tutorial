# Installing Next.js
> Part of **Basics** (GeeksforGeeks Next.js tutorial, section 1). Notes are in my own words.

Installing Next.js means getting three packages into a project: **`next`**, **`react`** and **`react-dom`**.

> **The rule:** you need **Node.js 20.9 or newer**. Then use the tool (`create-next-app`), or add the three packages by hand.

## What you need

| Thing | Minimum | Check |
|---|---|---|
| Node.js | 20.9 | `node -v` |
| System | macOS, Windows (also WSL) or Linux | |
| TypeScript (only if you use it) | 5.1 | `npx tsc -v` |
| Browser of your users | Chrome 111, Edge 111, Firefox 111, Safari 16.4 | |

Example: `node -v` prints `v18.20.0`. Is that enough? **No.** Install a newer version from nodejs.org first.

`npm` comes with Node.js, so there is nothing more to install.

## Quick commands: a React app and a Next.js app

| Step | Only React (with Vite) | Next.js |
|---|---|---|
| 1. Create | `npm create vite@latest my-react-app -- --template react` | `npx create-next-app@latest my-next-app` |
| 2. Go into the folder | `cd my-react-app` | `cd my-next-app` |
| 3. Install packages | `npm install` | Already done in step 1 |
| 4. Start | `npm run dev` | `npm run dev` |
| 5. Open | `http://localhost:5173` | `http://localhost:3000` |
| First file to edit | `src/App.jsx` | `app/page.js` |

**React app, to copy:**

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

**Next.js app, to copy:**

```bash
npx create-next-app@latest my-next-app
cd my-next-app
npm run dev
```

**Next.js with JavaScript and a `src` folder**, as in these notes:

```bash
npx create-next-app@latest my-next-app --js --src-dir
```

Then the first file is `src/app/page.js`.

- **Vite** is a tool that starts and builds a React app. React has no such tool of its own.
- Press `Ctrl + C` in the terminal to stop the app.
- `npx create-react-app my-app` is the old React command. It is retired, so do not use it for a new project.

## Way 1: the tool (use this)

```bash
npx create-next-app@latest my-app
```

It asks a few questions, makes the files and installs everything. `npx` runs the tool without installing it on your computer for good. The questions are explained in [create-next-app](04-create-next-app-first-application.md).

### With another package manager
A **package manager** downloads packages. All four make the same app. Pick **one** per project.

| | Create | Start | Add a package |
|---|---|---|---|
| **npm** | `npx create-next-app@latest` | `npm run dev` | `npm install dayjs` |
| **pnpm** | `pnpm create next-app` | `pnpm dev` | `pnpm add dayjs` |
| **Yarn** | `yarn create next-app` | `yarn dev` | `yarn add dayjs` |
| **Bun** | `bun create next-app` | `bun dev` | `bun add dayjs` |

These notes use npm. The other three were not run here.

## Way 2: by hand
Do this once. It shows how little a Next.js app needs.

**1. Make a folder and add the packages**

```bash
mkdir hand-made
cd hand-made
npm init -y
npm install next@latest react@latest react-dom@latest
```

**2. Add the scripts** to `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

**3. Add the root layout.** Every app needs one, with `<html>` and `<body>`:

```js
// src/app/layout.js
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

**4. Add the home page:**

```js
// src/app/page.js
export default function HomePage() {
  return <h1>Made by hand</h1>;
}
```

**5. Start it** with `npm run dev`, and open `http://localhost:3000`. You see **Made by hand**.

That is all: **one `package.json` and two files.**

### What if a file is missing?

| Missing | What happens |
|---|---|
| `layout.js` | Error: `page.js doesn't have a root layout`. It is not made for you (tested with 16.5.3) |
| `page.js` | The app runs, but `/` shows 404 |
| `next.config.mjs` | Fine. The default settings are used |

### Two settings the tool adds
An app made by hand has **no** `next.config.mjs`, so Cache Components is **off**. `create-next-app` turns it on. To match these notes, add:

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
};

export default nextConfig;
```

For short imports such as `@/lib/menu`, add this file too:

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

Now `@/` means "start from `src/`". You write `@/lib/menu`, not `../../lib/menu`.

## Check the version

```bash
npx next --version
```

Output in my app: `Next.js v16.5.3`.

## Update later

```bash
npx next upgrade
```

This moves the app to the newest version. A big jump (15 → 16) can also need code changes, so commit your work first and read the upgrade guide.

## Which way to use?

| Situation | Way |
|---|---|
| New project | The tool |
| Learning what each file does | By hand, once |
| Adding Next.js to an existing React project | By hand. See [Migrating from Create React App](../10-configuration-testing-deployment/13-migrating-from-create-react-app.md) |

## Older way

| Older tutorial | Now |
|---|---|
| Node.js 16 or 18 is enough | Next 16 needs 20.9 |
| `npm install -g create-next-app` | No global install. Use `npx create-next-app@latest` |
| `next dev --turbopack` | Turbopack is the default. Just `next dev` |
| `next lint` | Removed. Use `eslint` |

If a plugin only works with Webpack, `next dev --webpack` still uses it.

## Common mistakes
- Using an old Node.js version.
- Opening `localhost:3000` for a Vite app. Vite uses `5173`.
- Mixing package managers. Two lock files (`package-lock.json` and `yarn.lock`) in one project cause trouble.
- Installing only `next` and forgetting `react` and `react-dom`.
- Forgetting the root layout in a hand-made app.
- Committing `node_modules`. Commit the lock file, not this folder.

## Quick practice
1. Which three packages does every Next.js app need?
2. `node -v` prints `v20.5.0`. Can you use Next 16?
3. You made an app by hand and it says "doesn't have a root layout". What do you add?

<details><summary>Answers</summary>

1. `next`, `react` and `react-dom`.
2. No. You need 20.9 or newer.
3. `src/app/layout.js` with `<html>`, `<body>` and `{children}`.

</details>

**One line to remember:** Node 20.9+, then `npx create-next-app@latest`; under it are only three packages and two files.

---
← [Getting Started with Next.js](02-getting-started.md) | [Section overview](README.md) · [Quick view](notes.md) | [create-next-app and Your First Application](04-create-next-app-first-application.md) →
