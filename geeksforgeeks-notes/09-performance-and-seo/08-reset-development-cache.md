# Resetting the Development Cache
> Part of **Performance and SEO** (GeeksforGeeks Next.js tutorial, section 9). Notes are in my own words.

`next dev` saves its work in a folder named `.next`, so the next start is faster. Sometimes that saved work is **old**, and you see old code or old data. Then you reset it.

> **The rule:** stop the server, delete `.next`, start again. `.next` holds only generated files, so your code is safe.

## A small example
You fixed an error, but the browser still shows it. A restart did not help.

**Mac and Linux**

```bash
# 1. stop the server with Ctrl + C
rm -rf .next
npm run dev
```

**Windows (PowerShell)**

```powershell
Remove-Item -Recurse -Force .next
npm run dev
```

The first page opens a little slower, because everything is compiled again. That is normal.

## Try the small steps first
Go down the list and stop when the problem is gone:

| Step | Do this | It fixes |
|---|---|---|
| 1 | Save the file and look at the terminal | A typing error that you missed |
| 2 | Hard refresh: `Cmd+Shift+R` (Mac), `Ctrl+Shift+R` (Windows) | Old files in the browser. In `next dev` it also skips the server's data cache for that request |
| 3 | Restart `npm run dev` | Results of `"use cache"`, and values kept in the server's memory |
| 4 | Next.js badge in the corner → **Preferences** → **Reset bundler cache** → **Reset** | Old compiled code |
| 5 | Stop, delete `.next`, start | Old compiled code **and** saved `fetch` answers |
| 6 | Delete `node_modules` too, then `npm install` | A broken or half-installed package |

Step 4 clears the compiler's cache and restarts the server for you.

## What is saved, and where?

| Saved thing | Where | Lost after a restart? |
|---|---|---|
| Compiled code (Turbopack) | `.next/dev/cache/turbopack` | No |
| `fetch` answers of the older model (`force-cache`) | `.next/dev/cache/fetch-cache` | No |
| Results of `"use cache"` | Memory of the server | **Yes** |
| Compiled code of `next build` | `.next/cache/turbopack` | No |
| Smaller copies of pictures | `cache/images` | No |
| Files in the browser | The browser | No: use a hard refresh |

I tested the data rows with a page that prints a saved time:

| I did | `"use cache"` | `fetch` with `force-cache` |
|---|---|---|
| Normal reload | Same time | Same time |
| Request with `Cache-Control: no-cache` (what a hard refresh sends) | New time | New time |
| Restarted `next dev` | New time | **Same time** |
| Deleted `.next` | New time | New time |

So in an older app, restarting is not enough to get fresh `fetch` data.

## A shortcut in `package.json`
If you do this often, add a script. `node -e` works on every system:

```js no-run
// package.json   (only the scripts part; keep the rest of your file)
{
  "scripts": {
    "dev": "next dev",
    "dev:clean": "node -e \"fs.rmSync('.next',{recursive:true,force:true})\" && next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

Now `npm run dev:clean` starts from zero.

## If it happens every day
You can turn off the saved compiler work. Starts become slower, so use this only to test an idea:

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  experimental: {
    turbopackFileSystemCacheForDev: false,
  },
};

export default nextConfig;
```

## Is it really the cache?
Often it is something else:

| You see | More likely reason |
|---|---|
| Data does not change | You cached it with `"use cache"`. Use `updateTag`, see [Caching](07-caching.md) |
| `.env` change has no effect | `next dev` reads it again by itself (look for *Reload env* in the terminal). After `npm start` you must build and start again |
| Nothing changes at all | You are editing another folder, or `npm start` is running (it shows the last build) |
| Port 3000 shows another app | An old server is still running |

## Older way
- In Next 15 and before, `next dev` and `next build` shared the same `.next` folder. Running both at once could break it. Version 16 keeps dev files in `.next/dev`.
- Older tutorials delete `.next/cache`. In version 16 that is the **build** cache. For dev, delete `.next/dev` or simply all of `.next`.
- Saving Turbopack's dev work on disk is on by default since 16.1.

## Common mistakes
- Deleting `.next` while the server is running. Stop it first.
- Deleting `node_modules` at the first problem. It is slow and rarely the reason.
- Putting `.next` in Git. It must stay in `.gitignore`.
- Resetting the cache every time, and never finding the real bug.

## Quick practice
1. In `next dev`, a `"use cache"` function returns old test data. What is the quickest fix?
2. Is it safe to delete `.next`? Why?
3. Your Next 15 app shows old `fetch` data after a restart. What next?

<details><summary>Answers</summary>

1. A hard refresh. Restarting `npm run dev` also works.
2. Yes. It has only generated files, and Next.js makes them again.
3. Stop the server, delete `.next`, start again. Or do a hard refresh.

</details>

**One line to remember:** stop, delete `.next`, start.

---
← [Caching](07-caching.md) | [Section overview](README.md) · [Quick view](notes.md) | [generateMetadata](09-generate-metadata.md) →
