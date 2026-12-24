# Deploying a Next.js App
> Part of **Configuration, Testing and Deployment** (GeeksforGeeks Next.js tutorial, section 10). Notes are in my own words.

**Deploying** means putting the built app on a computer that is always on, so other people can open it.

> **The rule:** `next build` once, then run the **result** with `next start`. Never run `next dev` for real users.

```
your code ──► npm run build ──► .next folder ──► npm run start ──► users
```

## Try it on your own computer first
```json no-run
// package.json (only this part)
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

```bash
npm run build
npm run start -- -p 4106
```

If the build fails here, it also fails on the server. If a page is broken only after the build, you find it now.

## Four ways to deploy

| Way | All Next.js features? | You take care of | Good for |
|---|---|---|---|
| **Platform** (Vercel and others) | On Vercel yes; others differ | Almost nothing | Most people, first project |
| **Node.js server** (`next start`) | **Yes** | Server, HTTPS, updates | Your own VPS (a rented Linux server) |
| **Docker** | **Yes** | The image and where it runs | Teams, AWS ECS, Kubernetes |
| **Static export** | **No** | Only file hosting | Sites with no server work |

Static export has its own page: [Static HTML Export](12-static-html-export.md).

## 1. Vercel (not run here)
Vercel is the company behind Next.js.

1. Push your project to GitHub.
2. On vercel.com, choose **Add New → Project** and select the repository.
3. Add your environment variables.
4. Press **Deploy**.

After this, each push to the main branch updates the site, and each other branch gets its own test address.

**Other platforms** (Netlify, Cloudflare, AWS Amplify, Firebase App Hosting, Render, Railway and more) also run Next.js. Support is not the same everywhere, so check their page for the features you use: streaming, `proxy.js`, image optimization, caching.

## 2. A Node.js server
On the server (Node.js 20.9 or newer):

```bash
git clone <your-repo> my-app && cd my-app
npm ci              # exact versions from package-lock.json
npm run build
npm run start       # listens on port 3000
```

Two more things are needed:

| Need | Why | Common choice |
|---|---|---|
| A **process manager** | Starts the app again after a crash or restart | systemd, PM2 |
| A **reverse proxy** | Takes HTTPS on port 443 and passes requests to port 3000 | nginx, Caddy |

A small nginx part (not run here). `proxy_buffering off` lets **streaming** work, so Suspense parts arrive one by one:

```nginx
location / {
  proxy_pass http://127.0.0.1:3000;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_buffering off;
}
```

## 3. Standalone output and Docker
Normally the server needs the whole `node_modules` folder. `output: "standalone"` copies **only the files that are used**.

```js
// next.config.mjs
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  output: "standalone",
};

export default nextConfig;
```

A small route to check that the app is alive and which settings it uses:

```js
// src/app/api/health/route.js
import { connection } from "next/server";

export async function GET() {
  await connection(); // run for each request, not at build time
  return Response.json({ ok: true, stage: process.env.APP_STAGE ?? "not set" });
}
```

Build, copy two folders, start:

```bash
npm run build
cp -r public .next/standalone/
cp -r .next/static .next/standalone/.next/
APP_STAGE=production PORT=4106 HOSTNAME=127.0.0.1 node .next/standalone/server.js
```

What I got:

| Check | Result |
|---|---|
| Size | `node_modules` 639 MB (mine also has test tools), `.next/standalone` **46 MB** |
| `/api/health` | `{"ok":true,"stage":"production"}` |
| CSS and `/next.svg` **after** the two `cp` lines | 200 |
| The same files **without** the `cp` lines | **404**: the page has no styles |

The `public` and `static` folders are not copied for you, because big sites serve them from a CDN (servers near the user).

**Dockerfile** (not run here; it uses the same steps):

```dockerfile
FROM node:24-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24-slim
WORKDIR /app
ENV NODE_ENV=production PORT=3000 HOSTNAME=0.0.0.0
COPY --from=build --chown=node:node /app/public ./public
COPY --from=build --chown=node:node /app/.next/standalone ./
COPY --from=build --chown=node:node /app/.next/static ./.next/static
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

- The first part builds. The second part keeps only the result, so the image is small.
- `HOSTNAME=0.0.0.0` lets requests from outside the container in.
- `NEXT_PUBLIC_` values must be known in the **build** part. Pass them as build arguments (`ARG`).
- Add a `.dockerignore` with `node_modules`, `.next`, `.git` and `.env*`.

```bash
docker build -t my-app .
docker run -p 3000:3000 -e APP_STAGE=production my-app
```

## Environment variables: build time or run time?

| Variable | Read when | To change it |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | **Build**: the value is written into the browser code | Build again |
| `DATABASE_URL`, read during a request | **Run**: from the server | Restart with the new value |
| Any variable used in a prerendered page | **Build** | Build again |

- Never commit `.env.local`. Give the values on the server or in the platform settings.
- Standalone copies `.env` and `.env.production` into the output, but **not** `.env.local`. So keep secrets out of `.env`.

More in [Environment Variables](../08-authentication-and-security/03-environment-variables.md).

## More than one server

| Problem | Setting |
|---|---|
| Each server has its own cache | A shared cache: `cacheHandlers` in the config |
| "Failed to find Server Action", because each build makes its own key | The same `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` for each build |
| Old browser tabs ask for files of an old build | `deploymentId` in the config |

With one server you do not need these.

## Checklist before you deploy
- [ ] `npm run lint`, the tests and `npm run build` pass
- [ ] Environment variables are set on the server
- [ ] The site uses HTTPS
- [ ] `/api/health` answers
- [ ] You know how to go back to the last version

## Older way
- `next export` was a command. It is removed: use `output: "export"`.
- `target: "serverless"` in the config is gone. Use `output: "standalone"`.

## Common mistakes
- Running `next dev` on the server. It is slow and shows error details.
- Forgetting to copy `.next/static` and `public` for standalone.
- Changing a `NEXT_PUBLIC_` value and only restarting.
- `localhost` in a public URL setting. For your users, `localhost` is **their** computer.

## Quick practice
1. Which two commands run a Next.js app for real users?
2. Your standalone site has no styles. Why?
3. You changed `NEXT_PUBLIC_API_URL` on the server, but the browser uses the old one. What now?

<details><summary>Answers</summary>

1. `next build`, then `next start`.
2. `.next/static` was not copied into `.next/standalone/.next/`.
3. Build again. The value was written into the browser code at build time.

</details>

**One line to remember:** build once, run the result, and give secrets when the server starts.

---
← [Testing with Playwright](10-playwright-testing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Static HTML Export](12-static-html-export.md) →
