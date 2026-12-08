# Question 20: How Do You Fetch Data in a Server Component?

## Interview Question

How do you fetch data from an external API or database in a Next.js Server Component? How do you handle loading and error states, and how is the `fetch` response cached?

## Answer

### 1. Short Answer

Server Components can be **`async` functions**, so you fetch data by simply **`await`ing** it inside the component: with the native `fetch` API, an ORM, or any server SDK. There is no `useEffect` and no client-side loading state. Loading UI comes from **`loading.tsx`** or **`<Suspense>`** boundaries, and errors are handled by **`error.tsx`** (unexpected errors) or explicit checks (expected cases like 404). In Next.js 15+, `fetch` responses are **not cached by default**. You opt into caching with `cache: 'force-cache'`, `next: { revalidate }`, or (with Cache Components) the `'use cache'` directive.

### 2. Detailed Explanation

#### Why fetch on the server?

- **Closer to the data**: Server-to-API or server-to-DB latency is usually much lower than browser-to-API latency.
- **Secure**: API keys and DB credentials stay on the server.
- **Less JavaScript**: Data-fetching code and libraries aren't shipped to the browser.
- **SEO**: Data is included in the initial HTML.

#### `fetch` in Next.js

Next.js extends the Web `fetch` with options:

| Option | Meaning |
|---|---|
| `cache: 'force-cache'` | Store in the Data Cache and reuse across requests |
| `cache: 'no-store'` | Always fetch fresh (dynamic) |
| `next: { revalidate: 60 }` | Cache, but refresh in the background after 60 s (ISR) |
| `next: { tags: ['products'] }` | Label the entry for `revalidateTag` / `updateTag` |

**Version history of the default:**

- **Next.js 13–14**: `fetch` defaulted to `force-cache` (cached).
- **Next.js 15–16**: `fetch` is **not cached by default**. Without other signals, the route may still be prerendered at build time, but with no cached data it's typically rendered dynamically. Be explicit.
- **Next.js 16 with `cacheComponents: true`**: Route-level `fetch` cache semantics give way to the `'use cache'` directive. Uncached data must be wrapped in `<Suspense>`.

#### Request memoization

Within a **single render pass**, identical `fetch` calls (same URL and options, `GET`) are automatically **deduplicated**. You can call `getUser()` in the layout, page, and `generateMetadata`; only one network request is made. For non-`fetch` sources (ORMs), use `React.cache()`.

### 3. How Does It Work?

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js Server
    participant M as Request Memoization
    participant DC as Data Cache
    participant API as External API

    B->>N: GET /products
    N->>N: Render ProductsPage, async
    N->>M: fetch products URL
    alt Already fetched in this render
        M-->>N: Reuse in-flight result
    else First call in this render
        M->>DC: Check Data Cache, if caching opted in
        alt Cached and fresh
            DC-->>M: Cached response
        else Miss or not cached
            DC->>API: HTTP GET
            API-->>DC: JSON
        end
        DC-->>M: Response
        M-->>N: Response
    end
    N-->>B: Streamed HTML + RSC Payload
```

**Explanation:** Within a request, memoization prevents duplicate calls. Across requests, the Data Cache (when you opt in) prevents hitting the API on every visit. Only on a miss does the server call the external API.

### 4. Practical Example

```ts
// lib/api/products.ts
import 'server-only';

export type Product = { id: number; title: string; price: number; thumbnail: string };

export async function getProducts(category?: string): Promise<Product[]> {
  const url = new URL('https://dummyjson.com/products');
  if (category) url.pathname = `/products/category/${encodeURIComponent(category)}`;
  url.searchParams.set('limit', '12');

  const res = await fetch(url, {
    headers: { Authorization: `Bearer ${process.env.PRODUCTS_API_TOKEN}` }, // server-only secret
    next: { revalidate: 300, tags: ['products'] },
  });

  if (!res.ok) {
    throw new Error(`Products API failed: ${res.status}`);
  }

  const data: { products: Product[] } = await res.json();
  return data.products;
}
```

```tsx
// app/products/page.tsx
import Image from 'next/image';
import { getProducts } from '@/lib/api/products';

