# Question 6: What Are Dynamic Routes in Next.js?

## Interview Question

What are dynamic routes? Explain `[slug]`, `[...slug]`, and `[[...slug]]`, and show how to read route parameters and query strings in the App Router.

## Answer

### 1. Short Answer

A **dynamic route** is a route segment whose value is not known in advance, for example a product ID or blog slug. You create one by wrapping a folder name in square brackets: `app/blog/[slug]/page.tsx` matches `/blog/hello-world`, `/blog/nextjs-tips`, and so on. The matched value is passed to the page as `params`. In Next.js 15 and later, `params` and `searchParams` are **Promises** that must be awaited.

### 2. Detailed Explanation

| Folder | Example URL | `params` value |
|---|---|---|
| `app/blog/[slug]/page.tsx` | `/blog/a` | `{ slug: 'a' }` |
| `app/shop/[category]/[id]/page.tsx` | `/shop/shoes/42` | `{ category: 'shoes', id: '42' }` |
| `app/docs/[...path]/page.tsx` (catch-all) | `/docs/a/b/c` | `{ path: ['a', 'b', 'c'] }` |
| `app/docs/[...path]/page.tsx` | `/docs` | **No match (404)** |
| `app/shop/[[...filters]]/page.tsx` (optional catch-all) | `/shop` | `{ filters: undefined }` |
| `app/shop/[[...filters]]/page.tsx` | `/shop/red/xl` | `{ filters: ['red', 'xl'] }` |

**Query strings** (`?page=2&sort=price`) are not part of the route. They are passed to pages as `searchParams`.

Important points:

- `params` values are always **strings** (or string arrays). Convert and validate them yourself.
- Static segments win over dynamic ones: `app/blog/new/page.tsx` is matched before `app/blog/[slug]/page.tsx` for `/blog/new`.
- `searchParams` is only available in **pages**, not layouts. Layouts don't re-render on navigation, so they would show stale query values.

### 3. Why Do We Need Dynamic Routes?

Without them, you would have to create a file for every product or article. Dynamic routes let one template serve thousands of URLs, while still supporting:

- **Static generation** of known values via `generateStaticParams` (pages built at build time).
- **On-demand rendering** for values not known at build time.

### 4. How Does It Work?

1. The router compares the URL to the route tree and captures dynamic segment values.
2. Next.js passes them to `layout`, `page`, `route`, and `generateMetadata` as a `params` Promise.
3. If `generateStaticParams` is exported, the listed params are prerendered at build time. Other values are rendered on first request by default (`dynamicParams = true`) and can then be cached.

> **Version note:** In Next.js 14, `params` was a plain object. Next.js 15 made it a Promise and kept temporary synchronous access for compatibility; **Next.js 16 removed synchronous access**, so you must `await params` (or use `React.use(params)` in Client Components).

### 5. Practical Example

```tsx
// app/products/[id]/page.tsx
import { notFound } from 'next/navigation';
import type { Metadata } from 'next';

type Product = { id: number; title: string; description: string; price: number };

async function getProduct(id: string): Promise<Product | null> {
  // Validate before using untrusted input
  if (!/^\d+$/.test(id)) return null;
  const res = await fetch(`https://dummyjson.com/products/${id}`, {
    next: { revalidate: 600 },
  });
  if (res.status === 404) return null;
  if (!res.ok) throw new Error(`Failed to load product ${id}`);
  return res.json();
}

// Pre-build the most popular products at build time
export async function generateStaticParams() {
  return [{ id: '1' }, { id: '2' }, { id: '3' }];
}

export async function generateMetadata(
  { params }: { params: Promise<{ id: string }> },
): Promise<Metadata> {
  const { id } = await params;
  const product = await getProduct(id);
  return { title: product?.title ?? 'Product not found' };
}

