# Question 5: What Are Server Actions, and What Does `'use server'` Do?

## Interview Question

What are Server Actions? What does the `'use server'` directive do, how are Server Actions invoked from forms and Client Components, and what problems do they solve?

## Answer

### 1. Short Answer

**Server Actions** (React calls them **Server Functions**) are **async functions that run on the server but can be called from the client**, either as a `<form action={...}>` or as a regular function call in a Client Component. The **`'use server'`** directive marks them: Next.js generates a unique **action ID**, creates a server endpoint for it, and replaces the function on the client with a **reference** that sends a `POST` request to that endpoint. They remove the need to hand-write API routes, `fetch` calls, and JSON plumbing for **mutations**, and they integrate with caching (`revalidatePath`, `updateTag`) and navigation (`redirect`).

### 2. Detailed Explanation

#### Two ways to declare them

1. **Module level**: `'use server'` at the top of a file. Every exported async function becomes a Server Action. This is the recommended approach, and these actions can be imported into Client Components.
2. **Inline**: `'use server'` as the first line inside an async function defined in a **Server Component**. The function can close over server values (these are encrypted when sent to the client).

#### How they're invoked

| Invocation | Example | Progressive enhancement |
|---|---|---|
| Form `action` | `<form action={createPost}>` | **Yes**, works before JS loads (in Server Components) |
| `formAction` on a button | `<button formAction={deletePost}>` | Yes |
| Event handler / `startTransition` | `onClick={() => startTransition(() => like(id))}` | No, needs JS |
| `useActionState` | `const [state, action, pending] = useActionState(createPost, init)` | Yes (with form) |

#### Important characteristics

- They are **public HTTP endpoints**: anyone can call them with crafted requests. **Always authenticate, authorize, and validate input inside every action.**
- Arguments and return values must be **serializable**.
- They're invoked with `POST`, so they're meant for **mutations**, not for data fetching during render.
- Calls from the client are **queued and executed sequentially** per client, which makes them a poor fit for parallel reads.
- Next.js uses the action's response to send updated UI: after `revalidatePath`/`updateTag`/`refresh()`, the new RSC Payload comes back **in the same round trip**.
- Built-in protections: POST-only, **Origin vs Host header check** (CSRF mitigation), **encrypted closure variables**, **non-deterministic action IDs**, and **dead-code elimination** of unused actions. The body size limit defaults to 1 MB (configurable with `serverActions.bodySizeLimit`).

### 3. What Problems Do They Solve?

Before Server Actions, a simple "create post" needed:

1. A Route Handler or API route (`POST /api/posts`).
2. A client-side `fetch` with JSON serialization.
3. Manual loading and error state.
4. Manual cache invalidation and UI refresh.
5. Types kept in sync between client and server by hand.

With Server Actions, that is one typed function, called directly, that works even before JavaScript loads.

### 4. How Does It Work? — Architecture

```mermaid
sequenceDiagram
    participant U as User
    participant F as Form or Client Component
    participant N as Next.js Server
    participant A as Server Action createPost
    participant DB as Database
    participant C as Cache

    U->>F: Submit form
    F->>N: POST current URL with Next-Action ID header and FormData
    N->>N: Verify Origin matches Host, look up action by ID
    N->>A: Invoke createPost with FormData
    A->>A: Authenticate, authorize, validate with Zod
    A->>DB: INSERT post
    DB-->>A: OK
    A->>C: revalidatePath or updateTag
    A-->>N: Return value or redirect
    N-->>F: Action result + updated RSC Payload in one response
    F->>U: UI updates without a full reload
```

**Explanation:** The browser never sees the function body; it only knows the action ID. Submitting sends a `POST` with a `Next-Action` header. The server validates the request's origin, runs the function, updates data and caches, and returns both the result and the re-rendered UI in a single round trip.

### 5. Practical Example

```ts
// app/posts/actions.ts
'use server';

import { z } from 'zod';
import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';
import { db } from '@/lib/db';
import { verifySession } from '@/lib/auth/dal';

const PostSchema = z.object({
  title: z.string().trim().min(3, 'Title must be at least 3 characters').max(120),
  body: z.string().trim().min(10, 'Body must be at least 10 characters'),
});

export type CreatePostState = {
  errors?: { title?: string[]; body?: string[] };
  message?: string;
};

export async function createPost(
  _prevState: CreatePostState,
  formData: FormData,
): Promise<CreatePostState> {
  // 1. Authenticate — actions are public endpoints
  const session = await verifySession();
  if (!session) return { message: 'You must be signed in.' };

  // 2. Validate untrusted input
  const parsed = PostSchema.safeParse({
    title: formData.get('title'),
    body: formData.get('body'),
  });
  if (!parsed.success) {
    return { errors: parsed.error.flatten().fieldErrors };
  }

  // 3. Mutate
  let postId: string;
  try {
    const post = await db.post.create({
      data: { ...parsed.data, authorId: session.userId },
      select: { id: true },
    });
    postId = post.id;
  } catch {
    return { message: 'Database error: could not create post.' };
  }

  // 4. Invalidate cached pages that show posts
  revalidatePath('/posts');

  // 5. Navigate (outside try/catch, because redirect throws)
  redirect(`/posts/${postId}`);
}
```

