# Practice Examples — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 11. Notes are in my own words.

Eleven small parts that many websites need. Each one starts with what HTML and CSS can already do, then adds a little React.

## Topics at a glance

| # | Example | In one line |
|---|---|---|
| 01 | [Custom Local Fonts](01-custom-local-fonts.md) | File in `src/fonts/`, one `localFont` call for one family. |
| 02 | [Image Carousel](02-image-carousel.md) | One index in state moves one long row. |
| 03 | [Video Player](03-video-player.md) | `<video controls>` first; own buttons call its methods. |
| 04 | [Form Validation](04-form-validation.md) | Same checks in the browser (help) and on the server (safety). |
| 05 | [Custom Error Page](05-custom-error-page.md) | `not-found.js`, `error.js`, `global-error.js`. |
| 06 | [Skeleton Loading](06-skeleton-loading.md) | A grey copy of the same size as `<Suspense>` fallback. |
| 07 | [Popup](07-popup.md) | `<dialog>` + `showModal()`. |
| 08 | [Spinner Loader](08-spinner-loader.md) | A CSS ring; React says when to show it. |
| 09 | [Simple Date Picker](09-simple-datepicker.md) | `<input type="date">` first; dates as local text. |
| 10 | [YouTube Videos](10-youtube-videos.md) | `/embed/ID` in an iframe; a picture first for lists. |
| 11 | [Slider](11-slider.md) | `<input type="range">`, read with `Number()`. |

## Use the browser first

| You need | HTML that already does it | What you get for free |
|---|---|---|
| Popup | `<dialog>` | Esc, focus, dark background |
| Small menu or help text | `popover` attribute | Closes on outside click |
| Date | `<input type="date">` | Calendar, phone picker |
| Slider | `<input type="range">` | Keyboard, touch |
| Video | `<video controls>` | All buttons, captions |
| Simple form checks | `required`, `type="email"` | Messages |

## Server or Client Component?

| Client (`"use client"`) | Server is fine |
|---|---|
| Carousel, own video buttons, popup, own calendar, slider, form with messages, `error.js` | Skeleton, CSS spinner, `<video controls>`, iframe, `not-found.js`, fonts |

Keep the client part small: the page stays on the server and passes data as props.

## Which waiting sign?

| Waiting for | Use |
|---|---|
| Content with a known shape | Skeleton in `<Suspense>` |
| Form being sent | Spinner with `useFormStatus` |
| Work after a click | Spinner with `useTransition` |
| Less than 0.3 s | Nothing |

## Which error file?

| Problem | File |
|---|---|
| Unknown URL or `notFound()` | `not-found.js` |
| Crash in a page | `error.js` (client) |
| Crash in the root layout | `global-error.js` (client, with `<html>`) |
| Wrong form input | No file: return a message |

## Two rules from Cache Components
1. **Pages are hidden, not removed,** when you click a link. Close popups and pause videos in a `useLayoutEffect` cleanup.
2. **No `new Date()` while rendering.** Read the time in the browser (a ref function or an effect), or behind `<Suspense>` with `await connection()`.

## Code reminders
```js
setIndex((i) => (i + step + count) % count);                  // carousel, goes round
const [state, formAction, pending] = useActionState(action, {}); // action(prevState, formData)
dialogRef.current.showModal();                                // popup
export default function ErrorPage({ error, retry }) {}        // Next 15: reset
setVolume(Number(e.target.value));                            // slider
```

```css
@media (prefers-reduced-motion: reduce) { .track { transition: none; } }
```

## Make it usable for everyone
- `<button>` for clicks, never `<div>`.
- Every field has a label. Every iframe has a title.
- Error text next to the field, connected with `aria-describedby`.
- Hidden slides get `inert`.
- The focus outline stays visible.
- Movement has a stop button, and less movement for people who ask for it.

## Mistakes to avoid
- Checking a form only in the browser.
- A skeleton with another size than the content.
- `<Suspense>` inside the slow component and not around it.
- `useFormStatus` in the component that renders the `<form>`.
- `toISOString()` for a local date.
- `youtube.com/watch` in an iframe.
- `autoPlay` without `muted`.

## Practice questions

**Q1.** A carousel has 3 pictures and `index` is 0. What does `(0 - 1 + 3) % 3` give?
<details><summary>Answer</summary>

2, the last picture.
</details>

**Q2.** Why must the server check the form again?
<details><summary>Answer</summary>

Anyone can send data without your page. The browser check only helps the user.
</details>

**Q3.** Which file is shown for `/no-such-page`?
<details><summary>Answer</summary>

`src/app/not-found.js`, with status 404.
</details>

**Q4.** What is the difference between `retry` and `reset` in `error.js`?
<details><summary>Answer</summary>

`retry` loads the data again and renders. `reset` only renders again. Next 15 has only `reset`.
</details>

**Q5.** Skeleton or spinner for a "Save" button?
<details><summary>Answer</summary>

A spinner. There is no content shape to copy.
</details>

**Q6.** Name three things `showModal()` gives you.
<details><summary>Answer</summary>

Esc closes it, the page behind is blocked, and there is a `::backdrop`. The focus also goes back to the button.
</details>

**Q7.** It is 24 December, 3:00 in India. What does `toISOString()` say?
<details><summary>Answer</summary>

23 December, because it uses UTC.
</details>

**Q8.** Why does our YouTube list show pictures first?
<details><summary>Answer</summary>

Each player loads many files. The picture is light, and the player loads only after a click.
</details>

**Q9.** Why is `"40" + 5` a danger with a slider?
<details><summary>Answer</summary>

The value is text, so the result is `"405"`. Use `Number()` first.
</details>

**Q10.** You have a Regular and a Bold font file. How many `localFont` calls?
<details><summary>Answer</summary>

One, with an array in `src`.
</details>

**One line to remember:** start with the HTML tag that already does the job, add a little state, and test it with the keyboard.
