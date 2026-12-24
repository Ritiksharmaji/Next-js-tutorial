# Video Player
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

The browser already has a video player: the `<video>` tag. You can use its own buttons, or hide them and make your own.

> **The rule:** start with `<video controls>`. Make your own buttons only when the design needs it.

## The simple player
Put your video in `public/videos/tea.mp4` and a picture for the start in `public/videos/tea.svg`.

```html
<!-- public/videos/tea.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360">
  <rect width="640" height="360" fill="#14532d"/>
  <text x="320" y="190" fill="white" font-size="36" text-anchor="middle">How to make tea</text>
</svg>
```

```js
// src/app/page.js
export default function HomePage() {
  return (
    <video
      controls
      width={640}
      height={360}
      poster="/videos/tea.svg"
      preload="none"
      style={{ maxWidth: "100%", height: "auto" }}
    >
      <source src="/videos/tea.mp4" type="video/mp4" />
      <track src="/videos/tea.vtt" kind="captions" srcLang="en" label="English" default />
      Your browser cannot play this video.
    </video>
  );
}
```

**In the browser:** a green picture with a play button. The video file is downloaded only after a click on play. No `"use client"` is needed.

**Captions** are text for people who cannot hear the sound. They are in a small `.vtt` text file:

```text
WEBVTT

00:00.000 --> 00:03.000
Boil two cups of water.

00:03.000 --> 00:06.000
Add the tea and wait three minutes.
```

### The attributes

| Attribute | Meaning |
|---|---|
| `controls` | Show the browser's own buttons |
| `poster` | Picture before the video starts |
| `preload` | `"none"`: load nothing; `"metadata"`: only length and size; `"auto"`: the browser may load more |
| `width`, `height` | Keep the space free, so the page does not jump |
| `muted` | No sound at the start |
| `loop` | Start again at the end |
| `autoPlay` | Start alone. Browsers mostly block it unless the video is also `muted` |
| `playsInline` | On iPhone, play inside the page and not in full screen |

For a moving background use `autoPlay muted loop playsInline` together.

## Your own buttons
The `<video>` element has everything you need: `play()`, `pause()`, `currentTime`, `duration`, `muted`. We use a **ref** to reach it, and its **events** to keep our state correct.

```js
// src/app/_ui/video-player.js
"use client";

import { useLayoutEffect, useRef, useState } from "react";
import styles from "./video-player.module.css";

function clock(seconds) {
  const m = Math.floor(seconds / 60);
  const s = Math.floor(seconds % 60);
  return `${m}:${String(s).padStart(2, "0")}`;
}

export default function VideoPlayer({ src, poster, captions, title }) {
  const videoRef = useRef(null);
  const [playing, setPlaying] = useState(false);
  const [muted, setMuted] = useState(false);
  const [time, setTime] = useState(0);
  const [duration, setDuration] = useState(0);
  const [failed, setFailed] = useState(false);

  // Stop the video when the user goes to another page
  useLayoutEffect(() => {
    const video = videoRef.current;
    return () => video.pause();
  }, []);

  function togglePlay() {
    const video = videoRef.current;
    if (!video.paused) return video.pause();
    video.play().catch((error) => {
      // AbortError only means: paused before it could start
      if (error.name !== "AbortError") setFailed(true);
    });
  }

  function seek(event) {
    videoRef.current.currentTime = Number(event.target.value);
  }

  return (
    <div className={styles.player} role="group" aria-label={title}>
      <video
        ref={videoRef}
        src={src}
        poster={poster}
        preload="none"
        playsInline
        onClick={togglePlay}
        onPlay={() => setPlaying(true)}
        onPause={() => setPlaying(false)}
        onDurationChange={(e) => setDuration(e.currentTarget.duration)}
        onTimeUpdate={(e) => setTime(e.currentTarget.currentTime)}
        onVolumeChange={(e) => setMuted(e.currentTarget.muted)}
        onError={() => setFailed(true)}
      >
        {captions && <track src={captions} kind="captions" srcLang="en" label="English" default />}
      </video>

      <div className={styles.bar}>
        <button type="button" onClick={togglePlay}>{playing ? "Pause" : "Play"}</button>
        <input
          type="range"
          min={0}
          max={duration || 0}
          step={0.1}
          value={time}
          disabled={!duration}
          onChange={seek}
          aria-label="Position in the video"
          aria-valuetext={`${clock(time)} of ${clock(duration)}`}
        />
        <span>{clock(time)} / {clock(duration)}</span>
        <button type="button" onClick={() => { videoRef.current.muted = !muted; }}>
          {muted ? "Sound on" : "Mute"}
        </button>
        <button type="button" onClick={() => videoRef.current.requestFullscreen?.()}>
          Full screen
        </button>
      </div>

      {failed && <p role="alert">The video could not be played.</p>}
    </div>
  );
}
```

