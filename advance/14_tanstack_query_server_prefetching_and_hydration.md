# Question 14: How Do You Combine TanStack Query with Server Components Using Prefetching, Dehydration, and HydrationBoundary?

## Interview Question

Explain how to prefetch data on the server with TanStack Query in the App Router, dehydrate it, and hydrate it on the client with `HydrationBoundary`. How do you stream prefetched queries, handle dependent and infinite queries, avoid double fetching, and keep the TanStack cache and the Next.js cache consistent after mutations?

## Answer

### 1. Short Answer

The pattern:

1. In a **Server Component**, create a **request-scoped `QueryClient`**, call `prefetchQuery` / `prefetchInfiniteQuery` with the **same query keys** the client will use (calling the DAL directly, not your own API).
2. Serialize the cache with **`dehydrate(queryClient)`** and wrap Client Components in **`<HydrationBoundary state={...}>`**.
3. Client Components call `useQuery` / `useSuspenseQuery` with the same keys. The data is already in the cache, so there's **no loading state and no extra request**, and TanStack takes over with background refetching, polling, and mutations.
4. For **streaming**, don't await prefetches: configure `dehydrate.shouldDehydrateQuery` to include **pending** queries, so promises stream to the client and `useSuspenseQuery` suspends until they resolve.
5. After mutations, invalidate **both** caches: TanStack (`invalidateQueries` / `setQueryData`) and Next.js (`updateTag`/`revalidatePath` in the Server Action, if server-rendered parts depend on the data).

Use this pattern when a page needs **server-rendered initial data and rich client-side data behavior**. For static or read-only content, plain Server Components are simpler.

### 2. Detailed Explanation

#### Why not just pass `initialData` props?

`initialData` works for one component but doesn't scale. Every consumer needs the prop, there's no shared cache entry with timestamps, and deeply nested components must be prop-drilled. `HydrationBoundary` fills the **cache** itself, so any component using the key gets the data.

#### Avoiding double fetching

- Set **`staleTime > 0`** (for example 60 s) in the client's default options. Otherwise the hydrated data is immediately stale and refetched on mount.
- Use **identical query keys** on server and client (share a `queryOptions` factory).
- Never fetch your own Route Handler from the server prefetch; call the DAL.

#### Streaming hydration (TanStack Query v5.40+)

With `shouldDehydrateQuery: (q) => defaultShouldDehydrateQuery(q) || q.state.status === 'pending'`, pending queries are dehydrated as **promises**, so the server can send the shell immediately and stream results.

### 3. Architecture

```mermaid
sequenceDiagram
    participant RSC as Server Component
    participant QC as Request QueryClient
    participant DAL as Data Access Layer
    participant HB as HydrationBoundary
    participant CC as Client Component useSuspenseQuery
    participant BC as Browser QueryClient

    RSC->>QC: prefetchQuery orders list, not awaited
    QC->>DAL: listOrders
    RSC->>HB: dehydrate QueryClient including pending query
    HB-->>CC: Stream shell with dehydrated promise
    CC->>BC: Hydrate cache entry for orders key
    CC->>CC: Suspend until promise resolves
    DAL-->>QC: Rows
    QC-->>BC: Resolved data streamed
    CC->>CC: Render table, no client fetch
    Note over BC: Later: polling, refetch on focus, mutations handled client side
```

**Explanation:** The server starts the query, serializes the cache (including the in-flight promise), and streams. The browser's QueryClient receives the entry under the same key, so the Client Component renders from cache. After hydration, TanStack Query owns the data lifecycle in the browser.

### 4. Practical Example

#### Shared query options (single source of keys)

