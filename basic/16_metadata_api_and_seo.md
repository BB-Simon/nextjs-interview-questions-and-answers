# Question 16: How Does the Metadata API Work?

## Interview Question

How do you manage SEO metadata (title, description, Open Graph tags) in the Next.js App Router? Explain the static `metadata` object, `generateMetadata`, and file-based metadata.

## Answer

### 1. Short Answer

The App Router provides a **Metadata API** that replaces `next/head`. You export either:

- a static **`metadata`** object, for metadata known in advance, or
- an async **`generateMetadata()`** function, for metadata that depends on route params or fetched data,

from a `layout.tsx` or `page.tsx`. Next.js merges metadata from the root layout down to the page and renders the right `<head>` tags. You can also use **file-based metadata**: special files like `favicon.ico`, `opengraph-image.png|tsx`, `robots.ts`, and `sitemap.ts`. Metadata is only supported in **Server Components**.

### 2. Detailed Explanation

#### Static metadata

```tsx
export const metadata: Metadata = { title: 'About', description: '...' };
```

#### Dynamic metadata

```tsx
export async function generateMetadata({ params }): Promise<Metadata> { ... }
```

#### Merging rules

- Metadata is evaluated from the root layout down to the page.
- Child segments **override** fields of the same name from parents. Objects such as `openGraph` are replaced as a whole, **not** deep-merged.
- `title.template` in a layout (`'%s | Acme'`) is applied to titles defined in child segments.
- `metadataBase` sets the base URL used to resolve relative URLs (for example Open Graph image paths).

#### File-based metadata (in `app/` or route segments)

| File | Generates |
|---|---|
| `favicon.ico`, `icon.png`, `apple-icon.png` | `<link rel="icon">` etc. |
| `opengraph-image.(png\|jpg\|tsx)` | `<meta property="og:image">` (`.tsx` can generate images dynamically with `ImageResponse`) |
| `twitter-image.*` | Twitter card image |
| `robots.ts` | `/robots.txt` |
| `sitemap.ts` | `/sitemap.xml` |
| `manifest.ts` | Web app manifest |

### 3. Why Does It Exist?

- **SEO**: Correct titles, descriptions, canonical URLs, and robots directives are essential for search ranking.
- **Social sharing**: Open Graph and Twitter tags control link previews on Slack, LinkedIn, X, etc.
- **Server-first**: Metadata is in the initial HTML, and crawlers and scrapers don't need to run JavaScript.
- **Composition**: Layouts define defaults, and pages refine them, with no duplication.

### 4. How Does It Work?

During rendering, Next.js resolves metadata for all segments of the route (it runs `generateMetadata` functions, awaits them, and merges results) and inserts the tags into `<head>`.

> **Streaming metadata (Next.js 15.2+):** For dynamically rendered pages, `generateMetadata` no longer blocks the initial UI for normal browsers. Next.js streams the metadata tags once they resolve. For bots that need complete HTML (detected by user agent, configurable with `htmlLimitedBots`), it waits for metadata before sending the response.

`fetch` calls inside `generateMetadata` and the page with the same URL and options are **memoized**, so they execute only once per request. For database calls, wrap the function in `React.cache`.

### 5. Practical Example

```tsx
// app/layout.tsx — site-wide defaults
import type { Metadata } from 'next';

export const metadata: Metadata = {
  metadataBase: new URL('https://shop.example.com'),
  title: { default: 'Acme Shop', template: '%s | Acme Shop' },
  description: 'Quality gear for outdoor adventures.',
  openGraph: { siteName: 'Acme Shop', type: 'website', locale: 'en_US' },
  robots: { index: true, follow: true },
};
```

```tsx
// app/products/[slug]/page.tsx — dynamic per-product metadata
import type { Metadata } from 'next';
import { notFound } from 'next/navigation';
import { cache } from 'react';
import { db } from '@/lib/db';

// React.cache deduplicates this DB call between generateMetadata and the page
const getProduct = cache(async (slug: string) => {
  return db.product.findUnique({ where: { slug } });
});

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const product = await getProduct(slug);
  if (!product) return { title: 'Product not found' };

  return {
    title: product.name, // → "Trail Shoe | Acme Shop"
    description: product.summary,
    alternates: { canonical: `/products/${product.slug}` },
    openGraph: {
      title: product.name,
      description: product.summary,
      images: [{ url: product.imageUrl, width: 1200, height: 630, alt: product.name }],
    },
  };
}

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const product = await getProduct(slug);
  if (!product) notFound();
  return <h1>{product.name}</h1>;
}
```

