# Question 23: System Design — How Would You Build a High-Traffic E-commerce Platform with Next.js?

## Interview Question

Design the storefront for an e-commerce company with 2 million products, 50 million monthly visitors, Black Friday spikes of 20× normal traffic, personalized pricing for logged-in members, and strict SEO requirements. How do you use Next.js rendering, caching, and infrastructure to stay fast and available under load?

## Answer

### 1. Short Answer

The core principle: **make the vast majority of requests cache hits at the CDN, and keep personalization in small dynamic holes**.

- **Product and category pages**: **Partial Prerendering** (Cache Components). Product info is cached (`'use cache'`, `cacheLife('hours')`, tag `product:{id}`); price/stock/"member price" and cart count are **dynamic holes** in Suspense. Prerender the top ~10–50k products at build; generate the long tail **on demand** and cache.
- **Invalidation**: The catalog/PIM, pricing, and inventory services emit events → a webhook/consumer calls `revalidateTag('product:{id}', 'max')`. Stock and price for checkout are **always read live**.
- **Search and listing**: A dedicated search engine (Algolia/OpenSearch/Typesense), with URL-driven filters for SEO and cached popular queries.
- **Cart and checkout**: Fully dynamic, served from a separate scalable service. The cart lives server-side (Redis/DB), keyed by a cookie. Checkout pages are excluded from caching.
- **Infrastructure**: Global CDN with stale-while-revalidate, a shared Redis cache handler, autoscaling Next.js pods/functions in the region near the data, read replicas, queues for order processing, and **load shedding / waiting room** for extreme peaks.
- **SEO**: Server-rendered HTML for every product, canonical URLs, structured data (JSON-LD), sitemaps split into indexes, fast LCP.

### 2. Architecture

```mermaid
flowchart TB
    Users["Shoppers + crawlers"] --> CDN["Global CDN: static shells, assets, images, WAF, waiting room"]

    subgraph Web["Next.js storefront - autoscaled, region near data"]
        PDP["Product pages: PPR shell + dynamic holes"]
        PLP["Category and search pages"]
        Cart["Cart and checkout: dynamic, no-store"]
        Hooks["Revalidation webhooks"]
    end

    subgraph Services["Domain services"]
        Catalog["Catalog / PIM"]
        Pricing["Pricing + promotions"]
        Inventory["Inventory"]
        CartSvc["Cart service"]
        Orders["Order service"]
        SearchSvc["Search engine"]
        Personal["Personalization / recommendations"]
    end

    subgraph DataLayer["Data and infra"]
        Redis[("Redis: Next.js cache handler, sessions, cart")]
        PG[("PostgreSQL + replicas")]
        Queue["Queue: orders, emails, stock events"]
        ImgCDN["Image CDN + object storage"]
    end

    CDN -->|"miss or dynamic hole"| PDP
    CDN --> PLP
    CDN --> Cart
    PDP --> Catalog
    PDP --> Pricing
    PDP --> Inventory
    PDP --> Personal
    PLP --> SearchSvc
    Cart --> CartSvc
    Cart --> Orders
    Orders --> Queue
    Catalog -->|"product.updated"| Hooks
    Pricing -->|"price.changed"| Hooks
    Hooks -->|"revalidateTag"| Redis
    PDP --> Redis
    CartSvc --> Redis
    Orders --> PG
    CDN --> ImgCDN
```

**Explanation:** The CDN serves static shells, assets, and images for almost all traffic. Only dynamic holes (member price, stock badge, cart count) and checkout hit the Next.js servers. Catalog and pricing changes flow as events into revalidation webhooks, which invalidate the shared cache by tag. Orders are accepted quickly and processed asynchronously through a queue.

### 3. Product Page Implementation (Cache Components)

```tsx
// src/app/(store)/p/[slug]/page.tsx
import { Suspense } from 'react';
import type { Metadata } from 'next';
import { notFound } from 'next/navigation';
import { cacheLife, cacheTag } from 'next/cache';
import { catalog } from '@/features/catalog/server';
import { ProductGallery } from '@/features/catalog/components/product-gallery';
import { PriceAndStock } from '@/features/pricing/components/price-and-stock';
import { AddToCart } from '@/features/cart/components/add-to-cart';
import { Recommendations } from '@/features/recs/components/recommendations';

async function getProduct(slug: string) {
  'use cache';
  cacheLife('hours');
  const p = await catalog.getBySlug(slug);
  if (p) cacheTag('products', `product:${p.id}`);
  return p;
}

export async function generateStaticParams() {
  return (await catalog.topSellerSlugs(20_000)).map((slug) => ({ slug })); // the long tail renders on demand
}

export async function generateMetadata({ params }: { params: Promise<{ slug: string }> }): Promise<Metadata> {
  const { slug } = await params;
  const p = await getProduct(slug);
  if (!p) return {};
  return {
    title: p.name,
    description: p.seoDescription,
    alternates: { canonical: `/p/${p.slug}` },
    openGraph: { images: [{ url: p.images[0].url, width: 1200, height: 1200 }] },
  };
}

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const product = await getProduct(slug);
  if (!product) notFound();

  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'Product',
    name: product.name,
    sku: product.sku,
    image: product.images.map((i) => i.url),
    brand: { '@type': 'Brand', name: product.brand },
  };

  return (
    <main>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd).replace(/</g, '\\u003c') }}
      />
      <ProductGallery images={product.images} name={product.name} />   {/* LCP in static shell */}
      <h1>{product.name}</h1>

      <Suspense fallback={<div className="h-16" aria-busy="true" />}>
        <PriceAndStock productId={product.id} />    {/* dynamic: member price, live stock */}
      </Suspense>

      <AddToCart productId={product.id} />          {/* small client island */}

      <Suspense fallback={<div className="h-72" aria-busy="true" />}>
        <Recommendations productId={product.id} />  {/* dynamic, slowest, below the fold */}
      </Suspense>
    </main>
  );
}
```

