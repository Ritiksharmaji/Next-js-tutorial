# CSS-in-JS
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

**CSS-in-JS** means you write CSS **inside a JavaScript file**, next to the component that uses it. A library turns it into real CSS.

> **The rule:** these libraries mostly run in **Client Components**, and they need a **registry** in the root layout. The registry puts the CSS into the first HTML, so the page is not unstyled at the start.

## First example: styled-components
```bash
npm install styled-components
```

**Step 1.** Switch on its support in the config.

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  compiler: { styledComponents: true },
};

export default nextConfig;
```

**Step 2.** Add the registry. You write this once and do not touch it again.

```js
// src/lib/styled-registry.js
"use client";

import { useState } from "react";
import { useServerInsertedHTML } from "next/navigation";
import { ServerStyleSheet, StyleSheetManager } from "styled-components";

export default function StyledRegistry({ children }) {
  const [sheet] = useState(() => new ServerStyleSheet());

  // On the server: take the CSS collected so far and put it in the HTML
  useServerInsertedHTML(() => {
    const styles = sheet.getStyleElement();
    sheet.instance.clearTag();
    return <>{styles}</>;
  });

  // In the browser the library works alone
  if (typeof window !== "undefined") return <>{children}</>;

  return (
    <StyleSheetManager sheet={sheet.instance}>{children}</StyleSheetManager>
  );
}
```

```js
// src/app/layout.js
import StyledRegistry from "@/lib/styled-registry";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <StyledRegistry>{children}</StyledRegistry>
      </body>
    </html>
  );
}
```

**Step 3.** Make a styled component and use it.

```js
// src/app/_ui/price-tag.js
"use client";

import styled from "styled-components";

const Tag = styled.span`
  padding: 4px 10px;
  border-radius: 999px;
  color: white;
  background: ${(props) => (props.$sale ? "crimson" : "teal")};

  &:hover {
    opacity: 0.8;
  }
`;

export default function PriceTag({ price, sale }) {
  return <Tag $sale={sale}>Rs {price}</Tag>;
}
```

```js
// src/app/page.js
import PriceTag from "./_ui/price-tag";

export default function HomePage() {
  return (
    <main>
      <PriceTag price={400} />
      <PriceTag price={250} sale />
    </main>
  );
}
```

**In the browser:** a teal tag and a red tag.

- `` styled.span`...` `` makes a `<span>` with that CSS.
- A name with `$`, such as `$sale`, is only for the style. It is not written into the HTML.
- `page.js` is still a Server Component. Only `price-tag.js` is a Client Component.

## What the registry changes
I built the same styled Client Component twice and looked at the HTML file.

| | CSS inside the first HTML? | What the user sees |
|---|---|---|
| Without the registry | **No** | Plain text first, then the style appears |
| With the registry | Yes | The right style at once |

There is no error message when you forget it, so this is easy to miss.

## The libraries

| Library | How you write it | Install? |
|---|---|---|
| **styled-jsx** | A `<style jsx>` tag in the component | No, it comes with Next.js |
| **styled-components** | `` styled.div`...` `` | Yes |
| **Emotion** | `styled` or a `css` prop | Yes; used inside [Material UI](06-material-ui.md) |
| **vanilla-extract, Panda CSS, StyleX** | You write JS, but the CSS is made **at build time** | Yes |

### styled-jsx
The CSS applies only to this component, even with a plain selector like `p`.

```js
// src/app/note/note.js
"use client";

export default function Note({ children }) {
  return (
    <div>
      <p>{children}</p>
      <style jsx>{`
        p {
          padding: 12px;
          background: lightyellow;
        }
      `}</style>
    </div>
  );
}
```

```js
// src/app/note/page.js
import Note from "./note";
import StyledJsxRegistry from "./styled-jsx-registry";

export default function NotePage() {
  return (
    <StyledJsxRegistry>
      <Note>Shop closed on Sunday.</Note>
    </StyledJsxRegistry>
  );
}
```

It needs its own registry. In a real app put it in the root layout; here it is around one page to keep the example small.

```js
// src/app/note/styled-jsx-registry.js
"use client";

import { useState } from "react";
import { useServerInsertedHTML } from "next/navigation";
import { StyleRegistry, createStyleRegistry } from "styled-jsx";

export default function StyledJsxRegistry({ children }) {
  const [registry] = useState(() => createStyleRegistry());

  useServerInsertedHTML(() => {
    const styles = registry.styles();
    registry.flush();
    return <>{styles}</>;
  });

  return <StyleRegistry registry={registry}>{children}</StyleRegistry>;
}
```

## Server or Client Component?

| Case | Works? | Why |
|---|---|---|
| `<style jsx>` in a Client Component | Yes | |
| `<style jsx>` in a Server Component | **No** | Build error: `'styled-jsx' cannot be imported from a Server Component module` |
| `styled.div` in a Client Component | Yes | Add the registry |
| `styled.div` in a Server Component | Yes, in new versions | Tested with styled-components 6.7: it writes its own `<style>` tag |
| Hooks or a theme from React context in a Server Component | **No** | Server Components have no context |

## Should I use it?

| Point | CSS-in-JS at run time | CSS Modules / Tailwind |
|---|---|---|
| Extra JavaScript for the user | Yes, the library | No |
| Extra setup | Registry | None |
| Style from a prop | Very easy | Change a class or a CSS variable |

- **Yes:** the project already uses it, or your component library needs it.
- **For a new app:** start with [CSS Modules](02-css-modules-specificity.md) or [Tailwind](03-tailwind-css.md).

For one changing value you do not need a library:

```js
// src/app/meter/page.js
export default function MeterPage() {
  return <div style={{ width: `${70}%`, height: 10, background: "teal" }} />;
}
```

## Older way
In the Pages Router, the server CSS was collected in `pages/_document.js` with `getInitialProps`. The App Router has no `_document.js`. Use the registry with `useServerInsertedHTML`. It is the same in Next 15.

## Common mistakes
- Forgetting `"use client"` in a file with `<style jsx>`.
- Forgetting the registry, and seeing a flash of plain text.
- Creating a styled component **inside** another component. A new one is made on every render. Put it at the top of the file.
- Writing `sale={sale}` instead of `$sale={sale}`. The prop is then passed on to the HTML element.

## Quick practice
1. What does the registry do?
2. Which library needs no install?
3. Why does `$sale` start with `$`?

<details><summary>Answers</summary>

1. It collects the CSS on the server and puts it into the first HTML.
2. styled-jsx.
3. So that it is used only for the style and does not reach the HTML element.

</details>

**One line to remember:** CSS-in-JS is CSS written in the component file; in Next.js it needs a client file and a registry.

---
← [Sass](04-sass.md) | [Section overview](README.md) · [Quick view](notes.md) | [Material UI](06-material-ui.md) →
