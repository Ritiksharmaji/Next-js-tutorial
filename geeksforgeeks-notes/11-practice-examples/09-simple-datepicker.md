# Simple Date Picker
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

A **date picker** lets the user choose a day from a calendar. HTML already has one: `<input type="date">`.

> **The rule:** use `<input type="date">` first. Build your own calendar only when you need another look, or special days.

## Example 1: the built-in one
```js
// src/app/page.js
"use client";

import { useState } from "react";

// Local date as text: 2026-12-24
function toText(date) {
  const y = date.getFullYear();
  const m = String(date.getMonth() + 1).padStart(2, "0");
  const d = String(date.getDate()).padStart(2, "0");
  return `${y}-${m}-${d}`;
}

// Runs in the browser only, when the input is on the page
function setMinToday(input) {
  if (input) input.min = toText(new Date());
}

export default function BookingPage() {
  const [day, setDay] = useState("");

  return (
    <main>
      <label htmlFor="day">Day of your visit</label>
      <input
        id="day"
        name="day"
        type="date"
        ref={setMinToday}
        value={day}
        onChange={(e) => setDay(e.target.value)}
      />
      <p>{day ? `You chose ${day}` : "No day chosen"}</p>
    </main>
  );
}
```

**In the browser:** a field with a calendar button. Days before today cannot be chosen. On a phone, the phone's own date picker opens.

The look depends on the browser and the user's language. The **value** is always `YYYY-MM-DD` text, or `""`.

| Attribute | Meaning | Example |
|---|---|---|
| `min` / `max` | First and last allowed day | `min="2026-12-24"` |
| `defaultValue` | Start value, without state | `defaultValue="2027-01-01"` |
| `required` | Must be filled in | `required` |

Related types: `type="time"`, `type="datetime-local"`, `type="month"` (not in every browser).

### Two date traps
**Trap 1: `new Date()` while rendering.** The page is prepared during the build, so "today" would be the build day. With Cache Components, Next.js stops the build with an error about the current time. That is why the example reads the date in a **ref function**, which runs only in the browser.

**Trap 2: `toISOString()`.** It gives the date in UTC (world time), not in your time.

| Time in India | `toISOString().slice(0, 10)` | `toText(date)` |
|---|---|---|
| 24 Dec, 10:00 | `2026-12-24` | `2026-12-24` |
| 24 Dec, 03:00 | `2026-12-23` (wrong) | `2026-12-24` |

## Example 2: your own calendar
The plan:
1. Keep one date in state: the day that has the **focus**. Its month is the month we show.
2. Make the weeks of that month as a table.
3. Arrow keys move the focus. Enter or a click chooses.

```js
// src/lib/dates.js
export function fromText(text) {
  const [y, m, d] = text.split("-").map(Number);
  return new Date(y, m - 1, d); // months start at 0
}

export function toText(date) {
  const m = String(date.getMonth() + 1).padStart(2, "0");
  const d = String(date.getDate()).padStart(2, "0");
  return `${date.getFullYear()}-${m}-${d}`;
}

export function addDays(date, n) {
  return new Date(date.getFullYear(), date.getMonth(), date.getDate() + n);
}

// 31 January + 1 month = 28 February (not 3 March)
export function addMonths(date, n) {
  const last = new Date(date.getFullYear(), date.getMonth() + n + 1, 0).getDate();
  return new Date(date.getFullYear(), date.getMonth() + n, Math.min(date.getDate(), last));
}

// Rows of 7 cells, starting on Monday. Empty cells are null.
export function weeksOf(date) {
  const y = date.getFullYear();
  const m = date.getMonth();
  const empty = (new Date(y, m, 1).getDay() + 6) % 7;
  const total = new Date(y, m + 1, 0).getDate();
  const cells = Array(empty).fill(null);
  for (let d = 1; d <= total; d++) cells.push(new Date(y, m, d));
  while (cells.length % 7 !== 0) cells.push(null);
  return Array.from({ length: cells.length / 7 }, (_, i) => cells.slice(i * 7, i * 7 + 7));
}
```

