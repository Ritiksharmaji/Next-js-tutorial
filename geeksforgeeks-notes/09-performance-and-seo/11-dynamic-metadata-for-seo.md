# Dynamic Metadata for SEO
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

**SEO** (search engine optimization) means helping Google and others find and understand your pages. **Dynamic metadata** means every page gets its **own** title, description and picture from its data.

> **The rule:** each post has one source of data, and the page, the tags and the share picture all read from it.

This page builds a small, complete setup for a **blog**. The function itself is explained in [generateMetadata](09-generate-metadata.md).

## What we build

| File | Job |
|---|---|
| `src/lib/site.js` | Site name and address, in one place |
| `src/lib/posts.js` | The posts |
| `src/app/layout.js` | Tags for the whole site |
| `src/app/blog/[slug]/page.js` | Tags and structured data for one post |
| `src/app/blog/[slug]/opengraph-image.js` | The share picture of one post |

## Step 1: the data

```js
// src/lib/site.js
export const site = {
  name: "Slow Kitchen",
  url: process.env.NEXT_PUBLIC_SITE_URL ?? "https://kitchen.example.com",
  description: "Simple recipes for busy evenings.",
};
```

```js
// src/lib/posts.js
import { cacheLife, cacheTag } from "next/cache";

const posts = [
  {
    slug: "lemon-rice",
    title: "Lemon Rice in 15 Minutes",
    summary: "A bright rice dish with lemon, peanuts and curry leaves.",
    author: "Asha Rao",
    published: "2026-03-02",
    updated: "2026-04-10",
  },
  {
    slug: "soft-roti",
    title: "How to Make Soft Roti",
    summary: "Three small tricks that keep roti soft for hours.",
    author: "Ravi Nair",
    published: "2026-05-20",
    updated: "2026-05-20",
  },
];

export async function getPosts() {
  "use cache";
  cacheLife("days");
  cacheTag("posts");
  return posts; // a real app would read a database here
}

export async function getPost(slug) {
  const all = await getPosts();
  return all.find((post) => post.slug === slug);
}
```

## Step 2: the whole site

```js
// src/app/layout.js
import { site } from "@/lib/site";

export const metadata = {
  metadataBase: new URL(site.url),
  title: { default: site.name, template: `%s | ${site.name}` },
  description: site.description,
  openGraph: { siteName: site.name, type: "website", locale: "en_IN" },
  twitter: { card: "summary_large_image" },
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

## Step 3: one post

```js
// src/app/blog/[slug]/page.js
import { notFound } from "next/navigation";
import { getPost, getPosts } from "@/lib/posts";
import { site } from "@/lib/site";

export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map(({ slug }) => ({ slug }));
}

export async function generateMetadata({ params }) {
  const { slug } = await params;
  const post = await getPost(slug);
  if (!post) notFound();

  return {
    title: post.title,
    description: post.summary,
    authors: [{ name: post.author }],
    alternates: { canonical: `/blog/${slug}` },
    openGraph: {
      type: "article",
      siteName: site.name,
      title: post.title,
      description: post.summary,
      url: `/blog/${slug}`,
      publishedTime: post.published,
      modifiedTime: post.updated,
      authors: [post.author],
    },
  };
}

export default async function PostPage({ params }) {
  const { slug } = await params;
  const post = await getPost(slug);
  if (!post) notFound();

  const jsonLd = {
    "@context": "https://schema.org",
    "@type": "BlogPosting",
    headline: post.title,
    description: post.summary,
    datePublished: post.published,
    dateModified: post.updated,
    author: { "@type": "Person", name: post.author },
    mainEntityOfPage: `${site.url}/blog/${slug}`,
  };

  return (
    <article>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(jsonLd).replace(/</g, "\\u003c"),
        }}
      />
      <h1>{post.title}</h1>
      <p>
        By {post.author}, <time dateTime={post.published}>{post.published}</time>
      </p>
      <p>{post.summary}</p>
    </article>
  );
}
```

`siteName` is written again because a page's `openGraph` replaces the layout's `openGraph`.

## Step 4: the share picture

```js
// src/app/blog/[slug]/opengraph-image.js
import { ImageResponse } from "next/og";
import { getPost } from "@/lib/posts";
import { site } from "@/lib/site";

export const alt = "Title of the post on an orange card";
export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

