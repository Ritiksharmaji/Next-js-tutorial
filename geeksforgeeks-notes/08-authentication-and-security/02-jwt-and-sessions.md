# JWT and Sessions
> Part of **Authentication and Security** (GeeksforGeeks Next.js tutorial, section 8). Notes are in my own words.

A **session** is how the server remembers who you are after you log in. HTTP itself forgets you after every request.

> **The rule:** after login, give the browser a cookie it can't change or read with JavaScript, and check that cookie on the server **every time**.

There are two ways to do it:

| | What is in the cookie | Where the user data is |
|---|---|---|
| **JWT** (stateless) | A signed ticket: "user 1, admin, valid for 1 hour" | In the cookie itself |
| **Server session** (stateful) | A long random number that means nothing | In your database |

Picture a festival. A JWT is a **wristband** with your details printed on it: the guard only looks at it. A server session is a **cloakroom number**: the guard must look it up in his book.

## What is a JWT?
**JWT** means JSON Web Token. It is one text with three parts, joined by dots:

```text
eyJhbGciOiJIUzI1NiJ9 . eyJ1c2VySWQiOiIxIi... . 5Yk3v...
      header                  payload            signature
```

| Part | Holds |
|---|---|
| Header | Which signing method, here `HS256` |
| Payload | The data: user id, role, end time |
| Signature | Proof, made from the first two parts and your secret |

**Signed is not hidden.** Anyone can decode the payload and read it. They just can't change it, because then the signature no longer fits. So never put a password or private data inside.

## Build it: a signed cookie with `jose`

```bash
npm install jose
openssl rand -base64 32     # prints a random secret for .env.local
```

```bash
# .env.local
SESSION_SECRET=replace-this-with-your-own-long-random-text
```

```js
// src/lib/session.js
import "server-only";
import { cookies } from "next/headers";
import { SignJWT, jwtVerify } from "jose";

const ONE_HOUR = 60 * 60; // seconds

function getKey() {
  const secret = process.env.SESSION_SECRET;
  if (!secret) throw new Error("SESSION_SECRET is missing");
  return new TextEncoder().encode(secret);
}

export async function createSession({ userId, role }) {
  const token = await new SignJWT({ userId, role })
    .setProtectedHeader({ alg: "HS256" })
    .setIssuedAt()
    .setExpirationTime("1h")
    .sign(getKey());

  (await cookies()).set("session", token, {
    httpOnly: true, // JavaScript in the browser can't read it
    secure: process.env.NODE_ENV === "production", // only over HTTPS
    sameSite: "lax", // not sent with form posts from other sites
    path: "/",
    maxAge: ONE_HOUR,
  });
}

export async function readSession() {
  const token = (await cookies()).get("session")?.value;
  if (!token) return null;
  try {
    const { payload } = await jwtVerify(token, getKey(), { algorithms: ["HS256"] });
    return { userId: payload.userId, role: payload.role };
  } catch {
    return null; // changed, expired or signed with another secret
  }
}

export async function deleteSession() {
  (await cookies()).delete("session");
}
```

Three small routes use it. The user check is simplified. Real apps compare a password **hash**, as in [User Authentication with Auth.js](01-user-authentication-with-authjs.md).

```js
// src/app/api/login/route.js
import { createSession } from "@/lib/session";

export async function POST(request) {
  const { email, password } = await request.json();
  // Demo only: one invented user
  if (email !== "asha@example.com" || password !== "demo-pass-1") {
    return Response.json({ error: "Wrong email or password" }, { status: 401 });
  }
  await createSession({ userId: "1", role: "admin" });
  return Response.json({ ok: true });
}
```

```js
// src/app/api/me/route.js
import { readSession } from "@/lib/session";

export async function GET() {
  const session = await readSession();
  if (!session) return Response.json({ error: "Please log in" }, { status: 401 });
  return Response.json(session);
}
```

```js
// src/app/api/logout/route.js
import { deleteSession } from "@/lib/session";

export async function POST() {
  await deleteSession();
  return Response.json({ ok: true });
}
```

## Try it
`-c` saves cookies in a file, `-b` sends them.

```bash
curl -i -c cookies.txt -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"asha@example.com","password":"demo-pass-1"}'
# HTTP/1.1 200 OK
# set-cookie: session=eyJhbGciOiJIUzI1NiJ9.eyJ1c2Vy...; Path=/; Max-Age=3600; Secure; HttpOnly; SameSite=lax
# {"ok":true}

curl -b cookies.txt http://localhost:3000/api/me
# {"userId":"1","role":"admin"}

curl -i http://localhost:3000/api/me
# HTTP/1.1 401 Unauthorized
# {"error":"Please log in"}
```

Two more tests with the token:

| Test | Result |
|---|---|
| Decode the middle part, without the secret | Readable: `{"userId":"1","role":"admin","iat":1798109570,"exp":1798113170}` |
| Change `role` in the payload, keep the old signature | 401, "Please log in" |