```ts
// app/sitemap.ts — generates /sitemap.xml
import type { MetadataRoute } from 'next';
import { db } from '@/lib/db';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const products = await db.product.findMany({ select: { slug: true, updatedAt: true } });
  return [
    { url: 'https://shop.example.com', lastModified: new Date() },
    ...products.map((p) => ({
      url: `https://shop.example.com/products/${p.slug}`,
      lastModified: p.updatedAt,
    })),
  ];
}
```

```ts
// app/robots.ts — generates /robots.txt
import type { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: { userAgent: '*', allow: '/', disallow: ['/admin', '/api'] },
    sitemap: 'https://shop.example.com/sitemap.xml',
  };
}
```

### 6. Code Explanation

- **`metadataBase`**: Lets you use relative URLs (`/products/...`) in `canonical` and `openGraph.images`; Next.js resolves them to absolute URLs, which social platforms require.
- **`title.template`**: The page sets `title: product.name`, and the layout's template wraps it.
- **`React.cache`**: The DB query isn't a `fetch`, so it isn't memoized automatically. `cache` makes both `generateMetadata` and the page share one result per request.
- **`alternates.canonical`**: Prevents duplicate-content issues (for example the same product reachable with query parameters).
- **`openGraph`**: Defined at the page level, it **replaces** the layout's `openGraph` object entirely, so repeat shared fields if needed.
- **`sitemap.ts` / `robots.ts`**: Route-like special files that return typed objects. Next.js serializes them to XML and text. They're cached by default unless they use Dynamic APIs.

### 7. Visual Explanation

```mermaid
flowchart TD
    RL["Root layout metadata: title template, metadataBase, openGraph defaults"] --> SL["Segment layout metadata: optional overrides"]
    SL --> PG["Page generateMetadata: product title, description, og image"]
    PG --> Merge{"Shallow merge, child fields win"}
    Merge --> Head["Final head tags: title, meta description, og tags, canonical link"]
```

**Explanation:** Metadata flows from the most general segment (root layout) to the most specific (page). For each top-level field, the deepest definition wins; nested objects are replaced, not merged.

### 8. Best Practices

- Define defaults (site name, `metadataBase`, title template) in the root layout.
- Use `generateMetadata` for data-driven pages, and share data functions using `React.cache` or memoized `fetch`.
- Provide canonical URLs, Open Graph images (1200×630), and descriptive titles.
- Use `robots: { index: false }` for private or staging pages.
- Use `opengraph-image.tsx` with `ImageResponse` to generate social images dynamically.

### 9. Common Mistakes

- Exporting both `metadata` and `generateMetadata` from the same file (not allowed).
- Using `next/head` in the App Router (it isn't supported there).
- Exporting metadata from a Client Component file (`'use client'`). It is ignored or errors; metadata must come from Server Components.
- Expecting `openGraph` from the layout and page to be deep-merged.
- Duplicating expensive database queries in `generateMetadata` and the page without `React.cache`.

### 10. Interview Tip

Mention **static vs dynamic metadata**, **shallow merging from layout to page**, and **file-based metadata** (sitemap, robots, OG images). Bonus: note that metadata is streamed for dynamic pages since Next.js 15.2, while bots get blocking metadata.

## Key Takeaways

- Use `metadata` (static) or `generateMetadata` (dynamic) in Server Component layouts and pages.
- Metadata merges shallowly from root to page; child fields override parent fields.
- File conventions generate favicons, OG images, robots.txt, and sitemaps.
- Deduplicate data fetching between metadata and page with memoized fetch or `React.cache`.

## References

- [Next.js Docs: Metadata and OG images](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
- [Next.js Docs: generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata)
- [Next.js Docs: Metadata Files](https://nextjs.org/docs/app/api-reference/file-conventions/metadata)
