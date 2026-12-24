# Static File Serving
> Part of **Styling and Assets** (GeeksforGeeks Next.js tutorial, section 6). Notes are in my own words.

A **static file** is sent to the browser exactly as it is: a PDF, a picture, a text file. In Next.js you put these files in the **`public/`** folder.

> **The rule:** `public/` is the start of the URL. The file `public/menu.csv` opens at `/menu.csv`. The word `public` is never in the URL.

## First example
```text
# public/menu.csv
item,price
Tea,20
Coffee,35
```

```js
// src/app/page.js
export default function HomePage() {
  return (
    <main>
      <h1>Cafe</h1>
      <a href="/menu.csv" download>
        Download the menu
      </a>
    </main>
  );
}
```

(The first line, `# public/menu.csv`, only tells you the file name. Leave it out of the real file.)

**In the browser:** a click on the link saves `menu.csv`. You can also open `http://localhost:3000/menu.csv`.

The `public` folder is next to `src`, **not inside it**:

```text
my-app/
├── public/          → served at /
│   ├── menu.csv
│   └── img/logo.png
└── src/app/
```

## From file to URL

| File | URL | In code |
|---|---|---|
| `public/menu.csv` | `/menu.csv` | `<a href="/menu.csv">` |
| `public/img/logo.png` | `/img/logo.png` | `<Image src="/img/logo.png" width={80} height={80} alt="Cafe" />` |
| `public/sounds/bell.mp3` | `/sounds/bell.mp3` | `<audio src="/sounds/bell.mp3" controls />` |
| `src/data/menu.json` | **none** | Only code can import it |

Use a normal `<a>` for a file, not `<Link>`. `<Link>` is for pages.

Letters must match exactly. `/Menu.csv` is another file. This can work on your Mac or Windows computer and then fail on a Linux server.

## Which place for which file?

| File | Best place | Why |
|---|---|---|
| Logo or photo used in the design | Import it from `src/` | Size is automatic, long caching. See [Importing Images](07-import-image.md) |
| PDF, CSV, sound, video | `public/` | Needs a simple URL |
| Files another company must find at a fixed address | `public/` | Example: `/ads.txt` |
| `favicon.ico`, `robots.txt`, `sitemap.xml` | `src/app/` | Next.js has special [metadata files](../03-file-conventions/09-metadata-files.md) for them |
| Files uploaded by users | Storage such as S3, or a database | `public/` is fixed at build time |
| Passwords, private invoices | **Never `public/`** | Everyone can open them |

## Caching
Caching means the browser keeps a copy and does not download the file again.

```bash
curl -I http://localhost:3000/menu.csv
```

```text
HTTP/1.1 200 OK
Cache-Control: public, max-age=0
Content-Type: text/csv; charset=UTF-8
```

`max-age=0` means: **ask the server each time if the file changed**. Next.js cannot know when you replace `menu.csv`, so it is careful.

An **imported** file has a name made from its content, so it gets one year: `public, max-age=31536000, immutable`.

If a public file really does not change, set your own time:

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  async headers() {
    return [
      {
        source: "/menu.csv",
        headers: [{ key: "Cache-Control", value: "public, max-age=3600" }],
      },
    ];
  },
};

export default nextConfig;
```

3600 seconds is one hour. After a change, some users see the old file for up to one hour.

## Files added after the build
I started the built app with `npm start`, then copied a new file `late.txt` into `public/`.

| When | `/late.txt` |
|---|---|
| While the server is running | **404** |
| After restarting the server | 200 |

The server makes its list of public files when it starts. On most hosting sites you cannot add files to a running app at all.

So `public/` is for files that are in your project, not for uploads.

## A file that needs a login
Do not put it in `public/`. Keep it in another folder and send it from a route handler, where you can check the user first.

```js
// src/app/report/route.js
import { readFile } from "node:fs/promises";
import path from "node:path";

export async function GET(request) {
  // Example check only. Use your real login check here.
  if (request.headers.get("x-demo-user") !== "asha") {
    return new Response("Please log in", { status: 401 });
  }
  const file = await readFile(path.join(process.cwd(), "private", "report.txt"));
  return new Response(file, { headers: { "Content-Type": "text/plain" } });
}
```

```text
# private/report.txt
Sales this week: 1200
```

## Older way
Very old versions used a folder named `static/` and URLs like `/static/logo.png`. That is gone. Use `public/`. The rest is the same in Next 15 and in the Pages Router.

## Common mistakes
- `src="/public/logo.png"`. Remove `public`.
- `src="logo.png"` without the first `/`. On `/shop/tea` the browser then looks for `/shop/logo.png`.
- Putting the folder at `src/public`. It must be in the project root.
- Giving a public file the same path as a page, for example `public/about` and `app/about/page.js`. In my test with `npm start` the page won and the file could not be opened.
- Putting `.env` files or customer data in `public/`.

## Quick practice
1. What is the URL of `public/docs/help.pdf`?
2. Why does a public file get `max-age=0`?
3. Users upload profile photos. Should the app save them in `public/`?

<details><summary>Answers</summary>

1. `/docs/help.pdf`.
2. The name stays the same when the content changes, so the browser must ask again.
3. No. Use file storage or a database.

</details>

**One line to remember:** `public/x` opens at `/x`, for everyone, exactly as it is.

---
← [Fonts](08-fonts.md) | [Section overview](README.md) · [Quick view](notes.md) | [Quick view](notes.md) →