```tsx
// src/features/pricing/components/price-and-stock.tsx — dynamic hole
import { cookies } from 'next/headers';
import { pricing, inventory } from '@/features/pricing/server';

export async function PriceAndStock({ productId }: { productId: string }) {
  const tier = (await cookies()).get('member_tier')?.value; // personalization (verified server-side in pricing)
  const [price, stock] = await Promise.all([pricing.quote(productId, tier), inventory.availability(productId)]);
  return (
    <div>
      <p className="text-2xl font-bold">{price.formatted}</p>
      {price.memberDiscount && <p>Member price applied</p>}
      <p>{stock.inStock ? `In stock${stock.lowStock ? ' (only a few left)' : ''}` : 'Out of stock'}</p>
    </div>
  );
}
```

### 4. Code Explanation

- **`getProduct` with `'use cache'`**: Product content is cached for hours and tagged per product, so a catalog event can invalidate exactly one product.
- **`generateStaticParams` top 20k**: Builds stay fast; other products are generated on first request and then served from cache.
- **JSON-LD**: Structured data for rich results. Escaping `<` prevents breaking out of the script tag.
- **Static shell**: Gallery (LCP), title, and Add to Cart are instant from the CDN. **Dynamic holes** contain the price/stock and recommendations, streamed per request.
- **Price/stock never cached in the shared cache** when personalized. For anonymous users, a short `cacheLife('seconds')` cached quote could be used instead.
- **Checkout re-validates price and stock** server-side. The displayed price is never trusted.

### 5. Handling Black Friday (20× Traffic)

| Technique | Purpose |
|---|---|
| Pre-warm caches (crawl top pages after deploy) | Avoid cold-cache stampedes |
| `stale-while-revalidate` at CDN and in `cacheLife` | Serve stale content instead of failing |
| Autoscaling with headroom + pre-scaling before the event | Avoid scale-up lag |
| Queue-based order intake | Accept orders fast; process at a controllable rate |
| Inventory reservations with TTL in Redis | Prevent overselling under concurrency |
| Feature flags to disable expensive features (recommendations) | Load shedding |
| Virtual waiting room at the CDN | Protect checkout capacity |
| Code freeze + load tests (k6/Gatling) at 2× expected peak | Confidence |
| Circuit breakers / timeouts on downstream services | Recommendations failing must not break product pages |

### 6. Search and Category Pages

- Category pages: cached by `(category, sort, page)` for common combinations; filters in the URL; `noindex` on deep filter combinations to avoid crawl traps; canonical tags to the base category.
- Search: client-side instant search (InstantSearch-style UI) + server-rendered results page for SEO and sharing.

### 7. Trade-offs

- **PPR vs fully dynamic PDP**: PPR gives CDN-speed TTFB but requires discipline about what goes in the shell. Fully dynamic is simpler but much more expensive at scale.
- **On-demand ISR for the long tail**: The first visitor to a rare product pays render cost. Acceptable, and mitigated by caching after the first request.
- **Event-driven revalidation** introduces eventual consistency: a price change takes seconds to propagate, but checkout always re-validates.

### 8. Common Mistakes

- Personalizing the entire page (cookie read in the layout), which turns every request dynamic and makes the CDN useless.
- Caching price/stock for logged-in users in shared caches.
- Building all 2M products at build time.
- Synchronous order processing with payment, ERP, and email in one request.
- No timeouts on recommendation APIs, so one slow dependency slows every page.

### 9. Interview Tip

Lead with **"maximize CDN hit ratio; isolate personalization into dynamic holes; invalidate by events."** Then address peak traffic with concrete mechanisms (pre-warming, SWR, queues, waiting rooms) and highlight that checkout always re-validates price and stock.

## Key Takeaways

- Use PPR: cached product shells + Suspense holes for price, stock, and personalization.
- Prebuild top sellers, render the long tail on demand, and invalidate per product via tags.
- Protect peaks with SWR, pre-warming, queues, load shedding, and waiting rooms.
- Keep checkout dynamic and authoritative; never trust cached prices.

## References

- [Next.js Docs: Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
- [Next.js Docs: generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params)
- [Next.js Docs: JSON-LD](https://nextjs.org/docs/app/guides/json-ld)
- [Next.js Commerce (reference storefront)](https://github.com/vercel/commerce)
- [Google Search Central: Product structured data](https://developers.google.com/search/docs/appearance/structured-data/product)
