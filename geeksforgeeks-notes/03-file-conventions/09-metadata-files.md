# Metadata Files
> Part of **File Conventions** (GeeksforGeeks Next.js tutorial, section 3). Notes are in my own words.

**Metadata files** give information **about** your site: the tab icon, the picture for shared links, the list of pages for search engines.

> **The rule:** put a file with the right name in `src/app`. Next.js serves it and writes the needed tags in `<head>`.

Metadata = data about data. The visitor does not read it, but browsers, Google and WhatsApp do.

## The files

| File | Who uses it | Where |
|---|---|---|
| `favicon.ico` | Browser tab | Only `src/app/` |
| `icon.png`, `icon.svg`, `icon.js` | Browser tab | Any folder |
| `apple-icon.png`, `apple-icon.js` | iPhone home screen | Any folder |
| `opengraph-image.png`, `.js` | Link preview in chats and social apps | Any folder |
| `twitter-image.png`, `.js` | Link preview on X | Any folder |
| `robots.txt`, `robots.js` | Search engine robots | Only `src/app/` |
| `sitemap.xml`, `sitemap.js` | Search engines | `src/app/` (or a section) |
| `manifest.json`, `manifest.js` | "Install this site as an app" | Only `src/app/` |

An icon or image in a lower folder is used for that folder and the pages below it. The nearest file wins.

## Two ways: a ready file or code

| | Ready file | Code (`.js`) |
|---|---|---|
| Example | `icon.png` | `icon.js` |
| Use when | The picture or text is fixed | It is made from data |
| Work | Copy the file. Done | A function that returns the result |

**Ready file:** copy your logo to `src/app/icon.png`. No code, no `<link>` tag.

## Example with code

### 1. Icon
`ImageResponse` turns simple JSX into a PNG picture.

```js
// src/app/icon.js
import { ImageResponse } from "next/og";

export const size = { width: 32, height: 32 };
export const contentType = "image/png";

export default function Icon() {
  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: "green",
          color: "white",
          fontSize: 24,
        }}
      >
        T
      </div>
    ),
    size
  );
}
```

### 2. Picture for shared links
The normal size is 1200 x 630.

```js
// src/app/about/opengraph-image.js
import { ImageResponse } from "next/og";

export const alt = "About the tea shop";
export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

export default function Image() {
  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: "white",
          fontSize: 100,
        }}
      >
        About the tea shop
      </div>
    ),
    size
  );
}
```

```js
// src/app/layout.js
export const metadata = {
  metadataBase: new URL("https://tea.example.com"),
  title: "Tea Shop",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

```js
// src/app/about/page.js
export const metadata = { title: "About us" };

export default function AboutPage() {
  return <h1>About us</h1>;
}
```

`metadataBase` is your real domain. Preview pictures need a full URL. Set it once, in the root layout.

### 3. robots and sitemap

```js
// src/app/robots.js
export default function robots() {
  return {
    rules: { userAgent: "*", allow: "/", disallow: "/account/" },
    sitemap: "https://tea.example.com/sitemap.xml",
  };
}
```

```js
// src/app/sitemap.js
export default function sitemap() {
  return [
    { url: "https://tea.example.com/", lastModified: "2026-12-01" },
    { url: "https://tea.example.com/about", lastModified: "2026-11-15" },
  ];
}
```

### 4. Manifest

```js
// src/app/manifest.js
export default function manifest() {
  return {
    name: "Tea Shop",
    short_name: "Tea",
    start_url: "/",
    display: "standalone",
    background_color: "#ffffff",
    theme_color: "#008000",
    icons: [{ src: "/icon", sizes: "32x32", type: "image/png" }],
  };
}
```

## What you get
After `next build`, all of them are in the table with `○`: they are made once.

Open `/robots.txt`:

```
User-Agent: *
Allow: /
Disallow: /account/

Sitemap: https://tea.example.com/sitemap.xml
```

And in the `<head>` of `/about` (shortened; the real links also have a code after `?`):

```html
<link rel="manifest" href="/manifest.webmanifest"/>
<meta property="og:image" content="https://tea.example.com/about/opengraph-image"/>
<meta property="og:image:alt" content="About the tea shop"/>
<link rel="icon" href="/icon" type="image/png" sizes="32x32"/>
```

You did not write any of these tags.

Note the name: `robots.js` is served as `/robots.txt`, `sitemap.js` as `/sitemap.xml`, and `manifest.js` as `/manifest.webmanifest`.

## Metadata file or `metadata` export?

| What | Where |
|---|---|
| Title, description | `export const metadata` in `page.js` or `layout.js` |
| Icons, preview pictures, robots, sitemap | The files on this page |

If a page sets `openGraph.images` in its `metadata`, that wins over the picture file.

More: [generateMetadata](../09-performance-and-seo/09-generate-metadata.md), [Sitemap and robots.txt](../09-performance-and-seo/12-semantics-sitemap-robots.md), [generateImageMetadata](../09-performance-and-seo/10-generate-image-metadata.md).

## Watch out: `new Date()` in a sitemap
Many tutorials write `lastModified: new Date()`. With Cache Components on, the sitemap is then made **at each request** (`ƒ`) and always says "changed today". That is not true for your pages. Use the real date of the content. If the list comes from a database, put `"use cache"` in the function.

## `disallow` is not a lock
`robots.txt` is only a polite request to robots. Anyone can still open `/account/`. Protect private pages with a login.

## Older way
- **Pages Router:** icons and `<meta>` tags were written by hand in `<Head>`, and `robots.txt` was in `public/`. Files in `public/` still work, but you write the tags yourself.
- **Next 15 and before:** `params` in `icon.js` and `opengraph-image.js` was a plain object. Now it is a promise.

## Common mistakes
- `favicon.ico` in a lower folder. It works only in `src/app/`. Use `icon.png` there.
- `src/app/robots.txt` **and** `src/app/robots.js` together. The build does not complain, but only one can be `/robots.txt`. Keep one.
- No `metadataBase`. Then the preview picture gets a `localhost` URL.
- Using CSS grid in `ImageResponse`. It knows only simple CSS: use `display: "flex"`.

## Quick practice
1. You have a finished `logo.png`. What is the quickest way to make it the tab icon?
2. Which URL does `src/app/sitemap.js` have?
3. The `/shop` pages need another preview picture. Where do you put it?

<details><summary>Answers</summary>

1. Save it as `src/app/icon.png`.
2. `/sitemap.xml`
3. `src/app/shop/opengraph-image.png` (or `.js`).

</details>

**One line to remember:** right file name in `src/app`, and Next.js writes the `<head>` tags for you.

---
← [route.js](08-route-js.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
