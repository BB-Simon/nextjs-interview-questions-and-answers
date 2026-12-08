# Question 11: What Is Incremental Static Regeneration (ISR)?

## Interview Question

What is Incremental Static Regeneration (ISR)? How does it work, and how do you implement it in the App Router?

## Answer

### 1. Short Answer

**ISR** lets you keep the speed of static pages while still updating their content **after deployment, without rebuilding the whole site**. A static page is served from cache. After a configured time (time-based revalidation), or when you explicitly invalidate it (on-demand revalidation), Next.js regenerates the page **in the background** and replaces the cached version. Visitors always get a fast cached response. This is the **stale-while-revalidate** model.

### 2. Detailed Explanation

Pure SSG has a problem: an e-commerce site with 100,000 products can't rebuild everything each time a price changes. Pure SSR solves freshness but is slower and costs more. ISR sits between them:

- Pages are generated **statically**, at build time or on first request.
- Each page has a **revalidation period** or **cache tags**.
- When stale, the **next request still gets the stale page** immediately, and that request triggers regeneration in the background.
- Once regeneration succeeds, subsequent visitors get the fresh page. If it fails, the old page stays in place (resilience).

**Two kinds of revalidation:**

| Type | How | When to use |
|---|---|---|
| **Time-based** | `export const revalidate = 60` or `fetch(url, { next: { revalidate: 60 } })` | Content that changes on a schedule (news lists, exchange rates) |
| **On-demand** | `revalidatePath('/blog')` or `revalidateTag('posts', 'max')` from a Server Action or Route Handler | Content updated by an event (CMS publish webhook, admin edit) |

> **Version notes:**
> - Next.js 16 changed `revalidateTag` to accept a second argument, a **`cacheLife` profile** such as `'max'`, which gives stale-while-revalidate semantics. The single-argument form is deprecated.
> - Next.js 16 also added `updateTag(tag)` (Server Actions only) for "read-your-own-writes": it expires the cache immediately so the user who made the change sees it on the next render.
> - With Cache Components enabled, ISR is expressed with `'use cache'` + `cacheLife()` + `cacheTag()` instead of route segment config.

### 3. Why Do We Need It?

- **Performance at scale**: Millions of pages can be static without long build times. You prerender the top pages and generate the rest on demand.
- **Freshness**: Content updates within seconds or minutes, without redeploying.
- **Lower cost and better resilience**: Most requests are cache hits, and backend outages don't take the site down because the stale page is still served.

### 4. How Does It Work?

```mermaid
sequenceDiagram
    participant U1 as Visitor A
    participant U2 as Visitor B
    participant N as Next.js Cache
    participant S as Server Render
    participant CMS as CMS or DB

    Note over N: Page cached at T0 with revalidate of 60s
    U1->>N: GET /blog/post-1 at T0 + 30s
    N-->>U1: Cached page, fresh
    U2->>N: GET /blog/post-1 at T0 + 90s
    N-->>U2: Cached page, stale but served instantly
    N->>S: Trigger background regeneration
    S->>CMS: Fetch latest content
    CMS-->>S: Updated post
    S->>N: Store new HTML + RSC Payload
    Note over N: Next visitors receive the regenerated page
```

**Explanation:** Visitor A arrives within the revalidation window and gets the cached page. Visitor B arrives after the window expires: they still get the cached (stale) page instantly, and their request kicks off a background regeneration. The new version replaces the cache for all following visitors. Nobody waits for the regeneration.

**On-demand revalidation flow:**

```mermaid
flowchart LR
    Editor["Editor publishes in CMS"] --> Webhook["CMS webhook POST /api/revalidate"]
    Webhook --> Verify{"Verify secret"}
    Verify -->|"invalid"| Reject["401 Unauthorized"]
    Verify -->|"valid"| RT["revalidateTag posts"]
    RT --> Mark["Cache entries tagged posts marked stale"]
    Mark --> Next["Next request regenerates the page"]
```

**Explanation:** Instead of waiting for a timer, the CMS tells Next.js exactly when the content changed. Everything tagged `posts` is invalidated and regenerated on the next request.

### 5. Practical Example

**Time-based ISR for a blog:**

