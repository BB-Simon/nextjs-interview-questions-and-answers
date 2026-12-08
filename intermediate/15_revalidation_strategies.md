# Question 15: How Do Revalidation and Cache Invalidation Work in Next.js?

## Interview Question

Explain time-based and on-demand revalidation. How do `revalidatePath`, `revalidateTag`, `updateTag`, `refresh`, and `unstable_cache` work? How do you avoid stale data after a mutation?

## Answer

### 1. Short Answer

**Revalidation** is how cached data and pages are refreshed:

- **Time-based**: Cached data is considered stale after N seconds and refreshed in the background on the next request (`next: { revalidate: N }`, `export const revalidate = N`, or `cacheLife(...)` with Cache Components).
- **On-demand**: You invalidate cache entries explicitly after an event:
  - **`revalidatePath('/blog')`**: Invalidates cached data and rendered output for a path.
  - **`revalidateTag('posts', 'max')`**: Invalidates every entry tagged `posts`, with stale-while-revalidate semantics (Next.js 16 signature).
  - **`updateTag('posts')`** (Next.js 16, Server Actions only): Expires the tag **immediately**, so the next render waits for fresh data. This gives "read-your-own-writes."
  - **`refresh()`** (Next.js 16, Server Actions only): Refreshes the client router so uncached data is re-rendered, without touching tagged caches.
- **`unstable_cache`**: The older API for caching non-`fetch` functions (for example DB queries) in the Data Cache. With Cache Components it is superseded by `'use cache'`.

### 2. Detailed Explanation

#### Time-based revalidation

```ts
fetch(url, { next: { revalidate: 3600 } }); // per request
export const revalidate = 3600;             // per route segment (not with cacheComponents)
```

The **lowest** `revalidate` among a route's fetches determines how often the route is regenerated.

#### On-demand APIs at a glance (Next.js 16)

| API | Where callable | Semantics | Typical use |
|---|---|---|---|
| `revalidatePath(path, type?)` | Server Actions, Route Handlers | Invalidate a path (`type: 'page' \| 'layout'` for dynamic segments) | "Everything on /blog changed" |
| `revalidateTag(tag, profile)` | Server Actions, Route Handlers | Mark tagged entries stale; serve stale while fetching fresh (`'max'`), or use a custom profile | CMS webhooks, background updates |
| `updateTag(tag)` | **Server Actions only** | Expire immediately; next read blocks for fresh data | User edits their profile and must see it at once |
| `refresh()` | **Server Actions only** | Refresh client router / uncached data | After mutations affecting uncached UI (counters, notifications) |
| `router.refresh()` | Client Components | Re-fetch the current route's RSC Payload | After mutations done via Route Handlers or third-party SDKs |

> **Version notes:**
> - In **Next.js 14–15**, `revalidateTag(tag)` took a single argument and expired entries immediately.
> - In **Next.js 16**, the single-argument form is **deprecated**. Pass a `cacheLife` profile (`'max'` is recommended) for SWR behavior, or use `updateTag` for immediate expiry inside Server Actions.

#### `unstable_cache` (legacy, still functional)

```ts
import { unstable_cache } from 'next/cache';

const getCachedUser = unstable_cache(
  async (id: string) => db.user.findUnique({ where: { id } }),
  ['user-by-id'],                         // key parts (combined with args)
  { revalidate: 300, tags: ['users'] },
);
```

With `cacheComponents: true`, prefer:

```ts
async function getUser(id: string) {
  'use cache';
  cacheTag('users', `user:${id}`);
  cacheLife('minutes');
  return db.user.findUnique({ where: { id } });
}
```

### 3. Why Is This Important?

Caching makes apps fast, but stale data after a user action ("I saved, but I still see the old value") destroys trust. Revalidation is the mechanism that keeps fast caches **correct**.

### 4. How Does It Work?

```mermaid
flowchart TB
    subgraph Triggers["Invalidation triggers"]
        T1["Timer: revalidate seconds elapsed"]
        T2["Webhook to Route Handler: revalidateTag posts, max"]
        T3["Server Action: updateTag posts"]
        T4["Server Action: revalidatePath /blog"]
    end

    subgraph Cache["Next.js caches"]
        DC["Data Cache entries tagged posts"]
        FRC["Full Route Cache: /blog, /blog/slug"]
        RC["Client Router Cache"]
    end

    T1 -->|"mark stale"| DC
    T2 -->|"mark stale, serve stale while refreshing"| DC
    T3 -->|"expire now, next read waits"| DC
    T4 -->|"invalidate path"| FRC
    DC -->|"dependent routes invalidated"| FRC
    T3 -->|"same response carries fresh UI"| RC
    T4 -->|"action response refreshes"| RC
```

