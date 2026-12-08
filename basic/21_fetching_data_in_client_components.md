# Question 21: How Do You Fetch Data in a Client Component?

## Interview Question

When should you fetch data in a Client Component instead of a Server Component? Show how to do it with `useEffect`, with React's `use()` hook, and with a library like SWR or TanStack Query.

## Answer

### 1. Short Answer

Fetch data on the client when the data **depends on user interaction or browser state**, must **update in real time**, or is **private and per-interaction** in ways that don't suit server rendering (for example search-as-you-type, polling, infinite scroll). There are three main options:

1. **`useEffect` + `fetch`**: Built in, but you handle loading, errors, race conditions, and caching yourself.
2. **`use(promise)`** (React 19): A Server Component starts a fetch and passes the **promise** to a Client Component, which reads it with `use()` inside `<Suspense>`.
3. **Data libraries (SWR, TanStack Query)**: Recommended for real apps; they handle caching, deduplication, revalidation, retries, and pagination.

Client-side requests can only call **public endpoints** (your Route Handlers, or external APIs with CORS). Never put secrets in client code.

### 2. Detailed Explanation

| Situation | Where to fetch |
|---|---|
| Content for initial page view (SEO, LCP) | **Server Component** |
| Data driven by inputs (live search, filters without navigation) | Client |
| Polling or real-time data (stock ticker, notifications) | Client (or WebSockets/SSE) |
| Infinite scroll after the first page | Server for the first page, client for subsequent pages |
| Data needed after a mutation, without a full refresh | Server Action + `revalidatePath`, or client cache update |
| Browser-only inputs (geolocation, local storage) | Client |

### 3. Why Not Always Use `useEffect`?

Raw `useEffect` fetching has well-known pitfalls:

- **Race conditions**: Fast typing can cause an older response to arrive last and overwrite newer data.
- **No caching**: Navigating away and back refetches everything.
- **No deduplication**: Two components needing the same data make two requests.
- **Boilerplate**: Every component reimplements loading and error state.
- **Waterfalls**: Fetches start only after the component renders and JS loads.

Libraries solve these problems, which is why the React docs recommend frameworks or data libraries over hand-written effects.

### 4. Practical Examples

#### A) `useEffect` with proper cleanup

```tsx
// app/search/search-box.tsx
'use client';

import { useEffect, useState } from 'react';

type Result = { id: number; title: string };

export function SearchBox() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<Result[]>([]);
  const [status, setStatus] = useState<'idle' | 'loading' | 'error'>('idle');

  useEffect(() => {
    if (query.trim().length < 2) {
      setResults([]);
      return;
    }

    const controller = new AbortController();
    const timeout = setTimeout(async () => {
      setStatus('loading');
      try {
        const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        setResults(await res.json());
        setStatus('idle');
      } catch (err) {
        if ((err as Error).name !== 'AbortError') setStatus('error');
      }
    }, 300); // debounce

    return () => {
      clearTimeout(timeout);
      controller.abort(); // cancel stale request → no race condition
    };
  }, [query]);

  return (
    <div>
      <label htmlFor="q">Search products</label>
      <input id="q" value={query} onChange={(e) => setQuery(e.target.value)} />
      {status === 'loading' && <p role="status">Searching…</p>}
      {status === 'error' && <p role="alert">Search failed. Try again.</p>}
      <ul>{results.map((r) => <li key={r.id}>{r.title}</li>)}</ul>
    </div>
  );
}
```

#### B) Streaming a promise from server to client with `use()`

```tsx
// app/reviews/page.tsx (Server Component)
import { Suspense } from 'react';
import { getReviews } from '@/lib/reviews';
import { ReviewList } from './review-list';

export default function ReviewsPage() {
  const reviewsPromise = getReviews(); // NOT awaited, so it starts immediately
  return (
    <Suspense fallback={<p>Loading reviews…</p>}>
      <ReviewList reviewsPromise={reviewsPromise} />
    </Suspense>
  );
}
```

