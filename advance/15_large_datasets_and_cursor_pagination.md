# Question 15: How Do You Handle Large Datasets in Next.js? Cursor vs Offset Pagination, Server vs Client State, and Avoiding Duplicate Fetching

## Interview Question

You need to display a table of 5 million audit-log rows with filtering, sorting, and export. How do you design the data flow in Next.js? Compare offset and cursor pagination, explain how to manage server vs client state, avoid duplicated fetches and unnecessary API-to-API calls, and keep the browser fast.

## Answer

### 1. Short Answer

- **Never send large datasets to the client.** Paginate on the database, render only one page on the server, and stream additional pages on demand.
- Use **cursor (keyset) pagination** for large or frequently changing data: `WHERE (created_at, id) < ($cursor_ts, $cursor_id) ORDER BY created_at DESC, id DESC LIMIT 50`, backed by a matching **composite index**. It's O(log n) regardless of depth and stable under inserts. Use **offset pagination** only for small or rarely changing datasets where "jump to page N" matters.
- Keep **server state** (rows) in Server Components or TanStack Query, and **client state** (column visibility, selection, density) in local state or the URL. Filters and sort go in the **URL**.
- Avoid duplicate fetching with **request memoization** (`React.cache`), shared query keys, and by **calling the DAL directly** instead of your own API from the server (no API-to-API hops).
- Keep the browser fast with **virtualization** for long rendered lists, **minimal DTOs**, and **background jobs** for exports (no 5M-row CSV inside a request).

### 2. Offset vs Cursor Pagination

| | Offset (`LIMIT 50 OFFSET 100000`) | Cursor / keyset (`WHERE key < cursor LIMIT 50`) |
|---|---|---|
| Performance at depth | DB must scan and discard OFFSET rows: slow as pages increase | Uses the index directly: constant time |
| Consistency under writes | New rows shift pages, causing duplicates or skips | Stable: continues after the last-seen key |
| Jump to page N | Easy | Not directly (needs approximation or search) |
| Total count | Often required (`COUNT(*)` is expensive on big tables) | Optional ("load more", "next") |
| URL representation | `?page=7` | `?cursor=eyJ0Ijo...` (opaque) |
| Best for | Small admin lists, search results with page numbers | Feeds, logs, large tables, infinite scroll, APIs |

**Total counts on huge tables:** Use approximate counts (`pg_class.reltuples`/`EXPLAIN` estimates), cached counts updated asynchronously, or "10,000+" caps.

### 3. Architecture

```mermaid
flowchart TB
    subgraph Browser["Browser"]
        URL["URL state: filters, sort, cursor"]
        Grid["Virtualized grid: client state for selection and columns"]
        TQ["TanStack infinite query cache"]
    end

    subgraph Next["Next.js"]
        Page["Server Component: first page from URL"]
        RH["Route Handler GET /api/audit-logs: next pages"]
        SA["Server Action: start export"]
        DAL["DAL: auth + keyset query + DTO mapping, React.cache"]
    end

    subgraph Data["Data tier"]
        PG[("PostgreSQL: composite index on tenant_id, created_at, id")]
        Replica[("Read replica")]
        Queue["Job queue"]
        Worker["Export worker"]
        S3["Object storage: signed URL"]
    end

    URL --> Page
    Page --> DAL
    TQ --> RH --> DAL
    DAL --> Replica
    Grid --> TQ
    SA --> Queue --> Worker --> PG
    Worker --> S3
```

**Explanation:** The first page is server-rendered from URL state (fast, shareable). Further pages are fetched by TanStack Query from a cacheable `GET` Route Handler using the same DAL function, with reads going to a replica. The grid virtualizes rows so the DOM stays small. Exports run as background jobs that write a file to object storage and notify the user with a signed URL.

### 4. Practical Example

#### Index and keyset query

```sql
-- Composite index matching filter + sort order
CREATE INDEX CONCURRENTLY idx_audit_tenant_created_id
  ON audit_logs (tenant_id, created_at DESC, id DESC);
```

