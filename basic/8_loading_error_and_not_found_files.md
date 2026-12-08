# Question 8: What Are `loading.tsx`, `error.tsx`, and `not-found.tsx`?

## Interview Question

Explain the purpose of `loading.tsx`, `error.tsx`, `global-error.tsx`, and `not-found.tsx` in the App Router. How do they work internally?

## Answer

### 1. Short Answer

These are **special files** that let you define UI states per route segment without writing boilerplate:

- **`loading.tsx`** – Instant loading UI shown while a segment's content is loading. Next.js wraps the segment in a React **`<Suspense>`** boundary using this file as the fallback.
- **`error.tsx`** – Fallback UI for unexpected runtime errors in a segment. Next.js wraps the segment in a React **Error Boundary**. Must be a Client Component.
- **`global-error.tsx`** – Catches errors in the **root layout** itself. It replaces the root layout, so it must render its own `<html>` and `<body>`.
- **`not-found.tsx`** – UI rendered when `notFound()` is called or (at the root level) when no route matches. Returns HTTP 404.

### 2. Detailed Explanation

#### `loading.tsx`

- Shown immediately when navigating to the segment, while the server renders the page.
- It is **prefetched** along with links, so even on slow networks the loading state appears instantly.
- Shared layouts stay interactive while the page loads.
- During the initial load it is part of the streamed HTML. The page content streams in to replace it.

#### `error.tsx`

- Catches errors thrown while rendering the segment's page and its nested children (but **not** errors in the layout of the *same* segment, because the boundary sits *inside* that layout).
- Receives `error` (an `Error` with an optional `digest`) and `reset` (a function to retry rendering).
- In production, errors from Server Components are sanitized: the message is replaced with a generic one, and a `digest` hash lets you match it with server logs. This prevents leaking secrets.

#### `not-found.tsx`

- Rendered when you call `notFound()` from `next/navigation` in a page, layout, or `generateMetadata`.
- `app/not-found.tsx` also handles every unmatched URL in the app.
- Sends a 404 status for non-streamed responses. If streaming has started, Next.js adds `<meta name="robots" content="noindex">` instead, because the status code has already been sent.

> Newer additions: `forbidden.tsx` and `unauthorized.tsx` (with the `forbidden()` and `unauthorized()` functions) render 403/401 UIs. They are **experimental** and require `experimental.authInterrupts` in `next.config`.

### 3. Why Do We Need Them?

Every real page has three extra states beyond "success": loading, failed, and missing. Without conventions, each page reimplements spinners, try/catch, and 404 logic. These files:

- Standardize UX across the app.
- Use React's built-in primitives (Suspense, Error Boundaries) correctly by default.
- Enable **streaming**: the shell of the page is shown immediately.
- Isolate failures: a broken widget doesn't take down the whole app.

### 4. How Does It Work?

For a segment folder containing all of them, Next.js composes:

```tsx
<Layout>
  <ErrorBoundary fallback={<Error />}>
    <Suspense fallback={<Loading />}>
      <ErrorBoundary fallback={<NotFound />}>   {/* catches notFound() */}
        <Page />
      </ErrorBoundary>
    </Suspense>
  </ErrorBoundary>
</Layout>
```

Because the error boundary sits **below** the layout, an error in `dashboard/layout.tsx` is handled by the **parent** segment's `error.tsx`.

### 5. Practical Example

```tsx
// app/orders/loading.tsx
export default function OrdersLoading() {
  return (
    <div role="status" aria-live="polite" className="space-y-3">
      <span className="sr-only">Loading orders…</span>
      {Array.from({ length: 5 }).map((_, i) => (
        <div key={i} className="h-12 animate-pulse rounded bg-gray-200" />
      ))}
    </div>
  );
}
```

```tsx
// app/orders/error.tsx
'use client';

import { useEffect } from 'react';

export default function OrdersError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // Send to your error tracking service (e.g. Sentry)
    console.error(error);
  }, [error]);

  return (
    <div role="alert">
      <h2>We couldn&apos;t load your orders.</h2>
      <p>Reference: {error.digest}</p>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

```tsx
// app/orders/[id]/page.tsx
import { notFound } from 'next/navigation';
import { getOrder } from '@/lib/orders';