```tsx
// app/posts/new/post-form.tsx
'use client';

import { useActionState } from 'react';
import { createPost, type CreatePostState } from '../actions';

const initialState: CreatePostState = {};

export function PostForm() {
  const [state, formAction, isPending] = useActionState(createPost, initialState);

  return (
    <form action={formAction} noValidate>
      <label htmlFor="title">Title</label>
      <input id="title" name="title" aria-describedby="title-error" required />
      <p id="title-error" role="alert">{state.errors?.title?.[0]}</p>

      <label htmlFor="body">Body</label>
      <textarea id="body" name="body" aria-describedby="body-error" required />
      <p id="body-error" role="alert">{state.errors?.body?.[0]}</p>

      {state.message && <p role="alert">{state.message}</p>}

      <button type="submit" disabled={isPending}>
        {isPending ? 'Publishing…' : 'Publish'}
      </button>
    </form>
  );
}
```

Calling an action from an event handler:

```tsx
'use client';

import { useTransition } from 'react';
import { toggleLike } from '../actions';

export function LikeButton({ postId, liked }: { postId: string; liked: boolean }) {
  const [isPending, startTransition] = useTransition();
  return (
    <button
      aria-pressed={liked}
      disabled={isPending}
      onClick={() => startTransition(() => toggleLike(postId))}
    >
      {liked ? 'Unlike' : 'Like'}
    </button>
  );
}
```

### 6. Code Explanation

- **`'use server'` at the top of `actions.ts`**: All exports become Server Actions. The client bundle gets only references (IDs), never the DB code.
- **Signature `(prevState, formData)`**: Required by `useActionState`. The previous state is passed first and the `FormData` second.
- **`verifySession()`**: Authentication **inside** the action. Never rely on the page being protected, because the action endpoint can be called directly.
- **`safeParse`**: Validates `FormData` (values are `string | File | null`). Errors are returned as **data**, not thrown, so the form can display them.
- **`try/catch` only around the DB call**: Expected failures return a message. `redirect()` is placed **after** the try/catch because it works by throwing a special error.
- **`revalidatePath('/posts')`**: Marks the posts list as stale. Because this happens inside an action, the updated UI can be included in the response.
- **`useActionState`**: Returns `[state, formAction, isPending]`. It manages the state returned by the action and the pending flag. If used in a Server Component form, it works without JS (progressive enhancement).
- **`startTransition`**: When calling an action outside a form, wrap it in a transition so React tracks the pending state and applies the UI update.

### 7. Best Practices

- Put actions in dedicated `actions.ts` files with `'use server'`.
- **Authenticate + authorize + validate** in every action. Treat it exactly like a public API endpoint.
- Return **typed result objects** for expected errors; throw only for unexpected ones.
- Use `updateTag` (Next.js 16, actions only) when the user must immediately see their own write, and `revalidateTag(tag, 'max')`/`revalidatePath` for stale-while-revalidate.
- Return minimal data; don't leak internal errors or stack traces.

### 8. Common Mistakes

- Using Server Actions to **fetch data** for rendering. Use Server Components; actions are POST, sequential, and uncached.
- Skipping auth because "the button is only visible to admins."
- Calling `redirect()` inside `try/catch`, which swallows the redirect.
- Passing large objects or class instances as arguments.
- Using inline actions that close over sensitive data. Closures are encrypted, but it's better to pass IDs and look things up again on the server.

### 9. Interview Tip

Define them as **"type-safe RPC for mutations, implemented as POST endpoints."** Then stress the security point: **every Server Action is a public endpoint**. Also mention progressive enhancement with forms, which is a unique advantage.

## Key Takeaways

- `'use server'` turns async functions into server endpoints callable from the client by ID.
- Server Actions are designed for mutations and integrate with revalidation and redirects.
- Forms with actions work before JavaScript loads (progressive enhancement).
- Always authenticate, authorize, and validate inside each action.

## References

- [Next.js Docs: Updating Data (Server Functions)](https://nextjs.org/docs/app/getting-started/updating-data)
- [React: 'use server'](https://react.dev/reference/rsc/use-server)
- [React: useActionState](https://react.dev/reference/react/useActionState)
- [Next.js Blog: How to Think About Security in Next.js](https://nextjs.org/blog/security-nextjs-server-components-actions)
