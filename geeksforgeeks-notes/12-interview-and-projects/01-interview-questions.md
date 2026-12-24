# Interview Questions and Answers
> Part of **Interview Questions and Projects** (GeeksforGeeks Next.js tutorial, section 12). Notes are in my own words.

54 common Next.js questions, in the same order as the sections of these notes. All answers are for **Next.js 16** with the App Router.

**How to use this page:** say your answer aloud first, then open the hidden one. If you were wrong, follow the link.

## Basics

**1. What is Next.js?**
<details><summary>Answer</summary>

A framework built on React. React gives you components; Next.js adds routing, rendering on the server, data loading, caching, image and font help, and a build.

More: [Introduction to Next.js](../01-basics/01-next-js-introduction.md)
</details>

**2. What is the difference between React and Next.js?**
<details><summary>Answer</summary>

React is a library for the user interface. For routing, server rendering and building you choose extra tools. Next.js brings them together with fixed file rules.

More: [Next.js vs React](../01-basics/06-nextjs-vs-reactjs.md)
</details>

**3. What is the App Router, and what was before it?**
<details><summary>Answer</summary>

The App Router uses the `app` folder and Server Components. The older **Pages Router** uses the `pages` folder. Both still work, but new apps use `app`.

More: [Folder Structure](../01-basics/05-folder-structure.md)
</details>

**4. How do you start a new app, and what do `dev`, `build` and `start` do?**
<details><summary>Answer</summary>

`npx create-next-app@latest`. `next dev` is for writing code, `next build` makes the finished version, and `next start` runs that finished version.

More: [create-next-app and Your First Application](../01-basics/04-create-next-app-first-application.md)
</details>

**5. Which tool bundles the code in Next.js 16?**
<details><summary>Answer</summary>

**Turbopack**, for both `dev` and `build`. Before version 16 the default was Webpack.

More: [Installing Next.js](../01-basics/03-installation.md)
</details>

## Routing

**6. How does Next.js decide the URL of a page?**
<details><summary>Answer</summary>

By the folders. `src/app/shop/cart/page.js` is `/shop/cart`. A folder without `page.js` (or `route.js`) has no URL.

More: [Routing in Next.js](../02-routing/01-routing.md)
</details>

**7. What is a dynamic route?**
<details><summary>Answer</summary>

A folder in square brackets, such as `[id]`. It matches any value, and you read it with `await params`.

More: [Dynamic Route Segments](../02-routing/04-dynamic-route-segments.md)
</details>

**8. What is the difference between `[...slug]` and `[[...slug]]`?**
<details><summary>Answer</summary>

Both match many parts. Only the double brackets also match the address with **no** part.

More: [Optional Catch-all Routes](../02-routing/06-optional-catch-all-routes.md)
</details>

**9. `<Link>` or `<a>`?**
<details><summary>Answer</summary>

`<Link>` for pages in your app: it changes the page without a full reload and loads pages in advance. `<a>` for other websites.

More: [Linking Between Pages](../02-routing/07-linking-between-pages.md)
</details>

**10. When do you use `useRouter`?**
<details><summary>Answer</summary>

When code must change the page, for example after saving. It works only in Client Components and comes from `next/navigation`.

More: [Navigating Between Pages in Code](../02-routing/08-navigate-between-pages.md)
</details>

**11. What is the difference between `redirect` and `permanentRedirect`?**
<details><summary>Answer</summary>

`redirect` is temporary, `permanentRedirect` is permanent (308), so browsers and search engines remember it.

More: [Redirects](../02-routing/10-redirects.md)
</details>

## File Conventions

**12. What does `layout.js` do?**
<details><summary>Answer</summary>

It wraps the pages below it. It stays in place when you move between those pages, so its state is kept.

More: [Layouts (layout.js)](../03-file-conventions/02-layouts.md)
</details>

**13. How is `template.js` different from `layout.js`?**
<details><summary>Answer</summary>

A template is made new when you move to another page below it, so state and effects start again.

