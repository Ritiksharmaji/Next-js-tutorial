# Testing with Vitest
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**Vitest** is a test runner like Jest, built on **Vite** (a fast build tool). The tests look almost the same.

> **The rule:** in Vitest you **import** `test`, `expect` and `vi`, and you set up JSX and the `@/` alias yourself.

Next.js itself is not built with Vite. Vite is used only for the tests.

## Set it up

**1. Install** (a new Node.js is needed: my versions, Vitest 5 and jsdom 31, ask for Node 22.22+ or 24.15+)

```bash
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

**2. The config**

```js
// vitest.config.mjs
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  oxc: { lang: "jsx" }, // allow JSX in .js files
  resolve: { tsconfigPaths: true }, // read @/* from jsconfig.json or tsconfig.json
  test: {
    environment: "jsdom",
    setupFiles: ["./vitest.setup.js"],
  },
});
```

| Line | Without it |
|---|---|
| `oxc: { lang: "jsx" }` | `Unexpected JSX expression` for `.js` files. Not needed if your files are `.jsx` or `.tsx` |
| `tsconfigPaths: true` | `Failed to resolve import "@/lib/price"` |
| `environment: "jsdom"` | No `document` to render into |

**3. The setup file**

```js
// vitest.setup.js
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";

afterEach(cleanup);
```

`cleanup` removes the old component after each test. When I left it out, the second test failed with `Found multiple elements with the role "button"`, because both components were on the page. (Jest does this alone.)

**4. Scripts**

```json no-run
// package.json (only this part)
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

`vitest` **stays open** and runs again after each change. `vitest run` runs once and stops: use it in CI.

## Test a function

```js
// src/lib/greeting.js
export function greeting(date = new Date()) {
  return date.getHours() < 12 ? "Good morning" : "Good afternoon";
}
```

A test must not depend on the real clock. Give the date yourself, or stop the clock with fake timers:

```js
// src/lib/greeting.test.js
import { afterEach, expect, test, vi } from "vitest";
import { greeting } from "@/lib/greeting";

afterEach(() => {
  vi.useRealTimers();
});

test("12 o'clock is afternoon", () => {
  expect(greeting(new Date(2026, 0, 1, 12))).toBe("Good afternoon");
});

test("uses the current time", () => {
  vi.useFakeTimers();
  vi.setSystemTime(new Date(2026, 0, 1, 9));
  expect(greeting()).toBe("Good morning");
});
```

**Many values, one test:** `test.each` runs the same test for each row.

```js
// src/lib/slug.js
export function toSlug(title) {
  return title.trim().toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "");
}
```

```js
// src/lib/slug.test.js
import { expect, test } from "vitest";
import { toSlug } from "@/lib/slug";

test.each([
  ["Hello World", "hello-world"],
  ["  Next.js 16! ", "next-js-16"],
  ["", ""],
])("toSlug(%j) gives %j", (title, expected) => {
  expect(toSlug(title)).toBe(expected);
});
```

## Test a component with a mocked router

```js
// src/components/SearchBox.js
"use client";
import { useRouter } from "next/navigation";

export default function SearchBox() {
  const router = useRouter();

  function handleSubmit(event) {
    event.preventDefault();
    const q = new FormData(event.currentTarget).get("q").trim();
    if (q) router.push(`/search?q=${encodeURIComponent(q)}`);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="q">Search</label>
      <input id="q" name="q" />
      <button>Go</button>
    </form>
  );
}
```

```js
// src/components/SearchBox.test.js
import { beforeEach, expect, test, vi } from "vitest";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import SearchBox from "./SearchBox";

const { push } = vi.hoisted(() => ({ push: vi.fn() }));
vi.mock("next/navigation", () => ({ useRouter: () => ({ push }) }));

beforeEach(() => push.mockClear());

test("opens the search page", async () => {
  const user = userEvent.setup();
  render(<SearchBox />);

  await user.type(screen.getByLabelText("Search"), "red pen");
  await user.click(screen.getByRole("button", { name: "Go" }));

  expect(push).toHaveBeenCalledWith("/search?q=red%20pen");
});

test("an empty search does nothing", async () => {
  const user = userEvent.setup();
  render(<SearchBox />);

  await user.click(screen.getByRole("button", { name: "Go" }));

  expect(push).not.toHaveBeenCalled();
});
```

Vitest moves `vi.mock` to the **top** of the file. `vi.hoisted` moves `push` up too, so it exists in time.

`npx vitest run --reporter=verbose` prints:

```
 ✓ src/lib/greeting.test.js > 12 o'clock is afternoon 1ms
 ✓ src/lib/greeting.test.js > uses the current time 1ms
 ✓ src/lib/slug.test.js > toSlug("Hello World") gives "hello-world" 1ms
 ✓ src/lib/slug.test.js > toSlug("  Next.js 16! ") gives "next-js-16" 0ms
 ✓ src/lib/slug.test.js > toSlug("") gives "" 0ms
 ✓ src/components/SearchBox.test.js > opens the search page 112ms
 ✓ src/components/SearchBox.test.js > an empty search does nothing 16ms

 Test Files  3 passed (3)
      Tests  7 passed (7)
```

## Jest and Vitest side by side

| | Jest | Vitest |
|---|---|---|
| `test`, `expect` | Ready everywhere | Import from `"vitest"` (or set `test.globals: true`) |
| Fake function | `jest.fn()` | `vi.fn()` |
| Fake module | `jest.mock(...)` | `vi.mock(...)` |
| Next.js setup | `next/jest` does it | You write it |
| Run once | `jest` | `vitest run` |
| Watch | `jest --watch` | `vitest` |

Choose **one**. For the list of checks and queries, see [Testing with Jest](07-jest-testing.md#checks-you-use-most): they are the same.

## Older way
- Old guides use the extra plugin `vite-tsconfig-paths` for the alias. New Vite can do it with `resolve.tsconfigPaths: true`.
- Old guides use `esbuild: { ... }` for JSX in `.js` files. Newer Vite uses `oxc`.

## Common mistakes
- Using `vitest` in CI scripts. Write `vitest run`, so it is clear that it must end.
- Forgetting the import of `test` and `expect`.
- Writing `jest.fn()` in a Vitest file.
- Rendering an `async` Server Component. Vitest does not support it either: see [Unit Testing](06-unit-testing.md#the-async-server-component-problem).

## Quick practice
1. What is `jest.fn()` called in Vitest?
2. Your test says `Unexpected JSX expression`. Name two ways to fix it.
3. Why do we use fake timers for `greeting()`?

<details><summary>Answers</summary>

1. `vi.fn()`.
2. Add `oxc: { lang: "jsx" }`, or name the files `.jsx`.
3. Without them the result depends on the time of day when the test runs.

</details>

**One line to remember:** Vitest is like Jest with imports, `vi` in place of `jest`, and a small config you write yourself.

---
← [Testing with Jest](07-jest-testing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Testing with Cypress](09-cypress-testing.md) →
