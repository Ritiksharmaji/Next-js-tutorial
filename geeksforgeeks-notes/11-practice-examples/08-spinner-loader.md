# Spinner Loader
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

A **spinner** is a small turning circle. It says: "please wait, something is happening".

> **The rule:** the spinner is only CSS. The real question is **who tells you when to show it**. Next.js and React give you that signal for each case.

## The spinner
```js
// src/app/_ui/spinner.js
import styles from "./spinner.module.css";

export default function Spinner({ size = 24, label = "Loading" }) {
  return (
    <span role="status" className={styles.wrap}>
      <span className={styles.circle} style={{ width: size, height: size }} aria-hidden="true" />
      <span className={styles.hiddenText}>{label}</span>
    </span>
  );
}
```

```css
/* src/app/_ui/spinner.module.css */
.wrap { display: inline-flex; align-items: center; }

.circle {
  display: inline-block;
  border: 3px solid #d4d4d4;
  border-top-color: #7c3aed;
  border-radius: 50%;
  animation: turn 0.8s linear infinite;
}

@keyframes turn {
  to { transform: rotate(360deg); }
}

/* Less movement: turn very slowly */
@media (prefers-reduced-motion: reduce) {
  .circle { animation-duration: 6s; }
}

.hiddenText { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }
```

**How it works:** a square with a thick border and `border-radius: 50%` is a ring. One side has another colour. When the ring turns, you see the colour move.

`role="status"` and the hidden word "Loading" are for screen readers. They cannot see a turning ring. No `"use client"` is needed.

## Who gives the signal?

| You are waiting for | Signal | Section below |
|---|---|---|
| Slow data on the server | `<Suspense fallback>` | 1 |
| A form being sent | `useFormStatus()` | 2 |
| Work you start with a click | `useTransition()` | 3 |
| A page after a link click | `useLinkStatus()` | 4 |

### 1. Slow data
```js
// src/app/page.js
import { Suspense } from "react";
import { connection } from "next/server";
import Spinner from "./_ui/spinner";

async function Weather() {
  await connection(); // run for each visitor, not in the build
  await new Promise((resolve) => setTimeout(resolve, 1500)); // pretend to be slow
  return <p>Pune: 27 degrees</p>;
}

export default function HomePage() {
  return (
    <main>
      <h1>Weather</h1>
      <Suspense fallback={<Spinner size={32} label="Loading the weather" />}>
        <Weather />
      </Suspense>
    </main>
  );
}
```

**In the browser:** the title and the ring appear, and after 1.5 seconds the text takes the place of the ring.

If you know the shape of the content, a [skeleton](06-skeleton-loading.md) is better than a spinner.

### 2. A form being sent
`useFormStatus` tells a component inside a `<form>` if the form is being sent. The button must be its **own component**, inside the form.

```js
// src/app/_ui/save-button.js
"use client";

import { useFormStatus } from "react-dom";
import Spinner from "./spinner";

export default function SaveButton() {
  const { pending } = useFormStatus();
  return (
    <button disabled={pending} style={{ minWidth: 120 }}>
      {pending ? <Spinner size={16} label="Saving" /> : "Save"}
    </button>
  );
}
```

```js
// src/app/profile/page.js
import SaveButton from "../_ui/save-button";

async function save(formData) {
  "use server";
  await new Promise((resolve) => setTimeout(resolve, 1500));
  console.log("saved", formData.get("city"));
}

export default function ProfilePage() {
  return (
    <form action={save}>
      <label htmlFor="city">City</label>
      <input id="city" name="city" required />
      <SaveButton />
    </form>
  );
}
```

`disabled` stops a second click. `minWidth` keeps the button the same size when the text changes to a ring.

### 3. Work you start with a click
```js
// src/app/report/page.js
"use client";

import { useState, useTransition } from "react";
import Spinner from "../_ui/spinner";

const makeReport = () =>
  new Promise((resolve) => setTimeout(() => resolve("12 orders today"), 1500));

export default function ReportPage() {
  const [text, setText] = useState("");
  const [pending, startTransition] = useTransition();

  function onClick() {
    startTransition(async () => {
      const result = await makeReport();
      startTransition(() => setText(result));
    });
  }

  return (
    <main>
      <button type="button" onClick={onClick} disabled={pending}>Make report</button>
      {pending ? <Spinner label="Making the report" /> : <p>{text}</p>}
    </main>
  );
}
```

`pending` becomes `true` at the start and `false` at the end, also after an error. With your own `setLoading(true)` it is easy to forget the last `setLoading(false)`.

### 4. After a link click
`useLinkStatus` works in a component **inside** `<Link>`.

```js
// src/app/_ui/link-hint.js
"use client";

import { useLinkStatus } from "next/link";
import Spinner from "./spinner";

export default function LinkHint() {
  const { pending } = useLinkStatus();
  return <span style={{ display: "inline-block", width: 20 }}>{pending && <Spinner size={12} />}</span>;
}
```

```js
// src/app/menu/page.js
import Link from "next/link";
import LinkHint from "../_ui/link-hint";

export default function MenuPage() {
  return (
    <Link href="/profile" prefetch={false}>
      Profile <LinkHint />
    </Link>
  );
}
```

You will rarely see it. Next.js normally loads links **before** the click, so there is nothing to wait for. We used `prefetch={false}` to switch that off.

## Do not show it too early
A ring that flashes for 0.1 seconds looks like an error. Let CSS wait a little:

```css
.wrap { opacity: 0; animation: show 0s 0.3s forwards; }
@keyframes show { to { opacity: 1; } }
```

If the work ends in less than 0.3 seconds, the user never sees a ring.

## How long is the wait?

| Time | Show |
|---|---|
| Below 0.3 s | Nothing |
| 0.3 to about 10 s | Spinner or skeleton |
| Longer | A bar with a percent, or a text such as "This takes about a minute" |

## When to use a library
**react-spinners** has many shapes. Most design kits (Material UI, for example, with `CircularProgress`) have their own. A ring in ten lines of CSS needs no package.

## Older way
- `const [loading, setLoading] = useState(true)` with `useEffect` is the older pattern for page data. Use Suspense on the server.
- In the Pages Router, `router.events` (`routeChangeStart`) showed a bar while a page loaded. It does not exist in the App Router. Use `loading.js` or `useLinkStatus`.
- `useLinkStatus` came in Next 15.3, so a 15.4 app has it.

## Common mistakes
- Calling `useFormStatus` in the same component that renders the `<form>`. `pending` is then always `false`.
- A ring for the whole page when only one box is slow.
- No text for screen readers.
- A button that can be clicked again while it works.

## Quick practice
1. Which part of the CSS makes a ring from a square?
2. Why is `SaveButton` its own component?
3. The work takes 0.1 seconds. Which spinner is best?

<details><summary>Answers</summary>

1. `border-radius: 50%` with a border and no fill.
2. `useFormStatus` reads the form **above** it.
3. None.

</details>

**One line to remember:** the ring is ten lines of CSS; Suspense, `useFormStatus`, `useTransition` and `useLinkStatus` say when to show it.

---
← [Popup](07-popup.md) | [Section overview](README.md) · [Quick view](notes.md) | [Simple Date Picker](09-simple-datepicker.md) →
