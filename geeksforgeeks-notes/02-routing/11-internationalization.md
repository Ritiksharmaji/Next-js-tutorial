# Internationalization (i18n) Routing
> Part of **Routing** (GeeksforGeeks Next.js tutorial, section 2). Notes are in my own words.

**Internationalization** means one site in **several languages**. People write **i18n**: an "i", 18 letters, an "n".

> **The rule:** put the language in the URL with a `[lang]` folder: `/en/menu`, `/hi/menu`. Everything in `app` goes **inside** that folder.

## Some words

| Word | Meaning | Example |
|---|---|---|
| **Locale** | Language, maybe with a country | `en`, `hi`, `en-US` |
| **Dictionary** | A file with the texts of one language | `{ "title": "Menu" }` |
| **Default locale** | Used when we know nothing about the user | `en` |

## The plan

```
src/
├─ proxy.js                 /menu → /en/menu or /hi/menu
├─ i18n/
│  ├─ config.js             the list of languages
│  ├─ dictionaries.js       loads the right texts
│  ├─ en.json
│  └─ hi.json
└─ app/
   └─ [lang]/
      ├─ layout.js          <html lang="hi">
      ├─ page.js            /en  /hi
      └─ menu/page.js       /en/menu  /hi/menu
```

There is **no** `src/app/layout.js` now. `[lang]/layout.js` is the root layout. In a new project, **delete** `src/app/layout.js` and `src/app/page.js`.

## Step 1: languages and texts

```js
// src/i18n/config.js
export const locales = ["en", "hi"];
export const defaultLocale = "en";
```

```json
// src/i18n/en.json
{ "title": "Tea House", "menu": "Menu", "tea": "Tea" }
```

```json
// src/i18n/hi.json
{ "title": "चाय घर", "menu": "मेन्यू", "tea": "चाय" }
```

```js
// src/i18n/dictionaries.js
const dictionaries = {
  en: () => import("./en.json").then((m) => m.default),
  hi: () => import("./hi.json").then((m) => m.default),
};

export async function getDictionary(lang) {
  return dictionaries[lang]();
}
```

Only the needed language is loaded. The texts stay on the server, so they do not make the browser code bigger.

## Step 2: the layout

```js
// src/app/[lang]/layout.js
import { notFound } from "next/navigation";
import { locales } from "@/i18n/config";

export function generateStaticParams() {
  return locales.map((lang) => ({ lang }));
}

export default async function RootLayout({ children, params }) {
  const { lang } = await params;
  if (!locales.includes(lang)) notFound();
  return (
    <html lang={lang}>
      <body>{children}</body>
    </html>
  );
}
```

- `generateStaticParams` makes the pages of all languages during the build.
- `<html lang>` helps screen readers and search engines.

## Step 3: the pages

```js
// src/app/[lang]/page.js
import Link from "next/link";
import { getDictionary } from "@/i18n/dictionaries";

export default async function HomePage({ params }) {
  const { lang } = await params;
  const t = await getDictionary(lang);
  return (
    <main>
      <h1>{t.title}</h1>
      <Link href={`/${lang}/menu`}>{t.menu}</Link>
    </main>
  );
}
```

```js
// src/app/[lang]/menu/page.js
import { getDictionary } from "@/i18n/dictionaries";

export default async function MenuPage({ params }) {
  const { lang } = await params;
  const t = await getDictionary(lang);
  const price = new Intl.NumberFormat(lang, { style: "currency", currency: "INR" }).format(20);
  return <p>{t.tea}: {price}</p>;
}
```

| URL | You see |
|---|---|
| `/en` | Tea House, Menu |
| `/hi` | चाय घर, मेन्यू |
| `/en/menu` | Tea: ₹20.00 |
| `/hi/menu` | चाय: ₹20.00 |

`t` is a short name for "texts". **Every link needs the language**: `/${lang}/menu`.

## Step 4: choose a language for `/`
Someone opens `/menu` without a language. The browser sends a header, `Accept-Language`, with the languages of the user. The proxy reads it:

