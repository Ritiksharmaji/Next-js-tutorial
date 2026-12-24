# Data Fetching — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 5. Notes are in my own words.

Read data on the server first. Use the browser for typing and live data. Use Server Actions to change data.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Data Fetching Methods](01-data-fetching-methods.md) | All ways compared, and how to choose |
| 02 | [Fetching Data from an API](02-fetching-data-from-an-api.md) | `fetch`, check `res.ok`, then `res.json()` |
| 03 | [Client-Side Data Fetching](03-client-side-data-fetching.md) | The browser asks: `useEffect`, SWR, or `use(promise)` |
| 04 | [Server Actions](04-server-actions.md) | A form runs a server function that changes data |

## Which method?

| I want to... | Use | Build sign |
|---|---|---|
| Show the same data to everyone | `async` component + `"use cache"` | `○` |
| Show personal or live data | `async` component in `<Suspense>` | `◐` |
| Search while typing, poll | Client Component + SWR | `○` (the frame) |
| Save, change, delete | Server Action | - |
| Give data to other apps | `route.js` | `ƒ` or `○` |

## Small code reminders

```js
// read, saved
async function getPosts() {
  "use cache";
  cacheLife("hours");
  cacheTag("posts");
  const res = await fetch(url);
  if (!res.ok) throw new Error("API answered " + res.status);
  return res.json();
}

// change (actions.js, "use server" on top)
export async function addPost(formData) {
  // 1. who is it?  2. is the input correct?
  await save(formData.get("title"));
  updateTag("posts");
}

// form
<form action={addPost}><input name="title" /><button>Save</button></form>
```

## After a change

| Function | Effect | Where |
|---|---|---|
| `updateTag(tag)` | New data at once | Server Action only |
| `revalidateTag(tag, "max")` | Old data once more, new data in the background | Action or `route.js` |
| `revalidatePath(path)` | One page | Action or `route.js` |
| `refresh()` | Current page again, cache stays | Server Action |

## Does `fetch` throw?

| Case | Throws? |
|---|---|
| 404, 500 | No. Check `res.ok` |
| No connection, timeout | Yes |

## Old to new

| Old | New |
|---|---|
| `getStaticProps` | `"use cache"` function |
| `getServerSideProps` | `await` in a component inside `<Suspense>` |
| `getStaticPaths` | `generateStaticParams` |
| `{ next: { revalidate: 60 } }` | `cacheLife("minutes")` |
| `revalidateTag("posts")` | `revalidateTag("posts", "max")` or `updateTag("posts")` |
| `pages/api` + `onSubmit` + `fetch` | Server Action |

## Mistakes to avoid
- `await` in a page with no cache and no `<Suspense>`: the build stops.
- Calling your own `/api` from a Server Component.
- Caching personal data for everyone.
- No `res.ok` check.
- An action without a login check and an input check.
- An input without `name`.

## Practice questions

**Q1.** Where do you read data first: server or browser?
<details><summary>Answer</summary>

Server. The HTML arrives with the data, and secrets stay safe.
</details>

**Q2.** Is `fetch` saved by default in Next.js 16?
<details><summary>Answer</summary>

No. Use `"use cache"` to save the result.
</details>

**Q3.** The API gives 404. What does `await fetch(...)` do?
<details><summary>Answer</summary>

It gives a normal response with `res.ok === false`. It does not throw.
</details>

**Q4.** Name two cases for client-side fetching.
<details><summary>Answer</summary>

Suggestions while typing, and data that changes while the page is open.
</details>

**Q5.** Why cancel the old request in `useEffect`?
<details><summary>Answer</summary>

A late answer to an old question could replace the new answer.
</details>

**Q6.** What does `use(promise)` do?
<details><summary>Answer</summary>

It reads a promise in a Client Component. The server started the work, and `<Suspense>` shows the fallback.
</details>

**Q7.** Difference between `updateTag` and `revalidateTag(tag, "max")`?
<details><summary>Answer</summary>

`updateTag`: the next read waits for new data. `revalidateTag` with `"max"`: the old data is shown once more while new data is made.
</details>

**Q8.** What are the arguments of an action used with `useActionState`?
<details><summary>Answer</summary>

`(previousState, formData)`.
</details>

**Q9.** Is a hidden button enough to protect an action?
<details><summary>Answer</summary>

No. Anyone can send the request. Check the user inside the action.
</details>

**Q10.** What replaced `getServerSideProps`?
<details><summary>Answer</summary>

An `async` Server Component that reads request data inside `<Suspense>`.
</details>