```tsx
// app/reviews/review-list.tsx
'use client';

import { use, useState } from 'react';

type Review = { id: string; author: string; text: string; rating: number };

export function ReviewList({ reviewsPromise }: { reviewsPromise: Promise<Review[]> }) {
  const reviews = use(reviewsPromise); // suspends until resolved
  const [minRating, setMinRating] = useState(1);
  const visible = reviews.filter((r) => r.rating >= minRating);

  return (
    <>
      <label>
        Minimum rating
        <select value={minRating} onChange={(e) => setMinRating(Number(e.target.value))}>
          {[1, 2, 3, 4, 5].map((n) => <option key={n} value={n}>{n}+</option>)}
        </select>
      </label>
      <ul>{visible.map((r) => <li key={r.id}>{r.author}: {r.text}</li>)}</ul>
    </>
  );
}
```

#### C) SWR (simple and lightweight)

```tsx
'use client';

import useSWR from 'swr';

const fetcher = (url: string) =>
  fetch(url).then((r) => {
    if (!r.ok) throw new Error('Request failed');
    return r.json();
  });

export function Notifications() {
  const { data, error, isLoading } = useSWR<{ id: string; message: string }[]>(
    '/api/notifications',
    fetcher,
    { refreshInterval: 30_000 }, // poll every 30 s
  );

  if (isLoading) return <p>Loading…</p>;
  if (error) return <p role="alert">Could not load notifications.</p>;
  return <ul>{data!.map((n) => <li key={n.id}>{n.message}</li>)}</ul>;
}
```

### 5. Code Explanation

- **A)** `AbortController` cancels the previous request when `query` changes, which prevents race conditions. The 300 ms debounce reduces server load. `encodeURIComponent` escapes user input in the URL. The request targets an internal Route Handler (`/api/search`) that can safely use server secrets.
- **B)** The Server Component starts `getReviews()` **without awaiting**, so the page shell can stream right away. The promise is serialized across the boundary. The Client Component calls `use()`, which suspends until the data arrives, and the `<Suspense>` fallback shows meanwhile. The data still loads from the server, but the interactive filtering happens on the client.
- **C)** SWR caches by key (`/api/notifications`), deduplicates requests across components, revalidates on window focus, and polls with `refreshInterval`.

### 6. Visual Explanation

```mermaid
flowchart TB
    subgraph ServerFirst["Server-first pattern"]
        S1["Server Component starts fetch"] --> S2["Promise passed as prop"]
        S2 --> S3["Client Component calls use on the promise inside Suspense"]
    end

    subgraph ClientOnly["Client-only pattern"]
        C1["Page loads JS"] --> C2["Component mounts"]
        C2 --> C3["useEffect or SWR or TanStack Query fetches from Route Handler"]
        C3 --> C4["Cache, revalidate, poll"]
    end
```

**Explanation:** In the server-first pattern, fetching starts on the server immediately during the request, and the client only consumes the result. In the client-only pattern, fetching can't start until JavaScript has loaded and the component has mounted, so it should be reserved for interaction-driven or live data.

### 7. Best Practices

- Default to server fetching; use client fetching for interactive or live data.
- Use **TanStack Query or SWR** instead of hand-written effects in production code.
- Always handle loading, error, and empty states accessibly (`role="status"`, `role="alert"`).
- Cancel or ignore stale requests.
- Expose only the data the client needs through Route Handlers, and validate inputs there.

### 8. Common Mistakes

- Fetching initial page content in `useEffect`, which slows LCP and hurts SEO.
- Calling third-party APIs with secret keys from the browser.
- Ignoring race conditions in search inputs.
- Creating a promise **inside** a Client Component render and passing it to `use()`. A new promise on every render causes infinite suspense. Create promises on the server or cache them.

### 9. Interview Tip

Start with **when** to fetch on the client (interaction, real-time, browser state), then show you know the trade-offs of `useEffect` and why libraries exist. Mentioning the React 19 **`use()` + promise-from-server** pattern shows you are up to date.

## Key Takeaways

- Fetch on the client only for interactive, live, or browser-dependent data.
- Raw `useEffect` needs cancellation, loading, and error handling; libraries handle this for you.
- React 19's `use()` lets Client Components consume promises started on the server.
- Client code can only call public endpoints; keep secrets in Route Handlers or Server Actions.

## References

- [Next.js Docs: Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [React: use](https://react.dev/reference/react/use)
- [React: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [SWR Documentation](https://swr.vercel.app/)
