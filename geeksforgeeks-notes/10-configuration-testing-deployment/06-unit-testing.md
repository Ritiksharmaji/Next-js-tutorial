# Unit Testing
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

A **unit test** checks one small part of the app alone: one function or one component.

> **The rule:** give an input, look at the result, and compare it with what you expect.

This page is about the **ideas**. The setup is in [Testing with Jest](07-jest-testing.md) and [Testing with Vitest](08-vitest-testing.md).

## A small example
The code:

```js
// src/lib/shipping.js
export function shippingCost(total) {
  if (total < 0) throw new Error("Total cannot be negative");
  return total >= 500 ? 0 : 40;
}
```

The test (Jest style):

```js
// src/lib/shipping.test.js
import { shippingCost } from "./shipping";

test("small orders pay 40", () => {
  expect(shippingCost(499)).toBe(40);
});

test("orders from 500 are free", () => {
  expect(shippingCost(500)).toBe(0);
});

test("a negative total is refused", () => {
  expect(() => shippingCost(-1)).toThrow("negative");
});
```

All three pass. Now change `>=` to `>` in the code by mistake. The test finds it:

```
  ● orders from 500 are free

    Expected: 0
    Received: 40
```

Look at the numbers: 499, 500 and -1. Good tests check the **edges**, where mistakes happen.

## Every test has three steps

| Step | Meaning | In a component test |
|---|---|---|
| **Arrange** | Prepare | `render(<Counter />)` |
| **Act** | Do one thing | Click the button |
| **Assert** | Check the result | "Count: 1" is on the page |

## Types of tests

| Type | Checks | Speed | Example |
|---|---|---|---|
| **Unit** | One function or component | Very fast | `shippingCost(500)` is 0 |
| **Integration** | A few parts together | Fast | A form with its checks and messages |
| **End-to-end (E2E)** | The whole app in a real browser | Slow | Sign up, then see the dashboard |
| **Snapshot** | The HTML is the same as last time | Fast | A badge did not change |

Write **many** unit tests, and a **few** E2E tests for the most important paths.

## What to test

| Part | Unit test? | Why |
|---|---|---|
| Your own logic: prices, dates, form checks | **Yes, first** | Easy to test, and bugs cost a lot |
| A Client Component with state | Yes | Click and check the text |
| A simple Server Component (not `async`) | Yes | It is a function that returns JSX |
| An **`async` Server Component** | **Not directly** | See the next part |
| `<Link>` or `<Image>` itself | No | Next.js already tests them |
| Routing, cookies, redirects, streaming | No, use E2E | They need the running server |
| Colours and CSS details | No | Look at it in a browser |

Test what the **user sees**, not how the code is written. "The page shows Count: 1" stays correct when you rename a variable.

## The async Server Component problem
Test tools run your component like a **client** component, and those cannot be `async`. I tried `render(<Courses />)` with an async component in both Jest and Vitest. Both printed this and the test failed:

```
<Courses> is an async Client Component. Only Server Components can be async at the moment.
```

**The answer: split it.** Put the data in a function and the HTML in a normal component. Test those two. The page only joins them.

```js
// src/lib/courses.js
const courses = [
  { id: 1, title: "React", open: true },
  { id: 2, title: "Java", open: false },
];

export async function getOpenCourses() {
  return courses.filter((course) => course.open);
}
```

```js
// src/components/CourseList.js
export default function CourseList({ courses }) {
  if (courses.length === 0) return <p>No courses yet.</p>;
  return (
    <ul>
      {courses.map((course) => (
        <li key={course.id}>{course.title}</li>
      ))}
    </ul>
  );
}
```

```js
// src/app/courses/page.js
import CourseList from "@/components/CourseList";
import { getOpenCourses } from "@/lib/courses";

export default async function CoursesPage() {
  return <CourseList courses={await getOpenCourses()} />;
}
```

```js
// src/components/CourseList.test.js
import { render, screen } from "@testing-library/react";
import { getOpenCourses } from "@/lib/courses";
import CourseList from "./CourseList";

test("only open courses are returned", async () => {
  const titles = (await getOpenCourses()).map((course) => course.title);
  expect(titles).toEqual(["React"]);
});

test("shows a message for an empty list", () => {
  render(<CourseList courses={[]} />);
  expect(screen.getByText("No courses yet.")).toBeInTheDocument();
});
```

For the whole page, use an E2E test.

You may see the trick `render(await CoursesPage())`. It worked in my test for one async component, but it fails as soon as there is **another** async component inside. Splitting is safer.

## Mocks: fake helpers
A **mock** is a fake version of something the test should not really use.

| Mock it? | Example | Why |
|---|---|---|
| Yes | Network calls, payments, e-mail | Slow, costs money, can fail |
| Yes | `useRouter` from `next/navigation` | There is no Next.js router in a unit test |
| No | Your own small functions | Then you test only the fake |

## Which tool?

| Tool | Kind | Choose it when |
|---|---|---|
| **Jest** | Unit | You want the ready Next.js setup (`next/jest`), or the project has it already |
| **Vitest** | Unit | You like Vite, or want very fast re-runs |
| **Playwright** | E2E | You need several browsers, or are starting new |
| **Cypress** | E2E and component | You like its window that shows each step |

A good start: **one** unit tool plus **one** E2E tool. [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) works with both Jest and Vitest: it renders a component and finds things by role or text, as a user would.

## Common mistakes
- Testing the inside (state names, function calls) and not the result.
- One test that checks ten things. When it fails, you do not know which one.
- Only testing the good case. Also test empty, wrong and edge values.
- Tests that need each other. Each test must work alone.
- Trying to get 100% coverage. Test the risky parts first.

## Quick practice
1. Which values would you test for "free from 500"?
2. Your page is `async` and reads from a database. How do you unit test it?
3. Should a unit test call the real payment service?

<details><summary>Answers</summary>

1. 499 and 500 (both sides of the edge), and a wrong value such as -1.
2. Do not test the page directly. Test the data function and the normal list component, and check the page with E2E.
3. No. Mock it.

</details>

**One line to remember:** test small parts with clear inputs and results, and leave async Server Components to E2E tests.

---
← [Draft Mode](05-draft-mode.md) | [Section overview](README.md) · [Quick view](notes.md) | [Testing with Jest](07-jest-testing.md) →
