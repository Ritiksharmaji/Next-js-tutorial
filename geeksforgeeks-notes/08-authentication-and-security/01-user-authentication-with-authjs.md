# User Authentication with Auth.js (NextAuth)
> Part of **Authentication and Security** (GeeksforGeeks Next.js tutorial, section 8). Notes are in my own words.

**Auth.js** is a library that handles login for you: it checks the user, makes a session cookie, and gives you one function to ask "who is this?".

> **The rule:** set it up once in `src/auth.js`, then call `await auth()` wherever you need the user.

Two words that are easy to mix up:

| Word | Question | Example |
|---|---|---|
| **Authentication** | Who are you? | Log in with email and password |
| **Authorization** | What may you do? | Only an admin may open `/admin` |

## Which version?
The npm package is still called `next-auth`. I checked npm on 24 December 2026:

| Install command | You get | Status |
|---|---|---|
| `npm install next-auth` | 4.24.15 | Stable. The older style |
| `npm install next-auth@beta` | 5.0.0-beta.32 | Called **Auth.js**. Still a beta, but the Auth.js website teaches this one |

Both allow Next.js 16, and I ran both with it. This page uses **version 5**, because it fits the App Router best. The version 4 form is at the end.

Good to know: the Auth.js website says the project is now part of **Better Auth**, another login library. For a new, serious project, compare that one too. The ideas on this page stay the same.

## Step 1: install and make a secret

```bash
npm install next-auth@beta bcryptjs
npx auth secret     # writes a random AUTH_SECRET into .env.local
```

```bash
# .env.local
AUTH_SECRET=replace-this-with-your-own-long-random-text
# Needed when you run "next start" on your own computer or server:
AUTH_TRUST_HOST=true
```

`AUTH_SECRET` protects the cookie. Who knows it can log in as anyone. So keep it out of git, and never give it a `NEXT_PUBLIC_` name.

## Step 2: some users
Two invented users, only for learning. A real app reads them from a database.

```js
// src/lib/users.js
import "server-only";
import bcrypt from "bcryptjs";

// We store a hash, never the password. The demo passwords are demo-pass-1 and demo-pass-2
const users = [
  {
    id: "1", name: "Asha", email: "asha@example.com", role: "admin",
    passwordHash: "$2b$10$t8HEut/jmygRkeGyPwUetuTfrdsRh/B2w.abynlrVLdVTu9qRYFDO",
  },
  {
    id: "2", name: "Ravi", email: "ravi@example.com", role: "member",
    passwordHash: "$2b$10$e2NJrkQuN/GhkLFBbK99WumcRw4o.u8IOTf.uw1f1TzXn2zmqA1h6",
  },
];

export async function checkLogin(email, password) {
  if (typeof email !== "string" || typeof password !== "string") return null;
  const user = users.find((u) => u.email === email);
  if (!user) return null;
  if (!(await bcrypt.compare(password, user.passwordHash))) return null;
  return { id: user.id, name: user.name, email: user.email, role: user.role };
}
```

A **hash** is a one-way scramble. You can check a password against it, but you can't turn it back into the password. You make one with `await bcrypt.hash(password, 10)`.

## Step 3: the setup file

```js
// src/auth.js
import NextAuth from "next-auth";
import Credentials from "next-auth/providers/credentials";
import { checkLogin } from "@/lib/users";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    Credentials({
      credentials: { email: {}, password: { type: "password" } },
      // Return the user, or null when the login is wrong
      authorize: ({ email, password }) => checkLogin(email, password),
    }),
  ],
  pages: { signIn: "/login" },
  callbacks: {
    // Runs at login (with user) and on later reads (without user)
    jwt({ token, user }) {
      if (user) token.role = user.role;
      return token;
    },
    // Decides what auth() gives you
    session({ session, token }) {
      session.user.id = token.sub;
      session.user.role = token.role;
      return session;
    },
    // Used by proxy.js: true = let the visitor in
    authorized: ({ auth }) => Boolean(auth?.user),
  },
});
```

```js
// src/app/api/auth/[...nextauth]/route.js
import { handlers } from "@/auth";

export const { GET, POST } = handlers;
```

| You get | Use |
|---|---|
| `handlers` | The URLs under `/api/auth/...` |
| `auth()` | The session, or `null` |
| `signIn()`, `signOut()` | Log in and out, from server code |

## Step 4: the login page

```js
// src/app/login/page.js
import { Suspense } from "react";
import { redirect } from "next/navigation";
import { AuthError } from "next-auth";
import { signIn } from "@/auth";

async function login(formData) {
  "use server";
  try {
    await signIn("credentials", {
      email: formData.get("email"),
      password: formData.get("password"),
      redirectTo: "/dashboard",
    });
  } catch (err) {
    if (err instanceof AuthError) redirect("/login?error=1");
    throw err; // a successful login also "throws": it is the redirect
  }
}

async function ErrorText({ searchParams }) {
  const { error } = await searchParams;
  return error ? <p role="alert">Wrong email or password</p> : null;
}

export default function LoginPage({ searchParams }) {
  return (
    <main>
      <h1>Log in</h1>
      <Suspense>
        <ErrorText searchParams={searchParams} />
      </Suspense>
      <form action={login}>
        <label>Email <input name="email" type="email" required /></label>
        <label>Password <input name="password" type="password" required /></label>
        <button>Log in</button>
      </form>
    </main>
  );
}
```

Say "wrong email **or** password". If you say "this email does not exist", a stranger can find out who has an account.

## Step 5: a protected page

