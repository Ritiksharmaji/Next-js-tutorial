# Static HTML Export
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

A **static export** turns the whole site into plain files (HTML, CSS, JavaScript). Any web server can send them. Node.js is not needed.

> **The rule:** set `output: "export"`, run `next build`, and upload the `out` folder. Everything must be known at build time.

## A complete example
Static export does **not** work with Cache Components yet, so both new options are left out here.

```js old
// next.config.mjs
const nextConfig = {
  output: "export",
};

export default nextConfig;
```

```js old
// src/app/page.js
import Link from "next/link";

export default function Home() {
  return (
    <main>
      <h1>Home</h1>
      <Link href="/blog/first">First post</Link>
    </main>
  );
}
```

```js old
// src/app/blog/[slug]/page.js
export function generateStaticParams() {
  return [{ slug: "first" }, { slug: "second" }];
}

export default async function Post({ params }) {
  const { slug } = await params;
  return <h1>Post: {slug}</h1>;
}
```

```js old
// src/app/data.json/route.js
export const dynamic = "force-static";

export function GET() {
  return Response.json({ posts: 2 });
}
```

After `npx next build`, the main files in `out/` are:

```
out/
├── index.html          → /
├── 404.html            → any wrong address
├── blog/first.html     → /blog/first
├── blog/second.html    → /blog/second
├── data.json           → /data.json
├── next.svg            → copied from public/
└── _next/static/...    → CSS and JavaScript
```

(There are also `.txt` files. `<Link>` uses them to change pages without a full reload.)

To look at it, serve the folder. `next start` refuses:

```
Error: "next start" does not work with "output: export" configuration. Use "npx serve@latest out" instead.
```

## What works and what does not

| Feature | Works? | Why / what to do |
|---|---|---|
| Server Components | Yes | They run once, during the build |
| Client Components, `useState`, `fetch` in the browser | Yes | They run in the browser |
| `<Link>` | Yes | |
| Dynamic routes **with** `generateStaticParams` | Yes | One file for each value |
| Dynamic routes without it | **No** | The build does not know the values |
| `GET` route handler with `force-static` | Yes | Becomes a file |
| `POST` route handlers, Server Actions | **No** | They need a server |
| `cookies()`, `headers()` | **No** | There is no request at build time |
| `proxy.js`, `redirects`, `rewrites`, `headers` in the config | **No** | Set them on your web host |
| Revalidation (ISR), Draft Mode, intercepting routes | **No** | They need a server |
| `<Image>` with the normal loader | **No** | Images are made smaller by a server. See below |
| `cacheComponents`, `partialPrefetching` | **No** | Not supported yet |

## Some problems stop the build, some do not
I tried each one in this version:

| I used | Build result |
|---|---|
| `cacheComponents: true` | **Error:** `cacheComponents` is not yet supported with `output: 'export'` |
| A Server Action | **Error:** Server Actions are not supported with static export |
| `cookies()` | **Error:** couldn't be rendered statically because it used `cookies()` |
| `[id]` without `generateStaticParams` | **Error:** missing `generateStaticParams()` |
| A route handler without `force-static` | **Error:** not configured on route |
| `redirects` or `proxy.js` | Only a **warning**. The files are made, but the feature does nothing |
| `<Image src="/a.png">` | **No message at all**, and the picture is broken on the site |

The last one is a trap. The HTML asks for `/_next/image?url=...`, and no server is there to answer. `next dev` does show an error for it. The fix is `images: { unoptimized: true }`:

```js old
// next.config.mjs
const nextConfig = {
  output: "export",
  trailingSlash: true,
  images: { unoptimized: true },
};

export default nextConfig;
```

```js old
// src/app/logo/page.js
import Image from "next/image";

export default function LogoPage() {
  return <Image src="/next.svg" alt="Next.js logo" width={120} height={24} />;
}
```

Now the HTML has the normal address: `src="/next.svg"`.

## Useful options

| Option | Effect |
|---|---|
| `trailingSlash: true` | Makes `blog/first/index.html`, not `blog/first.html`. Simple hosts can then open `/blog/first/` |
| `basePath: "/my-repo"` | The site lives in a sub-folder, such as `name.github.io/my-repo` |
| `images: { unoptimized: true }` | `<Image>` uses the original files |
| `distDir: "dist"` | Another name for the `out` folder |

## Fresh data in a static site
The HTML is fixed, but the browser can still ask an API:

```js old
// src/app/live/page.js
"use client";
import { useEffect, useState } from "react";

export default function LivePage() {
  const [posts, setPosts] = useState(null);

  useEffect(() => {
    fetch("/data.json")
      .then((response) => response.json())
      .then((data) => setPosts(data.posts));
  }, []);

  return <p>{posts === null ? "Loading..." : `${posts} posts`}</p>;
}
```

## When to use it

| Site | Static export? | Why |
|---|---|---|
| Docs, portfolio, landing page | Yes | The same for everyone |
| A dashboard that talks to a separate API | Yes | All work is in the browser |
| Login with cookies, a shop with Server Actions | No | Needs a server |
| Thousands of pages that change every hour | No | Each change needs a new build |

Where to put the `out` folder: GitHub Pages, AWS S3 with CloudFront, Netlify, nginx, or any web host.

## Export is not the same as static rendering
A normal `next build` also makes static pages, and `next start` sends them. You need `output: "export"` only when there is **no Node.js server**. See [Static Site Generation](../04-rendering/02-static-site-generation.md).

## Older way
- **Before Next 14** you ran a second command: `next build && next export`. The command `next export` is removed.
- `exportPathMap` listed the pages by hand in the Pages Router. In the App Router use `generateStaticParams`.

## Common mistakes
- Keeping `cacheComponents: true` from the new app template.
- Opening `out/index.html` with a double click. The addresses start with `/`, so CSS does not load. Use a small web server.
- Using `<Image>` without `unoptimized` or your own loader, and not noticing the broken pictures.
- Expecting `redirects` in the config to work.

## Quick practice
1. Which folder do you upload?
2. Can an exported site have a contact form?
3. The build is green, but all `<Image>` pictures are broken. Why?

<details><summary>Answers</summary>

1. `out`.
2. Yes, if the browser sends it to an outside API or form service. A Server Action does not work.
3. The normal loader needs a server. Set `images: { unoptimized: true }` or a custom loader.

</details>

**One line to remember:** `output: "export"` gives plain files in `out`, so everything that needs a server is gone.

---
← [Deploying a Next.js App](11-deploying.md) | [Section overview](README.md) · [Quick view](notes.md) | [Migrating from Create React App](13-migrating-from-create-react-app.md) →
