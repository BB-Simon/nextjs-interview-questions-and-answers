# Question 22: How Do You Handle Errors in a Next.js App Router Application?

## Interview Question

What is your error-handling strategy in the App Router? How do you distinguish expected errors from unexpected exceptions, and how do you handle errors in Server Components, Server Actions, Route Handlers, and Client Components?

## Answer

### 1. Short Answer

Next.js recommends separating errors into two categories:

1. **Expected errors** (validation failures, "not found," "insufficient balance," failed external call you can recover from): **model them as return values**, not exceptions. Return `{ ok: false, error }` from Server Actions and display it with `useActionState`. Use `notFound()` for missing resources. Render fallbacks in Server Components.
2. **Unexpected exceptions** (bugs, outages, invariant violations): **let them throw** and catch them with **error boundaries** (`error.tsx`, `global-error.tsx`), log them on the server (`instrumentation.ts` `onRequestError`), and report them to an error-tracking service.

Each environment also has its own specifics: Route Handlers return proper HTTP status codes, and Client Component event handlers need try/catch, because error boundaries don't catch errors in event handlers or async callbacks.

### 2. Detailed Explanation

| Where | Expected errors | Unexpected errors |
|---|---|---|
| Server Component | Conditional rendering, `notFound()`, `redirect()`, fallback UI | Throw → nearest `error.tsx` |
| Server Action | Return `{ ok: false, ... }` → `useActionState` | Throw → nearest `error.tsx` (when invoked from that subtree) |
| Route Handler | `Response` with 4xx status and error body | Catch at top, log, return 500 (don't leak details) |
| Client Component render | Conditional UI | Throw → `error.tsx` (a Client Component boundary) |
| Client event handler / effect | try/catch, show message | try/catch + report; boundaries do **not** catch these |
| Root layout | n/a | `global-error.tsx` |

**Error boundary hierarchy:**

- `error.tsx` wraps a segment's page **and children**, but not that segment's own layout.
- Errors bubble up to the nearest parent boundary.
- `global-error.tsx` replaces the root layout when it fails (must render `<html>`/`<body>`).

**Production sanitization:** Errors thrown in Server Components reach the client with a **generic message** and a **`digest`** hash. The original message and stack are only in server logs. This prevents leaking secrets in error messages.

### 3. Architecture

```mermaid
flowchart TB
    subgraph Server["Server"]
        SC["Server Component throws"]
        SA["Server Action"]
        RH["Route Handler"]
        Instr["instrumentation.ts onRequestError: log + report"]
    end

    subgraph Client["Browser"]
        EB["error.tsx boundary: fallback UI + reset"]
        GE["global-error.tsx: root layout failure"]
        Form["Form via useActionState shows field errors"]
        Handler["Event handler try/catch: toast"]
    end

    Tracker["Error tracking: Sentry, Datadog"]

    SC -->|"sanitized error with digest"| EB
    SC --> Instr
    SA -->|"expected: return ok false"| Form
    SA -->|"unexpected: throw"| EB
    RH -->|"4xx or 500 JSON"| Handler
    EB --> Tracker
    Instr --> Tracker
    GE --> Tracker
```

**Explanation:** Expected errors travel as **data** to the UI that can handle them (forms, handlers). Unexpected errors **throw**, are logged on the server via `onRequestError`, and are shown to users through boundaries with only a digest. Both sides report to the same tracking system, correlated by the digest.

### 4. Practical Example

#### A) Expected error in a Server Action

```ts
// app/transfers/actions.ts
'use server';

import { z } from 'zod';
import { verifySession } from '@/lib/auth/dal';
import { transferFunds, InsufficientFundsError } from '@/lib/services/payments';

export type TransferState = { ok: boolean; message?: string; fieldErrors?: Record<string, string[]> };

const Schema = z.object({ to: z.string().uuid(), amountCents: z.coerce.number().int().positive() });

export async function transfer(_prev: TransferState, formData: FormData): Promise<TransferState> {
  const { userId } = await verifySession();
  const parsed = Schema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) return { ok: false, fieldErrors: parsed.error.flatten().fieldErrors };

  try {
    await transferFunds({ from: userId, ...parsed.data });
    return { ok: true, message: 'Transfer complete.' };
  } catch (err) {
    if (err instanceof InsufficientFundsError) {
      return { ok: false, message: 'Insufficient balance for this transfer.' }; // expected
    }
    throw err; // unexpected → error boundary + logs
  }
}
```

#### B) Server Component with graceful degradation

```tsx
// app/dashboard/weather-widget.tsx
import { getWeather } from '@/lib/api/weather';

export async function WeatherWidget({ city }: { city: string }) {
  const weather = await getWeather(city).catch(() => null); // non-critical widget
  if (!weather) return <p className="text-sm text-gray-500">Weather unavailable.</p>;
  return <p>{weather.tempC}°C in {city}</p>;
}
```

#### C) Segment error boundary with reporting and recovery

```tsx
// app/dashboard/error.tsx
'use client';

import { useEffect, startTransition } from 'react';
import { useRouter } from 'next/navigation';
import * as Sentry from '@sentry/nextjs';

export default function DashboardError({ error, reset }: { error: Error & { digest?: string }; reset: () => void }) {
  const router = useRouter();

  useEffect(() => {
    Sentry.captureException(error, { tags: { digest: error.digest } });
  }, [error]);

  return (
    <div role="alert">
      <h2>Something went wrong loading the dashboard.</h2>
      <p>Reference: {error.digest}</p>
      <button
        onClick={() =>
          startTransition(() => {
            router.refresh(); // re-fetch server data
            reset();          // re-render the segment
          })
        }
      >
        Try again
      </button>
    </div>
  );
}
```

#### D) Server-side logging with `instrumentation.ts`

```ts
// instrumentation.ts (project root or src/)
import type { Instrumentation } from 'next';

export const onRequestError: Instrumentation.onRequestError = async (err, request, context) => {
  await fetch(process.env.ERROR_INGEST_URL!, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      message: (err as Error).message,
      digest: (err as Error & { digest?: string }).digest,
      path: request.path,
      method: request.method,
      routerKind: context.routerKind,   // 'App Router' | 'Pages Router'
      routeType: context.routeType,     // 'render' | 'route' | 'action' | 'proxy'
    }),
  });
};
```

#### E) Route Handler

```ts
// app/api/reports/route.ts
import { NextResponse } from 'next/server';
import { buildReport, ReportNotReadyError } from '@/lib/services/reports';

export async function GET() {
  try {
    return NextResponse.json(await buildReport());
  } catch (err) {
    if (err instanceof ReportNotReadyError) {
      return NextResponse.json({ error: 'Report not ready' }, { status: 409 });
    }
    console.error(err); // also captured by onRequestError if rethrown
    return NextResponse.json({ error: 'Internal error' }, { status: 500 });
  }
}
```

### 5. Code Explanation

- **A)** Validation and business-rule failures are returned as typed state. Only unknown errors are rethrown, which keeps error boundaries for real failures.
- **B)** A non-critical widget degrades gracefully instead of failing the whole page.
- **C)** `error.tsx` reports the error with its digest. `reset()` alone re-renders using the **same** server data, so pairing it with `router.refresh()` inside `startTransition` retries the server fetch too.
- **D)** `onRequestError` (stable since Next.js 15) is called for errors thrown during rendering, Route Handlers, Server Actions, and proxy. It is the right hook for server-side error reporting. Tools such as Sentry's Next.js SDK use it.
- **E)** Known conditions map to meaningful status codes. Unknown errors return a generic 500 with no stack trace.

