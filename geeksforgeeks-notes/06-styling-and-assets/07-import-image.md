# Importing Images
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

You can **import** an image file in JavaScript, just like a component. Next.js then reads the file and already knows its width and height.

> **The rule:** an imported image is an **object**, not a string. Give the whole object to `<Image>`, or use `.src` for a normal `<img>`.

## First example
Save any photo as `src/images/hill.jpg`. Then import it.

```js
// src/app/page.js
import Image from "next/image";
import hill from "@/images/hill.jpg";

export default function HomePage() {
  return (
    <main>
      <h1>Hill walk</h1>
      <Image
        src={hill}
        alt="Green hills under a low sun"
        placeholder="blur"
        style={{ width: "100%", height: "auto" }}
      />
    </main>
  );
}
```

**In the browser:** the photo fills the page width. A blurred version shows while it loads. The text does not jump, because the space was kept free.

You did not write `width` or `height`. They come from the file.

## What is inside the import?
```js
// src/app/inside/page.js
import hill from "@/images/hill.jpg";

export default function InsidePage() {
  return (
    <ul>
      <li>type: {typeof hill}</li>
      <li>width: {hill.width}</li>
      <li>height: {hill.height}</li>
      <li>src: {hill.src}</li>
    </ul>
  );
}
```

For my 1200 × 800 test photo the page shows:

```text
type: object
width: 1200
height: 800
src: /_next/static/media/hill.3logvmus705ul.jpg
```

The strange letters in the name come from the file's content. Change the photo and the name changes, so browsers can keep the old file for a long time safely.

There is also `blurDataURL`, a tiny blurred copy. `placeholder="blur"` uses it.

## Three ways to give an image

| | Import | Path from `public/` | Remote URL |
|---|---|---|---|
| `src` | `src={hill}` | `src="/hill.jpg"` | `src="https://..."` |
| File is in | `src/` (anywhere) | `public/` | Another website |
| Width and height | Automatic | **You write them** | **You write them** |
| `placeholder="blur"` | Automatic | You make the `blurDataURL` | You make the `blurDataURL` |
| Wrong file name | **Build error** | Broken picture in the browser | Broken picture in the browser |
| Config needed | No | No | Yes: `images.remotePatterns` |

### Path from `public/`
The file `public/next.svg` is already in a new app.

```js
// src/app/logo/page.js
import Image from "next/image";

export default function LogoPage() {
  return <Image src="/next.svg" alt="Next.js" width={180} height={38} />;
}
```

The path starts with `/` and does **not** contain the word `public`.

### Remote URL
You must first allow the website in the config. The rest is in [Image Optimization](../09-performance-and-seo/01-image-optimization.md).

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  images: {
    remotePatterns: [new URL("https://images.example.com/shop/**")],
  },
};

export default nextConfig;
```

## SVG files
An SVG is a drawing made of shapes, so it is sharp at every size. Importing works the same way.

```html
<!-- src/images/star.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">
  <path fill="orange" d="M12 2l3 7h7l-5.5 4.5L18.5 21 12 16.5 5.5 21l2-7.5L2 9h7z"/>
</svg>
```

```js
// src/app/star/page.js
import Image from "next/image";
import star from "@/images/star.svg";

export default function StarPage() {
  return (
    <p>
      <Image src={star} alt="" width={48} height={48} /> 4.8 out of 5
    </p>
  );
}
```

- `<Image>` does not shrink or convert SVG files. It sends them as they are.
- `alt=""` is right here: the star is only decoration, and the text already says the meaning.
- To change the colour with CSS, do not import the file. Write the `<svg>` in a component and use `fill="currentColor"`.

## Many images
Import each one and put them in a list.

```js
// src/app/gallery/page.js
import Image from "next/image";
import hill from "@/images/hill.jpg";
import star from "@/images/star.svg";

const items = [
  { image: hill, alt: "Green hills" },
  { image: star, alt: "Orange star" },
];

export default function GalleryPage() {
  return items.map((item) => (
    <Image key={item.alt} src={item.image} alt={item.alt} width={200} />
  ));
}
```

With an imported image you may give only `width`. The height follows from the real shape.

**The file name is in a variable?** Use `await import()` in a Server Component. Keep a fixed folder in the path, because Next.js includes **all** matching files from it.

```js
// src/app/photo/page.js
import Image from "next/image";

async function Photo({ name, alt }) {
  const { default: photo } = await import(`@/images/${name}.jpg`);
  return <Image src={photo} alt={alt} width={400} />;
}

export default function PhotoPage() {
  return <Photo name="hill" alt="Green hills" />;
}
```

## Import or `public/`?
- **Import:** pictures that belong to the design, such as a logo or a hero photo.
- **`public/`:** files that need a fixed, readable URL, or a long list whose names come from data. See [Static File Serving](09-static-file-serving.md).
- **Remote:** user uploads and CMS pictures.

## Older way

| Older code | Now |
|---|---|
| In Create React App, `import logo` gives a **string** | It is an object. Use `logo.src` in `<img>` |
| `<Image priority />` | Deprecated in Next 16. Use `preload` or `loading="eager"` for the main picture at the top |
| `images.domains` | `images.remotePatterns` |
| `import Image from "next/legacy/image"` | `import Image from "next/image"` |

In Next 15, `priority` is still the normal way.

## Common mistakes
- `<img src={hill} />` shows a broken picture. The object becomes the text `[object Object]`. Write `hill.src`.
- `src="/public/hill.jpg"`. Remove `public`.
- `import hill from "/hill.jpg"` for a file in `public/`. Use the string `"/hill.jpg"` as `src`.
- Forgetting `alt`. Describe the picture, or use `alt=""` for decoration.

## Quick practice
1. What do you get from `import hill from "./hill.jpg"`?
2. Which way tells you about a wrong file name during the build?
3. When must you write `width` and `height` yourself?

<details><summary>Answers</summary>

1. An object with `src`, `width`, `height` and `blurDataURL`.
2. The import.
3. For a path from `public/` and for a remote URL (or use `fill`).

</details>

**One line to remember:** import gives an object that already knows its size; a path is only text.

---
← [Material UI](06-material-ui.md) | [Section overview](README.md) · [Quick view](notes.md) | [Fonts](08-fonts.md) →
