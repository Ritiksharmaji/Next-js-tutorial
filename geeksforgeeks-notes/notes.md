# Next.js — the whole tutorial on one page
> My own summary of the 12 sections. Next.js 16.5, App Router, JavaScript. Full pages: [README.md](README.md).

**Next.js** is a framework on top of React. React draws the screen; Next.js adds pages, a server, data loading and a build.

## 1. Files make the site

```
src/app/
├── layout.js            frame around every page
├── page.js              /
├── not-found.js         404 screen
├── about/page.js        /about
├── blog/[slug]/page.js  /blog/anything
└── api/notes/route.js   /api/notes  (data, not a screen)
```

| File or folder | Job | More |
|---|---|---|
| `page.js` | Opens the URL | [Pages](02-routing/02-pages.md) |
| `layout.js` | Shared frame, stays when you move | [Layouts](03-file-conventions/02-layouts.md) |
| `template.js` | Like a layout, but new on each move | [template.js](03-file-conventions/04-template-js.md) |
| `loading.js` | Shown while the page waits | [loading.js](03-file-conventions/05-loading-js.md) |
| `error.js` | Shown when something breaks | [Error page](11-practice-examples/05-custom-error-page.md) |
| `route.js` | An API endpoint | [route.js](03-file-conventions/08-route-js.md) |
| `[id]` | One part, any value | [Dynamic segments](02-routing/04-dynamic-route-segments.md) |
| `[...path]` | One or more parts | [Catch-all](02-routing/05-catch-all-routes.md) |
| `[[...path]]` | Zero or more parts | [Optional catch-all](02-routing/06-optional-catch-all-routes.md) |

## 2. Moving between pages

| You want | Use |
|---|---|
| A link | `<Link href="/about">` |
| To move after a click, in code | `useRouter().push("/about")` |
| To move from the server | `redirect("/about")` |
| An old URL to go to a new one | `redirects()` in `next.config.mjs` |
| The current URL | `usePathname()`, `useParams()`, `useSearchParams()` |

## 3. Server or Client Component?

| | Server Component | Client Component |
|---|---|---|
| How | The default | `"use client"` on the first line |
| Can use | Database, secrets, `await` | `useState`, `onClick`, `window` |
| JavaScript sent to the browser | None of its own | Yes |

Start with a server component. Make only the small part with a click or state a client component. → [Server Components](04-rendering/01-server-components.md)

## 4. When is the page made?

| Kind | How | Good for |
|---|---|---|
| **Static** (SSG) | Plain content | About page |
| **Cached** | `"use cache"` + `cacheLife("hours")` | Products, blog |
| **Live** (SSR) | Inside `<Suspense>`, no cache | Cart, "Hello Asha" |

One page can mix all three. With the default settings, data that is neither cached nor inside `<Suspense>` stops the build. → [Caching](09-performance-and-seo/07-caching.md)

## 5. Getting and changing data

| Job | Use |
|---|---|
| Show data | `await` it in a Server Component |
| Data that changes after a click or typing | Fetch in the browser (SWR or `useEffect`) |
| Save a form | A Server Action (`"use server"`) |
| An API for other apps | `route.js` |

After saving: `updateTag("notes")` so the user sees the change. → [Server Actions](05-data-fetching/04-server-actions.md)

## 6. Styling and assets

| Need | Use |
|---|---|
| CSS for the whole site | Import `globals.css` in the root layout |
| CSS for one component | `card.module.css` |
| Ready small classes | Tailwind CSS |
| Images | `<Image>` with a size and `alt` |
| Fonts | `next/font` |
| Plain files | `public/logo.svg` opens at `/logo.svg` |

## 7. Security in five lines
- Check the login **where the data is read**, not only in `proxy.js`.
- Check every input again on the server.
- No prefix = secret stays on the server. `NEXT_PUBLIC_` = everyone can read it.
- Keep the session in an `httpOnly` cookie.
- Set security headers once in `next.config.mjs`.

→ [Authentication and Security](08-authentication-and-security/notes.md)

## 8. What changed (old tutorials vs now)

| Old | Now |
|---|---|
| `pages/about.js` | `src/app/about/page.js` |
| `getStaticProps` | `await` in the component, plus `"use cache"` |
| `getServerSideProps` | `await` inside `<Suspense>` |
| `getStaticPaths` | `generateStaticParams` |
| `pages/api/x.js` | `src/app/api/x/route.js` |
| `middleware.js` | `proxy.js` (Next 16) |
| `params.id` | `(await params).id` |
| `next lint` | `eslint` |
| `export const revalidate = 60` | `cacheLife(...)`, when Cache Components is on |
| `runtime = "edge"` | Deprecated: remove it |

## 9. Commands

| Command | Job |
|---|---|
| `npx create-next-app@latest` | New app |
| `npm run dev` | Work on it |
| `npm run build` | Make the finished version |
| `npm start` | Run the finished version |

## Quick view of each section
[Basics](01-basics/notes.md) · [Routing](02-routing/notes.md) · [File conventions](03-file-conventions/notes.md) · [Rendering](04-rendering/notes.md) · [Data fetching](05-data-fetching/notes.md) · [Styling](06-styling-and-assets/notes.md) · [API](07-api-and-backend/notes.md) · [Security](08-authentication-and-security/notes.md) · [Performance and SEO](09-performance-and-seo/notes.md) · [Testing and deployment](10-configuration-testing-deployment/notes.md) · [Practice examples](11-practice-examples/notes.md) · [Interview questions](12-interview-and-projects/notes.md)

## Test yourself
1. Which file makes `/contact` open?
2. You need `onClick`. What do you add?
3. A price list may be one hour old. What do you write?
4. Where does the text of `NEXT_PUBLIC_KEY` end up?
5. What is `middleware.js` called now?

<details><summary>Answers</summary>

1. `src/app/contact/page.js`.
2. `"use client"` on the first line of that small component.
3. `"use cache"` and `cacheLife("hours")`.
4. In the browser, where everyone can read it.
5. `proxy.js`.

</details>

**One line to remember:** folders make the pages, the server does the work, and the browser gets only what it needs.
