# Question 13: How Do You Implement Pagination, Infinite Scrolling, and Optimistic Updates in Next.js?

## Interview Question

How would you implement URL-based pagination with Server Components, infinite scrolling on the client, and optimistic UI updates with `useOptimistic` and Server Actions?

## Answer

### 1. Short Answer

- **Pagination**: Store the page (and filters) in the **URL search params**. The Server Component reads `searchParams`, queries the database for that page, and renders it. Links or `router.push` change the URL, which re-renders on the server. This is shareable, SEO-friendly, and works without client state.
- **Infinite scrolling**: Render the **first page on the server**, then load more on the client, either with a Server Action or Route Handler plus an `IntersectionObserver`, or with TanStack Query's `useInfiniteQuery`. Use **cursor-based** pagination for stable results.
- **Optimistic updates**: Use React's **`useOptimistic`** to show the expected result immediately while a Server Action runs. React automatically reverts to the real server state when the action completes or fails.

### 2. Detailed Explanation

| Technique | Where state lives | Pros | Cons |
|---|---|---|---|
| URL pagination (`?page=3`) | URL | Shareable, bookmarkable, SEO, back button works | Full segment re-render per page |
| Infinite scroll | Client state | Smooth browsing, good on mobile | Harder SEO, memory growth, back-button position |
| "Load more" button | Client state | Simpler and more accessible than auto-scroll | Extra click |

**Offset vs cursor (preview):** `OFFSET 10000` gets slower as offsets grow and can skip or duplicate rows when data changes. Cursor pagination (`WHERE created_at < $cursor`) is stable and index-friendly. See the advanced question on large datasets.

### 3. Practical Example A — URL Pagination with Search

```tsx
// app/invoices/page.tsx
import { Suspense } from 'react';
import { z } from 'zod';
import { InvoicesTable } from './invoices-table';
import { Pagination } from './pagination';
import { Search } from './search';
import { getInvoicePageCount } from '@/lib/dal/invoices';

const ParamsSchema = z.object({
  query: z.string().max(100).optional().default(''),
  page: z.coerce.number().int().min(1).optional().default(1),
});

export default async function InvoicesPage({
  searchParams,
}: {
  searchParams: Promise<Record<string, string | string[] | undefined>>;
}) {
  const { query, page } = ParamsSchema.parse(await searchParams);
  const totalPages = await getInvoicePageCount(query);

  return (
    <main>
      <Search placeholder="Search invoices…" />
      <Suspense key={`${query}:${page}`} fallback={<p role="status">Loading…</p>}>
        <InvoicesTable query={query} page={page} />
      </Suspense>
      <Pagination totalPages={totalPages} />
    </main>
  );
}
```

```tsx
// app/invoices/search.tsx
'use client';

import { usePathname, useRouter, useSearchParams } from 'next/navigation';
import { useDebouncedCallback } from 'use-debounce';

export function Search({ placeholder }: { placeholder: string }) {
  const searchParams = useSearchParams();
  const pathname = usePathname();
  const { replace } = useRouter();

  const handleSearch = useDebouncedCallback((term: string) => {
    const params = new URLSearchParams(searchParams);
    params.set('page', '1'); // reset page on new search
    if (term) params.set('query', term);
    else params.delete('query');
    replace(`${pathname}?${params.toString()}`);
  }, 300);

  return (
    <input
      aria-label="Search invoices"
      placeholder={placeholder}
      defaultValue={searchParams.get('query') ?? ''}
      onChange={(e) => handleSearch(e.target.value)}
    />
  );
}
```

