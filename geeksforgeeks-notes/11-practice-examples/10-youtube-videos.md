# YouTube Videos
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

To show a YouTube video, you put YouTube's player in your page with an **`<iframe>`**. An iframe is a window to another website inside your page.

> **The rule:** you need only the **video ID**. The address is `https://www.youtube-nocookie.com/embed/` + the ID.

## First example
The ID is the part after `v=` in the address `https://www.youtube.com/watch?v=IU_qq_c_lKA`.

```js
// src/app/page.js
export default function HomePage() {
  return (
    <main>
      <h1>How images work in Next.js</h1>
      <iframe
        src="https://www.youtube-nocookie.com/embed/IU_qq_c_lKA"
        title="Video: images in Next.js"
        loading="lazy"
        allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerPolicy="strict-origin-when-cross-origin"
        allowFullScreen
        style={{ width: "100%", maxWidth: 720, aspectRatio: "16 / 9", border: 0 }}
      />
    </main>
  );
}
```

**In the browser:** the YouTube player, 720px wide on a computer and full width on a phone. No `"use client"` is needed.

| Part | Why |
|---|---|
| `title` | A screen reader says it. Always write one |
| `loading="lazy"` | Loads only when the user scrolls near it |
| `aspectRatio: "16 / 9"` | Keeps the right shape, and the space is free from the start |
| `youtube-nocookie.com` | YouTube's privacy mode: it stores less before the user plays |
| `allowFullScreen` | Lets the full screen button work |

**Not the `watch` address.** `youtube.com/watch?v=...` inside an iframe is refused by YouTube. Use `/embed/`.

## Settings in the address
Add them after `?`, with `&` between them.

| Setting | Meaning |
|---|---|
| `start=30` | Start at second 30 |
| `autoplay=1` | Start alone. Browsers allow it only after a click, or with `mute=1` |
| `mute=1` | No sound |
| `cc_load_policy=1` | Captions on |

Example: `/embed/IU_qq_c_lKA?start=30&cc_load_policy=1`

## A lighter player
One YouTube player loads many files, even if nobody plays the video. Six players make a page slow.

The trick: show only a **picture** with a play button. Load the player after a click.

### Step 1. Allow the pictures
YouTube keeps the preview pictures on `i.ytimg.com`.

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  images: {
    remotePatterns: [new URL("https://i.ytimg.com/vi/**")],
  },
};

export default nextConfig;
```

### Step 2. The component
```js
// src/app/_ui/youtube.js
"use client";

import { useState } from "react";
import Image from "next/image";
import styles from "./youtube.module.css";

export default function YouTube({ id, title }) {
  const [playing, setPlaying] = useState(false);

  if (playing) {
    return (
      <iframe
        className={styles.frame}
        src={`https://www.youtube-nocookie.com/embed/${id}?autoplay=1`}
        title={title}
        allow="autoplay; encrypted-media; picture-in-picture; web-share"
        referrerPolicy="strict-origin-when-cross-origin"
        allowFullScreen
      />
    );
  }

  return (
    <button type="button" className={styles.frame} onClick={() => setPlaying(true)}>
      <Image src={`https://i.ytimg.com/vi/${id}/hqdefault.jpg`} alt="" fill sizes="(max-width: 720px) 100vw, 360px" />
      <span className={styles.label}>▶ Play: {title}</span>
    </button>
  );
}
```

```css
/* src/app/_ui/youtube.module.css */
.frame {
  position: relative;
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  padding: 0;
  border: 0;
  border-radius: 10px;
  overflow: hidden;
  background: black;
  cursor: pointer;
}

.frame img { object-fit: cover; }

.label {
  position: absolute;
  inset: auto 0 0 0;
  padding: 10px;
  background: rgb(0 0 0 / 70%);
  color: white;
  text-align: left;
}

.frame:focus-visible { outline: 4px solid orange; }

.list { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 16px; }
```

### Step 3. A list of videos
```js
// src/app/videos/page.js
import YouTube from "../_ui/youtube";
import styles from "../_ui/youtube.module.css";

const videos = [
  { id: "IU_qq_c_lKA", title: "Images in Next.js" },
  { id: "L8_98i_bMMA", title: "Fonts in Next.js" },
];

export default function VideosPage() {
  return (
    <main>
      <h1>Videos</h1>
      <div className={styles.list}>
        {videos.map((video) => (
          <YouTube key={video.id} id={video.id} title={video.title} />
        ))}
      </div>
    </main>
  );
}
```

**In the browser:** two pictures with a text bar. After a click, that one becomes the real player and starts. No YouTube player is loaded before the click.

The user clicked, so `autoplay=1` is fine here.

## Get the ID from any YouTube address
Users copy different kinds of links. This function understands them.

```js
// src/lib/youtube-id.js
export function youtubeId(text) {
  let url;
  try {
    url = new URL(text);
  } catch {
    return null; // not an address
  }

  const host = url.hostname.replace(/^(www|m)\./, "");
  let id = null;
  if (host === "youtu.be") id = url.pathname.slice(1);
  if (host === "youtube.com") {
    id = url.searchParams.get("v") ?? url.pathname.match(/^\/(?:embed|shorts|live)\/([^/]+)/)?.[1];
  }

  return /^[\w-]{11}$/.test(id ?? "") ? id : null;
}
```

| Address | Result |
|---|---|
| `https://www.youtube.com/watch?v=IU_qq_c_lKA&t=10s` | `IU_qq_c_lKA` |
| `https://youtu.be/IU_qq_c_lKA` | `IU_qq_c_lKA` |
| `https://www.youtube.com/shorts/IU_qq_c_lKA` | `IU_qq_c_lKA` |
| `https://example.com/watch?v=IU_qq_c_lKA` | `null` |
| `hello` | `null` |

The last check (11 letters, numbers, `-` or `_`) is important. Never put a user's text directly into an iframe `src`.

## Ready-made options

| Option | Good for |
|---|---|
| `<iframe>` | One video |
| Our `YouTube` component | A list of videos |
| `YouTubeEmbed` from `@next/third-parties/google` | The same light idea, made by the Next.js team (separate package) |
| **react-player** | Your own buttons, and videos from many websites |

## Own file or YouTube?
YouTube gives free storage and picks the right quality for the user's internet. But it shows its own logo and other videos, and it knows who watches. For your own file, see [Video Player](03-video-player.md).

## Common mistakes
- Using the `watch?v=` address in the iframe.
- Fixed `width="560"`. It is too wide for small phones. Use `width: 100%` and `aspect-ratio`.
- No `title`.
- Ten iframes on one page.
- The site has a Content Security Policy (a list of allowed websites) without YouTube. Add `frame-src https://www.youtube-nocookie.com`. See [Security Headers](../08-authentication-and-security/04-security-headers.md).

## Quick practice
1. What is the ID in `https://youtu.be/L8_98i_bMMA?t=5`?
2. Why show a picture first?
3. Why does `autoplay=1` work in our component?

<details><summary>Answers</summary>

1. `L8_98i_bMMA`.
2. The heavy player is loaded only if the user wants the video.
3. It starts after a click by the user.

</details>

**One line to remember:** use `/embed/ID` with a title and `aspect-ratio`; for many videos, show a picture first.

---
← [Simple Date Picker](09-simple-datepicker.md) | [Section overview](README.md) · [Quick view](notes.md) | [Slider](11-slider.md) →
