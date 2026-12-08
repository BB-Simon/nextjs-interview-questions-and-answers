# Question 24: How Do You Use TypeScript Effectively in a Next.js Project?

## Interview Question

How does Next.js support TypeScript? How do you type pages, layouts, route params, Server Actions, Route Handlers, and API responses, and how do you get end-to-end type safety?

## Answer

### 1. Short Answer

Next.js has **built-in TypeScript support**: `create-next-app` sets up `tsconfig.json`, Next.js generates `next-env.d.ts`, and its TypeScript plugin warns about invalid segment config and misuse of client/server APIs. Since **Next.js 15.5**, Next.js generates **route-aware helper types** (`PageProps`, `LayoutProps`, `RouteContext`) and supports **typed routes** (stable in Next.js 16 via `typedRoutes: true`), so `<Link href>` is type-checked. End-to-end safety comes from: **Zod schemas → inferred types**, **Server Actions imported directly** (shared function types), **DTO types** at the data-access boundary, and **validating all external input at runtime**, because TypeScript types disappear at runtime.

### 2. Detailed Explanation

#### Built-in support

- `next.config.ts` can be written in TypeScript (`NextConfig` type).
- The **TypeScript plugin** (enable "Use Workspace Version" in VS Code) flags invalid `export const dynamic` values, using client hooks in Server Components, etc.
- `next build` runs type checking and fails on errors (configurable but not recommended to disable).
- `next typegen` generates route types without running a build.

#### Typing route props (Next.js 15+)

`params` and `searchParams` are Promises:

```ts
// Manual typing
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<Record<string, string | string[] | undefined>>;
};
```

Generated global helpers (Next.js 15.5+):

```ts
export default async function Page(props: PageProps<'/blog/[slug]'>) {
  const { slug } = await props.params; // typed as string
}

export default function Layout(props: LayoutProps<'/dashboard'>) {
  return props.children; // also typed parallel route slots, e.g. props.analytics
}

export async function GET(_req: Request, ctx: RouteContext<'/api/users/[id]'>) {
  const { id } = await ctx.params;
}
```

#### Typed routes

```ts
// next.config.ts
const nextConfig: NextConfig = { typedRoutes: true };
```

```tsx
<Link href="/blog/hello">OK</Link>
<Link href="/blgo/hello">Type error: route does not exist</Link>
```

### 3. Why It Matters

- **Refactoring safety**: Renaming a route or changing a data shape surfaces errors at compile time.
- **Boundary clarity**: Typed DTOs make it obvious what data crosses from server to client.
- **Fewer runtime bugs**: Combined with runtime validation, TypeScript gives strong guarantees from DB to UI.

### 4. Practical Example — End-to-End Typed Feature

```ts
// lib/schemas/task.ts — single source of truth
import { z } from 'zod';

export const TaskSchema = z.object({
  id: z.string().uuid(),
  title: z.string().min(1).max(200),
  status: z.enum(['todo', 'in_progress', 'done']),
  dueDate: z.coerce.date().nullable(),
});
export type Task = z.infer<typeof TaskSchema>;

export const CreateTaskInput = TaskSchema.pick({ title: true, dueDate: true });
export type CreateTaskInput = z.infer<typeof CreateTaskInput>;

// Discriminated union for action results
export type ActionResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: string; fieldErrors?: Partial<Record<string, string[]>> };
```

```ts
// lib/dal/tasks.ts — DTO boundary
import 'server-only';
import { db } from '@/lib/db';
import type { Task } from '@/lib/schemas/task';

export async function listTasks(projectId: string): Promise<Task[]> {
  const rows = await db.task.findMany({
    where: { projectId },
    select: { id: true, title: true, status: true, dueDate: true }, // no internal columns
  });
  return rows; // shape matches Task; extra DB fields never leak
}
```

```ts
// app/projects/[projectId]/actions.ts
'use server';

import { CreateTaskInput, type ActionResult, type Task } from '@/lib/schemas/task';
import { createTask } from '@/lib/services/tasks';

export async function createTaskAction(projectId: string, input: CreateTaskInput): Promise<ActionResult<Task>> {
  const parsed = CreateTaskInput.safeParse(input); // runtime validation; types alone are not enough
  if (!parsed.success) {
    return { ok: false, error: 'Invalid input', fieldErrors: parsed.error.flatten().fieldErrors };
  }
  const task = await createTask(projectId, parsed.data);
  return { ok: true, data: task };
}
```

```tsx
// app/projects/[projectId]/page.tsx
import { listTasks } from '@/lib/dal/tasks';
import { TaskBoard } from './task-board';

export default async function ProjectPage(props: PageProps<'/projects/[projectId]'>) {
  const { projectId } = await props.params;
  const tasks = await listTasks(projectId);
  return <TaskBoard projectId={projectId} initialTasks={tasks} />;
}
```

