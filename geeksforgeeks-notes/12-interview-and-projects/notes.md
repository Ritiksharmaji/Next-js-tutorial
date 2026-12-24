# Interview Questions and Projects — quick view

One page for the last hour before an interview, and to choose your next project.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Interview Questions and Answers](01-interview-questions.md) | 54 questions, grouped by section, with short hidden answers. |
| 02 | [Next.js Projects to Build](02-nextjs-projects.md) | Ten ideas from easy to hard, with routes and links. |

## Say it in one line

| Word | Meaning |
|---|---|
| Server Component | Runs only on the server; the default |
| Client Component | Has `"use client"`; for state and clicks |
| SSG / SSR | HTML made once / for each request |
| Partial Prerendering | The fixed part at once, the rest follows |
| Hydration | React makes the server's HTML interactive |
| Server Action | A server function that a form can call |
| Route handler | An API endpoint in `route.js` |
| Proxy | Code before the page; it was Middleware |
| `"use cache"` | Keep the result of this function |

## Pairs that are often mixed up

| Pair | Difference |
|---|---|
| `layout.js` / `template.js` | Stays / is made new on navigation |
| `[...a]` / `[[...a]]` | Needs one part / also matches none |
| Redirect / rewrite | New address / same address, other page |
| 401 / 403 | Not logged in / not allowed |
| `updateTag` / `revalidateTag` | New data at once, Server Actions only / old data may show while new data loads |
| Plain name / `NEXT_PUBLIC_` name | Server only / everybody |
| JWT / server session | Data in the cookie / only an id in the cookie |

## Small code reminders

```js
const { id } = await params; // params is a promise
const store = await cookies(); // so are cookies() and headers()
const [a, b] = await Promise.all([getA(), getB()]); // together, not one by one
```

## Projects by level

| Easy | Medium | Hard |
|---|---|---|
| Portfolio, blog, weather | To-do, notes API, members area, recipes | Shop, dashboard, job board |

## Mistakes to avoid
- Learning answers by heart without an example.
- Giving the answer for version 13 or 14 as if it were new.
- Showing a project you can't explain.
- Putting a secret in a public repository.

## Practice questions

**Q1.** Your page needs a click counter and data from a database. How do you split it?
<details><summary>Answer</summary>

A Server Component loads the data. A small Client Component inside it holds the counter.
</details>

**Q2.** The build says that `cookies()` was used outside `<Suspense>`. What do you do?
<details><summary>Answer</summary>

Move that part into its own component and put `<Suspense fallback={...}>` around it.
</details>

**Q3.** Name three ways to make a page faster.
<details><summary>Answer</summary>

Cache data with `"use cache"`, use `next/image`, and keep Client Components small.
</details>

**Q4.** A user saves a post and must see it at once. `updateTag` or `revalidateTag`?
<details><summary>Answer</summary>

`updateTag`, in the Server Action.
</details>

**Q5.** Why is Proxy not enough to protect data?
<details><summary>Answer</summary>

A changed matcher or a moved file can leave a gap. Check next to the data.
</details>

**Q6.** Which project shows API skills without any page?
<details><summary>Answer</summary>

The notes API for a mobile app.
</details>

**Q7.** What changed for `params` in Next.js 15?
<details><summary>Answer</summary>

It became a promise, so you write `await params`.
</details>

**Q8.** What do you do before you show a project?
<details><summary>Answer</summary>

Run the build, open it on a phone, check titles and the 404 page, and look for secrets in git.
</details>
