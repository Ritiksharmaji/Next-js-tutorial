# Authentication and Security — quick view

One page for revision: login, sessions, secrets and headers. The details are in the topic pages.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [User Authentication with Auth.js](01-user-authentication-with-authjs.md) | Set up once in `src/auth.js`, then ask `await auth()`. |
| 02 | [JWT and Sessions](02-jwt-and-sessions.md) | A JWT carries the data; a server session carries only an id. |
| 03 | [Environment Variables](03-environment-variables.md) | No prefix = server only; `NEXT_PUBLIC_` = everyone. |
| 04 | [Security Headers](04-security-headers.md) | Set once in `next.config.mjs`, check with `curl -I`. |

## Two words

| Word | Question | Wrong? Send |
|---|---|---|
| Authentication | Who are you? | 401 |
| Authorization | What may you do? | 403 |

## The layers

```text
Request
  │
  ▼
proxy.js          quick look at the cookie, sends strangers to /login
  │
  ▼
page / route      asks auth() or readSession(): THE REAL CHECK
  │
  ▼
data function     returns only what this user may see
```

## JWT or server session?

| | JWT | Server session |
|---|---|---|
| Cookie holds | Signed data | Random id |
| Database read per request | No | Yes |
| Block a user at once | Hard | Easy |
| Readable by the user | **Yes** | Nothing to read |

## The login cookie

```js
const options = {
  httpOnly: true, // scripts can't read it
  secure: process.env.NODE_ENV === "production", // HTTPS only
  sameSite: "lax", // not sent with form posts from other sites
  path: "/",
  maxAge: 60 * 60, // seconds
};
```

## Auth.js versions (npm, December 2026)

| Command | Version | Session on the server |
|---|---|---|
| `npm install next-auth` | 4 (stable) | `getServerSession(authOptions)` |
| `npm install next-auth@beta` | 5 (beta) | `auth()` |

## Environment files
First match wins: real environment → `.env.production.local` → `.env.local` → `.env.production` → `.env`
(`development` instead of `production` with `next dev`).

`NEXT_PUBLIC_` values are fixed at **build** time.

## Headers

| Header | Stops |
|---|---|
| `X-Content-Type-Options: nosniff` | Guessing the file type |
| `frame-ancestors 'none'` (in the CSP) | Your page in another site's frame |
| `Referrer-Policy` | Leaking full addresses |
| `Permissions-Policy` | Camera, microphone, location |
| `Strict-Transport-Security` | Plain HTTP |
| `Content-Security-Policy` | Scripts from elsewhere |

## Mistakes to avoid
- A secret in a `NEXT_PUBLIC_` name or in git.
- Private data in a JWT. It can be read by anyone who has it.
- Decoding a token without checking the signature.
- Reading the session outside `<Suspense>` (build error with Cache Components).
- Hiding a button instead of checking the role on the server.
- `'unsafe-eval'` in the CSP of the real site.

## Practice questions

**Q1.** Logged in as a member, a user opens an admin API. 401 or 403?
<details><summary>Answer</summary>

403. We know who it is, but it is not allowed.
</details>

**Q2.** What are the three parts of a JWT?
<details><summary>Answer</summary>

Header, payload and signature.
</details>

**Q3.** Can a user read the payload of a signed JWT? Can they change it?
<details><summary>Answer</summary>

Read: yes, once they have the text. Change: not without breaking the signature.
</details>

**Q4.** Which cookie option stops `document.cookie` from showing the session?
<details><summary>Answer</summary>

`httpOnly`.
</details>

**Q5.** After logout, a stolen copy of the cookie still works. Which kind of session is it?
<details><summary>Answer</summary>

A JWT. It is valid until its end time. A short lifetime limits the damage.
</details>

**Q6.** A Client Component needs data from a service with a secret key. What do you build?
<details><summary>Answer</summary>

A route handler (or Server Component) that calls the service with the key and returns only the result.
</details>

**Q7.** You changed `NEXT_PUBLIC_SITE_NAME` at the host, but the site shows the old name. Why?
<details><summary>Answer</summary>

It was written into the files during the build. Build again.
</details>

**Q8.** Why does Auth.js code throw `err` again after `signIn` in a `try/catch`?
<details><summary>Answer</summary>

A successful login redirects, and the redirect is a thrown value. If you swallow it, the user stays on the login page.
</details>

**Q9.** Why can't a page that is built once use a nonce?
<details><summary>Answer</summary>

The nonce must be new for each request, but the page's HTML is the same for all.
</details>
