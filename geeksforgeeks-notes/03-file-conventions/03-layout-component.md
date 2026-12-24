# Building a Layout Component
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

A **layout component** is a normal React component for the frame of your site: header, footer, sidebar. You write it once and use it in a `layout.js`.

> **The rule:** `layout.js` decides **where** the frame is used. The components in `src/components` decide **how it looks**.

How `layout.js` itself behaves is in [Layouts](02-layouts.md). Here we build the parts.

## The plan

```
src/
├── components/
│   ├── site-header.js
│   ├── nav-link.js        (client: knows the current page)
│   ├── site-footer.js
│   ├── site-shell.js      (puts the parts together)
│   └── site-shell.module.css
└── app/
    ├── layout.js          (uses SiteShell)
    └── about/page.js
```

## Step 1: a menu link that knows the current page
The current path is known in the browser, so this one small part is a Client Component.

```js
// src/components/nav-link.js
"use client";
import Link from "next/link";
import { usePathname } from "next/navigation";

export default function NavLink({ href, children }) {
  const pathname = usePathname();
  const active = pathname === href;
  return (
    <Link
      href={href}
      aria-current={active ? "page" : undefined}
      style={{ fontWeight: active ? "bold" : "normal" }}
    >
      {children}
    </Link>
  );
}
```

`aria-current="page"` tells screen readers which link is the current page.

## Step 2: header and footer
They stay Server Components. The links are in one list, so a new page needs one new line.

```js
// src/components/site-header.js
import NavLink from "./nav-link";

const links = [
  { href: "/", label: "Home" },
  { href: "/about", label: "About" },
];

export default function SiteHeader() {
  return (
    <header>
      <strong>Tea Shop</strong>
      <nav aria-label="Main">
        {links.map((link) => (
          <NavLink key={link.href} href={link.href}>
            {link.label}
          </NavLink>
        ))}
      </nav>
    </header>
  );
}
```

```js
// src/components/site-footer.js
export default function SiteFooter() {
  return <footer>Tea Shop, open every day from 8 to 20</footer>;
}
```

## Step 3: put the parts together
`children` is the page. `sidebar` is optional.

```css
/* src/components/site-shell.module.css */
.shell {
  min-height: 100vh;
  display: grid;
  grid-template-rows: auto 1fr auto;
}

.shell header nav {
  display: flex;
  gap: 1rem;
}

.body {
  display: flex;
  gap: 2rem;
  padding: 1rem;
}

.main {
  flex: 1;
}

@media (max-width: 600px) {
  .body {
    flex-direction: column;
  }
}
```

```js
// src/components/site-shell.js
import SiteHeader from "./site-header";
import SiteFooter from "./site-footer";
import styles from "./site-shell.module.css";

export default function SiteShell({ children, sidebar }) {
  return (
    <div className={styles.shell}>
      <SiteHeader />
      <div className={styles.body}>
        {sidebar && <aside>{sidebar}</aside>}
        <main className={styles.main}>{children}</main>
      </div>
      <SiteFooter />
    </div>
  );
}
```

`1fr` for the middle row pushes the footer to the bottom, also on a short page.

## Step 4: use it in the root layout

```js
// src/app/layout.js
import "./globals.css";
import SiteShell from "@/components/site-shell";

export const metadata = { title: "Tea Shop" };

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <SiteShell>{children}</SiteShell>
      </body>
    </html>
  );
}
```

```js
// src/app/about/page.js
export default function AboutPage() {
  return <h1>About us</h1>;
}
```

Open `/about`: header, "About us", footer, and the word **About** is bold. Click **Home**: only the middle changes, and Home becomes bold.

## A sidebar for one section only
Do not put an `if` in the root layout. Make a small component and use it in the layout of that section.

```js
// src/components/side-menu.js
import NavLink from "./nav-link";

export default function SideMenu({ title, links }) {
  return (
    <nav aria-label={title}>
      <h2>{title}</h2>
      <ul>
        {links.map((link) => (
          <li key={link.href}>
            <NavLink href={link.href}>{link.label}</NavLink>
          </li>
        ))}
      </ul>
    </nav>
  );
}
```

```js
// src/app/docs/layout.js
import SideMenu from "@/components/side-menu";

const links = [
  { href: "/docs", label: "Start" },
  { href: "/docs/brewing", label: "Brewing" },
];

export default function DocsLayout({ children }) {
  return (
    <div style={{ display: "flex", gap: "2rem" }}>
      <SideMenu title="Docs" links={links} />
      <div>{children}</div>
    </div>
  );
}
```

```js
// src/app/docs/page.js
export default function DocsPage() {
  return <h1>Start here</h1>;
}
```

```js
// src/app/docs/brewing/page.js
export default function BrewingPage() {
  return <h1>How to brew</h1>;
}
```

`/docs` has header + side menu + page + footer. `/about` has no side menu.

## Server or client?

| Part | Type | Why |
|---|---|---|
| Header, footer, shell | Server | Only text and links |
| Active link | Client | Needs `usePathname()` |
| Mobile menu button | Client | Needs a click and state |
| User name from a cookie | Server, inside `<Suspense>` | It is known only at the visit |

## One more case: dynamic pages
On a page like `/shop/[id]` without `generateStaticParams`, the path is not known at build time. Then `usePathname()` in the frame makes the build fail. Put the menu in `<Suspense>`:

```js
// src/components/safe-nav-link.js
import { Suspense } from "react";
import Link from "next/link";
import NavLink from "./nav-link";

export default function SafeNavLink({ href, children }) {
  return (
    <Suspense fallback={<Link href={href}>{children}</Link>}>
      <NavLink href={href}>{children}</NavLink>
    </Suspense>
  );
}
```

The fallback is the same link without the bold style, so nothing jumps.

## Older way
In the Pages Router you wrapped every page in `_app.js`:

```js old
// src/components/layout.js
export default function Layout({ children }) {
  return (
    <div>
      <header>Tea Shop</header>
      <main>{children}</main>
    </div>
  );
}
```

```js old
// src/pages/_app.js
import Layout from "@/components/layout";

export default function MyApp({ Component, pageProps }) {
  return (
    <Layout>
      <Component {...pageProps} />
    </Layout>
  );
}
```

```js old
// src/pages/old-about.js
export default function OldAbout() {
  return <h1>About us</h1>;
}
```

Many tutorials also write `<Layout>` inside **every page**. In the App Router do not do this. The frame would be made again on each click. Put it in `layout.js` one time.

## Common mistakes
- Calling the component file `layout.js` inside `src/app` by accident. There the name has a special meaning.
- Two `<main>` tags: one in the shell and one in the page.
- `"use client"` on the whole header for one active link.
- `usePathname()` in a Server Component. It is a hook, so it needs `"use client"`.

## Quick practice
1. The shop pages need a filter sidebar, the other pages do not. Where do you put it?
2. Why is `NavLink` a separate file?
3. `pathname === href` is false for `/docs/brewing` and the link `/docs`. How do you mark `/docs` as active for all docs pages?

<details><summary>Answers</summary>

1. In `src/app/shop/layout.js`.
2. It needs `"use client"`. In its own file, the header can stay a Server Component.
3. Use `pathname === href || pathname.startsWith(href + "/")`.

</details>

**One line to remember:** build the frame in `src/components`, use it once in `layout.js`.

---
← [Layouts (layout.js)](02-layouts.md) | [Section overview](README.md) · [Quick view](notes.md) | [template.js](04-template-js.md) →
