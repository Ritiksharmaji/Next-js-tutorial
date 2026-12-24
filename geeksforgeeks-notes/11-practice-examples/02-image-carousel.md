# Image Carousel
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

A **carousel** shows one picture at a time, with buttons to go to the next or previous one.

> **The idea:** keep one number in state, the **index** of the current picture. Everything on the screen follows from it.

## What we build
- Previous and Next buttons, and one dot for each picture
- Left and Right arrow keys
- Text for screen readers (programs that read the page aloud)
- No library

### Step 1. Three pictures
Use your own photos, or these simple drawings.

```html
<!-- public/slides/sun.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 400">
  <rect width="800" height="400" fill="#ffd9a0"/><circle cx="400" cy="200" r="90" fill="#ff8c1a"/>
</svg>
```

```html
<!-- public/slides/sea.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 400">
  <rect width="800" height="400" fill="#bfe6ff"/><rect y="240" width="800" height="160" fill="#1377b8"/>
</svg>
```

```html
<!-- public/slides/hill.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 400">
  <rect width="800" height="400" fill="#dff3e4"/><path d="M0 400 L300 120 L520 320 L640 220 L800 400z" fill="#2f7d4f"/>
</svg>
```

### Step 2. The component
```js
// src/app/_ui/carousel.js
"use client";

import { useState } from "react";
import Image from "next/image";
import styles from "./carousel.module.css";

export default function Carousel({ slides, label }) {
  const [index, setIndex] = useState(0);
  const count = slides.length;

  // step is 1 or -1. The % makes it go round: after the last comes the first.
  function move(step) {
    setIndex((i) => (i + step + count) % count);
  }

  function onKeyDown(event) {
    if (event.key === "ArrowRight") move(1);
    if (event.key === "ArrowLeft") move(-1);
  }

  return (
    <section
      className={styles.carousel}
      aria-roledescription="carousel"
      aria-label={label}
      onKeyDown={onKeyDown}
    >
      <div className={styles.window}>
        <div className={styles.track} style={{ transform: `translateX(-${index * 100}%)` }}>
          {slides.map((slide, i) => (
            <div key={slide.src} className={styles.slide} inert={i !== index}>
              <Image
                src={slide.src}
                alt={slide.alt}
                width={800}
                height={400}
                loading={i === 0 ? "eager" : "lazy"}
              />
            </div>
          ))}
        </div>
      </div>

      <div className={styles.controls}>
        <button type="button" onClick={() => move(-1)}>Previous</button>
        {slides.map((slide, i) => (
          <button
            key={slide.src}
            type="button"
            className={styles.dot}
            aria-label={`Show picture ${i + 1}`}
            aria-current={i === index}
            onClick={() => setIndex(i)}
          />
        ))}
        <button type="button" onClick={() => move(1)}>Next</button>
      </div>

      <p aria-live="polite">
        Picture {index + 1} of {count}: {slides[index].alt}
      </p>
    </section>
  );
}
```

### Step 3. The CSS
```css
/* src/app/_ui/carousel.module.css */
.carousel { max-width: 800px; margin: 0 auto; }

/* The window shows one slide and hides the rest */
.window { overflow: hidden; border-radius: 12px; }

/* All slides stand in one long row */
.track { display: flex; transition: transform 0.4s ease; }
.slide { flex: 0 0 100%; }
.slide img { display: block; width: 100%; height: auto; }

.controls { display: flex; gap: 8px; justify-content: center; align-items: center; padding: 12px; }
.controls button { min-height: 32px; padding: 0 12px; }
.controls .dot { width: 24px; min-height: 24px; padding: 0; border-radius: 50%; border: 2px solid #555; background: white; }
.controls .dot[aria-current="true"] { background: #555; }

@media (prefers-reduced-motion: reduce) {
  .track { transition: none; }
}
```

### Step 4. Use it
```js
// src/app/page.js
import Carousel from "./_ui/carousel";

const slides = [
  { src: "/slides/sun.svg", alt: "Orange sun" },
  { src: "/slides/sea.svg", alt: "Blue sea" },
  { src: "/slides/hill.svg", alt: "Green hills" },
];

export default function HomePage() {
  return <Carousel slides={slides} label="Holiday pictures" />;
}
```

**In the browser:** the sun picture, with `Picture 1 of 3: Orange sun` under it. Click **Next** and the row slides to the sea. On the last picture, **Next** goes back to the first.

## How it works

| Part | Why |
|---|---|
| `(i + step + count) % count` | From 0, one step back is `(0 - 1 + 3) % 3 = 2`, the last picture |
| `translateX(-100%)` | Moves the row left by one picture |
| `inert` on hidden slides | Keyboard and screen readers skip them |
| `aria-live="polite"` | The new text is read aloud after a click |
| `loading="lazy"` | Later pictures do not slow down the first view |
| `prefers-reduced-motion` | Some people feel sick from movement and switch it off in their computer |

The arrow keys work when the focus is on one of the buttons. We do not catch keys for the whole page, because arrow keys also scroll and move the cursor in text fields.

## Add automatic play
Text or pictures that move alone must have a **stop button**. This hook moves the carousel only while `playing` is true.

```js
// src/app/_ui/use-autoplay.js
"use client";

import { useEffect, useEffectEvent } from "react";

export function useAutoplay(playing, next, ms = 4000) {
  const onTick = useEffectEvent(next);

  useEffect(() => {
    if (!playing) return;
    const id = setInterval(() => onTick(), ms);
    return () => clearInterval(id);
  }, [playing, ms]);
}
```

In `carousel.js` add these lines:

```js
const [playing, setPlaying] = useState(false);
useAutoplay(playing, () => move(1));

<button type="button" onClick={() => setPlaying((p) => !p)}>
  {playing ? "Stop" : "Play"}
</button>
```

Start with `false`, so nothing moves until the user asks. Also use `aria-live={playing ? "off" : "polite"}`, or a screen reader talks every four seconds.

## Without JavaScript state: scroll snap
CSS alone can do a simple version. The user swipes or scrolls, and each picture stops in the right place.

```css
.row { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; }
.row > * { flex: 0 0 100%; scroll-snap-align: center; }
```

Use it when you do not need dots or buttons. Give the row `tabIndex={0}` so that keyboard users can scroll it.

## When to use a library
For swipe with a finger, many slides in view, or endless loops, look at **Embla Carousel** or **Swiper**. For three pictures and two buttons you do not need one.

A slider for choosing a **number** is something else: see [Slider](11-slider.md).

## Common mistakes
- `setIndex(index + 1)` with no limit. After the last picture the screen is empty.
- Clickable `<div>`s. They do not work with the keyboard. Use `<button>`.
- Hidden slides without `inert`. The Tab key goes to links nobody can see.
- Putting important information only on slide 3. Many people never see it.
- Autoplay without a stop button.

## Quick practice
1. There are 5 pictures and `index` is 4. What is `(4 + 1 + 5) % 5`?
2. Why do we add `count` before `%`?
3. Why is the component a Client Component?

<details><summary>Answers</summary>

1. 0, the first picture.
2. In JavaScript `-1 % 5` is `-1`, not 4. Adding `count` keeps the number positive.
3. It uses state and click events.

</details>

**One line to remember:** one index in state, one long row, and the row moves by `index × 100%`.

---
← [Custom Local Fonts](01-custom-local-fonts.md) | [Section overview](README.md) · [Quick view](notes.md) | [Video Player](03-video-player.md) →
