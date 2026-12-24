# create-next-app and Your First Application
> Part of **Basics** (GeeksforGeeks Next.js tutorial, section 1). Notes are in my own words.

**`create-next-app`** is the official tool that makes a new Next.js project for you.

> **The rule:** answer a few questions (or pass flags), and you get a project that already runs.

This page has two parts: **the questions**, then **one small app** built with the result.

# Part 1: the tool

```bash
npx create-next-app@latest
```

## The first two questions

```
? What is your project named? › my-app
? Would you like to use the recommended Next.js defaults?
❯   Yes, use recommended defaults
    No, reuse previous settings
    No, customize settings
```

| Choice | You get |
|---|---|
| **Yes, recommended** | TypeScript, ESLint, Tailwind CSS, Cache Components, AGENTS.md, agent feedback, **no** `src/` folder |
| **Reuse previous** | The same answers as last time (shown only if you used the tool before) |
| **Customize** | You answer each question yourself |

These notes use **JavaScript** and a **`src/` folder**, so choose **customize**.

## The other questions

| Question | Answer for these notes | What it means |
|---|---|---|
| Use TypeScript? | **No** | JavaScript with types. "No" gives `.js` files |
| Which linter? | **ESLint** | A linter finds likely mistakes in your code |
| Use React Compiler? | **No** | Makes some React re-renders faster. Not needed to learn |
| Use Tailwind CSS? | **No** | Styling with class names such as `p-4` |
| Code inside `src/`? | **Yes** | Your code in `src/`, settings files outside |
| Use Cache Components? | **Yes** | The new way to mix ready and live content |
| Customize the import alias? | **No** | Keeps `@/` as the short form of `src/` |
| Include AGENTS.md? | **Yes** or No | A help file for AI coding tools |
| Prepare agent feedback? | **No** | Lets AI tools prepare feedback about Next.js |

Use the left and right arrows for No/Yes, then press Enter.

## The same thing in one line
Flags skip the questions:

```bash
npx create-next-app@latest my-app --js --src-dir --no-tailwind
```

Everything you do not mention gets its default, and the tool prints which defaults it used.

| Flag | Meaning |
|---|---|
| `--js` / `--ts` | JavaScript / TypeScript |
| `--src-dir` / `--no-src-dir` | With / without `src/` |
| `--tailwind` / `--no-tailwind` | With / without Tailwind |
| `--empty` | A nearly blank starter page |
| `--api` | Only an API, no pages |
| `--example <name>` | Start from an official example |
| `--use-pnpm`, `--use-yarn`, `--use-bun` | Choose the package manager |
| `--skip-install` | Make the files, do not download packages |
| `--yes` | Use saved answers or defaults, ask nothing |

Then start it:

```bash
cd my-app
npm run dev
```

# Part 2: a small app, "Book Shelf"
It has a menu, a home page, and a book list with a search box.

```
src/
├─ lib/books.js            the data
└─ app/
   ├─ layout.js            menu on every page
   ├─ page.js              /
   └─ books/
      ├─ page.js           /books        (server)
      ├─ book-search.js    the search box (client)
      └─ books.module.css  styles
```

**1. The data**

```js
// src/lib/books.js
export const books = [
  { id: 1, title: "Learning React", author: "Meera", pages: 310 },
  { id: 2, title: "Clean CSS", author: "Karan", pages: 180 },
  { id: 3, title: "React in Practice", author: "Ravi", pages: 260 },
];
```

**2. The menu**

```js
// src/app/layout.js
import Link from "next/link";
import "./globals.css";

export const metadata = { title: "Book Shelf", description: "Books I want to read" };

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <nav>
          <Link href="/">Home</Link> | <Link href="/books">Books</Link>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

**3. The home page**

```js
// src/app/page.js
import { books } from "@/lib/books";

export default function HomePage() {
  return (
    <main>
      <h1>Book Shelf</h1>
      <p>{books.length} books to read</p>
    </main>
  );
}
```

**4. The search box.** It uses `useState`, so it is a Client Component:

```js
// src/app/books/book-search.js
"use client";
import { useState } from "react";
import styles from "./books.module.css";

export default function BookSearch({ books }) {
  const [text, setText] = useState("");
  const found = books.filter((b) =>
    b.title.toLowerCase().includes(text.toLowerCase())
  );

  return (
    <section>
      <input
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Search a title"
      />
      <ul className={styles.list}>
        {found.map((b) => (
          <li key={b.id}>
            {b.title} by {b.author} ({b.pages} pages)
          </li>
        ))}
      </ul>
      {found.length === 0 && <p>No book found</p>}
    </section>
  );
}
```

```css
/* src/app/books/books.module.css */
.list {
  margin-top: 12px;
  padding-left: 20px;
}
```

**5. The book page.** It stays on the server and passes the data down as a prop:

```js
// src/app/books/page.js
import { books } from "@/lib/books";
import BookSearch from "./book-search";

export default function BooksPage() {
  return (
    <main>
      <h1>All books</h1>
      <BookSearch books={books} />
    </main>
  );
}
```

**What you see**

| Do this | See this |
|---|---|
| Open `/` | "3 books to read" |
| Open `/books` | All three books |
| Type `react` | Learning React, React in Practice |
| Type `java` | "No book found" |

## Build it for real

```bash
npm run build
npm start
```

The build ends with a list of your pages:

```
Route (app)
┌ ○ /
├ ○ /_not-found
└ ○ /books

○  (Static)  prerendered as static content
```

`○ Static` means the HTML was made once, during the build. Both pages are ready before the first visitor comes.

## Older way
- Older versions asked "Would you like to use App Router?". Now you always get the App Router unless you ask for something else.
- In Next 15 there was no Cache Components question, and Turbopack was a question.
- `create-react-app` was the older tool for plain React apps. It is retired. It never made Next.js apps.

## Common mistakes
- Making the project inside another project's folder.
- Capital letters in the name. `My-App` stops with "name can no longer contain capital letters". Use `my-app`.
- Choosing "recommended", then wondering why the files end in `.tsx`.
- Forgetting `cd my-app` before `npm run dev`.

## Quick practice
1. Which flag gives JavaScript files?
2. Why is `book-search.js` a Client Component, but `books/page.js` is not?
3. What does `○` mean in the build list?

<details><summary>Answers</summary>

1. `--js`.
2. The search box uses `useState` and `onChange`. The page only reads data and passes it on.
3. Static: the HTML was made during the build.

</details>

**One line to remember:** run `npx create-next-app@latest`, choose your options once, and start editing `src/app/page.js`.

---
← [Installing Next.js](03-installation.md) | [Section overview](README.md) · [Quick view](notes.md) | [Folder Structure](05-folder-structure.md) →
