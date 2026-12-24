# Building and Managing API Routes
> Part of **API and Backend** (GeeksforGeeks Next.js tutorial, section 7). Notes are in my own words.

A real API does more than return JSON: it **checks the input, picks the right status code, and answers errors in one clear shape**.

> **The rule:** check first, do the work second, and always tell the client what happened with a status code.

This page builds one full small API for **tasks**. CRUD means **C**reate, **R**ead, **U**pdate, **D**elete. For the basics of `route.js`, read [API Routes](01-api-routes.md) first.

## The plan

| Action | Method and URL | Success | Can fail with |
|---|---|---|---|
| List tasks | `GET /api/tasks` | 200 | - |
| Add a task | `POST /api/tasks` | 201 | 400, 422 |
| Read one | `GET /api/tasks/1` | 200 | 404 |
| Change one | `PATCH /api/tasks/1` | 200 | 400, 404, 422 |
| Delete one | `DELETE /api/tasks/1` | 204 | 404 |

The URL is a **noun** (`tasks`). The method is the **verb**. So avoid URLs like `/api/deleteTask`.

```text
src/
  lib/
    tasks.js        the data (could be a database later)
    validate.js     checks the input
    api.js          error answers in one shape
  app/api/tasks/
    route.js        list, add
    [id]/route.js   read, change, delete
```

## Step 1: the data
To keep the example short, the tasks live in memory.

```js
// src/lib/tasks.js
// globalThis keeps one copy, even when files reload in development
const store = (globalThis.taskStore ??= {
  nextId: 3,
  tasks: [
    { id: 1, title: "Learn routing", done: true },
    { id: 2, title: "Build an API", done: false },
  ],
});

export function listTasks() {
  return store.tasks;
}

export function findTask(id) {
  return store.tasks.find((t) => t.id === id);
}

export function addTask({ title }) {
  const task = { id: store.nextId++, title, done: false };
  store.tasks.push(task);
  return task;
}

export function updateTask(id, changes) {
  const task = findTask(id);
  if (!task) return undefined;
  return Object.assign(task, changes);
}

export function removeTask(id) {
  const index = store.tasks.findIndex((t) => t.id === id);
  if (index === -1) return false;
  store.tasks.splice(index, 1);
  return true;
}
```

Memory is only for learning: the tasks are lost when the server restarts, and two servers would not share them. Next step: [Integrating MongoDB](07-integrate-mongodb.md).

## Step 2: check the input
**Never trust the body.** The client can send anything. This function returns the errors and **only the fields we allow**.

```js
// src/lib/validate.js
export function validateTask(body, { partial = false } = {}) {
  if (typeof body !== "object" || body === null || Array.isArray(body)) {
    return { errors: { body: "Send a JSON object" }, value: {} };
  }

  const errors = {};
  const value = {};

  if (body.title !== undefined) {
    if (typeof body.title !== "string" || body.title.trim().length < 3) {
      errors.title = "Title must be text with at least 3 letters";
    } else {
      value.title = body.title.trim();
    }
  } else if (!partial) {
    errors.title = "Title is required";
  }

  if (partial && body.done !== undefined) {
    if (typeof body.done !== "boolean") errors.done = "Done must be true or false";
    else value.done = body.done;
  }

  if (partial && Object.keys(value).length === 0 && Object.keys(errors).length === 0) {
    errors.body = "Send title or done";
  }

  return { errors, value };
}

export const hasErrors = (errors) => Object.keys(errors).length > 0;
```

`partial` is for `PATCH`, where the client sends only what changes. For bigger forms, a library such as Zod does the same job with less code.

## Step 3: one shape for errors

```js
// src/lib/api.js
export function apiError(status, message, details) {
  return Response.json({ error: { message, details } }, { status });
}

// Returns undefined when the body is not valid JSON
export async function readJson(request) {
  try {
    return await request.json();
  } catch {
    return undefined;
  }
}
```

Now the front end can always read `error.message`, whatever went wrong.

## Step 4: list and add

```js
// src/app/api/tasks/route.js
import { connection } from "next/server";
import { listTasks, addTask } from "@/lib/tasks";
import { validateTask, hasErrors } from "@/lib/validate";
import { apiError, readJson } from "@/lib/api";

export async function GET() {
  await connection(); // run on every request, not at build time
  return Response.json({ tasks: listTasks() });
}

export async function POST(request) {
  const body = await readJson(request);
  if (body === undefined) return apiError(400, "The body is not valid JSON");

  const { errors, value } = validateTask(body);
  if (hasErrors(errors)) return apiError(422, "Please check the fields", errors);

  const task = addTask(value);
  return Response.json(
    { task },
    { status: 201, headers: { Location: `/api/tasks/${task.id}` } }
  );
}
```

**Why `await connection()`?** It means "wait for a real request". This `GET` reads nothing from the request. In a file with **only** a `GET`, Next.js would build such an answer **once**, and new tasks would never show up. Here the `POST` in the same file already prevents that, but it is easy to move a function later, so say it clearly.

## Step 5: read, change, delete one

