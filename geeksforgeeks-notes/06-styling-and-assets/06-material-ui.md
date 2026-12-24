# Material UI
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

**Material UI (MUI)** is a library of ready-made React components: buttons, text fields, dialogs, tables. They follow Google's Material Design look.

> **The rule:** install MUI, wrap the root layout in **`AppRouterCacheProvider`**, then import and use the components.

## Setup
```bash
npm install @mui/material @mui/material-nextjs @emotion/react @emotion/styled @emotion/cache
```

MUI writes its CSS with a CSS-in-JS library called Emotion. That is why the Emotion packages are needed. See [CSS-in-JS](05-css-in-js.md).

**The theme** holds your colours and sizes. It is a client file.

```js
// src/theme.js
"use client";

import { createTheme } from "@mui/material/styles";

const theme = createTheme({
  cssVariables: true,
  palette: {
    primary: { main: "#0f766e" },
  },
  shape: { borderRadius: 10 },
});

export default theme;
```

**The layout** has three parts around the page.

```js
// src/app/layout.js
import { AppRouterCacheProvider } from "@mui/material-nextjs/v16-appRouter";
import { ThemeProvider } from "@mui/material/styles";
import CssBaseline from "@mui/material/CssBaseline";
import theme from "@/theme";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <AppRouterCacheProvider>
          <ThemeProvider theme={theme}>
            <CssBaseline />
            {children}
          </ThemeProvider>
        </AppRouterCacheProvider>
      </body>
    </html>
  );
}
```

| Part | What it does |
|---|---|
| `AppRouterCacheProvider` | Collects MUI's CSS on the server, so it is in the first HTML |
| `ThemeProvider` | Gives your theme to all MUI components |
| `CssBaseline` | A small reset: no body margin, same font everywhere |

## First example
```js
// src/app/page.js
import Button from "@mui/material/Button";
import Card from "@mui/material/Card";
import CardContent from "@mui/material/CardContent";
import Typography from "@mui/material/Typography";

export default function HomePage() {
  return (
    <Card sx={{ maxWidth: 320, m: 3 }}>
      <CardContent>
        <Typography variant="h5" component="h1">
          Green Tea
        </Typography>
        <Typography color="text.secondary">Box of 50 bags</Typography>
        <Button variant="contained" sx={{ mt: 2 }}>
          Buy
        </Button>
      </CardContent>
    </Card>
  );
}
```

**In the browser:** a card with a shadow and a dark green button.

`variant="h5"` is the **look**. `component="h1"` is the real **HTML tag**. Choose the tag for its meaning.

## Do I need `"use client"`?
MUI components are already Client Components inside. You may **use** them in a Server Component, as above. You need `"use client"` in your own file when you pass a **function** or use a hook.

| Code | In a Server Component? | Why |
|---|---|---|
| `<Button variant="contained">` | Yes | Plain text values |
| `<Button sx={{ mt: 2 }}>` | Yes | A plain object |
| `<Button href="/cart">` | Yes | Text, but it is a full page load |
| `<Button onClick={...}>` | **No** | A function cannot be sent to the browser |
| `<Button component={Link}>` | **No** | `Link` is a function too. The build stops with `Functions cannot be passed directly to Client Components` |

### A button that is also a Next.js link
Make one small client file and use it everywhere.

```js
// src/app/_ui/link-button.js
"use client";

import Button from "@mui/material/Button";
import Link from "next/link";

export default function LinkButton(props) {
  return <Button component={Link} {...props} />;
}
```

### A form with state
```js
// src/app/search/page.js
"use client";

import { useState } from "react";
import Stack from "@mui/material/Stack";
import TextField from "@mui/material/TextField";
import LinkButton from "../_ui/link-button";

const teas = ["Green Tea", "Black Tea", "Mint Tea"];

export default function SearchPage() {
  const [text, setText] = useState("");
  const found = teas.filter((t) => t.toLowerCase().includes(text.toLowerCase()));

  return (
    <Stack spacing={2} sx={{ p: 3, maxWidth: 320 }}>
      <TextField label="Search tea" value={text} onChange={(e) => setText(e.target.value)} />
      <ul>
        {found.map((t) => (
          <li key={t}>{t}</li>
        ))}
      </ul>
      <LinkButton href="/">Back</LinkButton>
    </Stack>
  );
}
```

## Ways to style MUI

| Way | Use it for | Example |
|---|---|---|
| `sx` prop | One element | `sx={{ mt: 2 }}` (2 steps of 8px = 16px) |
| Theme | The whole app | `palette.primary.main` |
| `styled()` | A reusable changed component | `styled(Button)({ ... })` |

Screen sizes inside `sx`: `{ width: { xs: "100%", md: 400 } }` means full width on phones and 400px from the `md` size up.

## Import style
```js
import Button from "@mui/material/Button";   // one component
import { Button } from "@mui/material";      // the whole index file
```

Both work. The first form is safe everywhere.

## When to use it
- **Good:** admin pages, dashboards and forms, where you want many finished components fast.
- **Less good:** a small site or a very special design. MUI adds JavaScript, and you spend time undoing its look.

## Older way
- The import path has the Next version in it: `v16-appRouter`, and `v15-appRouter` for a Next 15 app.
- Before `@mui/material-nextjs`, people copied a long `ThemeRegistry` or `_document.js` file. You do not need it now.
- Very old tutorials import from `@material-ui/core`. That is version 4. The name is now `@mui/material`.

## Common mistakes
- Forgetting `AppRouterCacheProvider`. MUI still works, but its CSS is spread as many `<style>` tags between the HTML elements.
- Creating the theme in a file without `"use client"` and passing it from the server layout.
- Passing `onClick` from a Server Component.
- Using `variant="h1"` only to get big text. Set `component` to the right tag.

## Quick practice
1. What are the three parts around `{children}` in the layout?
2. Why does `component={Link}` fail in a Server Component?
3. How many pixels is `p: 3` in `sx`?

<details><summary>Answers</summary>

1. `AppRouterCacheProvider`, `ThemeProvider` and `CssBaseline`.
2. `Link` is a function, and functions cannot go from the server to a Client Component.
3. 24 pixels. One step is 8px.

</details>

**One line to remember:** wrap the layout once, then use MUI components anywhere, with a client file when you pass a function.

---
← [CSS-in-JS](05-css-in-js.md) | [Section overview](README.md) · [Quick view](notes.md) | [Importing Images](07-import-image.md) →