export default async function ProductPage({
  params,
  searchParams,
}: {
  params: Promise<{ id: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
}) {
  const { id } = await params;
  const { currency = 'USD' } = await searchParams;

  const product = await getProduct(id);
  if (!product) notFound();

  return (
    <article>
      <h1>{product.title}</h1>
      <p>{product.description}</p>
      <p>
        Price: {product.price} {String(currency)}
      </p>
    </article>
  );
}
```

Catch-all example for documentation pages:

```tsx
// app/docs/[...path]/page.tsx
export default async function DocsPage({ params }: { params: Promise<{ path: string[] }> }) {
  const { path } = await params;          // /docs/guides/routing → ['guides', 'routing']
  const breadcrumb = path.join(' / ');
  return <h1>Docs: {breadcrumb}</h1>;
}
```

Reading params in a **Client Component**:

```tsx
'use client';
import { useParams, useSearchParams } from 'next/navigation';

export function ProductTabs() {
  const { id } = useParams<{ id: string }>();
  const searchParams = useSearchParams();
  const tab = searchParams.get('tab') ?? 'details';
  return <p>Product {id}, tab: {tab}</p>;
}
```

### 6. Code Explanation

- **`[id]` folder**: Captures the segment as `params.id`.
- **Validation (`/^\d+$/`)**: Route params come from the URL, which the user controls. Always validate them before using them in queries.
- **`generateStaticParams`**: Returns the list of params to prerender at build time. Here, products 1–3 become static HTML. Others render on demand.
- **`generateMetadata`**: Builds a dynamic `<title>`. `fetch` results are deduplicated within a request, so calling `getProduct` twice doesn't cause two network requests (request memoization).
- **`searchParams`**: Reading it makes the page **dynamic** (rendered per request), because query values are only known at request time.
- **`notFound()`**: Renders the nearest `not-found.tsx` with a 404 status.
- **Client Component hooks**: `useParams` and `useSearchParams` read the current URL in the browser. When a statically rendered route uses `useSearchParams`, wrap the component in `<Suspense>` so the static shell can still be prerendered.

### 7. Visual Explanation

```mermaid
flowchart LR
    URL["/products/42?currency=EUR"] --> Match{"Route matcher"}
    Match -->|"static segment products"| Seg1["app/products/"]
    Seg1 -->|"dynamic segment 42"| Seg2["app/products/[id]/page.tsx"]
    Seg2 --> P["params: Promise of id = 42"]
    Seg2 --> S["searchParams: Promise of currency = EUR"]
    P --> Render["Server renders ProductPage"]
    S --> Render
```

**Explanation:** The router splits the path into segments, matches `products` statically and `42` dynamically, and passes both the captured params and the query string into the page as Promises.

### 8. Best Practices

- Always `await params` and `searchParams` (Next.js 15+).
- Validate and parse params (for example with Zod) before using them in database queries.
- Use `generateStaticParams` for popular or known pages to get static performance.
- Use the generated `PageProps<'/products/[id]'>` helper type (Next.js 15.5+) for strong typing of params.
- Use `notFound()` for unknown IDs instead of rendering an empty page.

### 9. Common Mistakes

- Destructuring `params.id` synchronously. This breaks in Next.js 16.
- Treating `params.id` as a number without converting it.
- Reading `searchParams` in a layout (not supported); use a page or `useSearchParams` in a Client Component.
- Confusing `[...slug]` (requires at least one segment) with `[[...slug]]` (also matches the base path).
- Forgetting that reading `searchParams` opts the page into dynamic rendering.

### 10. Interview Tip

Show the three bracket forms with example URLs and mention the **Next.js 15+ async `params`** change. Interviewers often use this detail to check whether your knowledge is current.

## Key Takeaways

- `[param]`, `[...param]`, and `[[...param]]` create dynamic, catch-all, and optional catch-all segments.
- `params` and `searchParams` are Promises in Next.js 15+, and synchronous access is removed in 16.
- `generateStaticParams` prerenders known paths at build time.
- Treat URL params as untrusted input.

## References

- [Next.js Docs: Dynamic Routes](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [Next.js Docs: generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params)
- [Next.js Docs: page.js (params, searchParams)](https://nextjs.org/docs/app/api-reference/file-conventions/page)
