# Environment Variables
> Part of **Authentication and Security** (GeeksforGeeks Next.js tutorial, section 8). Notes are in my own words.

An **environment variable** is a value kept **outside** your code, such as a database address or an API key.

> **The rule:** names without a prefix stay on the server. Names that start with `NEXT_PUBLIC_` are copied into the browser code, where **everyone** can read them.

## A small example

```bash
# .env.local
WEATHER_API_KEY=put-your-own-key-here
NEXT_PUBLIC_SITE_NAME=Rainy Days
```

```js
// src/app/page.js
import { SiteName } from "./site-name";

export default function HomePage() {
  // This runs on the server, so it can see both
  const ready = Boolean(process.env.WEATHER_API_KEY);
  return (
    <main>
      <SiteName />
      <p>Key set: {ready ? "yes" : "no"}</p>
    </main>
  );
}
```

```js
// src/app/site-name.js
"use client";
export function SiteName() {
  // This also runs in the browser: only NEXT_PUBLIC_ works here
  return <h1>{process.env.NEXT_PUBLIC_SITE_NAME}</h1>;
}
```

The page shows **Rainy Days** and **Key set: yes**. The key itself never leaves the server.

Put the file in the **project root**, next to `package.json`, not in `src`. Restart `next start` after a change.

## Who can see it?

| Name | Server code | Browser code | Use it for |
|---|---|---|---|
| `DATABASE_URL` | Yes | No (`undefined`) | Passwords, keys, secrets |
| `NEXT_PUBLIC_MAP_STYLE` | Yes | **Yes, everybody** | Values that are public anyway |

I built the app above and searched the browser files:

```bash
grep -rl "Rainy Days" .next/static              # finds a file
grep -rl "put-your-own-key-here" .next/static   # finds nothing
```

**Never** do this:

```bash
NEXT_PUBLIC_DATABASE_PASSWORD=...    # wrong: every visitor can read it
```

## Keep the key on the server
The browser needs weather data, but it must not see the key. Let a route handler make the call:

```js
// src/app/api/weather/route.js
export async function GET(request) {
  const city = request.nextUrl.searchParams.get("city") ?? "Pune";
  const key = process.env.WEATHER_API_KEY;
  if (!key) return Response.json({ error: "Not set up" }, { status: 500 });

  // Real code would call the weather service here and send the key along.
  // The browser only gets the result:
  return Response.json({ city, degrees: 24 });
}
```

```bash
curl "http://localhost:3000/api/weather?city=Delhi"
# {"city":"Delhi","degrees":24}
```

## The files

| File | Loaded | In git? |
|---|---|---|
| `.env` | Always | Only if it has no secrets; `create-next-app` ignores it |
| `.env.development` | With `next dev` | Same |
| `.env.production` | With `next build` and `next start` | Same |
| `.env.local` | Always, except in tests | **No** |
| `.env.example` | Never. It is a list of names for your team | Yes, without real values |

If a name is in several places, the **first** one wins:

1. The real environment (set by your host or terminal)
2. `.env.development.local` or `.env.production.local`
3. `.env.local`
4. `.env.development` or `.env.production`
5. `.env`

So a value set at your host beats every file. On a real server you set the values in the settings of the host, and do not upload `.env.local`.

A good `.env.example`:

```bash
# .env.example
WEATHER_API_KEY=
NEXT_PUBLIC_SITE_NAME=
```

`create-next-app` ignores **all** `.env*` files. To share the example file, add the line `!.env.example` to `.gitignore`.

## When is the value read?
This surprises many people.

| Where | Fixed at `next build`? |
|---|---|
| `NEXT_PUBLIC_...` | **Yes**, always. It is written into the files |
| Server value in a page that is built once (static) | **Yes**, it is in the finished HTML |
| Server value after `await connection()`, or in a handler that reads the request | No. It is read while running |

```js
// src/app/status/page.js
import { Suspense } from "react";
import { connection } from "next/server";

async function RuntimeMode() {
  await connection(); // wait for a real request
  return <p>Runtime: {process.env.APP_MODE ?? "not set"}</p>;
}

export default function StatusPage() {
  return (
    <main>
      <p>Build: {process.env.APP_MODE ?? "not set"}</p>
      <Suspense fallback={<p>...</p>}>
        <RuntimeMode />
      </Suspense>
    </main>
  );
}
```

I built with `APP_MODE=blue` and started with `APP_MODE=green`:

```text
Build: blue
Runtime: green
```

Why it matters: if you build once and use the same build for testing and for real, `NEXT_PUBLIC_` values stay those of the build.

## Check the values early
A missing value often shows up as a strange error much later. One small file helps:

```js
// src/lib/env.js
import "server-only";

export function getEnv(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable: ${name}`);
  return value;
}
```

`getEnv("DATABASE_URL")` now fails with a clear message. This works only on the server. `import "server-only"` makes the build fail if a Client Component imports the file.

## Small rules for the file
- All values are **text**. `"false"` is a non-empty text, so it counts as true. Compare: `process.env.DEBUG === "true"`.
- `$NAME` inserts another variable. Write `\$` if the value has a real dollar sign.
- Use quotes if the value has spaces and a `#`.

## Older way
- `env: {...}` in `next.config.js` also copies values into the browser code. Do not put secrets there. Use `.env` files.
- `publicRuntimeConfig` and `serverRuntimeConfig` were removed in Next.js 16. Use normal variables with `await connection()`.
- Create React App used `REACT_APP_...`. In Next.js it is `NEXT_PUBLIC_...`.

## Common mistakes
- Adding `NEXT_PUBLIC_` to a secret "because it was undefined". Move the code to the server instead.
- Reading by a computed name in the browser: `process.env["NEXT_PUBLIC_" + x]`. Next.js replaces only the full, written-out name.
- Putting `.env.local` inside `src`. It is not read there.
- Committing a key to git. Deleting the file later does not help, because it stays in the history. Make a **new key**.
- Changing a `NEXT_PUBLIC_` value at the host without building again.

## Quick practice
1. A Client Component shows `undefined` for `process.env.API_KEY`. Is this a bug?
2. `PORT_NAME` is in `.env` (value A) and in `.env.local` (value B). Which one wins?
3. You pushed a secret to GitHub. What is the first thing to do?

<details><summary>Answers</summary>

1. No. It protects you: names without `NEXT_PUBLIC_` do not reach the browser. Use the key in a route handler.
2. B, because `.env.local` comes before `.env`.
3. Make a new key at the service and switch off the old one.

</details>

**One line to remember:** no prefix = server only; `NEXT_PUBLIC_` = printed on a poster for everyone.

---
← [JWT and Sessions](02-jwt-and-sessions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Security Headers](04-security-headers.md) →
