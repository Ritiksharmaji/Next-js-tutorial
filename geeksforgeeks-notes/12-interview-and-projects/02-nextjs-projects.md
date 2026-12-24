# Next.js Projects to Build
> Part of **Interview Questions and Projects** (GeeksforGeeks Next.js tutorial, section 12). Notes are in my own words.

Ten project ideas, from easy to hard. You learn Next.js by building, not only by reading.

> **The rule:** finish a small one completely before you start a big one.

## All ideas

| # | Project | Level | Main thing you learn |
|---|---|---|---|
| 1 | [Personal portfolio](#1-personal-portfolio) | Easy | Pages and layouts |
| 2 | [Markdown blog](#2-markdown-blog) | Easy | Building pages once |
| 3 | [Weather app](#3-weather-app) | Easy | Loading data in the browser |
| 4 | [To-do app with a database](#4-to-do-app-with-a-database) | Medium | Server Actions with a database |
| 5 | [Notes API for a mobile app](#5-notes-api-for-a-mobile-app) | Medium | Route handlers |
| 6 | [Members area](#6-members-area) | Medium | Login and roles |
| 7 | [Recipe site in two languages](#7-recipe-site-in-two-languages) | Medium | Languages |
| 8 | [Online shop](#8-online-shop) | Hard | Caching with tags |
| 9 | [Team dashboard](#9-team-dashboard) | Hard | Nested layouts and streaming |
| 10 | [Job board](#10-job-board) | Hard | A complete product |

## 1. Personal portfolio
**Easy.** A small site about you.

Features:
- Home, about and project list
- One page per project
- A 404 page in your style

**Routes:** `/`, `/about`, `/projects`, `/projects/[slug]`

**You learn:** Pages and layouts, links, images, fonts.

**Read first:** [Routing in Next.js](../02-routing/01-routing.md) · [Layouts (layout.js)](../03-file-conventions/02-layouts.md) · [Dynamic Route Segments](../02-routing/04-dynamic-route-segments.md) · [Image Optimization](../09-performance-and-seo/01-image-optimization.md) · [generateMetadata](../09-performance-and-seo/09-generate-metadata.md)

**One step further:** Add a sitemap and a dark mode.

## 2. Markdown blog
**Easy.** Posts are files in your project.

Features:
- List of posts, newest first
- One page per post, made at build time
- Title and description for each post

**Routes:** `/blog`, `/blog/[slug]`

**You learn:** Building pages once, MDX, metadata.

**Read first:** [generateStaticParams](../04-rendering/05-generate-static-params.md) · [MDX](../10-configuration-testing-deployment/04-mdx.md) · [Dynamic Metadata for SEO](../09-performance-and-seo/11-dynamic-metadata-for-seo.md) · [Semantics, Sitemap and robots.txt](../09-performance-and-seo/12-semantics-sitemap-robots.md)

**One step further:** Add tags with their own pages: `/blog/tag/[tag]`.

## 3. Weather app
**Easy.** Search a city and see the weather.

Features:
- Search box
- A loading state and a clear error message
- The API key stays on the server

**Routes:** `/`, `/api/weather`

**You learn:** Loading data in the browser, hiding a key, skeletons.

**Read first:** [Client-Side Data Fetching](../05-data-fetching/03-client-side-data-fetching.md) · [Environment Variables](../08-authentication-and-security/03-environment-variables.md) · [API Routes](../07-api-and-backend/01-api-routes.md) · [Skeleton Loading](../11-practice-examples/06-skeleton-loading.md)

**One step further:** Save favourite cities in `localStorage`.

## 4. To-do app with a database
**Medium.** The classic, with real storage.

Features:
- Add, tick, edit and delete
- Checks on the server
- The list updates at once

**Routes:** `/`, `/tasks/[id]/edit`

**You learn:** Server Actions with a database, form checks, refreshing cached data.

**Read first:** [Server Actions](../05-data-fetching/04-server-actions.md) · [Integrating MongoDB](../07-api-and-backend/07-integrate-mongodb.md) · [Form Validation](../11-practice-examples/04-form-validation.md) · [Caching](../09-performance-and-seo/07-caching.md)

**One step further:** Add due dates with your own date picker.

## 5. Notes API for a mobile app
**Medium.** Only a backend, no pages.

Features:
- Create, read, change and delete, with status codes
- Login with a token or key
- Search and paging

**Routes:** `/api/v1/notes`, `/api/v1/notes/[id]`

**You learn:** Route handlers, checking input, testing with curl.

**Read first:** [Building and Managing API Routes](../07-api-and-backend/02-building-and-managing-api-routes.md) · [Dynamic API Routes](../07-api-and-backend/03-dynamic-api-routes.md) · [NextRequest](../07-api-and-backend/05-next-request.md) · [Unit Testing](../10-configuration-testing-deployment/06-unit-testing.md)

**One step further:** Write tests for every status code.

## 6. Members area
**Medium.** A site with public and private parts.

Features:
- Log in and log out
- A profile page
- An admin page that only one role can open

**Routes:** `/login`, `/profile`, `/admin`

**You learn:** Login and roles, sessions, Proxy, headers.

**Read first:** [User Authentication with Auth.js (NextAuth)](../08-authentication-and-security/01-user-authentication-with-authjs.md) · [JWT and Sessions](../08-authentication-and-security/02-jwt-and-sessions.md) · [Middleware (now Proxy)](../07-api-and-backend/04-middleware.md) · [Security Headers](../08-authentication-and-security/04-security-headers.md)

**One step further:** Add login with GitHub.

## 7. Recipe site in two languages
**Medium.** The same content in English and one more language.

Features:
- Language in the address
- Filter by time or ingredient, kept in the URL
- Print-friendly page

**Routes:** `/[lang]`, `/[lang]/recipes`, `/[lang]/recipes/[slug]`

**You learn:** Languages, filters in the URL, SEO.

**Read first:** [Internationalization (i18n) Routing](../02-routing/11-internationalization.md) · [Getting the Current Route](../02-routing/09-get-current-route.md) · [Semantics, Sitemap and robots.txt](../09-performance-and-seo/12-semantics-sitemap-robots.md) · [CSS Modules and Specificity](../06-styling-and-assets/02-css-modules-specificity.md)

**One step further:** Make a picture for social media with code.

## 8. Online shop
**Hard.** Products, basket and orders, with **test** payments only.

Features:
- Product list with search and filter
- Basket kept in a cookie or database
- Checkout and a list of my orders
- Admin page to change products

**Routes:** `/products`, `/products/[slug]`, `/cart`, `/checkout`, `/orders`, `/admin/products`

**You learn:** Caching with tags, fixed and personal parts on one page, prices always read on the server.

**Read first:** [Caching](../09-performance-and-seo/07-caching.md) · [Fetching Data Faster with SSG and SSR](../04-rendering/04-ssg-and-ssr-data-fetching.md) · [Server Actions](../05-data-fetching/04-server-actions.md) · [User Authentication with Auth.js (NextAuth)](../08-authentication-and-security/01-user-authentication-with-authjs.md)

**One step further:** Refresh only one product when its price changes.

## 9. Team dashboard
**Hard.** Numbers and lists for a small company.

Features:
- A side menu that stays
- Several boxes that load on their own
- Roles: viewer and editor
- Export as CSV

**Routes:** `/dashboard`, `/dashboard/sales`, `/dashboard/team`, `/api/export`

**You learn:** Nested layouts and streaming, slow data, downloads.

**Read first:** [Nested Routes](../02-routing/03-nested-routes.md) · [loading.js](../03-file-conventions/05-loading-js.md) · [Dynamic Import](../09-performance-and-seo/05-dynamic-import.md) · [NextResponse](../07-api-and-backend/06-next-response.md)

**One step further:** Open the details of a row in a popup.

## 10. Job board
**Hard.** Companies post jobs, people apply.

Features:
- Two kinds of users
- Post, edit and close a job
- Apply with a file
- Mail when somebody applies

**Routes:** `/jobs`, `/jobs/[id]`, `/jobs/[id]/apply`, `/company/jobs`

**You learn:** A complete product, roles, uploads, tests, going live.

**Read first:** [User Authentication with Auth.js (NextAuth)](../08-authentication-and-security/01-user-authentication-with-authjs.md) · [Server Actions](../05-data-fetching/04-server-actions.md) · [Testing with Playwright](../10-configuration-testing-deployment/10-playwright-testing.md) · [Deploying a Next.js App](../10-configuration-testing-deployment/11-deploying.md)

**One step further:** Add saved searches and a daily mail.

## Which one should I take?

| You want to... | Take |
|---|---|
| Have something online this week | 1 or 3 |
| Practise the database and forms | 4 |
| Show backend skills | 5 |
| Show login and security | 6 |
| Have one big project for your CV | 8, 9 or 10 |

## How to work
1. Write down the routes on paper.
2. Build the pages with fixed data. No database yet.
3. Add loading, error and empty states.
4. Connect the real data.
5. Add login, if you need it.
6. Run `npm run build` and fix every error.
7. Put it online: [Deploying a Next.js App](../10-configuration-testing-deployment/11-deploying.md).
8. Write a README: what it does, a picture, how to start it.

## Before you show it

| Check | Why |
|---|---|
| Works on a phone | Many people will open it there |
| Every page has its own title | Search engines and browser tabs |
| Wrong addresses show a nice 404 | It looks finished |
| No secret in git or in a `NEXT_PUBLIC_` name | Everybody could read it: [Environment Variables](../08-authentication-and-security/03-environment-variables.md) |
| Forms are checked on the server | The browser check can be skipped |
| Invented data only | Real people's data does not belong in a demo |

## Common mistakes
- Starting with the online shop. It is easy to give up halfway.
- Copying a tutorial line by line. Change the topic, so you have to think.
- Writing `"use client"` at the top of every file.
- Building everything before the first `npm run build`. Build often.
- Adding ten features instead of making three work well.

**One line to remember:** small, finished and online is better than big and half done.

---
← [Interview Questions and Answers](01-interview-questions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
