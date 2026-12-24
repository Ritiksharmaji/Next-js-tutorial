# Testing with Playwright
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**Playwright** drives a real browser with code. One test can run in Chromium, Firefox and WebKit (the engine of Safari).

> **The rule:** `await` every step, find things with `getByRole`, and check with `await expect(...)`, which waits for you.

It is for **E2E** tests: the whole app, with the server, the router and the browser together.

## The pages to test

```js
// src/app/page.js
import Link from "next/link";

export default function Home() {
  return (
    <main>
      <h1>Home</h1>
      <p className="note">Welcome</p>
      <Link href="/about">About us</Link>
    </main>
  );
}
```

```js
// src/components/LikeButton.js
"use client";
import { useState } from "react";

export default function LikeButton() {
  const [likes, setLikes] = useState(0);
  return <button onClick={() => setLikes(likes + 1)}>Likes: {likes}</button>;
}
```

```js
// src/app/about/page.js
import { Suspense } from "react";
import { connection } from "next/server";
import LikeButton from "@/components/LikeButton";

async function Visitors() {
  await connection(); // run for each request
  return <p>Visitors today: 12</p>;
}

export default function AboutPage() {
  return (
    <main>
      <h1>About us</h1>
      <p className="note">Our story</p>
      <LikeButton />
      <Suspense fallback={<p>Counting...</p>}>
        <Visitors />
      </Suspense>
    </main>
  );
}
```

`Visitors` is an **async Server Component**. Jest and Vitest cannot render it, but for Playwright it is only a page like any other.

## Set it up

```bash
npm install -D @playwright/test
npx playwright install   # downloads the test browsers
```

(`npm init playwright` does the same with questions and example files.)

```js
// playwright.config.mjs
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  use: { baseURL: "http://localhost:3000" },
  projects: [
    { name: "chrome", use: { ...devices["Desktop Chrome"], channel: "chrome" } },
  ],
  webServer: {
    command: "npm run start",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
  },
});
```

| Setting | Meaning |
|---|---|
| `testDir` | Where the tests are |
| `baseURL` | Lets you write `page.goto("/about")` |
| `projects` | One entry for each browser |
| `channel: "chrome"` | Use the Google Chrome that is already installed, so no download |
| `webServer` | Playwright **starts the app**, waits for the address, and stops it at the end |

To add another browser: `{ name: "firefox", use: { ...devices["Desktop Firefox"] } }`. (I ran only Chrome.)

## The tests

```js
// e2e/about.spec.js
import { expect, test } from "@playwright/test";

test("a visitor can open the About page", async ({ page }) => {
  await page.goto("/");
  await page.getByRole("link", { name: "About us" }).click();

  await expect(page).toHaveURL("/about");
  await expect(page.getByRole("heading", { level: 1 })).toHaveText("About us");
});

test("server data appears", async ({ page }) => {
  await page.goto("/about");
  await expect(page.getByText("Visitors today: 12")).toBeVisible();
});

test("the like button counts", async ({ page }) => {
  await page.goto("/about");
  await page.getByRole("button", { name: "Likes: 0" }).click();
  await expect(page.getByRole("button", { name: "Likes: 1" })).toBeVisible();
});
```

Build first, then test:

```bash
npm run build
npx playwright test --reporter=list
```

```
Running 3 tests using 1 worker

  ✓  1 [chrome] › e2e/about.spec.js:4:1 › a visitor can open the About page (1.2s)
  ✓  2 [chrome] › e2e/about.spec.js:12:1 › server data appears (644ms)
  ✓  3 [chrome] › e2e/about.spec.js:17:1 › the like button counts (347ms)

  3 passed (12.7s)
```

Every test gets a **new, clean browser profile**. Cookies of one test do not reach the next one.

## Find things

| Locator | Finds | Use |
|---|---|---|
| `getByRole("button", { name: "Save" })` | By what it is, and its name | **First choice** |
| `getByLabel("E-mail")` | A form field by its label | Forms |
| `getByText("Thank you")` | By text | Messages |
| `getByTestId("total")` | `data-testid="total"` | When nothing else fits |
| `locator(".note")` | CSS selector | Last choice |

## The hidden old page
With Cache Components, the page you left stays in the HTML, but **hidden**. After a click on "About us", the class `.note` exists twice:

```js no-run
// e2e/wrong.spec.js (wrong)
await expect(page.locator(".note")).toHaveText("Our story");
```

```
Error: strict mode violation: locator('.note') resolved to 2 elements:
    1) <p class="note">Our story</p>
    2) <p class="note">Welcome</p>
```

Two ways to fix it:

- `getByRole(...)`: it leaves out hidden elements.
- `page.locator(".note").filter({ visible: true })`.

## See what went wrong

| Command | What it does |
|---|---|
| `npx playwright test --headed` | Show the browser window |
| `npx playwright test --ui` | A window with every step and picture |
| `npx playwright test about` | Only files with "about" in the name |
| `npx playwright test --trace on` | Record each step |
| `npx playwright show-report` | Open the last HTML report |

## Playwright or Cypress?

| | Playwright | Cypress |
|---|---|---|
| Style | Normal `async/await` | Its own command chain |
| Starts your app | Yes (`webServer`) | With an extra package |
| Safari engine (WebKit) | Yes | Experimental |
| Several tabs in one test | Yes | No |

Both are good. Choose one. See [Testing with Cypress](09-cypress-testing.md).

## Common mistakes
- Forgetting `await`. The test goes on before the step is done.
- `await page.waitForTimeout(3000)`. Use `await expect(...)`, which stops waiting at the right moment.
- Testing an old build. Run `npm run build` after each code change.
- Testing every small rule with E2E. Use [unit tests](06-unit-testing.md) for those; they are much faster.

## Quick practice
1. Which setting makes Playwright start your app?
2. Why can Playwright test an async Server Component, but Jest cannot?
3. What is wrong here? `expect(page.getByText("Saved")).toBeVisible();`

<details><summary>Answers</summary>

1. `webServer`.
2. Playwright opens the real page from the real Next.js server. Jest renders the component alone.
3. `await` is missing at the start.

</details>

**One line to remember:** Playwright is a robot user in a real browser: `await` each step and find things by role.

---
← [Testing with Cypress](09-cypress-testing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Deploying a Next.js App](11-deploying.md) →