export default async function Image({ params }) {
  const { slug } = await params;
  const post = await getPost(slug);

  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          flexDirection: "column",
          justifyContent: "space-between",
          padding: 80,
          background: "#c2410c",
          color: "white",
        }}
      >
        <div style={{ fontSize: 80 }}>{post ? post.title : site.name}</div>
        <div style={{ fontSize: 40 }}>{site.name}</div>
      </div>
    ),
    size
  );
}
```

You don't add this picture to `generateMetadata`. The file name is enough.

## Check the result
Build, start, and read the HTML:

```bash
curl -s http://localhost:3000/blog/lemon-rice
```

The important tags, from my run:

```html
<title>Lemon Rice in 15 Minutes | Slow Kitchen</title>
<meta name="description" content="A bright rice dish with lemon, peanuts and curry leaves."/>
<link rel="canonical" href="https://kitchen.example.com/blog/lemon-rice"/>
<meta property="og:title" content="Lemon Rice in 15 Minutes"/>
<meta property="og:type" content="article"/>
<meta property="article:published_time" content="2026-03-02"/>
<meta property="og:image" content="https://kitchen.example.com/blog/lemon-rice/opengraph-image?f7dd..."/>
<meta name="twitter:card" content="summary_large_image"/>
<meta name="twitter:title" content="Lemon Rice in 15 Minutes"/>
```

## What each part does for you

| Part | Who reads it | Result |
|---|---|---|
| `title` | Google, browser tab | The blue link in the results |
| `description` | Google | Often the text below the link. Google may choose other text |
| `canonical` | Google | `/blog/lemon-rice?ref=mail` counts as the same page |
| `og:*` and the picture | WhatsApp, LinkedIn, Facebook | A card with title and picture |
| `twitter:card` | X | A big picture. Title and text are taken from `openGraph` |
| JSON-LD | Google | Facts in a fixed format: author, dates. It can give a richer result |

**JSON-LD** is a small block of JSON inside a `<script>` tag. Use a plain `<script>`, not `next/script`, because it is data and not a program. The `.replace(/</g, ...)` part stops text like `</script>` inside a post from breaking the page.

## Good titles and descriptions

| | Bad | Good |
|---|---|---|
| Title | `Post` | `Lemon Rice in 15 Minutes` |
| Title | Same on all pages | Different on every page |
| Description | `Welcome to my blog` | `A bright rice dish with lemon, peanuts and curry leaves.` |

There is no fixed limit, but long text is cut in the results. About 60 letters for a title and 150 for a description usually fit.

## Pages that should not be in Google
Search results, carts and account pages have no value there:

```js
// src/app/cart/page.js
export const metadata = {
  title: "Your cart",
  robots: { index: false, follow: true },
};

export default function Cart() {
  return <h1>Your cart</h1>;
}
```

This makes `<meta name="robots" content="noindex, follow"/>`.

## A post that does not exist
`notFound()` shows the not-found page and adds `<meta name="robots" content="noindex"/>`, so Google does not keep it.

The status code can surprise you. For `/blog/none` I got:

| Visitor | First visit | Second visit |
|---|---|---|
| Browser or Googlebot | 200 | 404 |
| Twitterbot | 404 | 404 |

On the first visit Next.js has already started to send the page when it learns that the post is missing, so it can't change the 200 any more. The `noindex` tag is there in all cases.

## Check it with real tools
These need a public site, so I did not run them here:

- **Google Search Console** → URL inspection: what Google sees
- **Rich Results Test**: is the JSON-LD correct?
- The share preview tools of Facebook and LinkedIn

You also need a sitemap and `robots.txt`: see [Semantics, Sitemap and robots.txt](12-semantics-sitemap-robots.md).

## Older way
Older blogs use `next/head` with hand-written tags, or the package `next-seo`. In the App Router you need neither. In Next 14 code you will see `params.slug` without `await`.

## Common mistakes
- `localhost` or a preview address in `metadataBase` on the live site. Set `NEXT_PUBLIC_SITE_URL` before the build.
- The same canonical (for example `/`) in the root layout. Then every page says "my main address is the home page".
- Loading the title in `useEffect`. Many bots never see it.
- JSON-LD that says something the visitor can't see on the page.
- A `keywords` list full of words. Google ignores it.

## Quick practice
1. Two links open the same post: `/blog/soft-roti` and `/blog/soft-roti?from=home`. Which tag helps?
2. The title of a post changes in the database. How many places must you edit in this setup?
3. Where does the share picture's address in the `<head>` come from?

<details><summary>Answers</summary>

1. The canonical tag.
2. None in the code. All parts read the same post. Refresh the cache with the tag `posts`.
3. From the file `opengraph-image.js`, joined with `metadataBase`.

</details>

**One line to remember:** one post object feeds the page, the tags, the picture and the JSON-LD.

---
← [generateImageMetadata](10-generate-image-metadata.md) | [Section overview](README.md) · [Quick view](notes.md) | [Semantics, Sitemap and robots.txt](12-semantics-sitemap-robots.md) →