```tsx
// app/projects/[projectId]/task-board.tsx
'use client';

import { useState, useTransition } from 'react';
import type { Task } from '@/lib/schemas/task';
import { createTaskAction } from './actions';

export function TaskBoard({ projectId, initialTasks }: { projectId: string; initialTasks: Task[] }) {
  const [tasks, setTasks] = useState(initialTasks);
  const [error, setError] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();

  function add(title: string) {
    startTransition(async () => {
      const result = await createTaskAction(projectId, { title, dueDate: null });
      if (result.ok) setTasks((t) => [...t, result.data]); // narrowed: data is Task
      else setError(result.error);                         // narrowed: error is string
    });
  }

  return (
    <div>
      <button disabled={isPending} onClick={() => add('New task')}>Add task</button>
      {error && <p role="alert">{error}</p>}
      <ul>{tasks.map((t) => <li key={t.id}>{t.title}: {t.status}</li>)}</ul>
    </div>
  );
}
```

### 5. Code Explanation

- **Zod schema + `z.infer`**: One definition gives both runtime validation and static types. `pick` derives the input type from the entity.
- **`ActionResult<T>` discriminated union**: Checking `result.ok` narrows the type. TypeScript knows `data` exists only when `ok` is `true`.
- **DAL return type `Promise<Task[]>`**: The explicit `select` ensures internal columns (e.g. `deletedAt`, `internalNotes`) aren't returned. The type documents the server→client contract.
- **`PageProps<'/projects/[projectId]'>`**: Generated type; `params.projectId` is typed as `string` and stays in sync with the folder name.
- **Client calls the action directly**: The import gives full type inference of arguments and return values, which is end-to-end type safety without code generation.
- **Runtime validation still required**: The action is a public endpoint; TypeScript types don't exist at runtime.

#### Visual: How types flow end to end

```mermaid
flowchart LR
    Schema["Zod schema: single source of truth"] -->|"z.infer"| Types["Static TS types: Task, CreateTaskInput"]
    Schema -->|"safeParse at runtime"| Action["Server Action: validates untrusted input"]
    Types --> DAL["DAL: Promise of Task array"]
    Types --> Action
    Routes["App folder structure"] -->|"next typegen / build"| PageProps["Generated PageProps and typed routes"]
    PageProps --> Page["Server Component page"]
    DAL --> Page
    Page -->|"typed serializable props"| Client["Client Component"]
    Client -->|"typed import of action"| Action
    Action -->|"ActionResult discriminated union"| Client
```

**Explanation:** The Zod schema produces both the compile-time types (via `z.infer`) and the runtime validation inside the Server Action. Next.js generates `PageProps` and route types from the folder structure. Types then flow from the DAL into the page, across the server/client boundary as serializable props, and back through the imported Server Action, whose discriminated-union result the client narrows safely.

### 6. Useful `tsconfig.json` settings

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "moduleResolution": "bundler",
    "paths": { "@/*": ["./src/*"] },
    "plugins": [{ "name": "next" }]
  }
}
```

- `strict`: Required for meaningful safety.
- `noUncheckedIndexedAccess`: `arr[0]` is typed `T | undefined`, which catches common bugs.
- `paths`: The `@/` alias.
- `plugins`: Enables the Next.js TypeScript plugin.

### 7. Best Practices

- Enable `strict` mode; avoid `any` (use `unknown` + validation).
- Infer types from schemas instead of duplicating interfaces.
- Type the **boundary** (DTOs) between server and client explicitly.
- Use generated route types and typed routes.
- Use `satisfies` for config objects (`export const metadata = {...} satisfies Metadata`).

### 8. Common Mistakes

- Typing `params` as a plain object (outdated since Next.js 15).
- Trusting TypeScript types for request bodies, form data, or webhook payloads without runtime validation.
- Returning ORM entities directly to Client Components (types may hide sensitive fields; serialization may fail on class instances).
- Setting `typescript.ignoreBuildErrors: true` in `next.config` to ship faster.
- Using `as` assertions to silence errors instead of fixing the types.

### 9. Interview Tip

Emphasize **"types at compile time, validation at runtime."** Mention Next.js 15.5+ generated `PageProps`/`RouteContext` and typed routes in Next.js 16. This shows you use modern tooling.

## Key Takeaways

- Next.js has built-in TypeScript support, a TS plugin, and generated route types.
- `params`/`searchParams` are Promises; use `PageProps<'/route'>` helpers.
- Combine Zod (runtime) and TypeScript (compile time) for end-to-end safety.
- Server Actions provide typed client→server calls without code generation.

## References

- [Next.js Docs: TypeScript](https://nextjs.org/docs/app/api-reference/config/typescript)
- [Next.js Docs: typedRoutes](https://nextjs.org/docs/app/api-reference/config/next-config-js/typedRoutes)
- [Next.js 15.5 release blog (typed routes, route types)](https://nextjs.org/blog/next-15-5)
- [Zod Documentation](https://zod.dev/)
