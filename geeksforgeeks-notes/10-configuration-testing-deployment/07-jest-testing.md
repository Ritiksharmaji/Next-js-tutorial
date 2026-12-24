# Testing with Jest
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**Jest** is a tool that finds your test files, runs them in Node.js and tells you which ones pass.

> **The rule:** use `next/jest` in the config. It makes Jest understand Next.js code, CSS, images, fonts and the `@/` alias.

What to test is in [Unit Testing](06-unit-testing.md). This page is the setup and the daily use.

## Set it up

**1. Install**

```bash
npm install -D jest jest-environment-jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

| Package | Job |
|---|---|
| `jest` | Runs the tests |
| `jest-environment-jsdom` | A fake browser page (**jsdom**) inside Node.js |
| `@testing-library/react` | Renders components and finds things in them |
| `@testing-library/user-event` | Clicks and types like a user |
| `@testing-library/jest-dom` | Extra checks such as `toBeInTheDocument()` |

**2. Two small files in the project root**

```js
// jest.config.mjs
import nextJest from "next/jest.js";

const createJestConfig = nextJest({ dir: "./" });

const config = {
  testEnvironment: "jsdom",
  setupFilesAfterEnv: ["<rootDir>/jest.setup.js"],
};

export default createJestConfig(config);
```

```js
// jest.setup.js
import "@testing-library/jest-dom";
```

**3. Scripts**

```json no-run
// package.json (only this part)
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch"
  }
}
```

Jest runs files that end in `.test.js` or `.spec.js`, and files in a `__tests__` folder. I keep each test **next to** its code.

## Test a function

```js
// src/lib/price.js
export function finalPrice(price, percentOff = 0) {
  if (percentOff < 0 || percentOff > 100) {
    throw new Error("Discount must be 0 to 100");
  }
  return Math.round(price * (1 - percentOff / 100));
}
```

```js
// src/lib/price.test.js
import { finalPrice } from "@/lib/price";

test("takes the discount off", () => {
  expect(finalPrice(500, 10)).toBe(450);
});

test("no discount keeps the price", () => {
  expect(finalPrice(500)).toBe(500);
});

test("a wrong discount throws", () => {
  expect(() => finalPrice(500, 120)).toThrow("0 to 100");
});
```

`test`, `expect` and `jest` need no import. Jest gives them to every test file.

## Test a component

```css
/* src/components/AddToCart.module.css */
.box { padding: 8px; }
```

```js
// src/components/AddToCart.js
"use client";
import { useState } from "react";
import { useRouter } from "next/navigation";
import styles from "./AddToCart.module.css";

export default function AddToCart({ name }) {
  const [count, setCount] = useState(0);
  const router = useRouter();

  return (
    <div className={styles.box}>
      <h2>{name}</h2>
      <p>In cart: {count}</p>
      <button onClick={() => setCount(count + 1)}>Add</button>
      <button onClick={() => router.push("/cart")}>Go to cart</button>
    </div>
  );
}
```

There is no Next.js router in a unit test, so `useRouter` gets a **mock** (a fake):

```js
// src/components/AddToCart.test.js
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { useRouter } from "next/navigation";
import AddToCart from "./AddToCart";

jest.mock("next/navigation", () => ({ useRouter: jest.fn() }));

const push = jest.fn();

beforeEach(() => {
  push.mockClear();
  useRouter.mockReturnValue({ push });
});

test("clicking Add raises the count", async () => {
  const user = userEvent.setup();
  render(<AddToCart name="Pen" />);

  await user.click(screen.getByRole("button", { name: "Add" }));

  expect(screen.getByText("In cart: 1")).toBeInTheDocument();
});

test("Go to cart opens /cart", async () => {
  const user = userEvent.setup();
  render(<AddToCart name="Pen" />);

  await user.click(screen.getByRole("button", { name: "Go to cart" }));

  expect(push).toHaveBeenCalledWith("/cart");
});
```

`npx jest --verbose` prints (the `Badge` test is further down):

```
PASS src/lib/price.test.js
  ✓ takes the discount off (4 ms)
  ✓ no discount keeps the price
  ✓ a wrong discount throws (40 ms)
PASS src/components/Badge.test.js
  ✓ Badge looks the same as before (13 ms)
PASS src/components/AddToCart.test.js
  ✓ clicking Add raises the count (64 ms)
  ✓ Go to cart opens /cart (15 ms)

Test Suites: 3 passed, 3 total
Tests:       6 passed, 6 total
```

## Find things on the page

| Query | When nothing is found | Use it for |
|---|---|---|
| `getBy...` | Error | It must be there now |
| `queryBy...` | `null` | Check that it is **not** there |
| `await findBy...` | Waits, then error | It appears later |

Use `ByRole` first (`button`, `heading`, `link`, `textbox`), then `ByLabelText` for form fields, then `ByText`.

## Checks you use most

| Check | True when |
|---|---|
| `toBe(5)` | The same simple value |
| `toEqual({ a: 1 })` | Objects or arrays with the same content |
| `toThrow("text")` | The function throws this error |
| `toBeInTheDocument()` | The element is on the page |
| `toBeDisabled()` | The button or field is disabled |
| `toHaveBeenCalledWith("/cart")` | The mock was called with this value |

## Snapshot tests
A **snapshot** saves the HTML the first time and compares it later.

```js
// src/components/Badge.js
export default function Badge({ text }) {
  return <span className="badge">{text}</span>;
}
```

```js
// src/components/Badge.test.js
import { render } from "@testing-library/react";
import Badge from "./Badge";

test("Badge looks the same as before", () => {
  const { container } = render(<Badge text="New" />);
  expect(container.firstChild).toMatchSnapshot();
});
```

The first run writes a file in `__snapshots__`. Commit it. If the change was wanted, run `npx jest -u` to save the new one. Keep snapshots small, or nobody reads the differences.

## Useful commands

| Command | What it does |
|---|---|
| `npx jest price` | Only test files with "price" in the path |
| `npx jest -t "discount"` | Only tests with this text in the name |
| `npx jest --watch` | Run again when a file changes (needs Git) |
| `npx jest --coverage` | Show which lines were never run |

## Older way
- Before Next 12 you needed `babel-jest`, a `.babelrc` and fake files for CSS and images. `next/jest` does this now.
- Old guides add `moduleNameMapper` for `@/`. With `next/jest` my alias from `jsconfig.json` worked without it.
- Old guides import `@testing-library/jest-dom/extend-expect`. Now it is only `@testing-library/jest-dom`.

## Common mistakes
- Forgetting `testEnvironment: "jsdom"`. Then there is no `document`.
- Forgetting `await` before `user.click(...)`.
- Rendering an `async` Server Component. Jest does not support it: see [Unit Testing](06-unit-testing.md#the-async-server-component-problem).
- Forgetting the mock for `next/navigation`.

## Quick practice
1. Why do we use `next/jest` and not a plain Jest config?
2. How do you check that an error text is **not** shown?
3. The test clicks a button, but the count is still 0. What do you check first?

<details><summary>Answers</summary>

1. It sets up the Next.js compiler and handles CSS, images, fonts and the alias.
2. `expect(screen.queryByText("...")).not.toBeInTheDocument()`.
3. Is there an `await` before `user.click(...)`?

</details>

**One line to remember:** `next/jest` does the setup, Testing Library renders and clicks, `expect` checks the result.

---
← [Unit Testing](06-unit-testing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Testing with Vitest](08-vitest-testing.md) →
