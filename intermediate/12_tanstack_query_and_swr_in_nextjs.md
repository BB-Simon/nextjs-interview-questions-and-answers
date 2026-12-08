# Question 12: How Do You Use TanStack Query or SWR in a Next.js App Router Project?

## Interview Question

How do you set up TanStack Query (React Query) or SWR in the App Router? When do they add value compared to fetching in Server Components, and how do you avoid common pitfalls?

## Answer

### 1. Short Answer

TanStack Query and SWR are **client-side server-state libraries**: they cache remote data in the browser, deduplicate requests, refetch in the background, handle retries, pagination, and mutations. In the App Router they run inside **Client Components**, so you need a **client provider** (`QueryClientProvider` / `SWRConfig`) placed in a layout. They add value for **interactive, frequently changing, or user-driven data** (dashboards, infinite lists, polling, optimistic updates). For static or initial page content, **Server Components remain the default**. The two approaches combine well: prefetch on the server, hydrate into the client cache.

### 2. Detailed Explanation

| Need | Server Components | TanStack Query / SWR |
|---|---|---|
| SEO / first paint content | Best | Needs server prefetch |
| Zero client JS | Yes | Library ~13 KB gzipped (TanStack) / ~4 KB (SWR) |
| Background refetch / polling | Manual (`router.refresh`) | Built in |
| Refetch on window focus / reconnect | No | Built in |
| Infinite scroll | Server-driven pagination | `useInfiniteQuery` / `useSWRInfinite` |
| Optimistic updates with rollback | `useOptimistic` | `onMutate` / `optimisticData` |
| Client cache shared across components | No | Yes, by query key |

**TanStack Query vs SWR:**

| | TanStack Query | SWR |
|---|---|---|
| Size / API surface | Larger, more features | Smaller, simpler |
| Mutations | `useMutation` with lifecycle callbacks | `useSWRMutation`, `mutate` |
| Cache manipulation | Rich (`setQueryData`, `invalidateQueries`) | Simpler (`mutate(key)`) |
| DevTools | Excellent | Community tools |
| SSR hydration | `dehydrate` + `HydrationBoundary` | `fallback` in `SWRConfig` |

### 3. How Does It Work?

```mermaid
flowchart TB
    subgraph Server["Next.js Server"]
        Layout["Root layout, Server Component"]
    end

    subgraph Client["Browser"]
        Prov["Providers - use client, creates QueryClient once"]
        QC["QueryClient cache keyed by query key"]
        A["Component A: useQuery with key orders"]
        B["Component B: useQuery with key orders"]
        Prov --> QC
        A --> QC
        B --> QC
    end

    API["Route Handler GET /api/orders"]

    Layout --> Prov
    QC -->|"single deduplicated request"| API
    API -->|"JSON"| QC
```

**Explanation:** The provider creates one `QueryClient` per browser session. Components subscribe to data by key; if two components ask for `['orders']`, only one network request is made, and both re-render when the cache updates. Server Components can still render around and inside the provider via `children`.

### 4. Practical Example — TanStack Query Setup

```tsx
// app/providers.tsx
'use client';

import { QueryClient, QueryClientProvider, isServer } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 60 * 1000, // avoid immediate refetch after SSR/hydration
        retry: 2,
      },
    },
  });
}

let browserQueryClient: QueryClient | undefined;

function getQueryClient() {
  if (isServer) return makeQueryClient();            // new client per server request
  return (browserQueryClient ??= makeQueryClient()); // singleton in the browser
}

export function Providers({ children }: { children: React.ReactNode }) {
  const queryClient = getQueryClient();
  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

```tsx
// app/layout.tsx
import { Providers } from './providers';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

