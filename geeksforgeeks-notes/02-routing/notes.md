# Routing — quick view
> Source topics: GeeksforGeeks Next.js tutorial, section 2. Notes are in my own words.

One page for revision. Full notes with examples are in the topic files.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Routing](01-routing.md) | Folder = part of the URL, `page.js` = open |
| 02 | [Pages](02-pages.md) | `page.js` gets `params` and `searchParams`, both with `await` |
| 03 | [Nested Routes](03-nested-routes.md) | Folders in folders; layouts stay, pages change |
| 04 | [Dynamic Segments](04-dynamic-route-segments.md) | `[id]` = one part, any value |
| 05 | [Catch-all](05-catch-all-routes.md) | `[...path]` = one or more parts, an array |
| 06 | [Optional Catch-all](06-optional-catch-all-routes.md) | `[[...path]]` = zero or more parts |
| 07 | [Linking](07-linking-between-pages.md) | `<Link href>`: no reload, loaded early |
| 08 | [Navigating in Code](08-navigate-between-pages.md) | `useRouter` in the browser, `redirect` on the server |
| 09 | [Current Route](09-get-current-route.md) | `usePathname`, `useParams`, `useSearchParams` |
| 10 | [Redirects](10-redirects.md) | Old URL → new URL, 307 or 308 |
| 11 | [i18n](11-internationalization.md) | `[lang]` folder + dictionaries + proxy |

## Which folder matches?

| Folder | `/x` | `/x/a` | `/x/a/b` | Value |
|---|---|---|---|---|
| `x` | **Yes** | No | No | |
| `x/[id]` | No | **Yes** | No | `"a"` |
| `x/[...p]` | No | **Yes** | **Yes** | `["a", "b"]` |
| `x/[[...p]]` | **Yes** | **Yes** | **Yes** | `undefined` for `/x` |

**Who wins:** exact name → `[id]` → `[...p]`.

## `params` and `searchParams`

```
/shop/shoes?sort=price
      └─┬─┘ └───┬────┘
     params   searchParams
```

- Both are **promises**: `const { id } = await params`.
- Values are **text**. The same name twice in `?` gives an array.
- The component that awaits goes **inside `<Suspense>`**. For `params` you can use `generateStaticParams` in place of it.

```js
export default function Page({ params }) {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Item params={params} />
    </Suspense>
  );
}
```

## Moving around

| Situation | Use |
|---|---|
| Click on a link | `<Link>` |
| Other website, file, API URL | `<a>` |
| Code in an event | `router.push` |
| After login (Back must skip it) | `router.replace` |
| Server Action or page | `redirect()` |
| Old URL that you know | `redirects` in `next.config.mjs` |
| Check before many pages | `proxy.js` |

## Where am I? At `/songs/7?lang=hi`

| Hook | Gives |
|---|---|
| `usePathname()` | `"/songs/7"` |
| `useParams()` | `{ id: "7" }` |
| `useSearchParams().get("lang")` | `"hi"` |

Only in Client Components. `useSearchParams` always needs `Suspense`. The other two need it on pages with unknown `[id]` values.

## Status codes

| Code | Meaning | From |
|---|---|---|
| 307 | Temporary | `redirect()`, `permanent: false` |
| 308 | Permanent, the browser remembers | `permanentRedirect()`, `permanent: true` |
| 200 | A redirect inside `Suspense` | Finished in the browser |

## Old → new

| Older | Now |
|---|---|
| `params.id` | `(await params).id` |
| `next/router` | `next/navigation` |
| `getStaticPaths` | `generateStaticParams` |
| `dynamicParams = false` | Not allowed with Cache Components. Use `notFound()` |
| `i18n` in the config | `[lang]` folder |
| `middleware.js` | `proxy.js` |

## Mistakes to avoid
- `redirect()` inside `try`.
- `await searchParams` at the top of a page with no `Suspense`.
- `id === 7`. The value is `"7"`.
- `recipes/page.js` next to `recipes/[[...x]]/page.js`: the build stops.
- `[id]` and `[slug]` at the same place: `next start` crashes.
- "Home" active test with `startsWith("/")`.

## Practice
1. Which file makes `/team/india`?
2. `books/new` and `books/[id]` exist. Which opens for `/books/new`?
3. What is `p` in `docs/[...p]` for `/docs/a/b`?
4. Does `docs/[...p]` open `/docs`?
5. What is the type of `searchParams.page` for `?page=2`?
6. Why is `Suspense` needed around `await params`?
7. Which router method after a login?
8. Where do you import `useRouter` from?
9. A page moved forever. Which status?
10. Does `(help)/fees/page.js` have `help` in its URL?

<details><summary>Answers</summary>

1. `src/app/team/india/page.js`.
2. `books/new`. The exact name wins.
3. `["a", "b"]`.
4. No. `[[...p]]` does.
5. Text: `"2"`.
6. At build time the value is not known, so Next.js needs something to show first.
7. `router.replace`.
8. `next/navigation`.
9. 308.
10. No. It is `/fees`.

</details>
