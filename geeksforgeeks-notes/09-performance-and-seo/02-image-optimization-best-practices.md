# Image Optimization Best Practices
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

This page is a **checklist**: go through it for each picture on a page. How `next/image` works is in [Image Optimization](01-image-optimization.md).

> **The rule:** the main picture loads first, all others load late, and no picture is bigger than its box.

## The checklist

| # | Check | Why |
|---|---|---|
| 1 | Is it `<Image>`, not `<img>`? | Small copies, WebP and lazy loading come free |
| 2 | Does `alt` say what the picture shows? | Screen readers and search engines read it |
| 3 | Is the space reserved? | The text does not jump |
| 4 | Do grid and card pictures have `sizes`? | Phones do not download desktop pictures |
| 5 | Does only the **main** picture load early? | If everything is first, nothing is first |
| 6 | Is the quality normal? | 75 is enough for most photos |
| 7 | Is the list of allowed websites narrow? | Strangers can't use your server |
| 8 | Is the page still a Server Component? | `<Image>` does not need `"use client"` |

## One page, before and after
A shop page: one big banner and a grid of products.

**Before** (works, but slow. Not run here):

```js no-run
// src/app/page.js
export default function Shop() {
  return (
    <main>
      <img src="/hero.jpg" />
      <div className="grid">
        <img src="/cup.jpg" />
        <img src="/bowl.jpg" />
      </div>
    </main>
  );
}
```

Every visitor downloads every original file at once. There is no `alt`, and the text jumps when each picture arrives.

**After:** put three photos in `public`: `hero.jpg`, `cup.jpg` and `bowl.jpg`.

```css
/* src/app/shop.module.css */
.banner {
  position: relative;
  height: 400px;
}
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
.card {
  position: relative;
  aspect-ratio: 1;
}
.cover {
  object-fit: cover;
}
@media (max-width: 700px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
```

```js
// src/app/page.js
import Image from "next/image";
import styles from "./shop.module.css";

const products = [
  { id: 1, name: "Blue cup", photo: "/cup.jpg" },
  { id: 2, name: "Clay bowl", photo: "/bowl.jpg" },
];

export default function Shop() {
  return (
    <main>
      <div className={styles.banner}>
        <Image
          src="/hero.jpg"
          alt="Potter shaping a cup on a wheel"
          fill
          sizes="100vw"
          preload
          className={styles.cover}
        />
      </div>

      <div className={styles.grid}>
        {products.map((p) => (
          <div key={p.id} className={styles.card}>
            <Image
              src={p.photo}
              alt={p.name}
              fill
              sizes="(max-width: 700px) 100vw, 33vw"
              className={styles.cover}
            />
          </div>
        ))}
      </div>
    </main>
  );
}
```

## The checks one by one

### Good `alt` text

| Picture | Bad | Good |
|---|---|---|
| Product photo | `alt="image1"` | `alt="Blue cup with a white handle"` |
| Logo that links home | `alt="logo"` | `alt="Clay Shop home"` |
| Only decoration | `alt="green line"` | `alt=""` |

An empty `alt=""` tells a screen reader to skip the picture. Leaving `alt` out is different, and it is wrong.

### No jumping text
Text that jumps while a page loads is called **layout shift**. Reserve the space:

- fixed picture: `width` and `height`
- `fill` picture: give the parent a `height` or an `aspect-ratio`, as `.card` does above

If CSS changes the width, let the height follow:

```jsx
<Image src="/cup.jpg" alt="Blue cup" width={600} height={600}
       style={{ width: "100%", height: "auto" }} />
```

### Match `sizes` to your CSS
Look at the CSS and answer: how wide is the picture on a phone, and how wide on a laptop?

| Layout | `sizes` |
|---|---|
| Full-width banner | `100vw` |
| 1 column on phones, 3 on laptops | `(max-width: 700px) 100vw, 33vw` |
| Content column, never wider than 800px | `(max-width: 800px) 100vw, 800px` |
| Always 48px (avatar) | No `sizes`; use `width={48} height={48}` |

What it saves, on a 1440px wide normal screen with my test photo:

| Card picture | Browser thinks it needs | Copy used | Size |
|---|---|---|---|
| `fill`, no `sizes` | 1440px | 1920 | 186 KB |
| `fill`, `sizes="33vw"` | 475px | 640 | 31 KB |

I took the sizes from `/_next/image`. The copy is the next width that is big enough.

### Load only the main picture early
The biggest thing visible first is the **LCP** element (Largest Contentful Paint). It is often the banner, and Google measures how fast it appears.

| Picture | What to write |
|---|---|
| The one banner | `preload` |
| Phones and laptops show different main pictures | `loading="eager"` with `fetchPriority="high"`, not `preload` |
| Everything below | Nothing. Lazy is the default |

### Quality and format

| Setting | Advice |
|---|---|
| `quality` | Keep 75. Add `images.qualities` only if you see a problem |
| WebP | Default. Good for most sites |
| AVIF | `images.formats: ["image/avif", "image/webp"]`. Files are smaller, but the first request is slower and both kinds are stored |
| SVG icons | Served as they are |
| Animated GIF | Add `unoptimized`, or use a short video |

### Allow only what you need
```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "cdn.example.com",
        port: "",
        pathname: "/shop/**",
        search: "",
      },
    ],
  },
};

export default nextConfig;
```

| Pattern | Safe? | Why |
|---|---|---|
| host + folder, as above | Yes | Only your pictures |
| `hostname: "**"` | **No** | Any website can use your server |

## How to check your page
1. Open DevTools → **Network** → **Img** and reload.
2. Pictures below the screen should not be there until you scroll.
3. Click one: the type should be `webp`, and the size should look right.
4. Run **Lighthouse** on `next build` + `next start`, not on `next dev`.

## Older way
In Next 15 code the banner has `priority`. In version 16 write `preload`. Old code with `images: { domains: ["cdn.example.com"] }` should move to `remotePatterns`, because `domains` can't limit the folder.

## Common mistakes
- Putting `preload` on every picture. They all fight for the same network.
- Making the page a Client Component just to show a picture. You need that only for functions such as `onLoad`.
- Uploading a 6000px photo to `public`. Next.js shrinks it, but the first visitor waits longer. About 2400px is plenty.
- Copying `sizes="33vw"` to a page that has two columns.
- Testing speed in `next dev`.

## Quick practice
1. A footer has a payment-cards picture. Should it have `preload`?
2. A blog text column is at most 700px wide. Write `sizes` for its pictures.
3. A decorative wave sits between two sections. What is its `alt`?

<details><summary>Answers</summary>

1. No. It is at the bottom, so lazy loading is right.
2. `sizes="(max-width: 700px) 100vw, 700px"`
3. `alt=""`

</details>

**One line to remember:** preload one, lazy-load the rest, and write `sizes` that match your CSS.

---
← [Image Optimization](01-image-optimization.md) | [Section overview](README.md) · [Quick view](notes.md) | [Code Splitting](03-code-splitting.md) →
