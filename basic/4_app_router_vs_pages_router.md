# Question 4: What Is the App Router, and How Is It Different from the Pages Router?

## Interview Question

What is the App Router in Next.js? How does it differ from the Pages Router, and which one should you use for a new project?

## Answer

### 1. Short Answer

The **App Router** (the `app/` directory, introduced in Next.js 13 and stable since 13.4) is the modern Next.js routing system built on **React Server Components**, nested layouts, streaming with Suspense, and Server Actions. The **Pages Router** (the `pages/` directory) is the original system, in which every page is a Client Component rendered with SSR/SSG, and data is loaded with `getServerSideProps`, `getStaticProps`, and `getStaticPaths`. New projects should use the App Router. The Pages Router is still supported for existing applications.

### 2. Detailed Explanation

| Feature | Pages Router (`pages/`) | App Router (`app/`) |
|---|---|---|
| Default component type | Client Components (all JS shipped) | **Server Components** (zero JS by default) |
| Route definition | Every file is a route (`pages/about.tsx`) | Folders are routes; `page.tsx` makes them public |
| Layouts | Single `_app.tsx` + manual per-page layouts | Nested `layout.tsx` per segment, persistent state |
| Data fetching | `getServerSideProps`, `getStaticProps`, `getStaticPaths` | `async` components + `fetch`/DB calls, `generateStaticParams` |
| Loading UI | Manual | `loading.tsx` + Suspense streaming |
| Error handling | `_error.tsx`, `404.tsx`, `500.tsx` | `error.tsx`, `global-error.tsx`, `not-found.tsx` per segment |
| Mutations | API routes (`pages/api`) + client fetch | **Server Actions** + Route Handlers |
| API endpoints | `pages/api/*.ts` (`req`, `res` Node-style) | `app/**/route.ts` (Web `Request`/`Response`) |
| Head/SEO | `next/head` | Metadata API (`metadata`, `generateMetadata`) |
| Navigation hooks | `next/router` (`useRouter`) | `next/navigation` (`useRouter`, `usePathname`, `useSearchParams`) |
| Streaming | Limited | Built-in |
| Caching | Per page (ISR via `revalidate`) | Granular (`fetch` options, `'use cache'`, tags, paths) |

### 3. Why Was the App Router Created?

The Pages Router had architectural limits:

1. **All-or-nothing data fetching**: `getServerSideProps` ran once per page at the top. Components couldn't fetch their own data on the server, so data had to be prop-drilled.
2. **Everything was hydrated**: Even static content (blog text, footers) shipped JavaScript and was hydrated.
3. **No nested layouts**: Shared layouts re-rendered or required workarounds.
4. **Blocking rendering**: The whole page waited for the slowest data before sending HTML.

The App Router uses React 18/19 primitives (Server Components, Suspense, streaming, transitions) to solve each of these.

### 4. How Does It Work?

In the App Router, a request is served by composing segment files into a React tree on the server. Server Components render to an **RSC Payload**, which is used to generate HTML for the first load and to update the UI on client-side navigation. Layouts don't re-render when you navigate between sibling pages, and only the changed segment is fetched.

### 5. Practical Example — Same Page in Both Routers

**Pages Router:**

```tsx
// pages/posts/[id].tsx
import type { GetServerSideProps } from 'next';

type Post = { id: string; title: string; body: string };

export const getServerSideProps: GetServerSideProps<{ post: Post }> = async ({ params }) => {
  const res = await fetch(`https://api.example.com/posts/${params!.id}`);
  if (res.status === 404) return { notFound: true };
  const post: Post = await res.json();
  return { props: { post } };
};

export default function PostPage({ post }: { post: Post }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  );
}
```

**App Router:**

```tsx
// app/posts/[id]/page.tsx
import { notFound } from 'next/navigation';

type Post = { id: string; title: string; body: string };

export default async function PostPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const res = await fetch(`https://api.example.com/posts/${id}`);
  if (res.status === 404) notFound();
  if (!res.ok) throw new Error('Failed to fetch post');
  const post: Post = await res.json();

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  );
}
```

### 6. Code Explanation

- **Pages Router**: Data fetching is separated into `getServerSideProps`, which runs on the server per request and passes props to the component. The component itself is shipped to the client and hydrated, even though it has no interactivity.
- **App Router**: The component itself is `async` and fetches data inline. It is a Server Component, so no JS for it is sent to the browser. `notFound()` replaces `{ notFound: true }`.
- **Caching difference**: In Next.js 15+, this `fetch` is **not cached by default**, so the page renders dynamically per request. Add `next: { revalidate: N }` or `cache: 'force-cache'` (or use `'use cache'` with Cache Components) to make it static/ISR.

### 7. Visual Explanation

```mermaid
flowchart TB
    subgraph Pages["Pages Router"]
        P1["Request"] --> P2["getServerSideProps - fetch all data"]
        P2 --> P3["Render whole page to HTML"]
        P3 --> P4["Ship JS for ALL components"]
        P4 --> P5["Hydrate entire page"]
    end

    subgraph App["App Router"]
        A1["Request"] --> A2["Render Server Components - each fetches its own data"]
        A2 --> A3["Stream HTML progressively with Suspense"]
        A3 --> A4["Ship JS only for Client Components"]
        A4 --> A5["Hydrate only interactive islands"]
    end
```

**Explanation:** The Pages Router fetches data at the page level and hydrates everything. The App Router lets each component fetch its own data, streams parts of the page as they become ready, and hydrates only the components that need interactivity.

### 8. Migration and Coexistence

- Both routers can coexist in one project, which allows incremental migration route by route. A path must not be defined in both.
- `getServerSideProps` → `async` Server Component with dynamic data.
- `getStaticProps` → `async` Server Component with cached data (`force-cache`, `revalidate`, or `'use cache'`).
- `getStaticPaths` → `generateStaticParams`.
- `pages/api` → `app/**/route.ts` or Server Actions.
- `next/router` → `next/navigation`.

### 9. Best Practices

- Use the App Router for all new projects.
- Migrate high-value pages first and keep the rest in `pages/` until ready.
- Don't port Pages Router patterns verbatim. Rethink data fetching per component.

### 10. Common Mistakes

- Importing `useRouter` from `next/router` in the App Router. It must come from `next/navigation`.
- Trying to use `getServerSideProps` inside `app/`. It is silently ignored or causes errors.
- Assuming App Router pages are always dynamic, or always static. It depends on the APIs and caching used.
- Using `next/head` in the App Router instead of the Metadata API.

### 11. Interview Tip

Give the core difference in one sentence: **"The Pages Router renders pages; the App Router renders a tree of Server and Client Components with nested layouts and streaming."** Then mention one concrete migration mapping (`getStaticPaths` → `generateStaticParams`) to show practical experience.

## Key Takeaways

- The App Router is built on React Server Components, nested layouts, streaming, and Server Actions.
- The Pages Router uses page-level data functions and hydrates everything.
- Both can coexist for incremental migration.
- Navigation hooks come from `next/navigation` in the App Router.

## References

- [Next.js Docs: App Router](https://nextjs.org/docs/app)
- [Next.js Docs: Migrating from Pages to App Router](https://nextjs.org/docs/app/guides/migrating/app-router-migration)
- [Next.js Docs: Pages Router](https://nextjs.org/docs/pages)