```tsx
// app/invoices/pagination.tsx
'use client';

import Link from 'next/link';
import { usePathname, useSearchParams } from 'next/navigation';

export function Pagination({ totalPages }: { totalPages: number }) {
  const pathname = usePathname();
  const searchParams = useSearchParams();
  const current = Number(searchParams.get('page') ?? '1');

  const href = (page: number) => {
    const params = new URLSearchParams(searchParams);
    params.set('page', String(page));
    return `${pathname}?${params.toString()}`;
  };

  return (
    <nav aria-label="Pagination" className="flex gap-2">
      {current > 1 && <Link href={href(current - 1)}>Previous</Link>}
      <span aria-current="page">Page {current} of {totalPages}</span>
      {current < totalPages && <Link href={href(current + 1)}>Next</Link>}
    </nav>
  );
}
```

### 4. Practical Example B — Infinite Scroll with a Server Action

```ts
// app/feed/actions.ts
'use server';

import { z } from 'zod';
import { getPostsAfter } from '@/lib/dal/posts';

export async function loadMorePosts(cursor: string | null) {
  const safeCursor = z.string().datetime().nullable().parse(cursor);
  return getPostsAfter(safeCursor, 20); // returns { items, nextCursor }
}
```

```tsx
// app/feed/page.tsx — first page server-rendered
import { getPostsAfter } from '@/lib/dal/posts';
import { InfiniteFeed } from './infinite-feed';

export default async function FeedPage() {
  const firstPage = await getPostsAfter(null, 20);
  return <InfiniteFeed initialItems={firstPage.items} initialCursor={firstPage.nextCursor} />;
}
```

```tsx
// app/feed/infinite-feed.tsx
'use client';

import { useEffect, useRef, useState, useTransition } from 'react';
import { loadMorePosts } from './actions';

type Post = { id: string; title: string; createdAt: string };

export function InfiniteFeed({ initialItems, initialCursor }: { initialItems: Post[]; initialCursor: string | null }) {
  const [items, setItems] = useState(initialItems);
  const [cursor, setCursor] = useState(initialCursor);
  const [isPending, startTransition] = useTransition();
  const sentinelRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const el = sentinelRef.current;
    if (!el || !cursor) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting && !isPending) {
          startTransition(async () => {
            const next = await loadMorePosts(cursor);
            setItems((prev) => [...prev, ...next.items]);
            setCursor(next.nextCursor);
          });
        }
      },
      { rootMargin: '400px' }, // start loading before the user reaches the end
    );
    observer.observe(el);
    return () => observer.disconnect();
  }, [cursor, isPending]);

  return (
    <>
      <ul>{items.map((p) => <li key={p.id}>{p.title}</li>)}</ul>
      {cursor ? (
        <div ref={sentinelRef} role="status">{isPending ? 'Loading more…' : ''}</div>
      ) : (
        <p>You&apos;re all caught up.</p>
      )}
    </>
  );
}
```

> Using a Server Action for reads is acceptable here because it's triggered by user interaction and not needed for the initial render. But actions run sequentially and are not cacheable. For heavy feeds, a `GET` Route Handler + `useInfiniteQuery` gives caching, parallelism, and retries.

### 5. Practical Example C — Optimistic Updates with `useOptimistic`

```ts
// app/todos/actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { verifySession } from '@/lib/auth/dal';
import { db } from '@/lib/db';

export async function addTodo(title: string) {
  const { userId } = await verifySession();
  const clean = title.trim().slice(0, 200);
  if (!clean) return;
  await db.todo.create({ data: { title: clean, userId } });
  revalidatePath('/todos');
}
```

```tsx
// app/todos/todo-list.tsx
'use client';

import { useOptimistic, useRef } from 'react';
import { addTodo } from './actions';

type Todo = { id: string; title: string; pending?: boolean };

export function TodoList({ todos }: { todos: Todo[] }) {
  const formRef = useRef<HTMLFormElement>(null);
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (state: Todo[], newTitle: string) => [
      ...state,
      { id: `temp-${crypto.randomUUID()}`, title: newTitle, pending: true },
    ],
  );

  async function formAction(formData: FormData) {
    const title = String(formData.get('title') ?? '');
    addOptimisticTodo(title);    // instant UI
    formRef.current?.reset();
    await addTodo(title);        // server mutation + revalidation
  }

  return (
    <>
      <form ref={formRef} action={formAction}>
        <label htmlFor="title">New todo</label>
        <input id="title" name="title" required maxLength={200} />
        <button type="submit">Add</button>
      </form>
      <ul>
        {optimisticTodos.map((t) => (
          <li key={t.id} style={{ opacity: t.pending ? 0.5 : 1 }}>
            {t.title} {t.pending && <span className="sr-only">(saving)</span>}
          </li>
        ))}
      </ul>
    </>
  );
}
```