```tsx
// app/orders/orders-table.tsx
'use client';

import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

type Order = { id: string; number: string; status: 'open' | 'shipped' | 'cancelled' };

async function fetchOrders(status: string): Promise<Order[]> {
  const res = await fetch(`/api/orders?status=${status}`);
  if (!res.ok) throw new Error('Failed to load orders');
  return res.json();
}

export function OrdersTable({ status }: { status: 'open' | 'shipped' }) {
  const queryClient = useQueryClient();

  const { data, isPending, isError, refetch } = useQuery({
    queryKey: ['orders', { status }],
    queryFn: () => fetchOrders(status),
    refetchInterval: 30_000,
  });

  const cancel = useMutation({
    mutationFn: (id: string) => fetch(`/api/orders/${id}/cancel`, { method: 'POST' }),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['orders'] }),
  });

  if (isPending) return <p role="status">Loading orders…</p>;
  if (isError) return <button onClick={() => refetch()}>Retry</button>;

  return (
    <table>
      <tbody>
        {data.map((o) => (
          <tr key={o.id}>
            <td>{o.number}</td>
            <td>{o.status}</td>
            <td>
              <button disabled={cancel.isPending} onClick={() => cancel.mutate(o.id)}>
                Cancel
              </button>
            </td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

**SWR equivalent (lightweight):**

```tsx
'use client';

import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then((r) => (r.ok ? r.json() : Promise.reject(r)));

export function OpenOrdersCount() {
  const { data, error } = useSWR<{ count: number }>('/api/orders/count', fetcher, {
    refreshInterval: 30_000,
    revalidateOnFocus: true,
  });
  if (error) return <span>—</span>;
  return <span>{data?.count ?? '…'}</span>;
}
```

### 5. Code Explanation

- **`getQueryClient`**: On the server, a **new** client per request prevents data from leaking between users. In the browser, a **singleton** ensures the cache survives re-renders, including when React suspends during the initial render (otherwise a client created with `useState` could be thrown away).
- **`staleTime: 60s`**: Data hydrated from the server isn't immediately considered stale, which avoids a redundant refetch right after page load.
- **Provider in the root layout**: `Providers` is a Client Component, but `children` remains server-rendered.
- **`queryKey: ['orders', { status }]`**: The cache key includes parameters, so different statuses are cached separately. `invalidateQueries({ queryKey: ['orders'] })` invalidates all of them (prefix match).
- **`useMutation`**: Calls a Route Handler. On success, related queries are invalidated and refetched. (A Server Action could also be used as the `mutationFn`.)
- **SWR**: The key is the URL; `refreshInterval` polls and `revalidateOnFocus` refetches when the tab regains focus.

### 6. Server Prefetch + Hydration (Preview)

To avoid a loading spinner on first render, prefetch in a Server Component and pass the dehydrated cache:

```tsx
// app/orders/page.tsx
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query';
import { getOrders } from '@/lib/dal/orders';
import { OrdersTable } from './orders-table';

export default async function OrdersPage() {
  const queryClient = new QueryClient();
  await queryClient.prefetchQuery({
    queryKey: ['orders', { status: 'open' }],
    queryFn: () => getOrders({ status: 'open' }), // direct DAL call on the server
  });
  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <OrdersTable status="open" />
    </HydrationBoundary>
  );
}
```

This is covered in depth in the advanced section.

### 7. Best Practices

- Use these libraries for **interactive server state**, not for everything.
- Create the QueryClient correctly (per request on the server, singleton in the browser).
- Design hierarchical query keys (`['orders', { status, page }]`).
- Set a sensible `staleTime` to prevent refetch storms.
- Keep **client state** (UI toggles) in `useState`/Zustand, not in the query cache.

### 8. Common Mistakes

- Creating `new QueryClient()` at module scope in a file that also runs on the server (shared between users).
- Creating the QueryClient inside a component without `useState`/a singleton (cache lost on every render).
- Using TanStack Query to fetch static content that Server Components could render.
- Calling external APIs with secrets from `queryFn` in the browser.
- Mixing up Next.js cache invalidation (`revalidateTag`) and client cache invalidation (`invalidateQueries`). They're separate layers, and mutations may need both.

### 9. Interview Tip

Position these libraries correctly: **"Server Components for initial and static data; TanStack Query for live, interactive server state."** Then mention the QueryClient-per-request rule, since it's a common SSR pitfall.

## Key Takeaways

- TanStack Query and SWR manage server state in the browser: caching, dedupe, refetching, mutations.
- They require a client provider; Server Components can still be rendered inside it.
- Use them for interactive or live data; use Server Components for initial content.
- Prefetch on the server and hydrate to avoid loading spinners.

## References

- [TanStack Query: Advanced Server Rendering (App Router)](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr)
- [SWR: Usage with Next.js](https://swr.vercel.app/docs/with-nextjs)
- [Next.js Docs: Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
