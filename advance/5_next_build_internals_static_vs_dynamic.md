# Question 5: What Happens During `next build`, and How Does Next.js Decide Between Static and Dynamic Routes?

## Interview Question

Walk through the production build pipeline of a Next.js App Router application. How does Next.js determine whether a route is static, dynamic, or partially prerendered? How are static assets generated and served, and what does the `.next` output contain?

## Answer

### 1. Short Answer

`next build`:

1. Loads config and environment (`.env.production`, `NEXT_PUBLIC_*` inlined).
2. **Compiles** with Turbopack (default in Next.js 16) into multiple targets: **server (react-server condition)**, **SSR (client graph on the server)**, **browser client**, and **edge** (if used), generating client/server reference manifests.
3. **Type-checks** and generates route types.
4. **Collects page data**: runs `generateStaticParams` and analyzes each route.
5. **Prerenders**: renders each route at build time. If rendering completes without touching request-time data, the result (HTML + RSC Payload) is saved as **static**. If it encounters a Dynamic API, uncached data, or `force-dynamic`, the route is marked **dynamic**. With Cache Components, it saves a **static shell** and marks Suspense holes as dynamic (**Partial Prerendering**).
6. Emits **hashed static assets** (`/_next/static/...`), manifests, and server bundles to `.next/`, plus a route summary table.

The static/dynamic decision is **empirical**: Next.js *tries to prerender* and watches which APIs are used. It is not a guess from source code.

### 2. Detailed Explanation

#### 2.1 Static vs dynamic detection mechanics

During prerendering, Next.js runs routes with a special **"prerender" request context**:

- **Dynamic APIs** (`cookies()`, `headers()`, `searchParams`, `connection()`, `draftMode()`) throw or postpone internally when called during a static prerender. This signals "this route needs a request."
- **`fetch` with `no-store`** (or uncached `fetch` in 15+ when nothing makes the route static) does the same.
- In the **classic model**, any such signal makes **the whole route** dynamic (`ƒ`).
- With **Cache Components**, React's **prerender with postponement** lets Next.js keep everything rendered up to the nearest `<Suspense>` boundary, so the shell is static and only the boundary is dynamic (`◐`). Accessing request data **outside** any boundary fails the build, with an error pointing to the component.

#### 2.2 Build output (`.next/`)

| Path | Contents |
|---|---|
| `.next/static/chunks/` | Hashed client JS chunks (immutable caching) |
| `.next/static/media/` | Fonts and imported images |
| `.next/static/css/` | Extracted CSS |
| `.next/server/app/` | Server bundles per route + **prerendered HTML and `.rsc` payloads** for static routes |
| `.next/server/*manifest*.json` | Route, client reference, server reference, middleware/proxy, and image manifests |
| `.next/cache/` | Build cache, fetch cache (default disk-based Data Cache/ISR store when self-hosting) |
| `.next/standalone/` | (`output: 'standalone'`) Minimal server + traced `node_modules` |
| `.next/BUILD_ID` | Build identifier (used for asset paths and skew detection) |

#### 2.3 Output modes

| Mode | Use |
|---|---|
| Default | `next start` / platform adapters |
| `output: 'standalone'` | Docker and self-hosting: copies only required files using file tracing |
| `output: 'export'` | Pure static site: no server features (no ISR, cookies, Server Actions, Route Handlers except static GET) |

### 3. Visual Explanation — Build Pipeline

```mermaid
flowchart TB
    Start["next build"] --> Env["Load next.config + env, inline NEXT_PUBLIC values"]
    Env --> Compile["Turbopack compile"]
    Compile --> G1["Server graph: react-server"]
    Compile --> G2["SSR graph: client components on server"]
    Compile --> G3["Browser graph: client chunks"]
    G1 --> Man["Client and server reference manifests"]
    G3 --> Man
    Man --> TS["Type check + route types"]
    TS --> Params["Run generateStaticParams per dynamic route"]
    Params --> Pre["Attempt prerender of every route and param set"]
    Pre --> Q{"Request-time data accessed?"}
    Q -->|"no"| S["Static: write HTML + RSC payload"]
    Q -->|"yes, classic model"| D["Dynamic: render per request"]
    Q -->|"yes, inside Suspense with Cache Components"| P["Partial: static shell + dynamic holes"]
    S --> Out[".next output + route table"]
    D --> Out
    P --> Out
```