### 6. Best Practices

- Define **custom error classes** in the service layer for known failure modes.
- Return expected errors as data; throw only for the unexpected.
- Add `error.tsx` at meaningful segment levels (not only the root) to isolate failures.
- Always add `global-error.tsx` and a root `not-found.tsx`.
- Report errors from both server (`onRequestError`) and client (boundaries, `window.onerror` via SDK).
- Never show raw error messages or stack traces to users.

### 7. Common Mistakes

- Wrapping `redirect()`/`notFound()` in try/catch (they throw by design). Either call them outside the try or rethrow using `unstable_rethrow(err)` from `next/navigation`.
- Throwing for validation errors, which yields a generic error page instead of field messages.
- Expecting error boundaries to catch errors in event handlers or `setTimeout`.
- Relying on `error.message` from Server Component errors in production (sanitized).
- One root-level `error.tsx` only, so any widget failure blanks the whole app.

### 8. Interview Tip

Lead with **"expected errors are return values; unexpected errors are exceptions caught by boundaries,"** then walk through each environment. Mentioning `onRequestError`, the `digest`, and `unstable_rethrow` shows production experience.

## Key Takeaways

- Expected errors → return values and conditional UI; unexpected errors → throw to boundaries.
- `error.tsx` isolates failures per segment; `global-error.tsx` handles root layout failures.
- Production server errors are sanitized; correlate them using `digest`.
- Use `instrumentation.ts` `onRequestError` for centralized server error reporting.

## References

- [Next.js Docs: Error Handling](https://nextjs.org/docs/app/getting-started/error-handling)
- [Next.js Docs: error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error)
- [Next.js Docs: instrumentation.js (onRequestError)](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation)
- [Next.js Docs: unstable_rethrow](https://nextjs.org/docs/app/api-reference/functions/unstable_rethrow)