```ts
// src/features/audit/server/queries.ts
import 'server-only';
import { cache } from 'react';
import { z } from 'zod';
import { sql } from '@/shared/server/db'; // e.g. postgres.js tagged template (parameterized)
import { requirePermission } from '@/shared/server/auth/dal';

const PAGE_SIZE = 50;

const CursorSchema = z.object({ t: z.string().datetime(), id: z.string().uuid() });
export type AuditRowDTO = { id: string; actor: string; action: string; createdAt: string };

function encodeCursor(row: { createdAt: Date; id: string }) {
  return Buffer.from(JSON.stringify({ t: row.createdAt.toISOString(), id: row.id })).toString('base64url');
}
function decodeCursor(raw: string | null) {
  if (!raw) return null;
  try {
    return CursorSchema.parse(JSON.parse(Buffer.from(raw, 'base64url').toString()));
  } catch {
    return null; // tampered/invalid cursor → start from the beginning
  }
}

export const listAuditLogs = cache(
  async (filters: { action?: string; cursor: string | null }) => {
    const { tenantId } = await requirePermission('audit:read');
    const c = decodeCursor(filters.cursor);

    const rows = await sql<{ id: string; actor: string; action: string; created_at: Date }[]>`
      SELECT id, actor, action, created_at
      FROM audit_logs
      WHERE tenant_id = ${tenantId}
        ${filters.action ? sql`AND action = ${filters.action}` : sql``}
        ${c ? sql`AND (created_at, id) < (${c.t}::timestamptz, ${c.id}::uuid)` : sql``}
      ORDER BY created_at DESC, id DESC
      LIMIT ${PAGE_SIZE + 1}
    `;

    const page = rows.slice(0, PAGE_SIZE);
    const last = page.at(-1);
    return {
      items: page.map<AuditRowDTO>((r) => ({
        id: r.id, actor: r.actor, action: r.action, createdAt: r.created_at.toISOString(),
      })),
      nextCursor: rows.length > PAGE_SIZE && last ? encodeCursor({ createdAt: last.created_at, id: last.id }) : null,
    };
  },
);
```

#### Route Handler for subsequent pages (same DAL, no duplication)

```ts
// src/app/api/audit-logs/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { listAuditLogs } from '@/features/audit/server/queries';

export async function GET(req: NextRequest) {
  const action = req.nextUrl.searchParams.get('action') ?? undefined;
  const cursor = req.nextUrl.searchParams.get('cursor');
  const data = await listAuditLogs({ action, cursor });
  return NextResponse.json(data, { headers: { 'Cache-Control': 'private, no-store' } });
}
```

#### Virtualized client grid

```tsx
// src/features/audit/components/audit-grid.tsx
'use client';

import { useRef } from 'react';
import { useVirtualizer } from '@tanstack/react-virtual';
import { useInfiniteQuery } from '@tanstack/react-query';
import type { AuditRowDTO } from '../server/queries';

type Page = { items: AuditRowDTO[]; nextCursor: string | null };

export function AuditGrid({ action, firstPage }: { action?: string; firstPage: Page }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const q = useInfiniteQuery({
    queryKey: ['audit', { action }],
    initialPageParam: null as string | null,
    initialData: { pages: [firstPage], pageParams: [null] }, // server-rendered first page
    queryFn: async ({ pageParam }): Promise<Page> => {
      const qs = new URLSearchParams({ ...(action ? { action } : {}), ...(pageParam ? { cursor: pageParam } : {}) });
      const res = await fetch(`/api/audit-logs?${qs}`);
      if (!res.ok) throw new Error('Failed');
      return res.json();
    },
    getNextPageParam: (last) => last.nextCursor,
    staleTime: 30_000,
  });

  const rows = q.data.pages.flatMap((p) => p.items);
  const virtualizer = useVirtualizer({
    count: q.hasNextPage ? rows.length + 1 : rows.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 40,
    overscan: 10,
  });

  const items = virtualizer.getVirtualItems();
  const lastItem = items.at(-1);
  if (lastItem && lastItem.index >= rows.length - 1 && q.hasNextPage && !q.isFetchingNextPage) {
    void q.fetchNextPage();
  }

  return (
    <div ref={parentRef} className="h-[70vh] overflow-auto" role="table" aria-rowcount={-1}>
      <div style={{ height: virtualizer.getTotalSize(), position: 'relative' }}>
        {items.map((vi) => {
          const row = rows[vi.index];
          return (
            <div
              key={vi.key}
              role="row"
              style={{ position: 'absolute', top: 0, transform: `translateY(${vi.start}px)`, height: vi.size, width: '100%' }}
            >
              {row ? (
                <>
                  <span role="cell">{row.createdAt}</span> <span role="cell">{row.actor}</span>{' '}
                  <span role="cell">{row.action}</span>
                </>
              ) : (
                <span role="cell">Loading…</span>
              )}
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

#### Server page

```tsx
// src/app/(app)/audit/page.tsx
import { listAuditLogs } from '@/features/audit/server/queries';
import { AuditGrid } from '@/features/audit/components/audit-grid';