```css
/* src/app/_ui/video-player.module.css */
.player { max-width: 640px; }
.player video { display: block; width: 100%; aspect-ratio: 16 / 9; background: black; }
.bar { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; padding: 8px; background: #111; color: white; }
.bar input { flex: 1 1 120px; }
.bar button { min-height: 32px; padding: 0 10px; }
.bar :focus-visible { outline: 3px solid orange; outline-offset: 2px; }
```

```js
// src/app/lesson/page.js
import VideoPlayer from "../_ui/video-player";

export default function LessonPage() {
  return (
    <main>
      <h1>Lesson 1</h1>
      <VideoPlayer
        src="/videos/tea.mp4"
        poster="/videos/tea.svg"
        captions="/videos/tea.vtt"
        title="How to make tea"
      />
    </main>
  );
}
```

**In the browser:** the picture with a dark bar below it: Play, a position line, `0:00 / 0:00`, Mute, Full screen. After Play, the real length appears.

## Two ideas to remember

### 1. Events set the state, not the button
`togglePlay` does not call `setPlaying`. The `onPlay` and `onPause` events do. The video can also stop for other reasons: it ends, the user presses a key on the keyboard, or a phone call comes. With events, the button text is always right.

### 2. A hidden page can still make sound
With `cacheComponents: true`, Next.js **hides** the old page when you click a link. It does not remove it, so a playing video goes on with sound. The `useLayoutEffect` cleanup pauses it. When the user comes back, the position is still there.

In Next 15 (without Cache Components) the page is removed and the video stops. The cleanup does no harm there.

## Where should the file be?

| Place | Good for |
|---|---|
| `public/` | One or two short clips |
| Storage with a CDN (servers near the user), such as S3 | Many or large files |
| YouTube, Vimeo, Mux | Long videos in several qualities. See [YouTube Videos](10-youtube-videos.md) |

Big videos in `public/` make every deploy slow. Next.js does not make videos smaller.

## When to use a library
**react-player** plays files and many websites with one component. **video.js** has a full set of controls. Use one for quality choice, playlists or live video.

## Common mistakes
- `autoPlay` without `muted`. The browser blocks it.
- Forgetting `poster` with `preload="none"`. The user sees an empty box.
- Calling `play()` and ignoring its error. It returns a promise that can fail.
- Your own buttons as `<div>`. They do not work with the keyboard.
- No captions.

## Quick practice
1. Which attribute shows the browser's own buttons?
2. Why does `togglePlay` not call `setPlaying(true)`?
3. Why do we pause in a cleanup function?

<details><summary>Answers</summary>

1. `controls`.
2. The `onPlay` event does it, so the state is right even when something else starts or stops the video.
3. With Cache Components the old page is only hidden, and the video would go on playing.

</details>

**One line to remember:** use `<video controls>` first; for your own buttons, call the video's methods and listen to its events.

---
← [Image Carousel](02-image-carousel.md) | [Section overview](README.md) · [Quick view](notes.md) | [Form Validation](04-form-validation.md) →
