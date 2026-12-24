# Configuration, Testing and Deployment — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 10. Notes are in my own words.

One page for revision: set the project up well, test it, and put it online. Full examples are in the topic files.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [TypeScript](01-typescript.md) | `.tsx` files have types, and one type error stops the build. |
| 02 | [ESLint](02-eslint.md) | Finds likely mistakes. The build does **not** run it. |
| 03 | [src Directory](03-src-directory.md) | Code inside `src`; config, `public` and `.env` outside. |
| 04 | [MDX](04-mdx.md) | Markdown plus React components. |
| 05 | [Draft Mode](05-draft-mode.md) | A cookie that makes one browser skip the cache. |
| 06 | [Unit Testing](06-unit-testing.md) | Test small parts: input, result, compare. |
| 07 | [Jest](07-jest-testing.md) | Unit tests with the ready `next/jest` setup. |
| 08 | [Vitest](08-vitest-testing.md) | Like Jest, with imports, `vi` and your own small config. |
| 09 | [Cypress](09-cypress-testing.md) | Real browser tests with a command chain. |
| 10 | [Playwright](10-playwright-testing.md) | Real browser tests with `async/await`. |
| 11 | [Deploying](11-deploying.md) | `next build`, then run the result. |
| 12 | [Static HTML Export](12-static-html-export.md) | Plain files in `out`, no server. |
| 13 | [Migrating from CRA](13-migrating-from-create-react-app.md) | Run the old app inside Next.js first, then improve it. |

## Who finds what?

| Tool | Finds | Runs in `next build`? |
|---|---|---|
| TypeScript | Wrong types | **Yes** |
| ESLint | Bad patterns, such as a hook inside an `if` | No |
| Jest / Vitest | Wrong results of one function or component | No |
| Playwright / Cypress | Broken pages and user paths | No |

So a full check is: `npm run lint`, then the unit tests, then `npm run build`, then the E2E tests.

## Files and where they go

| File | Place |
|---|---|
| `tsconfig.json` / `jsconfig.json`, `next.config.mjs`, `eslint.config.mjs` | Root |
| `jest.config.mjs`, `vitest.config.mjs`, `playwright.config.mjs` | Root |
| `public/`, `.env`, `.env.local` | Root |
| `app/`, `components/`, `lib/` | `src/` |
| `proxy.js`, `mdx-components.js` | `src/`, next to `app` |

In the wrong place, these files are ignored **without an error**.

## Small reminders

```tsx
// a typed dynamic page (no import needed for PageProps)
export default async function Page({ params }: PageProps<"/courses/[id]">) {
  const { id } = await params;
  return <h1>Course {id}</h1>;
}
```

```js
// Jest or Vitest: render, act, check
const user = userEvent.setup();
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Add" }));
expect(screen.getByText("Count: 1")).toBeInTheDocument();
```

```js
// Playwright: await every step
await page.goto("/");
await page.getByRole("link", { name: "About us" }).click();
await expect(page).toHaveURL("/about");
```

```bash
# standalone: two folders to copy by hand
cp -r public .next/standalone/
cp -r .next/static .next/standalone/.next/
node .next/standalone/server.js
```

## What can test what?

| Part | Jest / Vitest | Playwright / Cypress |
|---|---|---|
| A function | **Yes** | Too slow for this |
| Client Component | **Yes** | Yes |
| `async` Server Component | No: split it into data + a normal component | **Yes** |
| Routing, cookies, redirects | No | **Yes** |

## Ways to deploy

| Way | Needs Node.js? | All features? |
|---|---|---|
| Vercel | They run it | Yes |
| `next start` on your server | Yes | Yes |
| Docker with `output: "standalone"` | Inside the image | Yes |
| `output: "export"` | No | **No** |

**Not possible with static export:** Server Actions, `cookies()`, `proxy.js`, config redirects, ISR, Draft Mode, the normal image loader, Cache Components.

**Environment variables:** `NEXT_PUBLIC_...` is fixed at **build** time. Server variables read during a request come from the **running** server.

## Changed in new versions

| Old | Now |
|---|---|
| `next lint` | `eslint` |
| `.eslintrc.json` | `eslint.config.mjs` |
| `next export` | `output: "export"` |
| `params.id` | `(await params).id` |
| `draftMode().enable()` | `(await draftMode()).enable()` |
| MDX plugin as a function | Plugin name as text: `"remark-gfm"` |
| `react-scripts`, `REACT_APP_` | `next`, `NEXT_PUBLIC_` |

## Mistakes to avoid
- Trusting a green build: it does not lint and does not run tests.
- `typescript.ignoreBuildErrors: true` to hide errors.
- A draft link without a secret check.
- `<Image>` in a static export without `images: { unoptimized: true }`. The build is green, the pictures are broken.
- In E2E tests, matching the old **hidden** page. Use `getByRole` or filter by visible.
- Fixed waiting times in tests. Let `expect` or `.should` wait.
- Running `next dev` for real users.

### One line to remember
**Types and lint find mistakes in the code, tests find mistakes in the behaviour, and you deploy the result of `next build`.**

## Practice questions

**Q1.** Does `next build` find type errors? And lint errors?
<details><summary>Answer</summary>

Type errors yes, and they stop the build. Lint errors no: run `eslint` yourself.
</details>

**Q2.** You moved `.env.local` into `src/`. What happens?
<details><summary>Answer</summary>

It is ignored, and the variables are `undefined`. It must be in the project root.
</details>

**Q3.** Name the three things MDX pages need.
<details><summary>Answer</summary>

The `@next/mdx` plugin in the config, `"mdx"` in `pageExtensions`, and an `mdx-components.js` file.
</details>

**Q4.** How does Next.js know that a request is in Draft Mode?
<details><summary>Answer</summary>

By the cookie `__prerender_bypass`, which `draft.enable()` sets.
</details>

**Q5.** How do you test an `async` Server Component?
<details><summary>Answer</summary>

Split it: unit test the data function and a normal component that gets the data as props. Test the whole page with Playwright or Cypress.
</details>

**Q6.** What is `jest.fn()` in Vitest, and what must you import?
<details><summary>Answer</summary>

`vi.fn()`. Import `test`, `expect` and `vi` from `"vitest"`.
</details>

**Q7.** After a link click, `page.locator("h1")` finds two titles. Why?
<details><summary>Answer</summary>

With Cache Components the old page stays in the HTML, hidden. Use `getByRole("heading")` or `.filter({ visible: true })`.
</details>

**Q8.** Your Docker site opens, but it has no styles. What is missing?
<details><summary>Answer</summary>

`.next/static` was not copied next to the standalone server.
</details>

**Q9.** Which would you choose for a portfolio on GitHub Pages, and what must you turn off?
<details><summary>Answer</summary>

`output: "export"`. Turn off `cacheComponents` and `partialPrefetching`, and set `images: { unoptimized: true }`. If the address has the repository name in it, set `basePath` too.
</details>

**Q10.** An old CRA app reads `localStorage` while rendering. How do you run it in Next.js without changing that?
<details><summary>Answer</summary>

Load it with `dynamic(() => import("../App"), { ssr: false })` in a Client Component.
</details>
