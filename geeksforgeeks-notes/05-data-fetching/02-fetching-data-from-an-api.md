# Fetching Data from an API
> Part of **Data Fetching** (GeeksforGeeks Next.js tutorial, section 5). Notes are in my own words.

An **API** is an address that gives data instead of a page. In Next.js you call it with `fetch` right inside a Server Component.

> **The rule:** `await fetch(url)`, then **check `res.ok`**, then `await res.json()`.

The examples use JSONPlaceholder, a free public test API.

## Example: a list of users

```js
// src/lib/users.js
const API = "https://jsonplaceholder.typicode.com";

export async function getUsers() {
  const res = await fetch(`${API}/users`);
  if (!res.ok) throw new Error(`Users API answered ${res.status}`);
  return res.json();
}

export async function getUser(id) {
  const res = await fetch(`${API}/users/${id}`);
  if (res.status === 404) return null;
  if (!res.ok) throw new Error(`Users API answered ${res.status}`);
  return res.json();
}
```

```js
// src/app/users/page.js
import { Suspense } from "react";
import Link from "next/link";
import { getUsers } from "@/lib/users";

async function UserList() {
  const users = await getUsers();
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          <Link href={`/users/${user.id}`}>{user.name}</Link>
        </li>
      ))}
    </ul>
  );
}

export default function UsersPage() {
  return (
    <main>
      <h1>Users</h1>
      <Suspense fallback={<p>Loading users...</p>}>
        <UserList />
      </Suspense>
    </main>
  );
}
```

Open `/users`. You see the heading, then a list that starts with **Leanne Graham**. There is no `useEffect` and no `useState`. The browser never calls the API. Your server does.

## The three steps

| Step | Code | If you skip it |
|---|---|---|
| 1. Ask | `await fetch(url)` | - |
| 2. Check | `if (!res.ok) throw ...` | A 404 or 500 looks like success |
| 3. Read | `await res.json()` | You have a response, not data |

**Step 2 is forgotten most often.** `fetch` fails by itself only when there is no answer at all (no internet, wrong domain). An answer with status 404 or 500 is not an error for `fetch`.

| What happened | `fetch` throws? | `res.ok` |
|---|---|---|
| Status 200 | No | `true` |
| Status 404 | **No** | `false` |
| Status 500 | **No** | `false` |
| No connection | Yes | - |

## One item: `/users/[id]`

```js
// src/app/users/[id]/page.js
import { Suspense } from "react";
import { notFound } from "next/navigation";
import { getUser } from "@/lib/users";

async function UserCard({ params }) {
  const { id } = await params;
  const user = await getUser(id);
  if (!user) notFound();
  return (
    <article>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </article>
  );
}

export default function UserPage({ params }) {
  return (
    <Suspense fallback={<p>Loading user...</p>}>
      <UserCard params={params} />
    </Suspense>
  );
}
```

| URL | You see | Why |
|---|---|---|
| `/users/1` | Leanne Graham | Status 200 |
| `/users/999` | The 404 screen | The API said 404, we called `notFound()` |

## When the API is down: error.js
`throw new Error(...)` shows the nearest `error.js`.

```js
// src/app/users/error.js
"use client";

export default function UsersError({ retry }) {
  return (
    <div role="alert">
      <p>We cannot load the users now.</p>
      <button onClick={() => retry()}>Try again</button>
    </div>
  );
}
```

## Fresh or saved?
In Next.js 16, `fetch` is **not saved**. Each visit calls the API again. If the data may be a little old, save it:

```js
// src/lib/saved-users.js
import { cacheLife } from "next/cache";

export async function getSavedUser(id) {
  "use cache";
  cacheLife("hours");
  const res = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`);
  if (!res.ok) throw new Error(`Users API answered ${res.status}`);
  return res.json();
}
```

| | Without `"use cache"` | With `"use cache"` |
|---|---|---|
| Calls to the API | Each visit | Once per hour for each `id` |
| Needs `<Suspense>` | Yes | No, if the `id` is known at build |
| Works at build time | Not called | **The API must answer during `next build`** |

The argument `id` is part of the key: user 1 and user 2 are saved separately.

Two components that call the same `fetch` in one page cause only **one** request. Next.js joins them.

## A secret key
Keep the key in `.env.local`, and send it in a header.

```bash
# .env.local
WEATHER_API_KEY=put-your-key-here
```

```js
// src/lib/weather.js
import "server-only";

export async function getWeather(city) {
  const url = new URL("https://api.example.com/weather");
  url.searchParams.set("city", city);
  const res = await fetch(url, {
    headers: { Authorization: `Bearer ${process.env.WEATHER_API_KEY}` },
    signal: AbortSignal.timeout(5000),
  });
  if (!res.ok) throw new Error(`Weather API answered ${res.status}`);
  return res.json();
}
```

(`api.example.com` is not a real API. This file is built, but not called.)

- `url.searchParams.set` writes special letters correctly: `New Delhi` becomes `New+Delhi`.
- `AbortSignal.timeout(5000)` stops waiting after 5 seconds.
- A name without `NEXT_PUBLIC_` stays on the server. `server-only` stops you from importing this file in the browser.

## Sending data
Use `method` and `body`. Do this in a [Server Action](04-server-actions.md) or a `route.js`, not while rendering a page.

```js
// src/app/users/actions.js
"use server";

export async function addUser(formData) {
  const res = await fetch("https://jsonplaceholder.typicode.com/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name: formData.get("name") }),
  });
  if (!res.ok) throw new Error(`Users API answered ${res.status}`);
}
```

JSONPlaceholder answers as if it saved the user, but it does not really save.

## Server or browser?
Call the API in the browser only if the request depends on typing, or must repeat while the page is open: [Client-Side Data Fetching](03-client-side-data-fetching.md).

## Older way

| Version | Is `fetch` saved by default? | How to change it |
|---|---|---|
| Next 13-14 | Yes | `{ cache: "no-store" }` for fresh data |
| Next 15 | No | `{ cache: "force-cache" }` or `{ next: { revalidate: 60 } }` to save |
| Next 16 with Cache Components | No | `"use cache"` + `cacheLife` |

```js old
// src/lib/old-users.js
export async function getUsers() {
  const res = await fetch("https://jsonplaceholder.typicode.com/users", {
    next: { revalidate: 60 },
  });
  return res.json();
}
```

In the Pages Router the `fetch` was inside `getStaticProps` or `getServerSideProps`. Many old pages use **axios**. It works, but `fetch` is built in.

## Common mistakes
- No `res.ok` check. Then `users.map is not a function` appears, because the answer was an error object.
- `res.json()` without `await`.
- Awaiting the fetch in the page itself, without `<Suspense>`. The build stops.
- Putting the secret key in a Client Component, or naming it `NEXT_PUBLIC_...`.

## Quick practice
1. The API answers with status 500. Does `fetch` throw?
2. Why does `getUser` return `null` for 404 and not throw?
3. Ten visitors open `/users`. How many API calls?

<details><summary>Answers</summary>

1. No. You must check `res.ok`.
2. "Does not exist" is a normal case: we show the 404 screen. A crash screen is for real problems.
3. About ten: one per visit, because it is not saved. With `"use cache"` nearly all of them use the saved copy.

</details>

**One line to remember:** fetch on the server, check `res.ok`, then choose fresh or saved.

---
← [Data Fetching Methods](01-data-fetching-methods.md) | [Section overview](README.md) · [Quick view](notes.md) | [Client-Side Data Fetching](03-client-side-data-fetching.md) →