```js
// src/app/api/tasks/[id]/route.js
import { findTask, updateTask, removeTask } from "@/lib/tasks";
import { validateTask, hasErrors } from "@/lib/validate";
import { apiError, readJson } from "@/lib/api";

export async function GET(request, { params }) {
  const { id } = await params;
  const task = findTask(Number(id));
  if (!task) return apiError(404, "Task not found");
  return Response.json({ task });
}

export async function PATCH(request, { params }) {
  const { id } = await params;
  if (!findTask(Number(id))) return apiError(404, "Task not found");

  const body = await readJson(request);
  if (body === undefined) return apiError(400, "The body is not valid JSON");

  const { errors, value } = validateTask(body, { partial: true });
  if (hasErrors(errors)) return apiError(422, "Please check the fields", errors);

  return Response.json({ task: updateTask(Number(id), value) });
}

export async function DELETE(request, { params }) {
  const { id } = await params;
  if (!removeTask(Number(id))) return apiError(404, "Task not found");
  return new Response(null, { status: 204 });
}
```

`[id]` is explained in [Dynamic API Routes](03-dynamic-api-routes.md).

## Step 6: test every endpoint
Start the app and run these in order. The outputs are real.

```bash
# Add
curl -i -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" -d '{"title":"Write notes"}'
# HTTP/1.1 201 Created
# location: /api/tasks/3
# {"task":{"id":3,"title":"Write notes","done":false}}

# Title too short
curl -i -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" -d '{"title":"Hi"}'
# HTTP/1.1 422 Unprocessable Entity
# {"error":{"message":"Please check the fields","details":{"title":"Title must be text with at least 3 letters"}}}

# Broken JSON
curl -i -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" -d '{title'
# HTTP/1.1 400 Bad Request
# {"error":{"message":"The body is not valid JSON"}}

# Change
curl -X PATCH http://localhost:3000/api/tasks/3 \
  -H "Content-Type: application/json" -d '{"done":true}'
# {"task":{"id":3,"title":"Write notes","done":true}}

# Read one
curl http://localhost:3000/api/tasks/3
# {"task":{"id":3,"title":"Write notes","done":true}}

# Delete, then ask again
curl -i -X DELETE http://localhost:3000/api/tasks/3
# HTTP/1.1 204 No Content
curl -i http://localhost:3000/api/tasks/3
# HTTP/1.1 404 Not Found
# {"error":{"message":"Task not found"}}

# List
curl http://localhost:3000/api/tasks
# {"tasks":[{"id":1,"title":"Learn routing","done":true},{"id":2,"title":"Build an API","done":false}]}
```

## Which status code?

| Code | Meaning | Use it when |
|---|---|---|
| 200 | OK | Read or change worked |
| 201 | Created | A new thing was made |
| 204 | No Content | Worked, nothing to send back |
| 400 | Bad Request | The request can't be read, such as broken JSON |
| 401 | Unauthorized | Not logged in |
| 403 | Forbidden | Logged in, but not allowed |
| 404 | Not Found | No such item |
| 405 | Method Not Allowed | Next.js sends it for you |
| 409 | Conflict | Already exists, such as a used email |
| 422 | Unprocessable | JSON is fine, but the values are wrong |
| 429 | Too Many Requests | The client calls too often |
| 500 | Server Error | A bug or a dead database, not the client's fault |

Some teams use 400 for wrong values too. Both are fine; pick one and keep it everywhere.

## Unexpected errors
If a handler throws and nothing catches it, Next.js sends **500 with an empty body**. Catch it yourself to log the detail and send a safe message:

```js
// src/app/api/report/route.js
import { connection } from "next/server";
import { apiError } from "@/lib/api";

async function buildReport() {
  throw new Error("db password wrong for user admin"); // pretend failure
}

export async function GET() {
  await connection();
  try {
    return Response.json(await buildReport());
  } catch (err) {
    console.error("report failed:", err); // full detail, only in the server log
    return apiError(500, "Could not build the report");
  }
}
```

```bash
curl -i http://localhost:3000/api/report
# HTTP/1.1 500 Internal Server Error
# {"error":{"message":"Could not build the report"}}
```

Never send `err.message` to the client. Here it would leak a user name.

## Keeping a growing API tidy
- Keep `route.js` thin: read, check, call a function, answer. Put the real work in `src/lib`.
- Return only the fields the client needs, never a whole user record with its password hash.
- Limit lists: `/api/tasks?page=2&limit=20`, with a maximum limit.
- If other people use the API, put a version in the path (`/api/v1/tasks`) so you can change it later without breaking them.
- Check the user inside **each** handler that needs a login. See [JWT and Sessions](../08-authentication-and-security/02-jwt-and-sessions.md).

## Common mistakes
- Answering `200` with `{ error: ... }`. Then `res.ok` is true and the client thinks it worked.
- Saving the whole body: `addTask(body)`. A client could set `done`, `role` or `price` that way.
- Sending a body with 204. Use `new Response(null, { status: 204 })`.
- Forgetting that `id` from the URL is a string, so `t.id === id` is never true.
- Reading changing data in a `GET`-only file without `connection()`. The answer stays frozen from the build.

## Quick practice
1. A client sends `{"title": 5}`. Which status code fits, and why not 400?
2. Why does `POST` answer with a `Location` header?
3. What does `PATCH /api/tasks/99` return if task 99 does not exist?

<details><summary>Answers</summary>

1. 422: the JSON can be read, but the value is wrong. 400 is for a body that can't be read at all.
2. It tells the client the URL of the new task.
3. 404 with `{"error":{"message":"Task not found"}}`.

</details>

**One line to remember:** check the input, do the work, answer with the right status code.

---
← [API Routes](01-api-routes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dynamic API Routes](03-dynamic-api-routes.md) →
