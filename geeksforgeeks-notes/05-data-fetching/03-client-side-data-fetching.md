# Client-Side Data Fetching
> Part of **Data Fetching** (GeeksforGeeks Next.js tutorial, section 5). Notes are in my own words.

**Client-side fetching** means: the page opens first, and then **the browser** asks for the data.

> **The rule:** use it when the data depends on what the user does **after** the page is open. Otherwise read it on the server.

| Case | Client-side? | Why |
|---|---|---|
| Suggestions while typing | Yes | The server does not know the word before |
| Live score, chat, "3 new messages" | Yes | New data while the page is open |
| "Load more" button | Yes | Starts with a click |
| Blog post, product list | **No** | The server can put it in the page |
| Anything with a secret key | **No** | The browser shows it to everyone |

## The API for the examples
The browser cannot read your database. It needs a URL.

```js
// src/app/api/cities/route.js
const cities = ["Pune", "Patna", "Panaji", "Delhi", "Mumbai"];

export async function GET(request) {
  const q = (request.nextUrl.searchParams.get("q") ?? "").toLowerCase();
  return Response.json(cities.filter((c) => c.toLowerCase().startsWith(q)));
}
```

`/api/cities?q=pa` gives `["Patna","Panaji"]`.

## Way 1: `useEffect` + `fetch`
Good to understand. Fine for one small thing.

```js
// src/app/search/city-search.js
"use client";
import { useEffect, useState } from "react";

export default function CitySearch() {
  const [q, setQ] = useState("");
  const [cities, setCities] = useState([]);
  const [status, setStatus] = useState("loading");

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      setStatus("loading");
      try {
        const res = await fetch(`/api/cities?q=${encodeURIComponent(q)}`, {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error("Server answered " + res.status);
        setCities(await res.json());
        setStatus("ready");
      } catch (error) {
        if (error.name !== "AbortError") setStatus("error");
      }
    }

    load();
    return () => controller.abort(); // cancel the old request
  }, [q]);

  return (
    <div>
      <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="City" />
      {status === "loading" && <p>Loading...</p>}
      {status === "error" && <p>Something went wrong.</p>}
      {status === "ready" && (
        <ul>
          {cities.map((c) => (
            <li key={c}>{c}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

```js
// src/app/search/page.js
import CitySearch from "./city-search";

export default function SearchPage() {
  return (
    <main>
      <h1>Find a city</h1>
      <CitySearch />
    </main>
  );
}
```

Type `pa`: the list becomes Patna and Panaji.

You must handle **three states** by hand: loading, error, ready. And you must **cancel** old requests. Without it, a slow answer for `p` can arrive after the answer for `pa` and show the wrong list.

## Way 2: SWR (a small library)
SWR does this work for you. Install it with `npm install swr`. (I tested with SWR 2.5.)

```js
// src/app/search-swr/city-search.js
"use client";
import { useState } from "react";
import useSWR from "swr";

async function fetcher(url) {
  const res = await fetch(url);
  if (!res.ok) throw new Error("Server answered " + res.status);
  return res.json();
}

export default function CitySearch() {
  const [q, setQ] = useState("");
  const { data, error, isLoading } = useSWR(
    `/api/cities?q=${encodeURIComponent(q)}`,
    fetcher,
    { keepPreviousData: true }
  );

  return (
    <div>
      <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="City" />
      {isLoading && <p>Loading...</p>}
      {error && <p>Something went wrong.</p>}
      <ul>{data?.map((c) => <li key={c}>{c}</li>)}</ul>
    </div>
  );
}
```

```js
// src/app/search-swr/page.js
import CitySearch from "./city-search";

export default function SearchSwrPage() {
  return <CitySearch />;
}
```

What SWR adds:

| Feature | Meaning |
|---|---|
| Cache in the browser | Type `pa` again: the old answer shows at once |
| Joined requests | Two components with the same URL make one request |
| Refresh on focus | Come back to the tab: the data is read again |
| `refreshInterval: 5000` | Reads again every 5 seconds, for live data |

**TanStack Query** is another popular library for the same job.

## Way 3: start on the server, show in the client with `use()`
Sometimes a Client Component needs data that the **server** can read. Do not fetch in the browser. Start the work on the server **without `await`**, and give the promise to the client.

```js
// src/app/tasks/task-list.js
"use client";
import { use, useState } from "react";

export default function TaskList({ tasksPromise }) {
  const tasks = use(tasksPromise);
  const [onlyOpen, setOnlyOpen] = useState(false);
  const shown = onlyOpen ? tasks.filter((t) => !t.done) : tasks;
  return (
    <div>
      <button onClick={() => setOnlyOpen(!onlyOpen)}>
        {onlyOpen ? "Show all" : "Only open"}
      </button>
      <ul>{shown.map((t) => <li key={t.id}>{t.text}</li>)}</ul>
    </div>
  );
}
```

```js
// src/app/tasks/page.js
import { Suspense } from "react";
import TaskList from "./task-list";

async function getTasks() {
  await new Promise((r) => setTimeout(r, 1000)); // pretend database
  return [
    { id: 1, text: "Buy tea", done: true },
    { id: 2, text: "Call Ravi", done: false },
  ];
}

export default function TasksPage() {
  const tasksPromise = getTasks(); // no await
  return (
    <Suspense fallback={<p>Loading tasks...</p>}>
      <TaskList tasksPromise={tasksPromise} />
    </Suspense>
  );
}
```

No API URL is needed, and the list is already in the HTML that the server sends.

## Compare

| | `useEffect` | SWR | `use(promise)` |
|---|---|---|---|
| Who fetches? | Browser | Browser | Server |
| Needs an API URL | Yes | Yes | No |
| Loading state | By hand | `isLoading` | `<Suspense>` |
| Reads again later | By hand | Yes | No |
| Use for | One simple request | Most client fetching | First data for an interactive list |

## Client-side or server-side?

| | Browser fetches | Server fetches |
|---|---|---|
| First HTML has the data | No, only "Loading..." | Yes |
| Order | Page → JavaScript → request → data | Page with data |
| Search engines | May see only "Loading..." | See the text |
| Reacts to typing | Yes | Needs a new URL |

## Older way
The browser part is the same in all versions and in the Pages Router: `useEffect` or SWR. Two changes:
- In `src/app` you must write `"use client"` on top.
- Older code had no `use()`. It passed finished data as props, or fetched everything in the browser.

## Common mistakes
- `useEffect` without `[q]`: it runs after each render and calls the API again and again.
- `async` directly on the effect: `useEffect(async () => ...)`. Write a function inside, as above.
- Making the component itself `async`. Client Components cannot be `async`.
- Creating the promise for `use()` inside the Client Component. It is new at each render. Create it on the server.

## Quick practice
1. A product page needs the price in the first HTML. `useEffect` or server?
2. Why do we call `controller.abort()`?
3. Which SWR option reads a live score every 10 seconds?

<details><summary>Answers</summary>

1. Server.
2. To cancel the old request, so that a late old answer does not replace the new one.
3. `refreshInterval: 10000`

</details>

**One line to remember:** fetch in the browser only for data that starts with the user, and let SWR do the hard parts.

---
← [Fetching Data from an API](02-fetching-data-from-an-api.md) | [Section overview](README.md) · [Quick view](notes.md) | [Server Actions](04-server-actions.md) →
