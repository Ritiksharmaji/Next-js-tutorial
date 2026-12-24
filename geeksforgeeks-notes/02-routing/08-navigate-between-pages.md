# Navigating Between Pages in Code
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

Sometimes the user does not click a link, but **your code** must open the next page: after a login, after saving, after a timer.

> **The rule:** in the **browser** (a click, an event) use **`useRouter`**. On the **server** (a page, a Server Action) use **`redirect`**.

If a simple click is enough, use [`<Link>`](07-linking-between-pages.md).

## A small example
A quiz that opens the result page when the answer is right:

```js
// src/app/quiz/page.js
"use client";
import { useState } from "react";
import { useRouter } from "next/navigation";

export default function QuizPage() {
  const router = useRouter();
  const [message, setMessage] = useState("");

  function check(answer) {
    if (answer === 4) {
      router.push("/quiz/won");
    } else {
      setMessage("Try again");
    }
  }

  return (
    <main>
      <p>2 + 2 = ?</p>
      <button onClick={() => check(3)}>3</button>
      <button onClick={() => check(4)}>4</button>
      <p>{message}</p>
    </main>
  );
}
```

```js
// src/app/quiz/won/page.js
export default function WonPage() {
  return <h1>Correct!</h1>;
}
```

Click 3: "Try again". Click 4: the page `/quiz/won` opens, without a reload.

`useRouter` is a hook, so the file needs `"use client"`. Import it from **`next/navigation`**.

## What the router can do

| Method | What it does | Example |
|---|---|---|
| `router.push("/a")` | Opens `/a` and **adds** a step to the history | Search result, next step |
| `router.replace("/a")` | Opens `/a` and **replaces** the current step | After login |
| `router.back()` | Like the browser's Back button | "Back" button |
| `router.forward()` | Like the Forward button | rarely used |
| `router.refresh()` | Asks the server for the current page again | Show new data |
| `router.prefetch("/a")` | Loads `/a` early | Before a likely `push` |

## The history, step by step
The browser keeps a list of the pages you opened. `push` and `replace` change it differently.

```
Start:                Home → Login          (you are at Login)

push("/account"):     Home → Login → Account      Back = Login
replace("/account"):  Home → Account              Back = Home
```

After a login, Back should not show the login form again. So use **`replace`**:

```js
// src/app/login/page.js
"use client";
import { useRouter } from "next/navigation";

export default function LoginPage() {
  const router = useRouter();

  function handleSubmit(event) {
    event.preventDefault();
    // a real app checks the password on the server here
    router.replace("/account");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="user" placeholder="Name" />
      <button>Log in</button>
    </form>
  );
}
```

```js
// src/app/account/page.js
import BackButton from "./back-button";

export default function AccountPage() {
  return (
    <main>
      <h1>Your account</h1>
      <BackButton />
    </main>
  );
}
```

```js
// src/app/account/back-button.js
"use client";
import { useRouter } from "next/navigation";

export default function BackButton() {
  const router = useRouter();
  return <button onClick={() => router.back()}>Go back</button>;
}
```

`back()` has a weak point: if the user opened the page from a WhatsApp link, "back" leaves your site or does nothing. A `<Link href="/">` is safer there.

## On the server: `redirect`
A Server Component or a Server Action has no router. It uses `redirect`:

```js
// src/app/notes/new/page.js
import { redirect } from "next/navigation";

async function saveNote(formData) {
  "use server";
  const text = formData.get("text");
  console.log("Saving:", text); // a real app writes to a database
  redirect("/notes");
}

export default function NewNotePage() {
  return (
    <form action={saveNote}>
      <input name="text" placeholder="Note" />
      <button>Save</button>
    </form>
  );
}
```

```js
// src/app/notes/page.js
export default function NotesPage() {
  return <h1>All notes</h1>;
}
```

Press Save. The code runs on the server, and then `/notes` opens.

**`redirect` works by throwing an error.** So never put it inside `try`:

```js no-run
// src/app/wrong/actions.js
"use server";
import { redirect } from "next/navigation";

export async function save() {
  try {
    // ... save
    redirect("/notes");      // wrong: catch swallows it, nobody moves
  } catch (error) {
    console.log("failed");
  }
}
```

Write `redirect` **after** the `try/catch`. All other kinds of redirect are in [Redirects](10-redirects.md).

## Which one do I use?

| Situation | Use | Why |
|---|---|---|
| A menu item | `<Link>` | A normal click |
| `onClick` with a check | `router.push` | Event in the browser |
| After login | `router.replace` | Back must skip the form |
| After a Server Action | `redirect` | The code is on the server |
| User may not see this page | `redirect` in the page | Before anything is shown |
| Change only `?sort=price` in the URL | `router.replace` or `history.replaceState` | See below |

## Only change the URL
A tab or a sort order can be in the URL, so the user can share it. If the server does **not** need it, use the browser's own function:

```js
// src/app/photos/page.js
"use client";
import { Suspense } from "react";
import { useSearchParams } from "next/navigation";

function View() {
  const view = useSearchParams().get("view") ?? "grid";
  return <p>View: {view}</p>;
}

export default function PhotosPage() {
  function show(view) {
    window.history.replaceState(null, "", `?view=${view}`);
  }
  return (
    <main>
      <button onClick={() => show("grid")}>Grid</button>
      <button onClick={() => show("list")}>List</button>
      <Suspense fallback={<p>View: ...</p>}>
        <View />
      </Suspense>
    </main>
  );
}
```

Click List: the URL becomes `/photos?view=list` and the text changes to **View: list**. No request goes to the server. If the server must load other data, use `router.replace("?view=list")`.

## Older way

| Older (`next/router`, Pages Router) | Now (`next/navigation`) |
|---|---|
| `import { useRouter } from "next/router"` | `import { useRouter } from "next/navigation"` |
| `router.query.id` | `useParams()`, `useSearchParams()` |
| `router.pathname` | `usePathname()` |
| `router.events.on("routeChangeStart", ...)` | A `useEffect` that watches `usePathname()` |
| `router.push(url, undefined, { shallow: true })` | `window.history.pushState` |

React Router's `useNavigate()("/a")` is `router.push("/a")` here.

## Common mistakes
- Importing from `next/router` in the `app` folder. It gives an error.
- Calling `router.push` while the component is drawing. Call it in an event or in `useEffect`.
- Calling `redirect` in `onClick`. Use the router there.
- Putting text from the user directly in `router.push`. A `javascript:` address would run as code. Allow only paths you know.
- `window.location.href = "/a"` for your own pages. It reloads everything.

## Quick practice
1. The user pays, then sees "Thank you". Back must not open the payment form. `push` or `replace`?
2. You are in a Server Action. How do you open `/orders`?
3. Where do you import `useRouter` from?

<details><summary>Answers</summary>

1. `replace`.
2. `redirect("/orders")`, outside `try`.
3. `next/navigation`.

</details>

**One line to remember:** browser event → `useRouter`, server code → `redirect`; `push` adds a step, `replace` does not.

---
← [Linking Between Pages](07-linking-between-pages.md) | [Section overview](README.md) · [Quick view](notes.md) | [Getting the Current Route](09-get-current-route.md) →