```tsx
// app/blog/[slug]/page.tsx
import { notFound } from 'next/navigation';

type Post = { slug: string; title: string; html: string };

export const revalidate = 300; // seconds: regenerate at most every 5 minutes

export async function generateStaticParams() {
  const posts: Post[] = await fetch('https://cms.example.com/posts?limit=50').then((r) => r.json());
  return posts.map((p) => ({ slug: p.slug })); // prebuild 50 latest posts
}

async function getPost(slug: string): Promise<Post | null> {
  const res = await fetch(`https://cms.example.com/posts/${slug}`, {
    next: { tags: ['posts', `post:${slug}`] }, // tags enable on-demand invalidation
  });
  if (res.status === 404) return null;
  if (!res.ok) throw new Error('CMS error');
  return res.json();
}

export default async function BlogPostPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPost(slug);
  if (!post) notFound();

  return (
    <article>
      <h1>{post.title}</h1>
      {/* Only render HTML you trust or have sanitized, see the security notes */}
      <div dangerouslySetInnerHTML={{ __html: post.html }} />
    </article>
  );
}
```

**On-demand revalidation via webhook:**

```ts
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const secret = request.headers.get('x-webhook-secret');
  if (secret !== process.env.CMS_WEBHOOK_SECRET) {
    return NextResponse.json({ message: 'Invalid secret' }, { status: 401 });
  }

  const { slug } = (await request.json()) as { slug?: string };

  revalidateTag('posts', 'max');                    // list pages and all posts
  if (slug) revalidateTag(`post:${slug}`, 'max');   // the specific post

  return NextResponse.json({ revalidated: true, now: Date.now() });
}
```

### 6. Code Explanation

- **`export const revalidate = 300`**: Route segment config. The page is static, and Next.js treats it as stale 300 seconds after generation.
- **`generateStaticParams`**: Pre-builds the 50 latest posts. Older posts are generated on their first request and then cached (because `dynamicParams` defaults to `true`).
- **`next: { tags: [...] }`**: Labels the cached fetch result so it can be invalidated precisely.
- **Route Handler**: Runs on the server. It verifies a shared secret (never trust unauthenticated webhooks), then calls `revalidateTag` with the `'max'` profile, which marks entries stale so the next visit triggers background regeneration.
- **Security**: `dangerouslySetInnerHTML` is only safe with trusted or sanitized HTML. Sanitize CMS content (for example with DOMPurify on the server) if editors can inject markup.

### 7. Best Practices

- Choose the revalidation time from business needs: how stale can this data be?
- Prefer **on-demand revalidation with tags** for CMS-driven content; keep a long time-based revalidation as a safety net.
- Use specific tags (`post:slug`) as well as broad tags (`posts`).
- Protect revalidation endpoints with secrets or signatures.
- When self-hosting on multiple instances, configure a **shared cache handler** (for example Redis); otherwise each instance has its own ISR cache.

### 8. Common Mistakes

- Expecting the **first** visitor after expiry to see fresh data. They see stale data; the regeneration happens in the background.
- Setting `revalidate = 1` "to be safe," which is effectively SSR with extra complexity.
- Calling `revalidateTag('posts')` with one argument in Next.js 16. It is deprecated; pass a profile such as `'max'`, or use `updateTag` inside Server Actions.
- Reading `cookies()` in an ISR page, which silently turns it into a dynamic route.
- Testing ISR in `next dev`. In development, pages render on every request; test with `next build && next start`.

### 9. Interview Tip

Describe ISR as **"static pages with stale-while-revalidate updates."** Explain both time-based and on-demand revalidation, and mention that the first request after expiry still gets the stale page. Many candidates get that detail wrong.

## Key Takeaways

- ISR updates static pages after deployment without full rebuilds.
- Time-based (`revalidate`) and on-demand (`revalidatePath`, `revalidateTag`) revalidation are both supported.
- Stale content is served while regeneration happens in the background.
- Next.js 16 changed `revalidateTag` (profile argument) and added `updateTag`.

## References

- [Next.js Docs: Incremental Static Regeneration](https://nextjs.org/docs/app/guides/incremental-static-regeneration)
- [Next.js Docs: revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)
- [Next.js Docs: updateTag](https://nextjs.org/docs/app/api-reference/functions/updateTag)
- [Next.js Docs: Route Segment Config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)
