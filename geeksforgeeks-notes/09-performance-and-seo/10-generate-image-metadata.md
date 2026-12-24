# generateImageMetadata
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

Next.js can **draw** the small pictures of your site with code: the tab icon and the share picture. **`generateImageMetadata`** lets one file make **several** of them.

> **The rule:** one file, one picture → export only the image function. One file, many pictures → also export `generateImageMetadata`, which returns a list with an `id` for each.

## First: one picture
A file with a special name makes the picture and adds the right tag to the `<head>`:

| File name | Picture for |
|---|---|
| `icon.js` | Browser tab |
| `apple-icon.js` | iPhone home screen |
| `opengraph-image.js` | Sharing on WhatsApp, Facebook, LinkedIn |
| `twitter-image.js` | Sharing on X |

```js
// src/app/apple-icon.js
import { ImageResponse } from "next/og";

export const size = { width: 180, height: 180 };
export const contentType = "image/png";

export default function AppleIcon() {
  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: "#7c3aed",
          color: "white",
          fontSize: 120,
        }}
      >
        T
      </div>
    ),
    size
  );
}
```

`ImageResponse` turns simple JSX into a PNG. You see a white **T** on violet.

## Now: several pictures from one file

```js
// src/app/icon.js
import { ImageResponse } from "next/og";

export function generateImageMetadata() {
  return [
    { id: "small", size: { width: 32, height: 32 }, contentType: "image/png" },
    { id: "large", size: { width: 192, height: 192 }, contentType: "image/png" },
  ];
}

export default async function Icon({ id }) {
  const name = await id; // "small" or "large"
  const side = name === "small" ? 32 : 192;

  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: "#7c3aed",
          color: "white",
          fontSize: side * 0.7,
        }}
      >
        T
      </div>
    ),
    { width: side, height: side }
  );
}
```

Next.js calls `Icon` once for each item in the list. The `<head>` gets two tags:

```html
<link rel="icon" href="/icon/small?124a3d5f4914956f" type="image/png" sizes="32x32"/>
<link rel="icon" href="/icon/large?124a3d5f4914956f" type="image/png" sizes="192x192"/>
```

The text after `?` is made by Next.js. It changes when the file changes, so browsers don't keep an old icon.

## What each item can have

| Key | Needed? | Meaning |
|---|---|---|
| `id` | **Yes** | The name of this picture. Also the end of its URL |
| `size` | No | `{ width, height }`, written in the tag |
| `contentType` | No | For example `"image/png"` |
| `alt` | No | Text for people who can't see the picture (share pictures) |

`size` here only fills the **tag**. The real size of the picture is the second argument of `ImageResponse`. Give both the same numbers.

## Share pictures for each product
A dynamic route can have its own pictures. Here each cup has two: front and back.

```js
// src/lib/cups.js
const cups = {
  blue: { name: "Blue cup", colour: "#2563eb" },
  green: { name: "Green cup", colour: "#15803d" },
};

export function getCup(slug) {
  return cups[slug];
}
```

```js
// src/app/cups/[slug]/opengraph-image.js
import { ImageResponse } from "next/og";
import { getCup } from "@/lib/cups";

const size = { width: 1200, height: 630 };

export function generateImageMetadata({ params }) {
  const cup = getCup(params.slug); // here params is a plain object
  if (!cup) return [];
  return ["front", "back"].map((side) => ({
    id: side,
    alt: `${cup.name}, ${side}`,
    size,
    contentType: "image/png",
  }));
}

export default async function Image({ params, id }) {
  const { slug } = await params; // here it is a promise
  const side = await id;
  const cup = getCup(slug);

  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: cup.colour,
          color: "white",
          fontSize: 90,
        }}
      >
        {`${cup.name} (${side})`}
      </div>
    ),
    size
  );
}
```

```js
// src/app/cups/[slug]/page.js
import { notFound } from "next/navigation";
import { getCup } from "@/lib/cups";

export const metadata = { metadataBase: new URL("https://tea.example.com") };

export function generateStaticParams() {
  return [{ slug: "blue" }, { slug: "green" }];
}

export default async function CupPage({ params }) {
  const { slug } = await params;
  const cup = getCup(slug);
  if (!cup) notFound();
  return <h1>{cup.name}</h1>;
}
```

The HTML of `/cups/blue`:

```html
<meta property="og:image" content="https://tea.example.com/cups/blue/opengraph-image/front?74ca..."/>
<meta property="og:image:alt" content="Blue cup, front"/>
<meta property="og:image" content="https://tea.example.com/cups/blue/opengraph-image/back?74ca..."/>
<meta property="og:image:alt" content="Blue cup, back"/>
```

**The confusing part:** the two functions get `params` differently.

| Function | `params` | `id` |
|---|---|---|
| `generateImageMetadata` | Plain object, no `await` | Not given: you create it here |
| The image function | Promise, needs `await` | Promise, needs `await` |

## Rules for the drawing
`ImageResponse` is not a browser. It knows only a part of CSS.

| Works | Does not work |
|---|---|
| `display: "flex"` | `display: "grid"` |
| `style={{ ... }}` | CSS files and CSS Modules |
| Text, colours, borders, `<img>` with a full URL | `onClick`, state, effects |

A `<div>` with more than one child needs `display: "flex"`. That is why the text above is one string and not two pieces.

## When do I need it?

| Need | Use |
|---|---|
| One icon that never changes | Put `icon.png` in `src/app`. No code |
| One share picture for each blog post | `opengraph-image.js` without `generateImageMetadata` |
| Icons in several sizes, or several pictures for one page | `generateImageMetadata` |

Most sites need only the first two rows.

## Older way
In Next 15 both values were plain: `function Icon({ id, params })` without `await`. Since version 16 the image function needs `await id` and `await params`. `generateImageMetadata` did not change.

## Common mistakes
- Forgetting `await id`. Then `name === "small"` is never true.
- Mixing up the two kinds of `params`. See the table above.
- Forgetting `metadataBase`. Social sites need a full address for the picture.
- Using `display: "grid"`.
- Giving two items the same `id`.

## Quick practice
1. Which key must every item have?
2. You need one share picture for `/about`. Do you need `generateImageMetadata`?
3. The list says 32×32, but `ImageResponse` gets `{ width: 64, height: 64 }`. What is the real size?

<details><summary>Answers</summary>

1. `id`
2. No. `src/app/about/opengraph-image.js` with one function is enough.
3. 64×64. The list fills only the tag.

</details>

**One line to remember:** `generateImageMetadata` makes the list, and the image function draws each `id`.

---
← [generateMetadata](09-generate-metadata.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dynamic Metadata for SEO](11-dynamic-metadata-for-seo.md) →