More: [template.js](../03-file-conventions/04-template-js.md)
</details>

**14. What does `loading.js` do?**
<details><summary>Answer</summary>

It shows something at once while the page is loading. Next.js puts the page inside `<Suspense>` with this file as the fallback.

More: [loading.js](../03-file-conventions/05-loading-js.md)
</details>

**15. How do you show a 404?**
<details><summary>Answer</summary>

Call `notFound()`. Next.js then shows the nearest `not-found.js`.

More: [not-found.js](../03-file-conventions/06-not-found-js.md)
</details>

**16. Why must `error.js` be a Client Component?**
<details><summary>Answer</summary>

It uses React's error boundary in the browser, and it gets a function to try again.

More: [File Conventions Overview](../03-file-conventions/01-file-conventions.md)
</details>

**17. Can one folder have `page.js` and `route.js`?**
<details><summary>Answer</summary>

No. Both would answer the same address.

More: [route.js](../03-file-conventions/08-route-js.md)
</details>

## Rendering

**18. What is a Server Component?**
<details><summary>Answer</summary>

A component that runs only on the server. It can read a database and keep secrets, and its code is not sent to the browser. It is the default in `app`.

More: [Server Components](../04-rendering/01-server-components.md)
</details>

**19. When do you need `"use client"`?**
<details><summary>Answer</summary>

For state, effects, click handlers and browser things such as `localStorage`. Put it as low in the tree as you can.

More: [Server Components](../04-rendering/01-server-components.md)
</details>

**20. Does a Client Component also run on the server?**
<details><summary>Answer</summary>

Yes. For the first page load it is usually turned into HTML on the server, and then it becomes interactive in the browser.

More: [Server Components](../04-rendering/01-server-components.md)
</details>

**21. What is the difference between SSG and SSR?**
<details><summary>Answer</summary>

**SSG**: the HTML is made once, at build time. **SSR**: it is made for every request.

More: [Server-Side Rendering (SSR)](../04-rendering/03-server-side-rendering.md)
</details>

**22. What is hydration?**
<details><summary>Answer</summary>

React takes the HTML from the server and attaches the click handlers and state. If the browser's first result is different, you get a hydration error.

More: [Server-Side Rendering (SSR)](../04-rendering/03-server-side-rendering.md)
</details>

**23. What is Partial Prerendering?**
<details><summary>Answer</summary>

One page with both: a fixed part is ready at once, and the parts inside `<Suspense>` follow for each request. With Cache Components on, this is how pages work.

More: [Fetching Data Faster with SSG and SSR](../04-rendering/04-ssg-and-ssr-data-fetching.md)
</details>

**24. What does `generateStaticParams` do?**
<details><summary>Answer</summary>

It lists values for a dynamic route, so those pages are made during the build.

More: [generateStaticParams](../04-rendering/05-generate-static-params.md)
</details>

## Data Fetching

**25. Where do you load data in the App Router?**
<details><summary>Answer</summary>

Best in an `async` Server Component, close to where it is shown.

More: [Data Fetching Methods](../05-data-fetching/01-data-fetching-methods.md)
</details>

**26. How do you load two things at the same time?**
<details><summary>Answer</summary>

Start both and wait together: `await Promise.all([getUser(), getOrders()])`. Two `await` lines in a row are slower.

More: [Fetching Data from an API](../05-data-fetching/02-fetching-data-from-an-api.md)
</details>

**27. When is loading in the browser better?**
<details><summary>Answer</summary>

When data changes while the user looks at it, or depends on typing: live search, prices, endless lists.

More: [Client-Side Data Fetching](../05-data-fetching/03-client-side-data-fetching.md)
</details>

**28. What is a Server Action?**
<details><summary>Answer</summary>

An `async` function marked with `"use server"`. A form or button can call it, and it runs on the server.

More: [Server Actions](../05-data-fetching/04-server-actions.md)
</details>

**29. Is a Server Action safe by itself?**
<details><summary>Answer</summary>