**Explanation:** Time and webhooks mark data stale; visitors keep getting fast responses while fresh data is fetched in the background. `updateTag` inside a Server Action expires the data immediately and returns the updated UI in the same response, so the acting user sees their change. Invalidating data also invalidates the rendered routes that depend on it.

### 5. Practical Example

```ts
// lib/data/profile.ts
import 'server-only';

export async function getProfile(userId: string) {
  const res = await fetch(`${process.env.API_URL}/users/${userId}`, {
    next: { tags: [`user:${userId}`], revalidate: 3600 },
    headers: { Authorization: `Bearer ${process.env.API_TOKEN}` },
  });
  if (!res.ok) throw new Error('Profile fetch failed');
  return (await res.json()) as { id: string; displayName: string; bio: string };
}
```

```ts
// app/settings/actions.ts
'use server';

import { updateTag, revalidateTag } from 'next/cache';
import { z } from 'zod';
import { verifySession } from '@/lib/auth/dal';

const Schema = z.object({ displayName: z.string().min(2).max(50), bio: z.string().max(280) });

export async function updateProfile(formData: FormData) {
  const { userId } = await verifySession();
  const data = Schema.parse(Object.fromEntries(formData));

  await fetch(`${process.env.API_URL}/users/${userId}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${process.env.API_TOKEN}` },
    body: JSON.stringify(data),
  });

  updateTag(`user:${userId}`);       // the editor sees the change immediately
  revalidateTag('authors', 'max');   // public author lists refresh in the background
}
```

```ts
// app/api/revalidate/route.ts — CMS webhook
import { revalidatePath, revalidateTag } from 'next/cache';

export async function POST(request: Request) {
  if (request.headers.get('authorization') !== `Bearer ${process.env.REVALIDATE_SECRET}`) {
    return new Response('Unauthorized', { status: 401 });
  }
  const { type, slug } = (await request.json()) as { type: 'post' | 'page'; slug: string };

  if (type === 'post') revalidateTag(`post:${slug}`, 'max');
  else revalidatePath(`/${slug}`);

  return Response.json({ revalidated: true });
}
```

### 6. Code Explanation

- **Tags per entity** (`user:${userId}`) allow surgical invalidation without wiping unrelated cache entries.
- **`updateTag`** is used in the Server Action because the user who edited must see the result right away. Stale-while-revalidate would briefly show the old profile.
- **`revalidateTag('authors', 'max')`** is fine for secondary views where a short delay is acceptable. It keeps those pages fast.
- **Webhook**: Authenticated with a shared secret; chooses tag-based or path-based invalidation.
- `revalidatePath('/blog/[slug]', 'page')` (with the literal dynamic segment and a type) invalidates **all** pages matching that route pattern.

### 7. Avoiding Stale Data — Checklist

1. Mutations go through **Server Actions** that call `updateTag`/`revalidatePath` (the client cache updates automatically).
2. Mutations done elsewhere (Route Handler, third-party SDK on the client) are followed by **`router.refresh()`** on the client.
3. External changes (CMS, admin tools, other services) trigger **webhooks** that call `revalidateTag`.
4. **Per-user data** is not put in shared caches; keep it dynamic.
5. Client libraries (TanStack Query) need their **own** invalidation (`invalidateQueries`).
6. Multi-instance self-hosting uses a **shared cache handler** so that invalidation reaches every instance.

### 8. Common Mistakes

- Using `revalidateTag('x')` without a profile in Next.js 16 (deprecated).
- Calling `updateTag` in a Route Handler. It throws; it is Server Action–only.
- Overusing `revalidatePath('/', 'layout')`, which purges almost everything and causes load spikes.
- Expecting time-based revalidation to show fresh data on the **first** request after expiry (it serves stale first).
- Forgetting the client Router Cache after a mutation that didn't go through a Server Action.

### 9. Interview Tip

Distinguish **"stale-while-revalidate for everyone"** (`revalidateTag(tag, 'max')`) from **"read-your-own-writes for the actor"** (`updateTag`). That distinction is new in Next.js 16 and shows strong, current knowledge.

## Key Takeaways

- Time-based revalidation refreshes in the background after a period; on-demand revalidation reacts to events.
- `revalidateTag(tag, 'max')` is SWR invalidation; `updateTag(tag)` is immediate expiry for Server Actions (Next.js 16).
- `revalidatePath` invalidates by route; tags give finer control.
- `unstable_cache` is legacy; `'use cache'` + `cacheTag` + `cacheLife` is the modern model.

## References

- [Next.js Docs: revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)
- [Next.js Docs: revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)
- [Next.js Docs: updateTag](https://nextjs.org/docs/app/api-reference/functions/updateTag)
- [Next.js Docs: unstable_cache](https://nextjs.org/docs/app/api-reference/functions/unstable_cache)
- [Next.js 16 release blog](https://nextjs.org/blog/next-16)
