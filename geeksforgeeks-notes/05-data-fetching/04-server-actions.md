# Server Actions
> Part of **Data Fetching** (GeeksforGeeks Next.js tutorial, section 5). Notes are in my own words.

A **Server Action** is a function that **runs on the server** but is **started by a form or a click** in the browser.

> **The rule:** write `"use server"`, give the function to `<form action={...}>`, change the data, then refresh what changed.

You do not write an API route and no `fetch`. Next.js makes the request for you.

## Example: a guest book

```js
// src/lib/messages.js
import { cacheTag } from "next/cache";

// Demo only: a list in memory. A real app uses a database.
const store = (globalThis.guestBook ??= {
  nextId: 2,
  items: [{ id: 1, text: "Welcome!" }],
});

export async function getMessages() {
  "use cache";
  cacheTag("messages");
  return [...store.items];
}

export function saveMessage(text) {
  store.items.push({ id: store.nextId++, text });
}

export function removeMessage(id) {
  store.items = store.items.filter((m) => m.id !== id);
}
```

```js
// src/app/guests/actions.js
"use server";
import { updateTag } from "next/cache";
import { removeMessage, saveMessage } from "@/lib/messages";

export async function addMessage(formData) {
  const text = String(formData.get("text") ?? "").trim();
  if (!text) return;
  saveMessage(text);
  updateTag("messages");
}

export async function deleteMessage(id) {
  removeMessage(Number(id));
  updateTag("messages");
}
```

```js
// src/app/guests/page.js
import { getMessages } from "@/lib/messages";
import { addMessage, deleteMessage } from "./actions";

export default async function GuestsPage() {
  const messages = await getMessages();
  return (
    <main>
      <h1>Guest book</h1>
      <form action={addMessage}>
        <input name="text" placeholder="Your message" />
        <button>Send</button>
      </form>
      <ul>
        {messages.map((m) => (
          <li key={m.id}>
            {m.text}
            <form action={deleteMessage.bind(null, m.id)}>
              <button>Delete</button>
            </form>
          </li>
        ))}
      </ul>
    </main>
  );
}
```

Open `/guests`, type "Nice tea" and press **Send**. The new line appears without a page reload, and the input is empty again.

## What happens, step by step
1. You press **Send**. The browser sends a POST request to the same page.
2. The server runs `addMessage(formData)`. `formData.get("text")` reads the field with `name="text"`.
3. `updateTag("messages")` throws away the saved list.
4. The server makes the page again and sends it back **in the same answer**.

`deleteMessage.bind(null, m.id)` fixes the first argument. So the button of each line knows its own id.

## Where can I write `"use server"`?

| Place | Allowed? | Note |
|---|---|---|
| Top of a file (`actions.js`) | Yes, **best** | Every export is an action. All must be `async` |
| First line inside an `async` function in a Server Component | Yes | Good for one small action |
| Inside a Client Component file | **No** | Import the action from `actions.js` |

Do not mix up: `"use server"` does **not** mean "Server Component". Those need no directive.

## Show errors and "Sending..."
`useActionState` gives you three things: the last answer, the action for the form, and `pending`.

```js
// src/app/contact/actions.js
"use server";

export async function sendContact(previousState, formData) {
  const email = String(formData.get("email") ?? "");
  if (!email.includes("@")) {
    return { ok: false, message: "Please write a correct email.", email };
  }
  await new Promise((r) => setTimeout(r, 1000)); // pretend to send
  return { ok: true, message: "Thank you!", email: "" };
}
```

```js
// src/app/contact/contact-form.js
"use client";
import { useActionState } from "react";
import { sendContact } from "./actions";

export default function ContactForm() {
  const [state, action, pending] = useActionState(sendContact, {
    ok: false,
    message: "",
    email: "",
  });
  return (
    <form action={action}>
      <input name="email" placeholder="Email" defaultValue={state.email} />
      <button disabled={pending}>{pending ? "Sending..." : "Send"}</button>
      <p role="status">{state.message}</p>
    </form>
  );
}
```

```js
// src/app/contact/page.js
import ContactForm from "./contact-form";

export default function ContactPage() {
  return <ContactForm />;
}
```

