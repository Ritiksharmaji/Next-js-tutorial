# Google Analytics
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

**Google Analytics (GA4)** counts your visitors: how many came, which pages they saw, what they pressed.

> **The rule:** add the Google tag **once**, in the root layout, and load it **after** the page works.

I built both versions below with a **placeholder id**, and did not send any data to Google. To see real numbers you need your own id.

## Get an id
1. Open Google Analytics and make a property for your site.
2. Add a **Web** data stream.
3. Copy the **Measurement ID**. It looks like `G-XXXXXXXXXX`.

```bash
# .env.local
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

The id is not a secret: every visitor can see it in the page. It starts with `NEXT_PUBLIC_` because the browser needs it.

## Way 1: `@next/third-parties` (recommended)
This is a package from the Next.js team.

```bash
npm install @next/third-parties
```

```js
// src/app/layout.js
import { GoogleAnalytics } from "@next/third-parties/google";

const gaId = process.env.NEXT_PUBLIC_GA_ID;

export const metadata = { title: "Clay Shop" };

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
      {gaId && <GoogleAnalytics gaId={gaId} />}
    </html>
  );
}
```

`{gaId && ...}` means: no id, no tag. So your own visits in development are not counted, if you set the id only on the live site.

### Count a click

```js
// src/components/BuyButton.js
"use client";
import { sendGAEvent } from "@next/third-parties/google";

export default function BuyButton({ item }) {
  return (
    <button onClick={() => sendGAEvent("event", "buy_click", { item_name: item })}>
      Buy
    </button>
  );
}
```

```js
// src/app/page.js
import BuyButton from "@/components/BuyButton";

export default function Home() {
  return (
    <main>
      <h1>Blue cup</h1>
      <BuyButton item="Blue cup" />
    </main>
  );
}
```

| Part | Meaning |
|---|---|
| `"event"` | Always this word |
| `"buy_click"` | A name you choose |
| `{ item_name: item }` | Extra facts, if you want them |

## Way 2: `next/script`, without a package
The same thing by hand. You will see this in many tutorials. It replaces the layout above:

```js
// src/app/layout.js
import Script from "next/script";

const gaId = process.env.NEXT_PUBLIC_GA_ID;

export const metadata = { title: "Clay Shop" };

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        {children}
        {gaId && (
          <>
            <Script src={`https://www.googletagmanager.com/gtag/js?id=${gaId}`} />
            <Script id="ga-start">
              {`
                window.dataLayer = window.dataLayer || [];
                function gtag(){ dataLayer.push(arguments); }
                gtag('js', new Date());
                gtag('config', '${gaId}');
              `}
            </Script>
          </>
        )}
      </body>
    </html>
  );
}
```

A script with its code inside needs an `id`, so Next.js can follow it. To count a click in this version, call `window.gtag("event", "buy_click", { item_name: "Blue cup" })` in a click handler. `sendGAEvent` works only with Way 1.

| | Way 1 | Way 2 |
|---|---|---|
| Extra package | Yes, marked experimental | No |
| Code | One line | About ten lines |
| Events | `sendGAEvent` | `window.gtag` |
| When it loads | After the page becomes interactive | The same (the default of `<Script>`) |

Choose one. With both, each visit is counted twice.

## When should the script load?

| `strategy` | Loads | For analytics? |
|---|---|---|
| `afterInteractive` (default) | Soon after the page works | Yes |
| `lazyOnload` | When the browser is free | Yes, but very short visits may be missed |
| `beforeInteractive` | Before everything else | **No**, it takes time from your page |

## Page views in a Next.js app
A click on `<Link>` does not reload the page. GA4 still sees it, because it watches the browser history. Check the setting: Admin → Data streams → your stream → **Enhanced measurement** → page views → *Page changes based on browser history events*.

So you don't need your own code with `usePathname`. If you add it, each page is counted twice.

## Ask the visitor first
In many countries (all of the EU, for example) you need a **yes** before analytics cookies. The simplest way is to add the tag only after that yes:

```js
// src/components/Consent.js
"use client";
import { useState } from "react";
import { GoogleAnalytics } from "@next/third-parties/google";

export default function Consent({ gaId }) {
  const [answer, setAnswer] = useState(null);

  if (answer === "yes") return <GoogleAnalytics gaId={gaId} />;
  if (answer === "no") return null;
  return (
    <aside aria-label="Cookies">
      <p>May we count your visit?</p>
      <button onClick={() => setAnswer("yes")}>Yes</button>
      <button onClick={() => setAnswer("no")}>No</button>
    </aside>
  );
}
```

```js
// src/app/consent-demo/page.js
import Consent from "@/components/Consent";

export default function Page() {
  return <Consent gaId="G-XXXXXXXXXX" />;
}
```

In a real site, use this **instead of** the tag in the layout, and remember the answer (for example in a cookie). The exact rules depend on the country, so check them. Never send names, emails or phone numbers to Google Analytics.

## Check that it works
Before you have a real id, read the HTML of the built page. Both ways put this line in it:

```html
<link rel="preload" href="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX" as="script"/>
```

With your real id on the live site:

1. Open your site in one window and GA → **Reports** → **Realtime** in another. You should appear within a minute.
2. In DevTools → **Network**, search for `collect`. Each hit is one message to Google.
3. Turn off your ad blocker. Most of them stop GA.

## Security header
If your site sends a Content-Security-Policy header, it must allow `https://www.googletagmanager.com` and the Google Analytics addresses, or the browser blocks the script.

## Older way
- Ids like `UA-12345-1` belong to the old Universal Analytics, which Google has closed. Use a `G-` id.
- In the Pages Router the tag was put in `pages/_app.js`, with code that listened to `router.events` for page views. The App Router has no `router.events`, and you don't need it.
- A plain `<script>` tag in the layout works, but ESLint warns, because `next/script` loads it at a better time.

## Common mistakes
- Adding the tag to every page instead of the root layout.
- Forgetting `NEXT_PUBLIC_`. Then the id is empty in Client Components.
- Changing the id and not building again. `NEXT_PUBLIC_` values are written into the files at build time.
- Using Tag Manager **and** this tag for the same id. Visits are counted twice.
- Calling `sendGAEvent` in a Server Component. It works only in the browser.

## Quick practice
1. Where do you put `<GoogleAnalytics />` for the whole site?
2. Is the Measurement ID a secret?
3. Your page views are double. Name two possible reasons.

<details><summary>Answers</summary>

1. In `src/app/layout.js`, once.
2. No. Every visitor can see it.
3. Two tags on the page (Way 1 and Way 2, or Tag Manager too), or your own page-view code next to Enhanced measurement.

</details>

**One line to remember:** one tag, in the root layout, after the page works, and after the visitor says yes.

---
← [Semantics, Sitemap and robots.txt](12-semantics-sitemap-robots.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