No. Anyone can send a request to it. Check the login and the input inside.

More: [Server Actions](../05-data-fetching/04-server-actions.md)
</details>

## Styling and Assets

**30. What are CSS Modules?**
<details><summary>Answer</summary>

Files named `x.module.css`. Class names are made unique, so two files can both use `.title`.

More: [CSS Modules and Specificity](../06-styling-and-assets/02-css-modules-specificity.md)
</details>

**31. Why do some CSS-in-JS libraries need `"use client"`?**
<details><summary>Answer</summary>

They work with React context or state while rendering, and that does not exist in Server Components.

More: [CSS-in-JS](../06-styling-and-assets/05-css-in-js.md)
</details>

**32. Why use `next/font`?**
<details><summary>Answer</summary>

It serves the fonts from your own site and reserves the right space, so text jumps less and the browser does not ask Google.

More: [Fonts](../06-styling-and-assets/08-fonts.md)
</details>

**33. Where do fixed files go?**
<details><summary>Answer</summary>

In `public`. The file `public/logo.png` has the address `/logo.png`.

More: [Static File Serving](../06-styling-and-assets/09-static-file-serving.md)
</details>

## API and Backend

**34. How do you make an API endpoint?**
<details><summary>Answer</summary>

A `route.js` file that exports functions such as `GET` and `POST`.

More: [API Routes](../07-api-and-backend/01-api-routes.md)
</details>

**35. Server Action or route handler?**
<details><summary>Answer</summary>

Server Action for forms in your own app. Route handler when something else calls you: a mobile app, a webhook, another site.

More: [API Routes](../07-api-and-backend/01-api-routes.md)
</details>

**36. What happened to Middleware?**
<details><summary>Answer</summary>

In Next.js 16 it is called **Proxy**: `proxy.js` with a function `proxy`. It runs on Node.js, before the page.

More: [Middleware (now Proxy)](../07-api-and-backend/04-middleware.md)
</details>

**37. What is the difference between a redirect and a rewrite?**
<details><summary>Answer</summary>

Redirect: the address changes. Rewrite: the address stays, and another page is shown.

More: [Middleware (now Proxy)](../07-api-and-backend/04-middleware.md)
</details>

**38. How do you avoid too many database connections in development?**
<details><summary>Answer</summary>

Keep one client on `globalThis`, because files are loaded again after each save.

More: [Integrating MongoDB](../07-api-and-backend/07-integrate-mongodb.md)
</details>

## Authentication and Security

**39. Where should you check the login?**
<details><summary>Answer</summary>

Next to the data: in the page, action or route. Proxy may do a quick first check, but not the only one.

More: [User Authentication with Auth.js (NextAuth)](../08-authentication-and-security/01-user-authentication-with-authjs.md)
</details>

**40. JWT or server session?**
<details><summary>Answer</summary>

JWT: the data is in a signed cookie, no database read. Server session: only an id is in the cookie, so you can end it at once.

More: [JWT and Sessions](../08-authentication-and-security/02-jwt-and-sessions.md)
</details>

**41. What does `NEXT_PUBLIC_` do?**
<details><summary>Answer</summary>

It copies the value into the browser code during the build. Never use it for a secret.

More: [Environment Variables](../08-authentication-and-security/03-environment-variables.md)
</details>

**42. What is a Content Security Policy?**
<details><summary>Answer</summary>

A header that lists where scripts, images and other files may come from. The browser blocks the rest.

More: [Security Headers](../08-authentication-and-security/04-security-headers.md)
</details>

## Performance and SEO

**43. What does `next/image` do for you?**
<details><summary>Answer</summary>

It sends a fitting size and a modern format, loads images late when they are off the screen, and keeps the space free so the page does not jump.

More: [Image Optimization](../09-performance-and-seo/01-image-optimization.md)
</details>

**44. What is code splitting?**
<details><summary>Answer</summary>

The browser gets only the JavaScript for the current page. Next.js does this per route. With `next/dynamic` you can split more.

