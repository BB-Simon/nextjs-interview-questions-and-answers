# Question 8: Server Actions vs Route Handlers — When Should You Use Each?

## Interview Question

Both Server Actions and Route Handlers run code on the server. What are the differences, and how do you decide which one to use?

## Answer

### 1. Short Answer

- **Server Actions** are **RPC-style functions for mutations triggered by your own Next.js UI**: form submissions, button clicks, optimistic updates. They're called like functions, are tightly integrated with React (forms, `useActionState`, transitions), and can revalidate caches and return updated UI in the same round trip.
- **Route Handlers** are **HTTP endpoints** with explicit URLs and methods, for **anyone** to call: external clients, mobile apps, webhooks, OAuth callbacks, file downloads, streaming responses, and cacheable `GET` APIs.
- **For reading data in your own UI, use neither**: fetch directly in Server Components.

### 2. Detailed Comparison

| Aspect | Server Actions | Route Handlers |
|---|---|---|
| Defined with | `'use server'` functions | `route.ts` exporting `GET`, `POST`, … |
| Called by | Your React components (forms, handlers) | Any HTTP client |
| URL | Implicit (POST to current page with action ID header) | Explicit, stable (`/api/orders`) |
| HTTP methods | POST only | All methods |
| Input | Serializable args or `FormData` | Raw `Request` (JSON, form, binary, streams) |
| Output | Serializable return value + updated RSC Payload | Any `Response` (JSON, HTML, CSV, images, SSE) |
| Progressive enhancement | Yes, with `<form action>` | No |
| Cache integration | `revalidatePath`, `revalidateTag`, `updateTag`, `refresh` + UI update in the same response | `revalidatePath`/`revalidateTag` (UI refresh happens on the next navigation) |
| Execution | Sequential per client (queued) | Parallel |
| Caching of responses | Never | `GET` can be cached (opt-in since Next.js 15) |
| Type safety | End-to-end TypeScript (import the function) | Manual (shared types or OpenAPI/tRPC) |
| Versioning / public contract | Not suitable (IDs change between builds) | Suitable |
| Security | Public endpoints; Next.js adds Origin/Host check | Public endpoints; you implement CSRF/CORS/auth |

### 3. Why Both Exist

They solve different problems:

- **Server Actions** optimize the **developer experience for app-internal mutations**: no API boilerplate, built-in pending states, cache revalidation, and automatic UI refresh.
- **Route Handlers** provide a **stable HTTP contract**. Action IDs are internal and change between deployments, so external systems can't rely on them.

### 4. Decision Flow

```mermaid
flowchart TD
    Start["Need server-side logic"] --> Q1{"Is it reading data for rendering your own UI?"}
    Q1 -->|"yes"| SC["Fetch in a Server Component, no endpoint needed"]
    Q1 -->|"no"| Q2{"Is the caller external? Webhook, mobile app, third party, OAuth"}
    Q2 -->|"yes"| RH["Route Handler"]
    Q2 -->|"no"| Q3{"Non-React response? File, CSV, stream, image, SSE"}
    Q3 -->|"yes"| RH
    Q3 -->|"no"| Q4{"Mutation triggered by your UI?"}
    Q4 -->|"yes"| SA["Server Action"]
    Q4 -->|"no, client-side reads like polling or infinite scroll"| RH2["Route Handler GET, or Server Component with refresh"]
```

**Explanation:** Start by asking whether you need an endpoint at all. Reads for rendering belong in Server Components. External callers and non-React responses need the stable HTTP contract of a Route Handler. Mutations from your own UI are the sweet spot for Server Actions. Client-side reads (polling, infinite scroll via TanStack Query) are usually best served by `GET` Route Handlers, because they're parallel and cacheable.

### 5. Practical Example — Same Feature, Both Ways

**"Add to wishlist" from the UI → Server Action:**

```ts
// app/products/actions.ts
'use server';

import { updateTag } from 'next/cache';
import { verifySession } from '@/lib/auth/dal';
import { addToWishlist } from '@/lib/services/wishlist';
import { z } from 'zod';

export async function addToWishlistAction(productId: string) {
  const session = await verifySession();
  if (!session) return { ok: false as const, error: 'UNAUTHENTICATED' };

  const id = z.string().uuid().parse(productId);
  await addToWishlist(session.userId, id);
  updateTag(`wishlist:${session.userId}`); // Next.js 16: user sees their change immediately
  return { ok: true as const };
}
```

**The same capability for a mobile app → Route Handler:**

```ts
// app/api/v1/wishlist/route.ts
import { NextResponse } from 'next/server';
import { z } from 'zod';
import { verifyBearerToken } from '@/lib/auth/tokens';
import { addToWishlist } from '@/lib/services/wishlist';

export async function POST(request: Request) {
  const user = await verifyBearerToken(request.headers.get('authorization'));
  if (!user) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });

  const body = z.object({ productId: z.string().uuid() }).safeParse(await request.json().catch(() => null));
  if (!body.success) return NextResponse.json({ error: 'Invalid body' }, { status: 422 });

  await addToWishlist(user.id, body.data.productId);
  return NextResponse.json({ ok: true }, { status: 201 });
}
```

### 6. Code Explanation

- Both entry points call **the same service function** (`addToWishlist`). Business logic and authorization rules live in one place, and the action and handler are thin adapters.
- The **Server Action** authenticates with the session cookie, validates its argument, and uses `updateTag` so the user's wishlist UI refreshes in the same response.
- The **Route Handler** authenticates with a **Bearer token** (mobile apps don't share browser cookies), has a versioned URL (`/api/v1`), and returns proper HTTP status codes.

### 7. Best Practices

- **Reads** → Server Components. **UI mutations** → Server Actions. **External/HTTP contracts** → Route Handlers.
- Share a service/DAL layer between actions and handlers.
- Don't call Route Handlers from Server Components or Server Actions (use the service directly).
- Treat both as public endpoints: authenticate, authorize, validate, rate-limit.

### 8. Common Mistakes

- Using Server Actions to fetch data for rendering (POST, uncached, sequential).
- Building a full REST API in Route Handlers for UI that only your Next.js app consumes. Server Actions plus Server Components are simpler.
- Exposing Server Actions to external consumers (IDs are unstable).
- Duplicating validation and auth logic in both places instead of sharing a service.

### 9. Interview Tip

Summarize with: **"Server Components read, Server Actions mutate, Route Handlers integrate."** Then cover one nuance, such as actions being sequential and uncacheable, or action IDs not being a stable public API.

## Key Takeaways

- Server Actions: POST-only RPC for UI mutations, with built-in revalidation and UI refresh.
- Route Handlers: stable HTTP endpoints for external clients, webhooks, files, and cacheable GETs.
- Data for rendering is fetched in Server Components, not through either one.
- Share business logic between both via a service layer.

## References

- [Next.js Docs: Updating Data](https://nextjs.org/docs/app/getting-started/updating-data)
- [Next.js Docs: Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [Next.js Docs: Backend for Frontend guide](https://nextjs.org/docs/app/guides/backend-for-frontend)