export default async function OrderPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const order = await getOrder(id); // may throw → error.tsx
  if (!order) notFound();           // → not-found.tsx
  return <h1>Order #{order.number}</h1>;
}
```

```tsx
// app/orders/[id]/not-found.tsx
import Link from 'next/link';

export default function OrderNotFound() {
  return (
    <div>
      <h2>Order not found</h2>
      <Link href="/orders">Back to all orders</Link>
    </div>
  );
}
```

```tsx
// app/global-error.tsx
'use client';

export default function GlobalError({ reset }: { error: Error; reset: () => void }) {
  return (
    <html lang="en">
      <body>
        <h1>Something went wrong</h1>
        <button onClick={() => reset()}>Reload</button>
      </body>
    </html>
  );
}
```

### 6. Code Explanation

- **`loading.tsx`**: A skeleton with `role="status"` and screen-reader text, so it is accessible. It is a Server Component (no `'use client'` needed).
- **`error.tsx`**:
  - `'use client'` is mandatory because Error Boundaries rely on client-side React features.
  - `error.digest` correlates the client-visible error with server logs without exposing the real message.
  - `reset()` re-renders the segment. It is useful for transient failures. To re-fetch server data as well, combine it with `router.refresh()` inside `startTransition`.
- **`notFound()`**: Throws a special error that Next.js intercepts. Code after it never runs, and TypeScript knows the function returns `never`.
- **`global-error.tsx`**: Only used when the root layout fails. It is active only in production; in development the error overlay is shown instead.

### 7. Visual Explanation

```mermaid
flowchart TD
    Req["Navigate to /orders/123"] --> L["orders layout renders"]
    L --> Load["loading.tsx shown immediately"]
    Load --> Render{"Render page.tsx"}
    Render -->|"data ready"| OK["Page streams in, replaces skeleton"]
    Render -->|"throws Error"| Err["error.tsx boundary shows fallback"]
    Render -->|"calls notFound"| NF["not-found.tsx, status 404"]
    Err -->|"user clicks Try again"| Render
```

**Explanation:** The loading UI appears first. The page render then ends in one of three outcomes: success replaces the skeleton, an exception is caught by the error boundary (which can retry with `reset`), or `notFound()` swaps in the 404 UI.

### 8. Best Practices

- Use **skeletons** that match the final layout to avoid layout shift (CLS).
- Use `loading.tsx` for whole-segment loading, and manual `<Suspense>` boundaries for finer-grained streaming inside a page.
- Use `error.tsx` for **unexpected** errors only. Handle expected errors (validation, "out of stock") as return values and render them normally.
- Log errors to an observability tool, and in production show users a reference ID, not the stack trace.
- Always add a root `app/not-found.tsx` with helpful navigation.

### 9. Common Mistakes

- Forgetting `'use client'` in `error.tsx`, which causes a build error.
- Expecting `error.tsx` to catch errors in the layout of the same folder. It only catches errors from that segment's children.
- Using try/catch around `notFound()` or `redirect()`. They work by throwing, so catching them breaks the behavior.
- Displaying `error.message` from a Server Component error and expecting the real text. In production it is sanitized.
- Making `loading.tsx` too generic, such as a full-page spinner that hides already-rendered layout content.

### 10. Interview Tip

Explain that these files are **syntactic sugar over React Suspense and Error Boundaries**. Drawing the composed component tree, with the error boundary inside the layout, shows deep understanding.

## Key Takeaways

- `loading.tsx` = Suspense fallback; `error.tsx` = Error Boundary; `not-found.tsx` = 404 UI.
- `error.tsx` must be a Client Component and receives `error` and `reset`.
- `global-error.tsx` handles root-layout failures and must render `<html>` and `<body>`.
- Production errors are sanitized; use `digest` to correlate them with logs.

## References

- [Next.js Docs: loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [Next.js Docs: error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error)
- [Next.js Docs: not-found.js](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)
- [Next.js Docs: Error Handling](https://nextjs.org/docs/app/getting-started/error-handling)