```js
// src/proxy.js
import { NextResponse } from "next/server";
import { defaultLocale, locales } from "./i18n/config";

function pickLocale(request) {
  const saved = request.cookies.get("lang")?.value;
  if (locales.includes(saved)) return saved;

  // "hi-IN,hi;q=0.9,en;q=0.8" -> ["hi", "hi", "en"]
  const wanted = (request.headers.get("accept-language") ?? "")
    .split(",")
    .map((part) => part.trim().slice(0, 2));
  return wanted.find((l) => locales.includes(l)) ?? defaultLocale;
}

export function proxy(request) {
  const { pathname } = request.nextUrl;
  const hasLocale = locales.some((l) => pathname === `/${l}` || pathname.startsWith(`/${l}/`));
  if (hasLocale) return;

  const url = request.nextUrl.clone();
  url.pathname = `/${pickLocale(request)}${pathname}`;
  return NextResponse.redirect(url);
}

export const config = {
  matcher: ["/((?!_next|api|.*\\..*).*)"],
};
```

| Request | `Accept-Language` | Goes to |
|---|---|---|
| `/menu` | `hi-IN,hi;q=0.9` | `/hi/menu` |
| `/menu` | `en-US` | `/en/menu` |
| `/menu` | `fr` (we do not have it) | `/en/menu`, the default |
| `/hi/menu` | anything | stays |
| `/xx/menu` (unknown language) | `en-US` | `/en/xx/menu`, which is a 404 |

The `matcher` skips Next.js files, API routes, and files with a dot such as `logo.png`.

This small reader takes the first language that fits. Real apps often use a library that also understands the `q` numbers.

## Step 5: a language switch

```js
// src/app/[lang]/language-switch.js
"use client";
import Link from "next/link";
import { usePathname } from "next/navigation";
import { locales } from "@/i18n/config";

export default function LanguageSwitch() {
  const rest = usePathname().split("/").slice(2).join("/");
  return (
    <nav>
      {locales.map((l) => (
        <Link key={l} href={`/${l}/${rest}`}>{l} </Link>
      ))}
    </nav>
  );
}
```

At `/en/menu` it links to `/en/menu` and `/hi/menu`. Put `<LanguageSwitch />` in the layout. If the app has pages with unknown `[id]` values, wrap it in `Suspense`.

To remember the choice, save the cookie `lang` when the user clicks. The proxy above already reads it.

## Where to put the language?

| Way | Example | Good | Bad |
|---|---|---|---|
| **In the path** | `/hi/menu` | Simple, one site, easy to share | Longer URLs |
| Own domain | `site.in`, `site.fr` | Clear for each country | Several domains to manage |
| Only a cookie | `/menu` | Short URL | Search engines see one language only |

Start with the path.

## Deeper components
Passing `lang` through many components is boring. The folder above the root layout can be read directly in any **Server Component**:

```js
// src/app/[lang]/footer.js
import { lang } from "next/root-params";

export default async function Footer() {
  return <footer>Language: {await lang()}</footer>;
}
```

The name `lang` comes from the folder name `[lang]`. It does not work in Client Components.

## Older way

| Older | Now |
|---|---|
| `i18n: { locales, defaultLocale }` in `next.config.js` | Works **only** in the Pages Router. Use a `[lang]` folder |
| `useRouter().locale` | `(await params).lang`, or `useParams().lang` |
| `<Link locale="hi" href="/menu">` | `<Link href="/hi/menu">` |
| `middleware.js` | `proxy.js` |

Libraries such as `next-intl` do most of these steps for you. They were not tested here.

## Common mistakes
- Keeping the old `src/app/page.js`. Then `/` has no language.
- Links without the language: `href="/menu"`. It works, but with an extra redirect each time.
- No check in the layout. Keep the `notFound()` there: it protects you if the proxy misses a URL.
- A `matcher` that also catches images. Then the logo is redirected and does not load.
- Writing prices and dates by hand. Use `Intl.NumberFormat` and `Intl.DateTimeFormat`.

## Quick practice
1. Which folder holds all pages?
2. A user with `Accept-Language: hi` opens `/menu`. Where do they land?
3. Which file does this move?

<details><summary>Answers</summary>

1. `src/app/[lang]`.
2. `/hi/menu`.
3. `src/proxy.js`.

</details>

**One line to remember:** language in the URL (`[lang]`), texts in dictionaries, and the proxy picks the language when the URL has none.

---
← [Redirects](10-redirects.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
