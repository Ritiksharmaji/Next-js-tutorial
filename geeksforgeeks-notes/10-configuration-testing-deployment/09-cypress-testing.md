# Testing with Cypress
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**Cypress** opens your app in a real browser and does what a user does: visit, click, type, look.

> **The rule:** start the app first, then let Cypress visit it. `cy.get()` waits by itself, so you do not write sleeps.

**Not run here:** Cypress needs its own large program, which is not on my computer. The Next.js pages below were built, but the Cypress files and commands were not run. For E2E tests that I did run, see [Testing with Playwright](10-playwright-testing.md).

## Two kinds of test

| Kind | What it opens | Needs the app running? | Use it for |
|---|---|---|---|
| **E2E** | Your whole site | **Yes** | Login, forms, moving between pages |
| **Component** | One component alone | No | A button, a form, a menu |

An `async` Server Component works only in an **E2E** test.

## The pages to test

```js
// src/app/page.js
import Link from "next/link";

export default function Home() {
  return (
    <main>
      <h1>Home</h1>
      <Link href="/contact">Contact</Link>
    </main>
  );
}
```

```js
// src/app/contact/page.js
import ContactForm from "@/components/ContactForm";

export default function ContactPage() {
  return (
    <main>
      <h1>Contact</h1>
      <ContactForm />
    </main>
  );
}
```

```js
// src/components/ContactForm.js
"use client";
import { useState } from "react";

export default function ContactForm() {
  const [message, setMessage] = useState("");

  function handleSubmit(event) {
    event.preventDefault();
    const email = new FormData(event.currentTarget).get("email");
    setMessage(email.includes("@") ? "Thank you!" : "Please write a correct e-mail.");
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <input name="email" data-cy="email" aria-label="E-mail" />
      <button data-cy="send">Send</button>
      <p data-cy="message">{message}</p>
    </form>
  );
}
```

`data-cy` is a name only for tests. It does not change when you change a class or a text.

## Set it up

```bash
npm install -D cypress start-server-and-test
```

The install also downloads the Cypress program (large).

```js no-run
// cypress.config.js
const { defineConfig } = require("cypress");

module.exports = defineConfig({
  e2e: {
    baseUrl: "http://localhost:3000",
    supportFile: false,
  },
});
```

- `baseUrl` lets you write `cy.visit("/contact")` and not the full address.
- `supportFile: false` means "I have no file with shared commands". Remove it if `npx cypress open` made that file for you.

## The E2E test

```js no-run
// cypress/e2e/contact.cy.js
describe("Contact", () => {
  it("opens from the home page", () => {
    cy.visit("/");
    cy.contains("a", "Contact").click();

    cy.location("pathname").should("eq", "/contact");
    cy.get("h1").filter(":visible").should("have.text", "Contact");
  });

  it("refuses a wrong e-mail", () => {
    cy.visit("/contact");
    cy.get("[data-cy=email]").type("asha");
    cy.get("[data-cy=send]").click();
    cy.get("[data-cy=message]").should("have.text", "Please write a correct e-mail.");
  });

  it("accepts a correct e-mail", () => {
    cy.visit("/contact");
    cy.get("[data-cy=email]").type("asha@example.com");
    cy.get("[data-cy=send]").click();
    cy.get("[data-cy=message]").should("have.text", "Thank you!");
  });
});
```

**Why `.filter(":visible")`?** With Cache Components, the page you left stays in the HTML, only **hidden**. After the click there are two `h1` tags: "Home" (hidden) and "Contact". Filter for the visible one.

## Run it

| Step | Command |
|---|---|
| 1. Build and start the app | `npm run build && npm run start` |
| 2a. With the Cypress window (while you write tests) | `npx cypress open` |
| 2b. Without a window (CI) | `npx cypress run` |

One command that starts the app, waits for it, tests and stops:

```json no-run
// package.json (only this part)
{
  "scripts": {
    "e2e": "start-server-and-test start http://localhost:3000 \"cypress run\""
  }
}
```

Test the **built** app, not `next dev`. It is what users get.

## Commands you use most

| Command | Meaning |
|---|---|
| `cy.visit("/x")` | Open a page |
| `cy.get("[data-cy=send]")` | Find by CSS selector |
| `cy.contains("a", "Contact")` | Find by text |
| `.click()`, `.type("text")`, `.clear()` | Act |
| `.should("be.visible")` | Check, and try again until it is true or time is over |
| `cy.intercept("GET", "/api/items", { body: [] })` | Give a fake answer to a **browser** request |

`cy.intercept` cannot change a `fetch` in a Server Component. That request goes from your server, not from the browser.

## A component test

```js no-run
// cypress/component/ContactForm.cy.js
import ContactForm from "../../src/components/ContactForm";

it("shows an error", () => {
  cy.mount(<ContactForm />);
  cy.get("[data-cy=send]").click();
  cy.get("[data-cy=message]").should("contain", "correct e-mail");
});
```

Run `npx cypress open`, choose **Component Testing** and then **Next.js**. Cypress makes the config and the `cy.mount` command for you.

## Common mistakes
- The app is not running, so every test fails at `cy.visit`.
- `cy.wait(3000)`. Use `.should(...)`, which waits only as long as needed.
- `const button = cy.get(...)`. Cypress commands are put in a queue and do not return the element. Chain them: `cy.get(...).click()`.
- Mixing `async/await` with `cy` commands.
- Depending on the test before. Each `it` starts with its own `cy.visit`.

## Quick practice
1. Which kind of Cypress test needs a running app?
2. Why is `data-cy="send"` better than `.btn-blue`?
3. After a click, `cy.get("h1")` finds two titles. Why?

<details><summary>Answers</summary>

1. The E2E test.
2. A style class can change with the design. `data-cy` is only for tests.
3. The old page is still in the HTML but hidden. Add `.filter(":visible")`.

</details>

**One line to remember:** start the app, visit it, act like a user, and let `.should()` do the waiting.

---
← [Testing with Vitest](08-vitest-testing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Testing with Playwright](10-playwright-testing.md) →
