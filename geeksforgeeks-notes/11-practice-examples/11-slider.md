# Slider
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

A **slider** lets the user choose a number by moving a handle on a line, for example a price or the volume. HTML has it: `<input type="range">`.

> **The rule:** a range input gives you **text**. Change it with `Number(...)` before you calculate or compare.

**Not what you want?** Some people say "slider" for pictures that move left and right. That is a [carousel](02-image-carousel.md).

## First example
```js
// src/app/page.js
"use client";

import { useState } from "react";

export default function VolumePage() {
  const [volume, setVolume] = useState(40);

  return (
    <main>
      <label htmlFor="volume">Volume</label>
      <input
        id="volume"
        type="range"
        min={0}
        max={100}
        step={5}
        value={volume}
        onChange={(e) => setVolume(Number(e.target.value))}
      />
      <output htmlFor="volume">{volume}%</output>
    </main>
  );
}
```

**In the browser:** a line with a handle in the left half and the text `40%`. Move the handle and the text changes at once: 45%, 50%, 55%.

It already works with a finger, a mouse and the **keyboard**: arrow keys for one step, Home for the lowest and End for the highest value.

| Attribute | Meaning | If missing |
|---|---|---|
| `min` | Lowest value | 0 |
| `max` | Highest value | 100 |
| `step` | Size of one step | 1 |
| `value` + `onChange` | React holds the value | Use `defaultValue` in a simple form |
| `aria-valuetext` | What a screen reader says | It says only the number |

For numbers like 0.5, use `step={0.1}` or `step="any"`.

## Change the look
**Small change:** one line of CSS gives your brand colour.

```css
input[type="range"] { accent-color: #7c3aed; }
```

**Full change:** switch off the normal look with `appearance: none`, then style the line and the handle. Chrome and Safari use one name for the handle, Firefox another. You must write **two separate rules**.

```js
// src/app/_ui/slider.js
"use client";

import { useId, useState } from "react";
import styles from "./slider.module.css";

export default function Slider({ label, name, min = 0, max = 100, step = 1, start = min, unit = "" }) {
  const [value, setValue] = useState(start);
  const id = useId();
  const percent = ((value - min) / (max - min)) * 100;

  return (
    <div className={styles.slider}>
      <label htmlFor={id}>{label}</label>
      <output htmlFor={id}>{value}{unit}</output>
      <input
        id={id}
        name={name}
        type="range"
        min={min}
        max={max}
        step={step}
        value={value}
        style={{ "--fill": `${percent}%` }}
        aria-valuetext={`${value}${unit}`}
        onChange={(e) => setValue(Number(e.target.value))}
      />
    </div>
  );
}
```

```css
/* src/app/_ui/slider.module.css */
.slider { display: grid; grid-template-columns: 1fr auto; gap: 8px; max-width: 320px; }

.slider input {
  grid-column: 1 / -1;
  appearance: none;
  height: 8px;
  border-radius: 4px;
  /* purple up to the handle, grey after it */
  background: linear-gradient(to right, #7c3aed var(--fill), #d4d4d4 var(--fill));
}

.slider input::-webkit-slider-thumb {
  appearance: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 3px solid #7c3aed;
  background: white;
}

.slider input::-moz-range-thumb {
  box-sizing: border-box;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 3px solid #7c3aed;
  background: white;
}

.slider input:focus-visible { outline: 3px solid orange; outline-offset: 6px; }
```

```js
// src/app/tea/page.js
import Slider from "../_ui/slider";

export default function TeaPage() {
  return (
    <form>
      <Slider label="Temperature" name="heat" min={60} max={100} step={5} start={80} unit="°C" />
      <Slider label="Minutes" name="minutes" min={1} max={10} start={3} />
    </form>
  );
}
```

**In the browser:** two purple sliders. The line is filled up to the handle.

The fill comes from `percent`. For 80 between 60 and 100: `(80 - 60) / (100 - 60) × 100 = 50%`. JavaScript puts it in the CSS variable `--fill`, and the CSS reads it.

## Two handles: a price range
HTML has no slider with two handles. The simplest solution that works for everyone is **two sliders** that cannot pass each other.

```js
// src/app/shop/price-filter.js
"use client";

import { useState } from "react";

export default function PriceFilter({ products }) {
  const [low, setLow] = useState(0);
  const [high, setHigh] = useState(3000);
  const found = products.filter((p) => p.price >= low && p.price <= high);

  return (
    <>
      <fieldset>
        <legend>Price: Rs {low} to Rs {high}</legend>
        <label>
          From
          <input type="range" min={0} max={3000} step={100} value={low}
            onChange={(e) => setLow(Math.min(Number(e.target.value), high))} />
        </label>
        <label>
          To
          <input type="range" min={0} max={3000} step={100} value={high}
            onChange={(e) => setHigh(Math.max(Number(e.target.value), low))} />
        </label>
      </fieldset>

      <p aria-live="polite">{found.length} products</p>
      <ul>
        {found.map((p) => (
          <li key={p.name}>{p.name}: Rs {p.price}</li>
        ))}
      </ul>
    </>
  );
}
```

```js
// src/app/shop/page.js
import PriceFilter from "./price-filter";

const products = [
  { name: "Lamp", price: 900 },
  { name: "Chair", price: 2400 },
  { name: "Shelf", price: 1500 },
];

export default function ShopPage() {
  return <PriceFilter products={products} />;
}
```

**In the browser:** move **From** to 1000 and the lamp disappears: `2 products`.

`Math.min(value, high)` stops the lower handle at the higher one.

## Do something slow only at the end
`onChange` in React runs on **every small move**. For a filter in memory that is fine. For a request to the server, wait until the user lets go:

| Way | How |
|---|---|
| Wait for the end | `onPointerUp` for mouse and finger, `onKeyUp` for the keyboard |
| Wait for a pause | `setTimeout` of about 300 ms, cleared on each move |

## When is a slider the right choice?

| Task | Better |
|---|---|
| Volume, brightness, "about how much" | **Slider** |
| An exact number, such as age or amount | `<input type="number">` |
| Three or four choices | Radio buttons |

It is hard to hit exactly 1,375 with a handle. If the exact value matters, put a number field next to the slider.

## When to use a library
For a real two-handle slider, or marks on the line, use **Radix UI Slider**, **rc-slider** or the `Slider` of Material UI.

## Common mistakes
- Forgetting `Number()`. Then `"40" + 5` gives `"405"`.
- Writing both handle rules together: `::-webkit-slider-thumb, ::-moz-range-thumb { }`. A browser that does not know one of them ignores the whole rule.
- `value` without `onChange`. The handle cannot move.
- No label, or no visible number.
- Removing the focus outline. Keyboard users then do not see where they are.

## Quick practice
1. What type is `e.target.value` in a range input?
2. `min` is 10, `max` is 50, `value` is 20. How many percent is the fill?
3. Why are there two CSS rules for the handle?

<details><summary>Answers</summary>

1. A string (text).
2. `(20 - 10) / (50 - 10) × 100 = 25%`.
3. Firefox uses another name than Chrome and Safari, and one unknown name breaks a shared rule.

</details>

**One line to remember:** `<input type="range">` does the hard work; read it with `Number()` and always show the value.

---
← [YouTube Videos](10-youtube-videos.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
