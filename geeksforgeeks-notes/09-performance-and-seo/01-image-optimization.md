# Image Optimization
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

**Image optimization** means sending each visitor a small copy of the picture that fits their screen, not the big original file.

> **The rule:** use `<Image>` from `next/image`, and tell it how big the picture is.

This page explains how the component works. For a checklist to use on a real project, see [Image Optimization Best Practices](02-image-optimization-best-practices.md).

## A small example
Put any photo in the `public` folder and name it `hero.jpg`.

```js
// src/app/page.js
import Image from "next/image";

export default function Home() {
  return (
    <main>
      <h1>Sunset walk</h1>
      <Image src="/hero.jpg" alt="Bridge over the sea at sunset" width={600} height={400} />
    </main>
  );
}
```

You see a normal picture. The work is in the HTML (shortened here):

```html
<img alt="Bridge over the sea at sunset" loading="lazy" width="600" height="400"
     srcSet="/_next/image?url=%2Fhero.jpg&w=640&q=75 1x,
             /_next/image?url=%2Fhero.jpg&w=1200&q=75 2x" ... />
```

The browser does not ask for `hero.jpg`. It asks `/_next/image`, which makes a smaller copy, saves it, and sends it.

## What Next.js does for you

| Job | How |
|---|---|
| Smaller size | Makes copies in several widths (`srcSet`), and the browser picks one |
| Better format | Sends WebP if the browser accepts it |
| Lazy loading | `loading="lazy"`: a picture far down the page waits until you scroll near it |
| No page jump | `width` and `height` keep the space free while the picture loads |

My test photo was 2400×1600 and **1,038 KB**. These are the copies I got from `/_next/image`:

| Width asked | Format | Size |
|---|---|---|
| 384 | WebP | 12 KB |
| 640 | WebP | 31 KB |
| 1200 | WebP | 93 KB |
| 1920 | WebP | 186 KB |

Your numbers will differ, because every photo is different.

The copy is made on the **first request**, not during the build. The second request for the same width comes from the cache.

## Three ways to give the size

| Way | Use it when | Example |
|---|---|---|
| `width` + `height` | You know the size | `width={600} height={400}` |
| Import the file | The picture is inside your project | `import logo from "./logo.png"` |
| `fill` | The parent box decides the size | `<Image fill ... />` |

`width` and `height` are the **shape** of the picture (here 3:2). CSS can still show it bigger or smaller.

```js
// src/app/sizes/page.js
import Image from "next/image";
import logo from "../../../public/next.svg"; // width and height come from the file

export default function Sizes() {
  return (
    <main>
      <Image src={logo} alt="Next.js logo" />

      {/* fill: the parent needs position: relative and a height */}
      <div style={{ position: "relative", height: 300 }}>
        <Image
          src="/hero.jpg"
          alt="Bridge over the sea at sunset"
          fill
          sizes="100vw"
          style={{ objectFit: "cover" }}
        />
      </div>
    </main>
  );
}
```

An SVG is served as it is. It can grow without losing quality, so there is nothing to shrink.

## The `sizes` prop
`sizes` tells the browser **how wide the picture will be on the page**. The browser reads it before the CSS is ready.

| You write | Copies offered in `srcSet` | Good for |
|---|---|---|
| `width` only | Two: `1x` and `2x` | A picture that always has the same size |
| `width` + `sizes` | Many: 640w, 750w, 828w ... | A picture that changes with the screen |
| `fill` without `sizes` | Many, and the browser assumes full screen width | A full-width banner only |
| `fill` + `sizes` | Many, small ones too | Cards and grids |

```jsx
sizes="(max-width: 700px) 100vw, 33vw"
```

Read it as: on screens up to 700px the picture is full width, on others it takes one third.

## When does the picture load?

| Prop | What it does | Use it for |
|---|---|---|
| nothing (default) | Loads when you scroll near it | Most pictures |
| `loading="eager"` | Loads at once | A picture visible without scrolling |
| `fetchPriority="high"` | Asks the browser to load it before other pictures. Does **not** turn off lazy loading | Together with `eager`, for the main picture |
| `preload` | Puts a `<link rel="preload">` in the `<head>` | One big hero picture that you are sure about |

Do not combine `preload` and `loading`. Pick one.

## Blur while loading
`placeholder="blur"` shows a tiny blurred copy first.

- Imported JPG, PNG, WebP or AVIF: the blur is made for you.
- Text path or remote picture: you must also pass `blurDataURL`.

## Pictures from another website
Next.js refuses unknown websites. If it did not, anyone could use your server to shrink their pictures. Allow a site in the config:

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  images: {
    remotePatterns: [new URL("https://images.example.com/blog/**")],
  },
};

export default nextConfig;
```

```js
// src/app/remote/page.js
import Image from "next/image";

export default function Remote() {
  return (
    <Image
      src="https://images.example.com/blog/tea.jpg"
      alt="A cup of tea"
      width={600}
      height={400}
    />
  );
}
```

`images.example.com` is only a placeholder, so this picture will not appear. Use your own image host.

| Picture URL | Allowed? | Why |
|---|---|---|
| `https://images.example.com/blog/tea.jpg` | Yes | Matches the pattern |
| `https://images.example.com/users/a.jpg` | **No** | Wrong folder |
| `https://other.com/blog/tea.jpg` | **No** | Wrong website |

If the site is not allowed, `next dev` shows the error *hostname ... is not configured*. `next build` does **not** warn you. In production the picture just fails with status 400.

## Older way (Next.js 15 and before)
Version 16 changed several defaults:

| Topic | Before 16 | Now |
|---|---|---|
| Main picture | `priority` | `priority` still works but is deprecated. Write `preload`, or `loading="eager"` |
| Quality | Any `quality` from 1 to 100 | Only values in `images.qualities`, and the default list is `[75]`. `quality={90}` becomes 75 |
| Cache time of a copy | 60 seconds | 4 hours (`minimumCacheTTL: 14400`) |
| Smallest width | 16 | 32 |
| Local picture with `?v=1` | Allowed | Build error until you add it to `images.localPatterns` |
| Redirects of remote pictures | No limit | At most 3 |

Two older things to replace: `images.domains` (use `remotePatterns`) and `onLoadingComplete` (use `onLoad`).

To allow more qualities, add `images: { qualities: [50, 75, 90] }` to the config.

## Common mistakes
- Leaving out `width` and `height` without `fill`. `next dev` stops with *missing required "width" property*.
- Using `fill` when the parent has no `position: relative` or no height.
- Using `fill` for small cards without `sizes`. The browser downloads a copy as wide as the screen.
- Thinking `width={600}` always shows 600px. CSS has the last word.
- Writing `/public/hero.jpg`. The path starts after `public`: `/hero.jpg`.

## Quick practice
1. Your page has `<Image src="/a.jpg" width={300} height={200} alt="A" />`. Does the browser download `a.jpg` itself?
2. A picture in a 3-column grid uses `fill`. Which prop is missing?
3. You write `quality={100}` but the picture URL says `q=75`. Why?

<details><summary>Answers</summary>

1. No. It downloads a smaller copy from `/_next/image`.
2. `sizes`, for example `sizes="33vw"`.
3. Only the values in `images.qualities` are allowed, and the default list has only 75.

</details>

**One line to remember:** give `<Image>` the size, and Next.js sends the smallest copy that fits.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [Image Optimization Best Practices](02-image-optimization-best-practices.md) →