**Explanation:** Compilation produces three graphs and manifests linking them. Then Next.js actually runs every route in a prerender context. What happens during that run (no request data, request data, or request data only inside Suspense) decides how each route is classified and stored.

### 4. How Static Assets Are Served

```mermaid
flowchart LR
    Build["Build output"] --> Hashed["/_next/static/* hashed files"]
    Build --> Pub["public/* files"]
    Build --> Pre["Prerendered HTML + RSC"]
    Hashed -->|"Cache-Control: public, max-age=31536000, immutable"| CDN["CDN"]
    Pub -->|"conservative caching, no hash"| CDN
    Pre -->|"s-maxage / stale-while-revalidate per revalidate setting"| CDN
    CDN --> Users["Users"]
```

**Explanation:** Content-hashed assets can be cached forever because any change produces a new filename. Prerendered pages are cached at the CDN according to their revalidation settings. Next.js emits `s-maxage` and `stale-while-revalidate` headers that platforms and CDNs can honor. Public files are not hashed, so they use short cache lifetimes.

### 5. Practical Example — Enforcing Expectations in CI

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'standalone',
  deploymentId: process.env.DEPLOYMENT_ID, // asset/version-skew protection across instances
  generateBuildId: async () => process.env.GIT_SHA ?? null, // consistent ID across instances
};

export default nextConfig;
```

```tsx
// app/(marketing)/pricing/page.tsx
export const dynamic = 'error'; // classic model: fail build if this page becomes dynamic
export default function Pricing() {
  return <h1>Pricing</h1>;
}
```

```bash
# CI: fail if a route expected to be static is reported as dynamic
next build | tee build.log
grep -E "ƒ /(pricing|about)\b" build.log && echo "Marketing page became dynamic!" && exit 1 || true
```

### 6. Code Explanation

- **`output: 'standalone'`**: Uses `@vercel/nft` file tracing to copy only the files the server needs, which shrinks Docker images.
- **`deploymentId`**: Appended to asset requests so the server can detect clients from older deployments and force hard navigation instead of failing to load missing chunks.
- **`generateBuildId`**: Ensures every instance built from the same commit has the same build ID. This matters when you build per-container instead of once.
- **`dynamic = 'error'`**: Turns an accidental dynamic API usage into a build failure.
- **CI grep**: A simple guardrail on the build summary; teams often parse `.next` manifests for more robust checks.

### 7. Senior-Level Considerations

- **Build once, deploy many**: `NEXT_PUBLIC_*` are inlined at build time, so per-environment public config needs runtime injection (props from server env, or a config endpoint).
- **Build time grows** with `generateStaticParams` cardinality: prerender the top N, and let the rest be generated on demand (ISR).
- **Database access at build time**: Static prerendering runs your data code during CI. Ensure CI has network access to data sources, or mock/skip with an empty `generateStaticParams`.
- **Server Actions encryption key**: Generated per build. For multiple instances built separately, set `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` so closures encrypted by one instance can be decrypted by another.

### 8. Common Mistakes

- Assuming static detection is static analysis; it's based on runtime behavior during prerender.
- Building separately on each server (different build IDs, action keys, chunk hashes).
- Generating 1M static pages at build time.
- Using `output: 'export'` and expecting Server Actions or ISR.

### 9. Interview Tip

Emphasize that Next.js **"attempts to prerender every route and observes request-time API usage."** Then explain the three outcomes (static, dynamic, partial) and their storage in `.next/server/app`. Mention multi-instance build consistency (`deploymentId`, build ID, action encryption key).

## Key Takeaways

- `next build` compiles server, SSR, and browser graphs, then prerenders routes in a request-less context.
- Static vs dynamic is decided by actual Dynamic API and uncached data usage during prerender.
- Cache Components enable partial prerendering: static shell + Suspense holes.
- Hashed assets are immutable; prerendered output carries revalidation-based cache headers.

## References

- [Next.js Docs: next build (CLI)](https://nextjs.org/docs/app/api-reference/cli/next#next-build-options)
- [Next.js Docs: output](https://nextjs.org/docs/app/api-reference/config/next-config-js/output)
- [Next.js Docs: Self-hosting](https://nextjs.org/docs/app/guides/self-hosting)
- [Next.js Docs: Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
