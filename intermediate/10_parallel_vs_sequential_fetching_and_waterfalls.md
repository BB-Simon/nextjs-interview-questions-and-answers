# Question 10: Parallel vs Sequential Data Fetching — How Do You Avoid Request Waterfalls?

## Interview Question

What is a request waterfall? When is sequential fetching necessary, and how do you implement parallel fetching in Server Components using `Promise.all`, Suspense, and preloading?

## Answer

### 1. Short Answer

A **request waterfall** happens when requests run **one after another even though they don't depend on each other**, so the total time is the **sum** of all requests instead of the **slowest one**. In Server Components this often happens accidentally because each `await` blocks the next line, or because a nested async component only starts fetching after its parent has finished. Fix it by:

1. **Starting independent requests together** and awaiting them with `Promise.all` / `Promise.allSettled`.
2. **Splitting UI into separate async components wrapped in `<Suspense>`**, so each streams independently.
3. **Preloading**: kicking off a fetch early (without awaiting) so it's already in flight when needed.

Sequential fetching is correct only when one request **needs the result of another** (dependent data).

### 2. Detailed Explanation

#### Sequential (waterfall)

```ts
const user = await getUser(id);        // 300 ms
const orders = await getOrders(id);    // 400 ms  (doesn't need `user`)
const recs = await getRecs(id);        // 500 ms  (doesn't need either)
// Total ≈ 1200 ms
```

#### Parallel

```ts
const [user, orders, recs] = await Promise.all([getUser(id), getOrders(id), getRecs(id)]);
// Total ≈ 500 ms (the slowest)
```

#### Dependent (legitimately sequential)

```ts
const artist = await getArtist(username);         // need artist.id …
const albums = await getAlbums(artist.id);        // … to fetch albums
```

Even with dependent data you can improve UX by **showing the first result immediately** and streaming the dependent part with Suspense.

#### Component-level waterfalls

```tsx
async function Page() {
  const user = await getUser();     // Page blocks…
  return <Orders userId={user.id} />; // …Orders only starts fetching after
}
```

Nested async components that each `await` create waterfalls across the tree. Hoist independent fetches or pass promises down.

### 3. Visual Explanation

```mermaid
gantt
    title Sequential vs Parallel fetching in milliseconds
    dateFormat x
    axisFormat %L
    section Sequential
    getUser 300ms        :s1, 0, 300
    getOrders 400ms      :s2, 300, 700
    getRecs 500ms        :s3, 700, 1200
    section Parallel
    getUser 300ms        :p1, 0, 300
    getOrders 400ms      :p2, 0, 400
    getRecs 500ms        :p3, 0, 500
```

**Explanation:** In the sequential section each bar starts after the previous one ends, so the page waits about 1200 ms. In the parallel section all three start at time 0, so the page waits only for the slowest (500 ms).

```mermaid
flowchart LR
    subgraph Streaming["Parallel + streaming with Suspense"]
        Shell["Shell HTML sent immediately"] --> A["Profile section streams at 300ms"]
        Shell --> B["Orders section streams at 400ms"]
        Shell --> C["Recommendations stream at 500ms"]
    end
```

**Explanation:** With Suspense, you don't even wait for the slowest request before showing something. The shell renders immediately and each section appears as soon as its own data is ready.

### 4. Practical Example

#### A) `Promise.all` for data needed together

```tsx
// app/dashboard/page.tsx
import { getUser, getOrders, getNotifications } from '@/lib/dal';

export default async function DashboardPage() {
  // Start all three immediately; await them together
  const [user, orders, notifications] = await Promise.all([
    getUser(),
    getOrders({ limit: 5 }),
    getNotifications({ unreadOnly: true }),
  ]);

  return (
    <>
      <h1>Welcome, {user.name}</h1>
      <p>{notifications.length} unread notifications</p>
      <ul>{orders.map((o) => <li key={o.id}>{o.number}</li>)}</ul>
    </>
  );
}
```

#### B) `Promise.allSettled` when some data is optional

```tsx
const [orders, recs] = await Promise.allSettled([getOrders(), getRecommendations()]);

const orderList = orders.status === 'fulfilled' ? orders.value : [];
const recList = recs.status === 'fulfilled' ? recs.value : null; // hide the widget on failure
```

#### C) Independent sections with Suspense (best UX)

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';
import { Profile, RecentOrders, Recommendations } from './sections';
import { CardSkeleton } from '@/components/skeletons';