| You type | You see |
|---|---|
| `abc` | Please write a correct email. |
| `a@b.com` | "Sending..." for 1 second, then "Thank you!" |

**With `useActionState` the action gets one more argument in front:** `(previousState, formData)`.

**Return** a message for normal mistakes of the user. **Throw** only for real problems.

## Refresh the data after a change

| Function | What it does | Use when |
|---|---|---|
| `updateTag("messages")` | Throws the saved data away now | The user must see the own change at once |
| `revalidateTag("messages", "max")` | Shows the old data once more, makes new data in the background | A small delay is fine |
| `revalidatePath("/guests")` | Refreshes one page | You have no tag |
| `refresh()` | Makes the current page again. Saved data stays | The data is not cached |
| `redirect("/thanks")` | Sends the user to another page | After a long form |

- All come from `next/cache`, only `redirect` comes from `next/navigation`.
- `updateTag` works **only** in Server Actions. `revalidateTag` also works in `route.js`.
- `redirect` stops the function. Write it as the **last** line, after `updateTag`, and not inside `try/catch`.

## Start an action from a click
A form is the best way. If there is no form, use `startTransition` in a Client Component:

```js
// src/app/likes/like-button.js
"use client";
import { useState, useTransition } from "react";
import { addLike } from "./actions";

export default function LikeButton() {
  const [likes, setLikes] = useState(0);
  const [pending, startTransition] = useTransition();
  return (
    <button
      disabled={pending}
      onClick={() =>
        startTransition(async () => {
          const total = await addLike();
          setLikes(total);
        })
      }
    >
      Likes: {likes}
    </button>
  );
}
```

```js
// src/app/likes/actions.js
"use server";

let total = 0; // demo only

export async function addLike() {
  total = total + 1;
  return total;
}
```

```js
// src/app/likes/page.js
import LikeButton from "./like-button";

export default function LikesPage() {
  return <LikeButton />;
}
```

## Safety: an action is a public door
Anyone can send a request to an action, without your form. So check inside **every** action:

| Check | Example |
|---|---|
| Who is it? | Read the session. No user: stop |
| May they do this? | Does message 5 belong to this user? |
| Is the input correct? | Empty, too long, wrong type |

Hiding the Delete button is **not** protection. This guest book has no login, so everybody can delete. A real app needs the first two checks. See [JWT and Sessions](../08-authentication-and-security/02-jwt-and-sessions.md).

## Server Action or `route.js`?

| | Server Action | `route.js` |
|---|---|---|
| Called by | Your own forms and buttons | Anybody with the URL |
| Good for | Save, change, delete | Mobile app, webhook, public API |
| For **reading** data? | No. Actions run one after the other | Yes |

## Older way
- **Pages Router:** a file in `pages/api`, then `onSubmit`, `preventDefault` and `fetch` in the browser. This still works, but it is more code.
- **Next 13:** actions had to be switched on in the config. Since Next 14 they are on by default.
- **Next 14-15:** `revalidateTag("messages")` with one argument. Now give a second one: `"max"`. `updateTag` is new in Next 16.
- **React 18:** the hook was called `useFormState`. Now it is `useActionState`, from `react`.

## Common mistakes
- Input without `name`. Then `formData.get(...)` is `null`.
- `action={addMessage()}` with brackets. This calls it while rendering. Write `action={addMessage}`.
- Forgetting to refresh. The data is saved, but the page shows the old list.
- Trusting an id or a price that comes from the form.
- Forgetting `previousState` when you use `useActionState`.

## Quick practice
1. The list does not change after Send, but after some time it does. What is missing?
2. Can you write `"use server"` inside a function in a `"use client"` file?
3. A webhook must refresh the messages. `updateTag` or `revalidateTag`?

<details><summary>Answers</summary>

1. `updateTag("messages")` (or `revalidatePath`) after saving.
2. No. Put the action in its own file and import it.
3. `revalidateTag`. A webhook arrives in `route.js`, and `updateTag` works only in Server Actions.

</details>

**One line to remember:** form → `"use server"` function → change data → `updateTag`.

---
← [Client-Side Data Fetching](03-client-side-data-fetching.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
