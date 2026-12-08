# Question 9: What Are the Different Ways to Fetch Data in Next.js, and When Should You Use Each?

## Interview Question

Compare the main data-fetching approaches in a Next.js App Router project: native `fetch`, Axios, direct database access, an external backend API, Route Handlers, Server Actions, and client libraries like TanStack Query or SWR. When would you use each, and when would you avoid it?

## Answer

### 1. Short Answer

The default, recommended path is **fetching on the server in Server Components**, either:

- with **direct database / ORM access** (when Next.js owns the data), or
- with **`fetch` to a backend API** (when another service owns the data).

Use **client-side libraries (TanStack Query / SWR)** for interaction-driven, live, or paginated data. Use **Route Handlers** as the HTTP endpoints those client libraries call (or for external consumers). Use **Server Actions** for **mutations**, not reads. **Axios** works but loses Next.js's `fetch` integration (Data Cache, tags, request memoization), so prefer `fetch` on the server.

### 2. Detailed Comparison

| Approach | Runs | Caching integration | Best for | Avoid when |
|---|---|---|---|---|
| **Native `fetch` in Server Components** | Server | Full: memoization, Data Cache, `revalidate`, tags | Calling backend/3rd-party APIs during render | Mutations from the UI |
| **Direct DB / ORM in Server Components** | Server | Via `React.cache`, `'use cache'`, `unstable_cache` (legacy) | Full-stack apps where Next.js owns the database | Another service owns the data or business rules |
| **Axios (server)** | Server | **None** automatic (no memoization or Data Cache) | Reusing an existing Axios SDK, interceptors | You need ISR / tags; prefer `fetch` |
| **Axios / fetch (client)** | Browser | Browser HTTP cache only | Simple one-off client requests | Server-renderable data |
| **TanStack Query** | Browser (+ server prefetch) | Client cache, dedupe, background refetch | Dashboards, infinite lists, polling, optimistic UI | Static content, SEO-critical first paint (unless prefetched) |
| **SWR** | Browser | Client cache, revalidate on focus | Lightweight client data needs | Complex mutations / cache manipulation |
| **Route Handlers** | Server | `GET` optional caching | Endpoints for client libs, mobile apps, webhooks | Called from your own Server Components |
| **Server Actions** | Server | Triggers revalidation | Mutations from UI | Reading data for render |
| **External backend (NestJS, Express, Go…)** | Server or browser | Via `fetch` options | Microservices, shared backend for web + mobile | Simple apps (adds network hop + ops) |

### 3. Architecture Overview

```mermaid
flowchart TB
    subgraph Browser["Browser"]
        CC["Client Components"]
        TQ["TanStack Query or SWR cache"]
        CC --> TQ
    end

    subgraph Next["Next.js Server"]
        SC["Server Components - reads during render"]
        SA["Server Actions - mutations"]
        RH["Route Handlers - HTTP API"]
        DAL["Data Access Layer: auth checks + queries + DTOs"]
        SC --> DAL
        SA --> DAL
        RH --> DAL
    end

    subgraph Data["Data Sources"]
        DB[("PostgreSQL")]
        BE["External backend: NestJS or Express"]
        TP["Third-party APIs"]
    end

    TQ -->|"GET /api/..."| RH
    CC -->|"call action"| SA
    DAL --> DB
    DAL -->|"fetch with cache options"| BE
    DAL --> TP
```

**Explanation:** All three server entry points (Server Components, Server Actions, Route Handlers) go through one **Data Access Layer**, which centralizes authorization and data shaping. The browser never talks to the database directly. It either receives server-rendered data or calls Route Handlers and Server Actions.

### 4. Practical Examples

#### A) Direct database access (Drizzle + PostgreSQL)

```ts
// lib/dal/invoices.ts
import 'server-only';
import { cache } from 'react';
import { and, desc, eq } from 'drizzle-orm';
import { db } from '@/lib/db';
import { invoices } from '@/lib/db/schema';
import { verifySession } from '@/lib/auth/dal';

export const getRecentInvoices = cache(async () => {
  const { userId } = await verifySession(); // throws/redirects if not signed in
  return db
    .select({ id: invoices.id, amount: invoices.amountCents, status: invoices.status })
    .from(invoices)
    .where(and(eq(invoices.ownerId, userId)))
    .orderBy(desc(invoices.createdAt))
    .limit(10);
});
```

#### B) `fetch` to an external backend with caching