export default function DashboardPage() {
  return (
    <div className="grid gap-6 md:grid-cols-3">
      <Suspense fallback={<CardSkeleton />}>
        <Profile />          {/* async component: fetches user */}
      </Suspense>
      <Suspense fallback={<CardSkeleton />}>
        <RecentOrders />     {/* async component: fetches orders */}
      </Suspense>
      <Suspense fallback={<CardSkeleton />}>
        <Recommendations />  {/* async component: slow ML service */}
      </Suspense>
    </div>
  );
}
```

#### D) Dependent data without blocking everything

```tsx
// app/artists/[username]/page.tsx
import { Suspense } from 'react';
import { getArtist, getAlbums } from '@/lib/dal/music';

export default async function ArtistPage({ params }: { params: Promise<{ username: string }> }) {
  const { username } = await params;
  const artist = await getArtist(username); // required first

  return (
    <>
      <h1>{artist.name}</h1>
      <Suspense fallback={<p>Loading albums…</p>}>
        <Albums artistId={artist.id} />
      </Suspense>
    </>
  );
}

async function Albums({ artistId }: { artistId: string }) {
  const albums = await getAlbums(artistId);
  return <ul>{albums.map((a) => <li key={a.id}>{a.title}</li>)}</ul>;
}
```

#### E) Preload pattern

```ts
// lib/dal/product.ts
import 'server-only';
import { cache } from 'react';

export const getProduct = cache(async (id: string) => { /* DB query */ });

export function preloadProduct(id: string) {
  void getProduct(id); // start now, result cached for this request
}
```

```tsx
// app/products/[id]/page.tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  preloadProduct(id);                       // starts fetching immediately
  const allowed = await checkFeatureFlag(); // unrelated await runs concurrently
  return allowed ? <ProductDetails id={id} /> : null; // ProductDetails calls getProduct(id) → cache hit
}
```

### 5. Code Explanation

- **A)** Calling all three functions *before* awaiting starts all requests concurrently. `Promise.all` rejects if any one fails, so it's right when the page is useless without all the data (the error goes to `error.tsx`).
- **B)** `allSettled` never rejects; you inspect each result. Use it for optional widgets so one failing service doesn't break the page.
- **C)** Each section is its own async Server Component. React renders all of them concurrently and streams each when ready. Slow recommendations don't delay the profile.
- **D)** The artist must be loaded first (truly dependent), but the albums are streamed so the heading appears immediately.
- **E)** `React.cache` makes `getProduct` return the same promise within a request. `preloadProduct` starts it early without awaiting (`void` makes intent explicit), so the later call in `ProductDetails` reuses the in-flight result.

### 6. Best Practices

- Identify dependencies explicitly: only `await` sequentially when the next call needs the previous result.
- Prefer **Suspense boundaries per independent section** for perceived performance.
- Use `allSettled` for non-critical data.
- Push dependent fetches into child components wrapped in Suspense.
- Measure: add server timing logs or OpenTelemetry spans to spot waterfalls.

### 7. Common Mistakes

- Writing consecutive `await`s out of habit.
- Wrapping the **entire page** in one Suspense boundary, which forces everything to wait for the slowest fetch.
- Creating waterfalls in nested layouts: layout awaits → page awaits → component awaits.
- Starting promises without handling rejections (unhandled promise rejection). With `Promise.all`, or when passing promises to `use()`, errors are handled by boundaries.
- Over-parallelizing against a database with a tiny connection pool, which causes pool exhaustion.

### 8. Interview Tip

Use the formula **"sequential = sum of latencies, parallel = max latency, streaming = time to first section."** Then show `Promise.all`, Suspense sections, and the preload pattern. Mentioning `allSettled` for optional data shows resilience thinking.

## Key Takeaways

- Waterfalls come from unnecessary sequential awaits and nested async components.
- Use `Promise.all` for required data and `Promise.allSettled` for optional data.
- Suspense boundaries let independent sections stream as soon as they're ready.
- Only dependent data should be fetched sequentially, ideally with streaming.

## References

- [Next.js Docs: Fetching Data — Parallel and Sequential](https://nextjs.org/docs/app/getting-started/fetching-data#parallel-data-fetching)
- [React: Suspense](https://react.dev/reference/react/Suspense)
- [React: cache](https://react.dev/reference/react/cache)
- [MDN: Promise.allSettled](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)