```ts
// src/features/orders/queries.ts — shared between server and client
import { queryOptions, infiniteQueryOptions } from '@tanstack/react-query';
import type { OrderSummaryDTO } from './types';

type Page = { items: OrderSummaryDTO[]; nextCursor: string | null };

export const orderKeys = {
  all: ['orders'] as const,
  list: (status: string) => [...orderKeys.all, 'list', { status }] as const,
  infinite: (status: string) => [...orderKeys.all, 'infinite', { status }] as const,
  detail: (id: string) => [...orderKeys.all, 'detail', id] as const,
};

// Client fetchers call Route Handlers; server prefetch overrides queryFn with DAL calls
export const ordersListOptions = (status: string) =>
  queryOptions({
    queryKey: orderKeys.list(status),
    queryFn: async (): Promise<OrderSummaryDTO[]> => {
      const res = await fetch(`/api/orders?status=${status}`);
      if (!res.ok) throw new Error('Failed to load orders');
      return res.json();
    },
  });

export const ordersInfiniteOptions = (status: string) =>
  infiniteQueryOptions({
    queryKey: orderKeys.infinite(status),
    initialPageParam: null as string | null,
    queryFn: async ({ pageParam }): Promise<Page> => {
      const qs = new URLSearchParams({ status, ...(pageParam ? { cursor: pageParam } : {}) });
      const res = await fetch(`/api/orders/feed?${qs}`);
      if (!res.ok) throw new Error('Failed');
      return res.json();
    },
    getNextPageParam: (last) => last.nextCursor,
  });
```

#### QueryClient factory with streaming dehydration

```ts
// src/shared/lib/query-client.ts
import { QueryClient, defaultShouldDehydrateQuery, isServer } from '@tanstack/react-query';

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { staleTime: 60_000 },
      dehydrate: {
        shouldDehydrateQuery: (q) => defaultShouldDehydrateQuery(q) || q.state.status === 'pending',
        shouldRedactErrors: () => false, // let Next.js handle error sanitization/digests
      },
    },
  });
}

let browserClient: QueryClient | undefined;
export function getQueryClient() {
  if (isServer) return makeQueryClient();
  return (browserClient ??= makeQueryClient());
}
```

#### Server Component: prefetch (streamed) + infinite prefetch

```tsx
// src/app/(account)/orders/page.tsx
import { dehydrate, HydrationBoundary } from '@tanstack/react-query';
import { getQueryClient } from '@/shared/lib/query-client';
import { orderKeys } from '@/features/orders/queries';
import { listOrders, listOrdersPage } from '@/features/orders/server';
import { OrdersTable } from '@/features/orders/components/orders-table';
import { OrdersFeed } from '@/features/orders/components/orders-feed';

export default function OrdersPage() {
  const queryClient = getQueryClient(); // new per request on the server

  // Not awaited → streamed as pending queries
  void queryClient.prefetchQuery({ queryKey: orderKeys.list('open'), queryFn: () => listOrders('open') });
  void queryClient.prefetchInfiniteQuery({
    queryKey: orderKeys.infinite('all'),
    initialPageParam: null as string | null,
    queryFn: ({ pageParam }) => listOrdersPage('all', pageParam),
  });

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <OrdersTable status="open" />
      <OrdersFeed status="all" />
    </HydrationBoundary>
  );
}
```

#### Client Components

```tsx
// src/features/orders/components/orders-table.tsx
'use client';

import { Suspense } from 'react';
import { useSuspenseQuery } from '@tanstack/react-query';
import { ordersListOptions } from '../queries';

function Table({ status }: { status: string }) {
  const { data } = useSuspenseQuery({ ...ordersListOptions(status), refetchInterval: 30_000 });
  return <ul>{data.map((o) => <li key={o.id}>{o.number}: {o.status}</li>)}</ul>;
}

export function OrdersTable({ status }: { status: string }) {
  return (
    <Suspense fallback={<p role="status">Loading orders…</p>}>
      <Table status={status} />
    </Suspense>
  );
}
```

```tsx
// src/features/orders/components/orders-feed.tsx
'use client';

import { useSuspenseInfiniteQuery } from '@tanstack/react-query';
import { ordersInfiniteOptions } from '../queries';

export function OrdersFeed({ status }: { status: string }) {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useSuspenseInfiniteQuery(ordersInfiniteOptions(status));
  const items = data.pages.flatMap((p) => p.items);
  return (
    <>
      <ul>{items.map((o) => <li key={o.id}>{o.number}</li>)}</ul>
      {hasNextPage && (
        <button onClick={() => fetchNextPage()} disabled={isFetchingNextPage}>
          {isFetchingNextPage ? 'Loading…' : 'Load more'}
        </button>
      )}
    </>
  );
}
```

