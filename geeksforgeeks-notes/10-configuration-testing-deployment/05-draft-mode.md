# Draft Mode
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**Draft Mode** lets an editor see unpublished content on the real site, while everyone else still sees the published page.

> **The rule:** `enable()` puts a cookie in one browser. Requests with that cookie skip the cache; all other requests do not change.

Why it is needed: published pages are made once and cached. An editor who changes a text would see the old page. A **CMS** (a website where editors write content) can open a secret link that turns Draft Mode on.

```
editor clicks Preview ─► /api/draft?secret=...&slug=hello
                              │ checks the secret, sets the cookie
                              ▼
                         /posts/hello  (fresh, with the draft text)
```

## A complete example
My "CMS" is a small file with a published and a draft title.

```bash
# .env.local
DRAFT_SECRET=change-me
```

```js
// src/lib/posts.js
import { cacheLife } from "next/cache";
import { draftMode } from "next/headers";

const posts = [
  { slug: "hello", published: "Hello, version 1", draft: "Hello, version 2" },
];

export function findPost(slug) {
  return posts.find((post) => post.slug === slug);
}

export async function getTitle(slug) {
  "use cache";
  cacheLife("max");

  const { isEnabled } = await draftMode();
  const post = findPost(slug);
  return {
    title: isEnabled ? post.draft : post.published,
    readAt: new Date().toISOString(),
  };
}
```

**1. The door: check the secret, then turn it on**

```js
// src/app/api/draft/route.js
import { draftMode } from "next/headers";
import { redirect } from "next/navigation";
import { findPost } from "@/lib/posts";

export async function GET(request) {
  const { searchParams } = new URL(request.url);
  const secret = process.env.DRAFT_SECRET;

  if (!secret || searchParams.get("secret") !== secret) {
    return new Response("Wrong secret", { status: 401 });
  }

  const post = findPost(searchParams.get("slug"));
  if (!post) return new Response("No such post", { status: 404 });

  const draft = await draftMode();
  draft.enable();
  redirect(`/posts/${post.slug}`);
}
```

**2. The page: show the content, a note, and an exit button**

```js
// src/app/posts/[slug]/page.js
import { draftMode } from "next/headers";
import { notFound, redirect } from "next/navigation";
import { findPost, getTitle } from "@/lib/posts";

export function generateStaticParams() {
  return [{ slug: "hello" }];
}

async function exitDraft() {
  "use server";
  const draft = await draftMode();
  draft.disable();
  redirect("/");
}

export default async function PostPage({ params }) {
  const { slug } = await params;
  if (!findPost(slug)) notFound();

  const { isEnabled } = await draftMode();
  const { title, readAt } = await getTitle(slug);

  return (
    <main>
      {isEnabled && (
        <form action={exitDraft}>
          Draft preview <button>Exit</button>
        </form>
      )}
      <h1>{title}</h1>
      <p>Read at {readAt}</p>
    </main>
  );
}
```

## What I saw with curl
After `next build` and `next start`:

| Request to `/posts/hello` | Title | "Read at" time |
|---|---|---|
| Normal visitor, twice | Hello, version 1 | The same both times (cached) |
| With the draft cookie, twice | Hello, version 2 | **New each time** (not cached) |
| Normal visitor again | Hello, version 1 | The old time: the cache was not touched |

The door answers like this:

```
/api/draft?secret=bad&slug=hello        → 401 Wrong secret
/api/draft?secret=change-me&slug=hello  → 307, location: /posts/hello
set-cookie: __prerender_bypass=...; Path=/; Secure; HttpOnly; SameSite=none
```

The page is also sent with a different `Cache-Control` header:

| Visitor | Header |
|---|---|
| Normal | `s-maxage=2592000, stale-while-revalidate=28944000` |
| Draft | `private, no-cache, no-store, max-age=0, must-revalidate` |

## The three parts of draftMode()

| Part | Meaning | Where it works |
|---|---|---|
| `isEnabled` | `true` when this browser has the cookie | Server Components, also inside `"use cache"` |
| `enable()` | Set the cookie | Route handler or Server Action |
| `disable()` | Delete the cookie | Route handler or Server Action |

`enable()` and `disable()` are **not** allowed inside `"use cache"`. `isEnabled` is allowed there, but `cookies()` and `headers()` are not.

## Do you need to check isEnabled?

| Your CMS | Check `isEnabled` when fetching? |
|---|---|
| Same address for draft and published text | No. Skipping the cache is enough |
| A separate address (or key) for drafts | **Yes**: choose the address with `isEnabled` |

The cookie lasts until the browser is closed, or until `disable()`. Each `next build` makes a new cookie value, so old draft cookies stop working.

## Older way
- **Next 14 and before:** `draftMode()` had no `await`: `draftMode().enable()`. Since Next 15 it is async.
- **Pages Router:** `res.setDraftMode({ enable: true })` in an API route, and before that "Preview Mode" with `res.setPreviewData({})`.

## Common mistakes
- No secret check. Then **anyone** can read your drafts.
- Redirecting to the `slug` text from the URL. A bad link could send the editor to another site. Find the post first and use **its** slug.
- Using `<Link>` to a GET route that turns Draft Mode off. Next.js can load links early, so the cookie can disappear before the click. Use a form.
- Using Draft Mode as a login. It only skips the cache.

## Quick practice
1. An editor turns Draft Mode on. What do other visitors see?
2. Why does the route handler check a secret?
3. Can you call `draft.enable()` inside a `"use cache"` function?

<details><summary>Answers</summary>

1. The normal cached, published page.
2. The address is public. Without the check, anyone could turn it on and see drafts.
3. No, it throws an error. Use a route handler or a Server Action.

</details>

**One line to remember:** Draft Mode is a cookie that makes one browser skip the cache.

---
← [MDX](04-mdx.md) | [Section overview](README.md) · [Quick view](notes.md) | [Unit Testing](06-unit-testing.md) →