```js
// src/app/_ui/date-picker.js
"use client";

import { useEffect, useRef, useState } from "react";
import { addDays, addMonths, fromText, toText, weeksOf } from "@/lib/dates";
import styles from "./date-picker.module.css";

const keys = {
  ArrowLeft: (d) => addDays(d, -1),
  ArrowRight: (d) => addDays(d, 1),
  ArrowUp: (d) => addDays(d, -7),
  ArrowDown: (d) => addDays(d, 7),
  PageUp: (d) => addMonths(d, -1),
  PageDown: (d) => addMonths(d, 1),
};

export default function DatePicker({ label, name, start }) {
  const [value, setValue] = useState("");
  const [open, setOpen] = useState(false);
  const [focus, setFocus] = useState(() => fromText(start));
  const openButton = useRef(null);
  const focusButton = useRef(null);
  const moveFocus = useRef(false);

  // After a key press or opening: put the real focus on the right day
  useEffect(() => {
    if (open && moveFocus.current) focusButton.current?.focus();
    moveFocus.current = false;
  }, [open, focus]);

  function show() {
    moveFocus.current = true;
    setOpen(true);
  }

  function close() {
    setOpen(false);
    openButton.current.focus();
  }

  function onDayKey(event) {
    const change = keys[event.key];
    if (!change) return;
    event.preventDefault(); // do not scroll the page
    moveFocus.current = true;
    setFocus(change(focus));
  }

  function choose(day) {
    setValue(toText(day));
    setFocus(day);
    close();
  }

  const month = focus.toLocaleDateString("en-GB", { month: "long", year: "numeric" });

  return (
    <div className={styles.picker} onKeyDown={(e) => { if (open && e.key === "Escape") close(); }}>
      <input type="hidden" name={name} value={value} />
      <button type="button" ref={openButton} aria-expanded={open} onClick={open ? close : show}>
        {label}: {value || "choose a day"}
      </button>

      {open && (
        <div role="dialog" aria-label={label} className={styles.box}>
          <div className={styles.top}>
            <button type="button" aria-label="Previous month" onClick={() => setFocus(addMonths(focus, -1))}>‹</button>
            <strong aria-live="polite">{month}</strong>
            <button type="button" aria-label="Next month" onClick={() => setFocus(addMonths(focus, 1))}>›</button>
          </div>

          <table onKeyDown={onDayKey}>
            <thead>
              <tr>{["Mo", "Tu", "We", "Th", "Fr", "Sa", "Su"].map((d) => <th key={d} scope="col">{d}</th>)}</tr>
            </thead>
            <tbody>
              {weeksOf(focus).map((week, w) => (
                <tr key={w}>
                  {week.map((day, i) => {
                    if (!day) return <td key={i} />;
                    const text = toText(day);
                    const isFocus = text === toText(focus);
                    return (
                      <td key={i}>
                        <button
                          type="button"
                          ref={isFocus ? focusButton : null}
                          tabIndex={isFocus ? 0 : -1}
                          aria-pressed={text === value}
                          aria-label={day.toLocaleDateString("en-GB", { dateStyle: "full" })}
                          onClick={() => choose(day)}
                        >
                          {day.getDate()}
                        </button>
                      </td>
                    );
                  })}
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      )}
    </div>
  );
}
```

```css
/* src/app/_ui/date-picker.module.css */
.picker { position: relative; display: inline-block; }
.box { position: absolute; z-index: 1; margin-top: 4px; padding: 12px; background: white; color: #111; border: 1px solid #bbb; border-radius: 10px; }
.top { display: flex; justify-content: space-between; align-items: center; }
.box button { width: 36px; height: 36px; border: none; border-radius: 8px; background: none; color: inherit; cursor: pointer; }
.box button:hover { background: #ede9fe; }
.box button:focus-visible { outline: 3px solid #7c3aed; }
.box button[aria-pressed="true"] { background: #7c3aed; color: white; }
```

```js
// src/app/trip/page.js
import DatePicker from "../_ui/date-picker";

export default function TripPage() {
  return (
    <form>
      <DatePicker label="Start of the trip" name="start" start="2026-12-24" />
    </form>
  );
}
```

**In the browser:** a button. A click opens December 2026 with the focus on 24. Press the right arrow for 25, Page Down for January 2027, Enter to choose, Esc to close.

### Points to understand

| Part | Why |
|---|---|
| `start` comes from the parent | No `new Date()` while rendering (trap 1) |
| `(getDay() + 6) % 7` | `getDay()` gives 0 for Sunday. This makes Monday 0 |
| `new Date(y, m + 1, 0)` | Day 0 of the next month = the last day of this month |
| `tabIndex` 0 for one day, -1 for the others | Tab jumps to one day only; arrows do the rest |
| `<input type="hidden">` | The chosen date is sent with the form |

## Always check on the server
`min` and your calendar can be skipped. Check the date again in the Server Action. See [Form Validation](04-form-validation.md).

## When to use a library
Choose one when you need date ranges, blocked days or many languages: **React DayPicker** or **react-datepicker**. A calendar that is easy for everyone to use is hard work, so this is a good place for a library.

## Common mistakes
- `new Date("2026-12-24")` is midnight in **UTC**. In America it shows 23 December. Use `fromText`.
- Forgetting that months start at 0: `new Date(2026, 12, 1)` is January 2027.
- `min={toText(new Date())}` directly in the JSX. See trap 1.
- Days as `<div>`. They cannot get the focus.

## Quick practice
1. Which format does `<input type="date">` give you?
2. What is `new Date(2027, 2, 0)`?
3. Why does only one day have `tabIndex={0}`?

<details><summary>Answers</summary>

1. Text: `YYYY-MM-DD`.
2. 28 February 2027: day 0 of March.
3. So that the Tab key does not stop at 31 buttons. The arrow keys move between days.

</details>

**One line to remember:** `<input type="date">` first; keep dates as local `YYYY-MM-DD` text, and never read "today" while rendering.

---
← [Spinner Loader](08-spinner-loader.md) | [Section overview](README.md) · [Quick view](notes.md) | [YouTube Videos](10-youtube-videos.md) →