More: [Code Splitting](../09-performance-and-seo/03-code-splitting.md)
</details>

**45. How does caching work with Cache Components?**
<details><summary>Answer</summary>

Nothing is cached until you say so. Write `"use cache"` in a function or component, set the time with `cacheLife`, and give it a name with `cacheTag`.

More: [Caching](../09-performance-and-seo/07-caching.md)
</details>

**46. `updateTag` or `revalidateTag`?**
<details><summary>Answer</summary>

`updateTag("posts")`: only in Server Actions, and the user sees the new data at once. `revalidateTag("posts", "max")`: also in route handlers; old data may be shown while new data loads.

More: [Caching](../09-performance-and-seo/07-caching.md)
</details>

**47. How do you set the page title?**
<details><summary>Answer</summary>

Export `metadata`, or `generateMetadata` when it depends on data. Only in Server Components.

More: [generateMetadata](../09-performance-and-seo/09-generate-metadata.md)
</details>

## Configuration, Testing and Deployment

**48. How do you check types and code style?**
<details><summary>Answer</summary>

Next.js supports TypeScript out of the box. `next lint` was removed in version 16, so run ESLint directly.

More: [ESLint](../10-configuration-testing-deployment/02-eslint.md)
</details>

**49. Which test for what?**
<details><summary>Answer</summary>

Vitest or Jest for functions and small components. Playwright or Cypress for real pages, also for `async` Server Components.

More: [Unit Testing](../10-configuration-testing-deployment/06-unit-testing.md)
</details>

**50. How can you deploy?**
<details><summary>Answer</summary>

On a Node.js server, in a Docker container, on a platform such as Vercel, or as plain files with `output: "export"`.

More: [Deploying a Next.js App](../10-configuration-testing-deployment/11-deploying.md)
</details>

**51. What does a static export **not** support?**
<details><summary>Answer</summary>

Everything that needs a server for each request: Server Actions, Proxy, cookies, and `next/image` with its default loader.

More: [Static HTML Export](../10-configuration-testing-deployment/12-static-html-export.md)
</details>

## Practice Examples

**52. How do you check a form well?**
<details><summary>Answer</summary>

Twice: in the browser for quick help, and on the server for safety. The browser check can be skipped by anyone.

More: [Form Validation](../11-practice-examples/04-form-validation.md)
</details>

**53. Skeleton or spinner?**
<details><summary>Answer</summary>

A skeleton shows the shape of the coming content and suits whole pages. A spinner suits short waits, such as a button.

More: [Skeleton Loading](../11-practice-examples/06-skeleton-loading.md)
</details>

**54. How do you build a popup without a library?**
<details><summary>Answer</summary>

With the HTML `<dialog>` element and `showModal()`. It handles the Escape key and keeps the focus inside.

More: [Popup](../11-practice-examples/07-popup.md)
</details>

## Answers that changed
Interviewers often use older questions. Know both sides:

| Topic | Older answer | Next.js 16 |
|---|---|---|
| Data in a page | `getStaticProps`, `getServerSideProps` | `async` Server Component |
| Code before a request | `middleware.js`, Edge runtime | `proxy.js`, Node.js |
| `params`, `cookies()` | Plain values | Promises: use `await` |
| Caching | `fetch` was cached by default (version 14) | Nothing is, until you write `"use cache"` |
| Make a page fresh every N seconds | `export const revalidate = 60` | `"use cache"` + `cacheLife` |
| Bundler | Webpack | Turbopack |
| API | `pages/api` | `route.js` |

## Tips for the interview
- Start with one plain sentence, then give an example from your own project.
- Say **why** you would choose something, not only what it is.
- If you know only the older way, say so: "In version 14 it was..., now it is...".
- Not sure? Say what you would check in the documentation. That is better than guessing.
- Have one project ready to show: see [Next.js Projects to Build](02-nextjs-projects.md).

**One line to remember:** answer in one simple sentence, then prove it with an example.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Next.js Projects to Build](02-nextjs-projects.md) →