### 6. Code Explanation

- **URL pagination**: `searchParams` is validated with Zod (`page` coerced to a positive int, `query` length-limited). The `Suspense key` makes the fallback show again for each new query or page. `Search` debounces input and uses `replace` (not `push`) so every keystroke doesn't create a history entry. `Pagination` uses `<Link>` for accessible, prefetchable page links.
- **Infinite scroll**: The first page is server-rendered (fast LCP, SEO). The `IntersectionObserver` watches a sentinel element and triggers `loadMorePosts` 400px before the end. The cursor is validated in the action because it comes from the client.
- **`useOptimistic(state, updateFn)`**: Returns an optimistic copy of `todos`. `addOptimisticTodo` applies `updateFn` immediately. When the action finishes and the server re-renders with the real `todos` prop (thanks to `revalidatePath`), React discards the optimistic state and shows the real data. If the action throws, the optimistic item disappears automatically.
- **`form action={formAction}`**: A client function used as a form action runs inside a transition, which is required for `useOptimistic`.

### 7. Visual Explanation — Optimistic Update Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as TodoList Client
    participant SA as Server Action addTodo
    participant DB as Database

    U->>C: Submit new todo Buy milk
    C->>C: addOptimisticTodo, show item faded immediately
    C->>SA: addTodo with title
    SA->>DB: INSERT todo
    DB-->>SA: OK
    SA->>SA: revalidatePath /todos
    SA-->>C: Response with fresh RSC Payload, real todos
    C->>C: Optimistic state replaced by server state
    Note over C: On error the optimistic item is rolled back automatically
```

**Explanation:** The UI updates instantly based on the expected outcome. The server remains the source of truth: when its response arrives, the real list replaces the optimistic one.

### 8. Best Practices

- Keep pagination and filters in the URL for shareability.
- Server-render the first page of infinite lists.
- Use cursor pagination for feeds and large tables.
- Validate all client-provided pagination parameters (cap `limit`).
- Use optimistic UI only for actions that usually succeed, and give clear feedback on failure.

### 9. Common Mistakes

- Holding pagination state only in `useState` (lost on refresh, not shareable).
- Not resetting `page` to 1 when the search query changes.
- Infinite scroll without a fallback "Load more" button or end-of-list message (accessibility).
- Using offset pagination on frequently changing feeds (duplicates/missed items).
- Using `useOptimistic` outside a transition or action, which triggers a React warning and the update doesn't apply.

### 10. Interview Tip

Show you choose the technique by **UX and data characteristics**: URL pagination for tables and SEO, infinite scroll for feeds, optimistic UI for high-success interactions. Mentioning that `useOptimistic` rolls back automatically and that the server stays the source of truth shows depth.

## Key Takeaways

- URL search params are the best home for pagination and filter state.
- Infinite scroll: server-render the first page, load more on the client with cursors.
- `useOptimistic` gives instant feedback and reconciles with the server result.
- Validate every client-supplied pagination parameter.

## References

- [Next.js Learn: Adding Search and Pagination](https://nextjs.org/learn/dashboard-app/adding-search-and-pagination)
- [React: useOptimistic](https://react.dev/reference/react/useOptimistic)
- [TanStack Query: Infinite Queries](https://tanstack.com/query/latest/docs/framework/react/guides/infinite-queries)
- [MDN: Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