export default async function AuditPage(props: PageProps<'/audit'>) {
  const sp = await props.searchParams;
  const action = typeof sp.action === 'string' ? sp.action : undefined;
  const firstPage = await listAuditLogs({ action, cursor: null });
  return <AuditGrid key={action ?? 'all'} action={action} firstPage={firstPage} />;
}
```

### 5. Code Explanation

- **Composite index** matches `WHERE tenant_id = ? ORDER BY created_at DESC, id DESC`, so each page is an index range scan.
- **Row-value comparison** `(created_at, id) < (...)` handles ties on timestamps; `id` makes ordering deterministic.
- **Opaque cursor**: base64url JSON, validated with Zod on decode. A tampered cursor can't inject SQL (values are parameterized) and falls back gracefully.
- **`LIMIT PAGE_SIZE + 1`**: Detects whether more rows exist without `COUNT(*)`.
- **Tenant scoping + permission** in the DAL: Every page request is authorized; the Route Handler is a thin adapter.
- **No API-to-API**: The server page calls `listAuditLogs` directly. The Route Handler exists only for client-initiated pagination.
- **`initialData` with the first page**: No loading state on first paint, and no duplicate request. (`HydrationBoundary` is an alternative.)
- **Virtualization**: Only about 30 DOM rows exist at a time, even after loading thousands, which keeps INP and memory healthy.
- **`key={action}`**: Resets the grid when filters change.
- **`private, no-store`**: Tenant data must never be cached by CDNs.

### 6. Exports and Heavy Operations

- Don't stream 5M rows through a Server Action. Enqueue a job (BullMQ, SQS, Cloud Tasks), have a worker stream query results with a DB cursor to CSV in object storage, and notify the user with a **short-lived signed URL**.
- Rate-limit exports per tenant.

### 7. Best Practices

- Use keyset pagination plus matching indexes; verify with `EXPLAIN ANALYZE`.
- Use read replicas for heavy reads (be mindful of replication lag after writes; read-your-writes may need the primary).
- Keep filters and sort in the URL; keep selection and column settings in client state.
- Select only the needed columns and cap page sizes server-side.
- Virtualize long lists; avoid rendering 1,000+ DOM rows.

### 8. Common Mistakes

- `OFFSET` on multi-million-row tables.
- `COUNT(*)` on every page load.
- Sending entire datasets to Client Components "for client-side filtering."
- Server Component → own `/api` → DB (extra hop, double serialization).
- Caching tenant data at the CDN.

### 9. Interview Tip

Lead with **"paginate in the database with keyset pagination and indexes; render one page on the server; virtualize on the client; offload exports to jobs."** Then compare offset vs cursor with their trade-offs.

## Key Takeaways

- Keyset (cursor) pagination scales and is stable; offset suits small lists and page-number UIs.
- Server-render the first page, fetch more on the client, and virtualize rendering.
- Separate URL state, server state, and client UI state.
- Avoid API-to-API hops and duplicated fetches by sharing a DAL and memoizing.

## References

- [Use The Index, Luke: Paging Through Results (keyset)](https://use-the-index-luke.com/no-offset)
- [TanStack Virtual](https://tanstack.com/virtual/latest)
- [TanStack Query: Infinite Queries](https://tanstack.com/query/latest/docs/framework/react/guides/infinite-queries)
- [PostgreSQL: Row Constructor Comparison](https://www.postgresql.org/docs/current/functions-comparisons.html#ROW-WISE-COMPARISON)