```ts
// lib/api/catalog.ts
import 'server-only';

const API = process.env.CATALOG_API_URL!;

export async function getCategories() {
  const res = await fetch(`${API}/categories`, {
    headers: { 'x-api-key': process.env.CATALOG_API_KEY! },
    next: { revalidate: 3600, tags: ['categories'] },
  });
  if (!res.ok) throw new Error(`Catalog API ${res.status}`);
  return (await res.json()) as { id: string; name: string }[];
}
```

#### C) Axios on the server (when you must)

```ts
// lib/api/legacy-crm.ts
import 'server-only';
import axios from 'axios';
import { cache } from 'react';

const crm = axios.create({
  baseURL: process.env.CRM_URL,
  timeout: 5_000,
  headers: { Authorization: `Bearer ${process.env.CRM_TOKEN}` },
});

// Axios isn't memoized by Next.js; React.cache restores per-request dedupe
export const getCustomer = cache(async (id: string) => {
  const { data } = await crm.get<{ id: string; name: string }>(`/customers/${id}`);
  return data;
});
```

#### D) Client-side with TanStack Query calling a Route Handler

```tsx
'use client';

import { useQuery } from '@tanstack/react-query';

export function LiveOrderCount() {
  const { data, isPending, isError } = useQuery({
    queryKey: ['orders', 'count'],
    queryFn: async () => {
      const res = await fetch('/api/orders/count');
      if (!res.ok) throw new Error('Failed');
      return (await res.json()) as { count: number };
    },
    refetchInterval: 15_000,
  });

  if (isPending) return <span>…</span>;
  if (isError) return <span role="alert">Unavailable</span>;
  return <span>{data.count} open orders</span>;
}
```

### 5. Code Explanation

- **A)** The DAL function verifies the session **before** querying, selects only the needed columns, and is wrapped in `React.cache` so multiple components can call it within one request with a single query.
- **B)** `fetch` with `revalidate` and `tags` gets ISR-style caching and on-demand invalidation, which is the main reason to prefer `fetch` on the server.
- **C)** Axios gives interceptors and timeouts but bypasses Next.js caching. `React.cache` restores per-request deduplication; for cross-request caching wrap it in `'use cache'` (Cache Components) or `unstable_cache` (legacy).
- **D)** TanStack Query polls every 15 s, deduplicates across components, and caches the result. The Route Handler at `/api/orders/count` performs auth and calls the same DAL.

### 6. When to Use What — Summary Rules

1. **Rendering a page?** → Server Component + DAL (DB or `fetch`).
2. **User changed something?** → Server Action → revalidate.
3. **Data changes while the user watches (polling, live search, infinite scroll)?** → TanStack Query/SWR → Route Handler. Optionally prefetch the first page on the server.
4. **External consumer or webhook?** → Route Handler.
5. **Separate backend exists?** → Call it from the server (BFF pattern) to hide tokens and aggregate calls. Call it from the browser only when it's designed for public access (CORS + auth).

### 7. Best Practices

- Centralize data access in a server-only DAL.
- Prefer `fetch` over Axios on the server for caching integration.
- Avoid **API-to-API hops** inside the same app (Server Component → own Route Handler → DB).
- Be explicit about caching for every data source.
- Shape data into DTOs before passing it to Client Components.

### 8. Common Mistakes

- Fetching from `http://localhost:3000/api/...` inside Server Components.
- Using Server Actions as a "GET" mechanism.
- Using TanStack Query for everything, including static content that should be server-rendered.
- Assuming Axios responses are cached or deduplicated by Next.js.
- Exposing a database to the client through overly generic Route Handlers.

### 9. Interview Tip

Organize your answer by **purpose** (render-time reads, mutations, client-driven reads, external integration) instead of listing libraries. Then mention one trade-off per approach. This shows architectural thinking.

## Key Takeaways

- Server Components with a DAL are the default for reads.
- Server Actions are for mutations; Route Handlers for HTTP endpoints and client libraries.
- `fetch` integrates with Next.js caching; Axios does not.
- Client libraries shine for interactive, live, and paginated data.

## References

- [Next.js Docs: Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Next.js Docs: Data Security / Data Access Layer](https://nextjs.org/docs/app/guides/data-security)
- [TanStack Query: Advanced Server Rendering](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr)
- [Next.js Docs: Backend for Frontend](https://nextjs.org/docs/app/guides/backend-for-frontend)
