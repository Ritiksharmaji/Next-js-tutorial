# Form Validation
> Part of **Practice Examples** (GeeksforGeeks Next.js tutorial, section 11). Notes are in my own words.

**Validation** means checking what the user typed before you use it. For example: is this an email address?

> **The rule:** checks in the browser are for **comfort**. Checks on the server are for **safety**. You always need the server check, because anyone can send data without your form.

## The three levels

| Level | Example | Fast for the user? | Safe? |
|---|---|---|---|
| 1. HTML attributes | `required`, `type="email"` | Yes | No |
| 2. JavaScript in the browser | Message when leaving a field | Yes | No |
| 3. Server Action | Check again before saving | After sending | **Yes** |

### Level 1 alone
```js
// src/app/newsletter/page.js
async function subscribe(formData) {
  "use server";
  const email = String(formData.get("email") ?? "");
  if (!email.includes("@")) return; // the server still checks
  console.log("subscribe", email);
}

export default function NewsletterPage() {
  return (
    <form action={subscribe}>
      <label htmlFor="news-email">Email</label>
      <input id="news-email" name="email" type="email" required />
      <button>Subscribe</button>
    </form>
  );
}
```

**In the browser:** an empty field gives the browser's own message, and the form is not sent. This is enough for a small form.

## A full sign-up form
We want our own messages, next to each field. The trick: write the checks **once**, and use them in both places.

### Step 1. The checks
```js
// src/lib/check-signup.js
export function checkSignup({ name, email, password }) {
  const errors = {};
  if (name.trim().length < 2) errors.name = "Write at least 2 letters.";
  if (!/^\S+@\S+\.\S+$/.test(email)) errors.email = "Write an email like asha@example.com.";
  if (password.length < 8) errors.password = "Use at least 8 characters.";
  return errors; // {} means everything is fine
}
```

### Step 2. The server
```js
// src/app/signup/actions.js
"use server";

import { checkSignup } from "@/lib/check-signup";

export async function signup(prevState, formData) {
  const name = String(formData.get("name") ?? "");
  const email = String(formData.get("email") ?? "");
  const password = String(formData.get("password") ?? "");

  const errors = checkSignup({ name, email, password });
  if (Object.keys(errors).length > 0) {
    // Send back what was typed, but never the password
    return { errors, values: { name, email } };
  }

  // Save the user here. Hash the password first.
  return { done: `Welcome, ${name}!` };
}
```

### Step 3. The form
```js
// src/app/signup/signup-form.js
"use client";

import { useActionState, useEffect, useRef, useState } from "react";
import { checkSignup } from "@/lib/check-signup";
import { signup } from "./actions";
import styles from "./signup.module.css";

const fields = [
  { name: "name", label: "Name", type: "text", autoComplete: "name" },
  { name: "email", label: "Email", type: "email", autoComplete: "email" },
  { name: "password", label: "Password", type: "password", autoComplete: "new-password" },
];

export default function SignupForm() {
  const [state, formAction, pending] = useActionState(signup, {});
  const [typed, setTyped] = useState({}); // messages from the browser check
  const formRef = useRef(null);

  // After the server answers, go to the first wrong field
  useEffect(() => {
    if (state.errors) formRef.current.querySelector('[aria-invalid="true"]')?.focus();
  }, [state]);

  function checkField(event) {
    const values = Object.fromEntries(new FormData(formRef.current));
    const field = event.target.name;
    setTyped((old) => ({ ...old, [field]: checkSignup(values)[field] ?? "" }));
  }

  if (state.done) return <p role="status">{state.done}</p>;

  return (
    <form ref={formRef} action={formAction} onSubmit={() => setTyped({})} noValidate className={styles.form}>
      {fields.map(({ name, label, type, autoComplete }) => {
        const error = typed[name] ?? state.errors?.[name];
        return (
          <div key={name}>
            <label htmlFor={`signup-${name}`}>{label}</label>
            <input
              id={`signup-${name}`}
              name={name}
              type={type}
              autoComplete={autoComplete}
              defaultValue={state.values?.[name]}
              onBlur={checkField}
              aria-invalid={Boolean(error)}
              aria-describedby={error ? `signup-${name}-error` : undefined}
            />
            {error && (
              <p id={`signup-${name}-error`} className={styles.error}>{error}</p>
            )}
          </div>
        );
      })}
      <button disabled={pending}>{pending ? "Sending..." : "Create account"}</button>
    </form>
  );
}
```

```css
/* src/app/signup/signup.module.css */
.form { display: grid; gap: 12px; max-width: 320px; }
.form input { display: block; width: 100%; padding: 8px; border: 1px solid #777; border-radius: 6px; }
.form input[aria-invalid="true"] { border: 2px solid #b91c1c; }
.error { margin: 4px 0 0; color: #b91c1c; font-size: 14px; }
```

```js
// src/app/signup/page.js
import SignupForm from "./signup-form";

export default function SignupPage() {
  return (
    <main>
      <h1>Create an account</h1>
      <SignupForm />
    </main>
  );
}
```

**In the browser:**
1. Type `A` in Name and press Tab: `Write at least 2 letters.` appears. (Browser check.)
2. Press **Create account** with empty fields: three messages appear, and the cursor goes to Name. (Server check.)
3. Fill in everything correctly: `Welcome, Asha!`

## How it works

| Part | Job |
|---|---|
| `useActionState` | Gives the last answer of the server (`state`) and `pending` while waiting |
| `prevState` | The first argument of the action when you use `useActionState` |
| `noValidate` | Switches off the browser's own bubbles, so only our messages show |
| `onBlur` | Runs when the user **leaves** a field. Checking on every key shows errors too early |
| `defaultValue={state.values?.name}` | React empties the form after an action. This puts the text back |
| `aria-invalid` | Tells a screen reader that the field is wrong |
| `aria-describedby` | Connects the message to its field |

## Which check goes where?

| Check | Browser | Server |
|---|---|---|
| Empty, too short, wrong shape | Yes | Yes |
| "This email is already used" | No, it needs the database | Yes |
| Is the user logged in and allowed? | No | Yes |

## When to use a library
**Zod** describes the shape of the data in one place and gives you the errors; it is useful with many fields. **React Hook Form** helps with very large forms in the browser. The idea stays the same: check on the server too.

For Server Actions themselves, see [Server Actions](../05-data-fetching/04-server-actions.md).

## Older way
- Older tutorials use `onSubmit`, `event.preventDefault()`, `useState` for each field, and `fetch("/api/signup")`. It still works, but a Server Action needs less code.
- `useFormState` from `react-dom` was the old name of `useActionState` from `react`. Next 15 with React 19 already has the new name.

## Common mistakes
- Checking only in the browser.
- Forgetting `prevState`. Then `formData` is really the old state, and `formData.get` fails.
- Throwing an error for a wrong email. Return the message instead; `throw` opens the [error page](05-custom-error-page.md).
- Showing the error only with a red border. Colour alone is not enough; write a text.
- Sending the password back in `values`.

## Quick practice
1. A user switches off JavaScript or uses `curl`. Which check still runs?
2. Why `onBlur` and not `onChange`?
3. What does an empty object from `checkSignup` mean?

<details><summary>Answers</summary>

1. Only the server check.
2. With `onChange` the user sees an error after the first letter, before they finish.
3. There are no errors.

</details>

**One line to remember:** write the checks once, use them in the browser to help and on the server to be safe.

---
← [Video Player](03-video-player.md) | [Section overview](README.md) · [Quick view](notes.md) | [Custom Error Page](05-custom-error-page.md) →