export default async function ProductsPage() {
  const products = await getProducts();

  if (products.length === 0) {
    return <p>No products available right now.</p>;
  }

  return (
    <ul className="grid grid-cols-2 gap-6 md:grid-cols-4">
      {products.map((product) => (
        <li key={product.id}>
          <Image src={product.thumbnail} alt={product.title} width={300} height={300} />
          <h2>{product.title}</h2>
          <p>${product.price.toFixed(2)}</p>
        </li>
      ))}
    </ul>
  );
}
```

```tsx
// app/products/loading.tsx
export default function Loading() {
  return <p role="status">Loading products…</p>;
}
```

```tsx
// app/products/error.tsx
'use client';

export default function Error({ reset }: { error: Error; reset: () => void }) {
  return (
    <div role="alert">
      <p>Products could not be loaded.</p>
      <button onClick={reset}>Retry</button>
    </div>
  );
}
```

**Direct database access (no API in between):**

```tsx
// app/orders/page.tsx
import { db } from '@/lib/db'; // e.g. Drizzle/Prisma client
import { verifySession } from '@/lib/auth/dal';

export default async function OrdersPage() {
  const session = await verifySession(); // auth check close to data
  const orders = await db.query.orders.findMany({
    where: (o, { eq }) => eq(o.userId, session.userId),
    columns: { id: true, total: true, createdAt: true }, // select only what's needed
  });

  return (
    <ul>
      {orders.map((o) => (
        <li key={o.id}>
          #{o.id}: ${o.total} on {o.createdAt.toLocaleDateString('en-US')}
        </li>
      ))}
    </ul>
  );
}
```

### 5. Code Explanation

- **`lib/api/products.ts`**: Keeps fetching logic out of components and is reusable. `'server-only'` ensures the API token is never bundled for the client.
- **`new URL(...)` + `encodeURIComponent`**: Builds URLs safely from user-influenced input.
- **`next: { revalidate: 300, tags: ['products'] }`**: Caches for 5 minutes and allows on-demand invalidation through the `products` tag.
- **`if (!res.ok) throw`**: `fetch` does **not** reject on HTTP errors; you must check `res.ok`. Throwing triggers `error.tsx`.
- **Empty state**: Handled explicitly. An empty list is an expected case, not an exception.
- **`loading.tsx`**: Shown while the async page resolves, using streaming.
- **Direct DB access**: Allowed because the component runs on the server. `verifySession()` performs authorization before querying, and `columns` limits the data selected.

### 6. Best Practices

- Fetch data **where it is used** (colocate); memoization prevents duplicate requests.
- Be **explicit about caching** for every data source.
- Start independent requests **in parallel** (`Promise.all`) to avoid waterfalls.
- Put data access in a dedicated layer (`lib/` or a Data Access Layer) with `server-only`.
- Use `<Suspense>` around slow sections so the rest of the page streams first.

### 7. Common Mistakes

- Calling your **own Route Handler** from a Server Component (`fetch('/api/products')`). This adds an extra HTTP hop, and relative URLs don't work on the server. Call the data function directly instead.
- Forgetting `res.ok` checks.
- Assuming `fetch` is cached by default (Next.js 14 behavior).
- Using `useEffect` for data that could be fetched on the server.
- Fetching sequentially when requests are independent.

### 8. Interview Tip

Highlight three things: **`async` components with `await`**, **explicit caching options** (and the Next.js 15 default change), and **request memoization**. Mentioning "don't call your own API routes from Server Components" is a strong practical signal.

## Key Takeaways

- Server Components fetch data with `await`; no `useEffect` is needed.
- `fetch` is uncached by default in Next.js 15+; opt in with `force-cache`, `revalidate`, or `'use cache'`.
- Identical fetches in one render are memoized; use `React.cache` for non-fetch sources.
- Use `loading.tsx`/Suspense for loading and `error.tsx` for unexpected errors.

## References

- [Next.js Docs: Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Next.js Docs: fetch API reference](https://nextjs.org/docs/app/api-reference/functions/fetch)
- [Next.js Docs: Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)