```js
// src/app/dashboard/page.js
import { Suspense } from "react";
import { redirect } from "next/navigation";
import { auth, signOut } from "@/auth";

async function Welcome() {
  const session = await auth();
  if (!session) redirect("/login");

  return (
    <>
      <p>Hello {session.user.name}, your role is {session.user.role}</p>
      {session.user.role === "admin" && <p>Admin tools</p>}
      <form
        action={async () => {
          "use server";
          await signOut({ redirectTo: "/login" });
        }}
      >
        <button>Log out</button>
      </form>
    </>
  );
}

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Suspense fallback={<p>Loading...</p>}>
        <Welcome />
      </Suspense>
    </main>
  );
}
```

`auth()` reads the cookie, so with Cache Components it must sit inside `<Suspense>`. Without it, the build stops with an error.

## Step 6: protect an API route and add the guard

```js
// src/app/api/orders/route.js
import { auth } from "@/auth";

export async function GET() {
  const session = await auth();
  if (!session) return Response.json({ error: "Please log in" }, { status: 401 });
  if (session.user.role !== "admin") {
    return Response.json({ error: "Admins only" }, { status: 403 });
  }
  return Response.json({ orders: [{ id: 1, total: 250 }] });
}
```

```js
// src/proxy.js
export { auth as proxy } from "@/auth";

export const config = { matcher: ["/dashboard/:path*"] };
```

The [proxy](../07-api-and-backend/04-middleware.md) only sends strangers to `/login` early. The checks in Step 5 and Step 6 are the real protection. Keep both.

## What I saw when I ran it
Built with `next build`, started with `next start`:

```bash
curl -i http://localhost:3000/api/orders
# HTTP/1.1 401 Unauthorized
# {"error":"Please log in"}
```

| Test | Result |
|---|---|
| Open `/dashboard` logged out | Sent to `/login?callbackUrl=...` |
| Log in with a wrong password | `/login?error=1`, "Wrong email or password" |
| Log in as Asha | `/dashboard`: "Hello Asha, your role is admin" |
| `/api/orders` as Asha | 200, with the orders |
| `/api/orders` as Ravi | 403, "Admins only" |

## Kinds of login (providers)

| Provider | The user... | You store passwords? |
|---|---|---|
| **OAuth** (Google, GitHub...) | Clicks "Sign in with GitHub" | No |
| **Email link** | Clicks a link in a mail | No, but you need a database and a mail service |
| **Credentials** | Types email and password | Yes, as a hash. You also build sign-up, reset and limits on wrong tries |

If you can choose, OAuth is less work and safer. It needs an account at that company, so this part is **not run here**:

```js no-run
// src/auth.js  (GitHub, not run: needs your own keys)
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [GitHub], // reads AUTH_GITHUB_ID and AUTH_GITHUB_SECRET by itself
});
```

1. On GitHub, create an "OAuth app".
2. Set its callback URL to `http://localhost:3000/api/auth/callback/github`.
3. Put the two values into `.env.local` as `AUTH_GITHUB_ID` and `AUTH_GITHUB_SECRET`.
4. In a Server Action, call `await signIn("github")`.

## Where is the session kept?
By default in an **encrypted cookie** (a JWT), with no database. With an *adapter* Auth.js keeps sessions in your database instead. The Credentials provider works only with the cookie way by default. The difference is explained in [JWT and Sessions](02-jwt-and-sessions.md).

## Older way: version 4
Most tutorials, and a plain `npm install next-auth`, use version 4. It also ran on Next.js 16.5.3 in my test:

```js no-run
// src/lib/auth.js  (version 4)
import CredentialsProvider from "next-auth/providers/credentials";
import { checkLogin } from "@/lib/users";

export const authOptions = {
  providers: [
    CredentialsProvider({
      name: "Email",
      credentials: { email: {}, password: { type: "password" } },
      authorize: ({ email, password }) => checkLogin(email, password),
    }),
  ],
};
```

```js no-run
// src/app/api/auth/[...nextauth]/route.js  (version 4)
import NextAuth from "next-auth";
import { authOptions } from "@/lib/auth";

const handler = NextAuth(authOptions);
export { handler as GET, handler as POST };
```

| | Version 4 | Version 5 |
|---|---|---|
| Get the session on the server | `await getServerSession(authOptions)` | `await auth()` |
| Setup | `authOptions` passed around | One `NextAuth({...})` in `src/auth.js` |
| Secret | `NEXTAUTH_SECRET` | `AUTH_SECRET` |
| Site address | `NEXTAUTH_URL` | Usually found by itself |

With Cache Components on, version 4 logged an error about a random value (`randomBytes`) on my page. Writing `await connection()` before `getServerSession(...)` fixed it.

Do not mix the versions: `auth()` does not exist in version 4.

## Common mistakes
- Following a version 5 tutorial after `npm install next-auth`. That installs version 4.
- Catching every error around `signIn`. The redirect after a good login is also thrown, so throw it again.
- `UntrustedHost` error with `next start`: set `AUTH_TRUST_HOST=true`, but only if your server or host sets the host name correctly.
- Hiding a button and calling it security. Check the role in the API route or Server Action too.
- Checking login only in a `layout.js`. A layout does not run again on every navigation.

## Quick practice
1. What does `auth()` return for a visitor who is not logged in?
2. Ravi (member) calls `/api/orders`. Which status, and why not 401?
3. Why store a hash and not the password?

<details><summary>Answers</summary>

1. `null`.
2. 403: we know who he is, but he is not allowed. 401 means "not logged in".
3. If the database leaks, the attacker does not get the real passwords.

</details>

**One line to remember:** set up once in `src/auth.js`, then ask `await auth()` next to the data you protect.

---
← [All sections](../README.md) | [Section overview](README.md) · [Quick view](notes.md) | [JWT and Sessions](02-jwt-and-sessions.md) →