#### Mutation that keeps both caches consistent

```tsx
'use client';

import { useMutation, useQueryClient } from '@tanstack/react-query';
import { cancelOrderAction } from '@/features/orders/actions';
import { orderKeys } from '@/features/orders/queries';
import type { OrderSummaryDTO } from '@/features/orders/types';

export function useCancelOrder() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (id: string) => cancelOrderAction(id), // Server Action (calls updateTag on server)
    onMutate: async (id) => {
      await qc.cancelQueries({ queryKey: orderKeys.all });
      const prev = qc.getQueryData<OrderSummaryDTO[]>(orderKeys.list('open'));
      qc.setQueryData<OrderSummaryDTO[]>(orderKeys.list('open'), (old) => old?.filter((o) => o.id !== id));
      return { prev };
    },
    onError: (_e, _id, ctx) => ctx?.prev && qc.setQueryData(orderKeys.list('open'), ctx.prev),
    onSettled: () => qc.invalidateQueries({ queryKey: orderKeys.all }),
  });
}
```

### 5. Code Explanation

- **`orderKeys` factory**: Hierarchical keys guarantee the server and client use identical keys, and allow prefix invalidation (`orderKeys.all`).
- **`queryOptions` / `infiniteQueryOptions`**: Type-safe, reusable configs. On the server, the `queryFn` is replaced with **direct DAL calls**, which avoids an HTTP hop to your own API.
- **Streaming dehydration**: `pending` queries are included, so the page isn't blocked by the prefetch. `useSuspenseQuery` suspends inside a `<Suspense>` boundary on the client until data arrives.
- **`staleTime: 60_000`**: Prevents an immediate refetch after hydration.
- **Infinite queries**: Prefetching only the **first page** keeps the HTML small. Subsequent pages load on the client with cursor pagination.
- **Mutation**: Optimistic removal with rollback (`onMutate`/`onError`), then `invalidateQueries` to sync with the server. The Server Action also calls `updateTag`, so any **server-rendered** views depending on that data refresh too.

### 6. When to Use This vs Plain Server Components

| Use plain Server Components | Use TanStack + HydrationBoundary |
|---|---|
| Read-only content | Data mutated frequently on the page |
| Data changes only on navigation | Polling, refetch on focus, real-time-ish UI |
| SEO pages | Complex dashboards, infinite feeds, optimistic UX |
| Minimal client JS desired | Rich client interactivity is required anyway |

### 7. Common Mistakes

- A **shared QueryClient on the server** (module singleton), which leaks data across users.
- **Mismatched keys** between prefetch and client, causing double fetching.
- `staleTime: 0` with SSR, causing an instant refetch after hydration.
- Prefetching every page of an infinite list.
- Invalidating only the TanStack cache while server-rendered parts show stale data (or vice versa).
- Using `useQuery` (non-suspense) with pending dehydration and expecting it to suspend.

### 8. Interview Tip

Explain **request-scoped QueryClient → prefetch with the DAL → dehydrate (including pending for streaming) → HydrationBoundary → same keys on the client**, then discuss **dual-cache invalidation** after mutations.

## Key Takeaways

- Prefetch with a request-scoped QueryClient and hydrate with `HydrationBoundary`.
- Share query keys and options between server and client; set `staleTime` to avoid refetching.
- Dehydrate pending queries to stream data with `useSuspenseQuery`.
- After mutations, invalidate both TanStack and Next.js caches as needed.

## References

- [TanStack Query: Advanced Server Rendering](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr)
- [TanStack Query: Query Options](https://tanstack.com/query/latest/docs/framework/react/guides/query-options)
- [TanStack Query: Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
- [Next.js Docs: updateTag](https://nextjs.org/docs/app/api-reference/functions/updateTag)
