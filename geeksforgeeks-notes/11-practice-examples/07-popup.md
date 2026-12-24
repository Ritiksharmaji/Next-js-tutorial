# Popup
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

A **popup** is a small box on top of the page. HTML has a tag for it: `<dialog>`.

> **The rule:** use `<dialog>` and open it with `showModal()`. The browser then does the hard parts: the Esc key, the focus and the dark background.

## What we build
A button opens a box in the middle of the screen. You can close it with the **Close** button, the **Esc** key, or a click outside.

```js
// src/app/_ui/popup.js
"use client";

import { useId, useLayoutEffect, useRef } from "react";
import styles from "./popup.module.css";

export default function Popup({ buttonText, title, children }) {
  const dialogRef = useRef(null);
  const titleId = useId();

  // Close it when the user goes to another page
  useLayoutEffect(() => {
    const dialog = dialogRef.current;
    return () => dialog.close();
  }, []);

  function closeOnOutsideClick(event) {
    // The dialog itself is only hit when the click is outside the inner box
    if (event.target === dialogRef.current) dialogRef.current.close();
  }

  return (
    <>
      <button type="button" onClick={() => dialogRef.current.showModal()}>
        {buttonText}
      </button>

      <dialog
        ref={dialogRef}
        className={styles.popup}
        aria-labelledby={titleId}
        onClick={closeOnOutsideClick}
      >
        <div className={styles.inner}>
          <h2 id={titleId}>{title}</h2>
          {children}
          <button type="button" onClick={() => dialogRef.current.close()}>Close</button>
        </div>
      </dialog>
    </>
  );
}
```

```css
/* src/app/_ui/popup.module.css */
.popup {
  margin: auto; /* keeps it in the middle, even with a "* { margin: 0 }" reset */
  padding: 0;
  width: min(420px, 90vw);
  border: none;
  border-radius: 12px;
}

.popup::backdrop { background: rgb(0 0 0 / 50%); }

.inner { display: grid; gap: 16px; padding: 24px; }
```

```js
// src/app/page.js
import Popup from "./_ui/popup";

export default function HomePage() {
  return (
    <main>
      <h1>Tea shop</h1>
      <Popup buttonText="Delivery times" title="When do we deliver?">
        <p>Monday to Saturday, from 9 to 18.</p>
      </Popup>
    </main>
  );
}
```

**In the browser:** a click on **Delivery times** makes the page dark and shows the box. Press Esc: the box closes, and the focus is back on the button.

`page.js` is a Server Component. The text inside `<Popup>` can come from the server too.

## What the browser does for you

| Job | With `<dialog>` + `showModal()` | With your own `<div>` |
|---|---|---|
| On top of everything | Yes, no `z-index` needed | You fight with `z-index` |
| Esc closes it | Yes | You write it |
| Page behind cannot be clicked | Yes | You write it |
| Focus moves into the box, and back after closing | Yes | You write it |
| Dark background | `::backdrop` | Another `<div>` |

**`show()` or `showModal()`?** `show()` opens the box without blocking the page and without a dark background. For a popup you want `showModal()`.

## Ask "are you sure?"
A popup can also ask a question. Here the parent decides what happens after **Yes**.

```js
// src/app/_ui/confirm-button.js
"use client";

import { useId, useRef } from "react";
import styles from "./popup.module.css";

export default function ConfirmButton({ children, question, onYes }) {
  const dialogRef = useRef(null);
  const questionId = useId();

  function yes() {
    dialogRef.current.close();
    onYes();
  }

  return (
    <>
      <button type="button" onClick={() => dialogRef.current.showModal()}>{children}</button>
      <dialog ref={dialogRef} className={styles.popup} aria-labelledby={questionId}>
        <div className={styles.inner}>
          <p id={questionId}>{question}</p>
          <button type="button" autoFocus onClick={() => dialogRef.current.close()}>No, keep it</button>
          <button type="button" onClick={yes}>Yes, delete</button>
        </div>
      </dialog>
    </>
  );
}
```

```js
// src/app/cart/page.js
"use client";

import { useState } from "react";
import ConfirmButton from "../_ui/confirm-button";

export default function CartPage() {
  const [items, setItems] = useState(["Green tea", "Cup"]);
  return (
    <ul>
      {items.map((item) => (
        <li key={item}>
          {item}{" "}
          <ConfirmButton
            question={`Delete ${item}?`}
            onYes={() => setItems((old) => old.filter((i) => i !== item))}
          >
            Delete
          </ConfirmButton>
        </li>
      ))}
    </ul>
  );
}
```

The safe answer comes first and gets the focus. So a quick Enter does not delete anything. There is no close on outside click here, because the user should answer.

## Which kind of popup?

| Kind | Blocks the page? | HTML | Example |
|---|---|---|---|
| **Modal** | Yes | `<dialog>` + `showModal()` | "Delete this?" |
| **Popover** | No | `popover` attribute | Small menu, help text |
| **Toast** | No, and goes away alone | A box with `role="status"` | "Saved" |

A popover needs no state and no JavaScript of your own. A click outside closes it.

```js
// src/app/help/page.js
export default function HelpPage() {
  return (
    <main>
      <button type="button" popoverTarget="size-help">Which size?</button>
      <div id="size-help" popover="auto">
        <p>Small is 200 ml. Large is 350 ml.</p>
      </div>
    </main>
  );
}
```

## Good manners
- Open a popup after a **click**. A popup that opens alone on page load annoys people.
- One popup at a time.
- For a long form, use a normal page.
- If people should be able to share the popup as a link, use its own URL.

## Why the cleanup?
With `cacheComponents: true`, Next.js hides the old page and keeps its state when you click a link. An open popup would be open again when the user comes back. `dialog.close()` in the cleanup stops that. In Next 15 the page is removed, so this problem does not exist there, but the code still works.

## When to use a library
**Radix UI**, **Headless UI** and **React Aria** have dialogs, menus and tooltips that work together. They help when you have many kinds. For a few popups, `<dialog>` is enough.

## Older way
Older tutorials use a `<div>` with `position: fixed`, `useState(false)`, `createPortal` and a high `z-index`, or the package `reactjs-popup`. They were written before all browsers had `<dialog>`. All current browsers have it now.

## Common mistakes
- Writing `<dialog open>`. It opens without the dark background and without blocking the page. Use `showModal()`.
- A CSS reset `* { margin: 0 }` moves the box to the top left corner. Set `margin: auto` on the dialog.
- `display: flex` on the `dialog` itself. Then it is visible even when closed. Put it on the inner box.
- No title for screen readers. Use `aria-labelledby`.
- Closing only with an X icon with no text. Add `aria-label="Close"`.

## Quick practice
1. What is the difference between `show()` and `showModal()`?
2. Why is there a `.inner` box inside the dialog?
3. You want a "Saved" message for three seconds. Modal, popover or toast?

<details><summary>Answers</summary>

1. `showModal()` blocks the page, adds the dark background and closes with Esc. `show()` does not.
2. It covers the whole dialog, so a click that hits the `dialog` itself must be outside the box.
3. A toast.

</details>

**One line to remember:** `<dialog>` plus `showModal()` gives you Esc, focus and the dark background for free.

---
← [Skeleton Loading](06-skeleton-loading.md) | [Section overview](README.md) · [Quick view](notes.md) | [Spinner Loader](08-spinner-loader.md) →