`iat` is the time it was issued and `exp` the time it ends, both in seconds.

## Build it: a server session
Now the cookie holds only a random id. The data stays on the server. A `Map` plays the database here.

```js
// src/lib/server-session.js
import "server-only";
import { randomBytes } from "node:crypto";
import { cookies } from "next/headers";

const store = (globalThis.sessionStore ??= new Map()); // use a database table in real life

export async function startSession(userId) {
  const id = randomBytes(32).toString("hex"); // impossible to guess
  store.set(id, { userId, expires: Date.now() + 60 * 60 * 1000 });
  (await cookies()).set("sid", id, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60,
  });
}

export async function findSession() {
  const id = (await cookies()).get("sid")?.value;
  const session = id && store.get(id);
  if (!session || session.expires < Date.now()) return null;
  return { userId: session.userId };
}

export async function endSession() {
  const jar = await cookies();
  store.delete(jar.get("sid")?.value); // really gone, also for a stolen copy
  jar.delete("sid");
}
```

```js
// src/app/api/v2/session/route.js
import { startSession, findSession, endSession } from "@/lib/server-session";

export async function POST() {
  await startSession("1"); // after checking the password, as above
  return Response.json({ ok: true });
}

export async function GET() {
  const session = await findSession();
  return Response.json(session ?? { error: "Please log in" }, { status: session ? 200 : 401 });
}

export async function DELETE() {
  await endSession();
  return Response.json({ ok: true });
}
```

I logged in, kept a copy of the cookie, logged out, and sent the copy again:

| After logout, the old copy... | Answer |
|---|---|
| JWT cookie | **200**: still works until it expires |
| Server session cookie | **401**: the id is no longer in the store |

## Which one?

| Question | JWT | Server session |
|---|---|---|
| Needs a database read per request? | No | Yes |
| Log out **now**, on all devices? | Hard | Easy: delete the rows |
| Role changed: seen at once? | No, only in the next token | Yes |
| Cookie size | Bigger, grows with the data | Small |
| Good for | Small apps, short sessions, quick checks | Banks, admin panels, "log out everywhere" |

With a JWT, keep the lifetime **short** (minutes or hours), so a stolen one soon stops working.

## Use it in a page

```js
// src/app/profile/page.js
import { Suspense } from "react";
import { redirect } from "next/navigation";
import { readSession } from "@/lib/session";

async function Profile() {
  const session = await readSession();
  if (!session) redirect("/");
  return <p>User {session.userId}, role {session.role}</p>;
}

export default function ProfilePage() {
  return (
    <main>
      <h1>Profile</h1>
      <Suspense fallback={<p>Loading...</p>}>
        <Profile />
      </Suspense>
    </main>
  );
}
```

`readSession()` reads a cookie, so it needs `<Suspense>` around it (Cache Components). Do the check in **every** page, Server Action and route that shows private data.

You can **read** cookies in a Server Component, but **set** them only in a Server Action or route handler.

## The cookie options

| Option | Stops this |
|---|---|
| `httpOnly` | A bad script on your page stealing the cookie |
| `secure` | Someone on the same Wi-Fi reading it over plain HTTP |
| `sameSite: "lax"` | Another site sending a form in your user's name (CSRF) |
| `maxAge` | A forgotten login that stays open forever |

## Older way
- Many React tutorials keep the JWT in `localStorage`. Any script on the page can read it there. Use an `httpOnly` cookie.
- Many tutorials use the `jsonwebtoken` package. It did not work in Middleware on the old Edge runtime, so `jose` became common. `jose` works everywhere.
- Before Next.js 15, `cookies()` had no `await`. Now it is `await cookies()`.

## Common mistakes
- Only **decoding** the token (`decodeJwt`) and trusting it. Use `jwtVerify`, which checks the signature.
- Putting an email, phone number or password in the payload. Everybody who has the cookie can read it.
- A short secret such as `secret123`. It can be guessed. Use 32 random bytes.
- Thinking that logout deletes a JWT everywhere. It only removes the cookie from this browser.
- Setting a cookie while a Server Component renders. That throws an error.

## Quick practice
1. A user changes `"role":"member"` to `"role":"admin"` inside the JWT. What happens?
2. You must be able to block a user at once. Which way fits better?
3. Is a signed JWT secret?

<details><summary>Answers</summary>

1. The signature does not fit any more, `jwtVerify` fails, and `readSession` returns `null`.
2. A server session: delete it and the next request gets 401.
3. No. Anyone can read it. It only can't be changed without being noticed.

</details>

**One line to remember:** a JWT carries the data and is checked by its signature; a server session carries only an id and is checked in the store.

---
← [User Authentication with Auth.js (NextAuth)](01-user-authentication-with-authjs.md) | [Section overview](README.md) · [Quick view](notes.md) | [Environment Variables](03-environment-variables.md) →
