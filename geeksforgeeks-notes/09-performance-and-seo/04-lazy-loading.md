# Lazy Loading
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

**Lazy loading** means: don't download something until the visitor needs it.

> **The rule:** if it is visible when the page opens, load it normally. If it is hidden or far below, load it later.

This page is about **what** to delay and **when**. The options of `next/dynamic` and `import()` are in [Dynamic Import](05-dynamic-import.md).

## A small example
A help panel that most visitors never open:

```js
// src/components/HelpPanel.js
"use client";

export default function HelpPanel() {
  return (
    <section>
      <h2>Help</h2>
      <p>HELP-PANEL-CODE: write to us any time.</p>
    </section>
  );
}
```

```js
// src/components/HelpButton.js
"use client";
import { useState, useTransition } from "react";
import dynamic from "next/dynamic";

const HelpPanel = dynamic(() => import("./HelpPanel"));

export default function HelpButton() {
  const [open, setOpen] = useState(false);
  const [isPending, startTransition] = useTransition();

  return (
    <>
      <button disabled={isPending} onClick={() => startTransition(() => setOpen(true))}>
        {isPending ? "Opening..." : "Help"}
      </button>
      {open && <HelpPanel />}
    </>
  );
}
```

```js
// src/app/page.js
import HelpButton from "@/components/HelpButton";

export default function Home() {
  return (
    <main>
      <h1>Clay Shop</h1>
      <HelpButton />
    </main>
  );
}
```

Open DevTools → **Network** → **JS** and press the button. A new small file arrives **at the click**, and then the panel shows. A visitor who never clicks never downloads it.

`startTransition` keeps the old screen visible while the file loads, so nothing flashes.

## Should I delay it?

| Thing on the page | Delay it? | Why |
|---|---|---|
| Heading, menu, first text | **No** | Visible at once |
| Main banner picture | **No** | It is the first thing people see |
| Popup, help panel, chat box | Yes, load on click | Few people open it |
| Reply box that most people open | Yes, but preload on hover | The click feels instant |
| Big chart far below | Yes, load when visible | Not everyone scrolls there |
| A library used by one button (export, search) | Yes, load on click | The page works without it |
| A tiny button or icon | **No** | One more request costs more than it saves |
| Server Component | Nothing to delay | It sends no JavaScript |

## Four moments to load

### 1. On click: a library
You can delay plain functions too, not only components. `import()` gives you the file as a promise.

```js
// src/lib/toCsv.js
export function toCsv(rows) {
  const head = Object.keys(rows[0]).join(",");
  const lines = rows.map((row) => Object.values(row).join(","));
  return ["CSV-LIB-CODE", head, ...lines].join("\n");
}
```

```js
// src/components/ExportButton.js
"use client";
import { useState } from "react";

const orders = [
  { id: 1, item: "Cup", price: 250 },
  { id: 2, item: "Bowl", price: 400 },
];

export default function ExportButton() {
  const [csv, setCsv] = useState("");

  async function handleClick() {
    const { toCsv } = await import("@/lib/toCsv"); // loaded now, not before
    setCsv(toCsv(orders));
  }

  return (
    <>
      <button onClick={handleClick}>Export</button>
      <pre>{csv}</pre>
    </>
  );
}
```

Clicking twice does not download twice. The browser keeps the loaded file.

### 2. On hover: a preload
When people will probably click, start the download when the mouse arrives:

```js
// src/components/ReplyBox.js
"use client";

export default function ReplyBox() {
  return <textarea placeholder="Your reply" />;
}
```

```js
// src/components/ReplyButton.js
"use client";
import { startTransition, useState } from "react";
import dynamic from "next/dynamic";

const load = () => import("./ReplyBox");
const ReplyBox = dynamic(load);

export default function ReplyButton() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button
        onMouseEnter={load}
        onFocus={load}
        onClick={() => startTransition(() => setOpen(true))}
      >
        Reply
      </button>
      {open && <ReplyBox />}
    </>
  );
}
```

`onFocus` does the same for people who use the keyboard.

### 3. On scroll: when it becomes visible

```js
// src/components/WhenVisible.js
"use client";
import { useEffect, useRef, useState } from "react";

export default function WhenVisible({ children, height }) {
  const box = useRef(null);
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) {
        setVisible(true);
        observer.disconnect();
      }
    });
    observer.observe(box.current);
    return () => observer.disconnect();
  }, []);

  return (
    <div ref={box} style={{ minHeight: height }}>
      {visible && children}
    </div>
  );
}
```

```js
// src/components/ChartArea.js
"use client";
import dynamic from "next/dynamic";
import WhenVisible from "./WhenVisible";

const SalesChart = dynamic(() => import("./SalesChart"));

export default function ChartArea() {
  return (
    <WhenVisible height={200}>
      <SalesChart />
    </WhenVisible>
  );
}
```

```js
// src/components/SalesChart.js
"use client";

export default function SalesChart() {
  const sales = [40, 90, 60];
  return (
    <svg width="160" height="100" role="img" aria-label="Sales of three months">
      {sales.map((value, i) => (
        <rect key={i} x={i * 50} y={100 - value} width="40" height={value} />
      ))}
    </svg>
  );
}
```

```js
// src/app/report/page.js
import ChartArea from "@/components/ChartArea";
import ExportButton from "@/components/ExportButton";
import ReplyButton from "@/components/ReplyButton";

export default function Report() {
  return (
    <main>
      <h1>Report</h1>
      <ExportButton />
      <ReplyButton />
      <div style={{ height: 1500 }}>Scroll down</div>
      <ChartArea />
    </main>
  );
}
```

`height` keeps the space free, so the page does not jump when the chart arrives. Search engines may not see content that loads only on scroll, so don't do this to your main text.

### 4. By the browser: pictures and embeds

| Thing | How |
|---|---|
| Picture | `<Image>` is lazy by default |
| Map or video in an `<iframe>` | Add `loading="lazy"` |
| `<video>` | Add `preload="none"` and a `poster` picture |
| Analytics or chat script | `<Script strategy="lazyOnload">` |

## Older way
Older tutorials use `React.lazy` with `<Suspense>` for every page. In Next.js, pages are already separate files (see [Code Splitting](03-code-splitting.md)). Use lazy loading only for parts **inside** a page.

Many older examples also call `setOpen(true)` without `startTransition`. It works, but the nearest `<Suspense>` or `loading.js` can replace the whole screen for a moment.

## Common mistakes
- Lazy-loading what is visible first. The page then feels slower, not faster.
- Making twenty tiny lazy parts. Twenty small requests are worse than one file.
- Writing `import HelpPanel from "./HelpPanel"` at the top **as well**. A normal import puts the code back in the page.
- Forgetting to reserve space, so the page jumps.

## Quick practice
1. A login popup opens from the menu. Few people use it. When should its code load?
2. You lazy-load the page title component. Good idea?
3. A PDF library is used by one "Download" button. How do you load it?

<details><summary>Answers</summary>

1. On click, or on hover to feel faster.
2. No. It is visible at once, so import it normally.
3. With `await import("...")` inside the click handler.

</details>

**One line to remember:** visible now, load now; hidden or far away, load later.

---
← [Code Splitting](03-code-splitting.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dynamic Import](05-dynamic-import.md) →
