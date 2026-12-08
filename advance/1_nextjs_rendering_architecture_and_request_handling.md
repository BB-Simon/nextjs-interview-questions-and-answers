# Question 1: How Does Next.js Handle an Incoming HTTP Request? Explain the Rendering Architecture End to End.

## Interview Question

Describe, at a senior level, what happens inside Next.js from the moment an HTTP request hits the server until the browser shows an interactive page. Include routing, proxy, caching layers, Server Component rendering, HTML generation, streaming, and hydration.

## Answer

### 1. Short Answer

A request flows through a pipeline of layers, each able to short-circuit:

1. **Edge/CDN** serves cached static output if possible.
2. The **Next.js server** applies `next.config` **headers/redirects/rewrites**, then runs **`proxy.ts`** (middleware before v16).
3. The **router** resolves the URL against the route manifest (filesystem routes, `beforeFiles`/`afterFiles`/`fallback` rewrites, dynamic segments) and determines the **route type**: static asset, Route Handler, page, Server Action, or image optimization.
4. For pages, the **Full Route Cache** is checked (static/ISR output). On a miss or a dynamic route, the **App Router renderer** builds the segment tree (layouts → templates → boundaries → page).
5. **React's RSC renderer** executes Server Components, which consult Request Memoization, the Data Cache, and `'use cache'` entries, and produces the **RSC Payload stream**.
6. **React DOM's server renderer** consumes that stream, renders Client Components to HTML, and **streams HTML** with Suspense fallbacks; resolved boundaries are flushed later with inline swap scripts. The RSC Payload is inlined for hydration.
7. The **browser** paints HTML progressively, loads client chunks, reconstructs the tree from the payload, and **hydrates** Client Components selectively.
8. Subsequent navigations use the **client router**: prefetching, the Router Cache, and payload-only fetches.

### 2. Detailed Explanation

#### Request routing order (simplified)

1. `headers` from `next.config`
2. `redirects` from `next.config`
3. `proxy.ts` (can redirect, rewrite, set headers/cookies, or respond)
4. `beforeFiles` rewrites
5. Filesystem routes: `public/`, `_next/static`, pages, and app routes
6. `afterFiles` rewrites
7. Dynamic routes (`[slug]`)
8. `fallback` rewrites

#### Route types the server distinguishes

| Request | Handler |
|---|---|
| `/_next/static/*` | Immutable static asset (hashed) |
| `/_next/image?url=…` | Image optimizer |
| `POST` with `Next-Action` header | Server Action invocation (then re-render) |
| Request with `RSC: 1` header | App Router payload-only render (client navigation / prefetch) |
| `app/**/route.ts` | Route Handler |
| `app/**/page.tsx` | Page render (HTML + payload) |

#### Rendering phases

- **RSC phase** (in the `react-server` module condition): Executes Server Components. Client Components are **not executed** here; they are emitted as references.
- **SSR phase** (classic React DOM): Turns the RSC stream + Client Component code into HTML. Client Components **are executed** here, once, to produce HTML.
- **Hydration phase** (browser): Client Components execute again and attach to the DOM.

So a Client Component's render function runs twice for the first page view (SSR + browser), and a Server Component's runs **once** (RSC phase only).

### 3. Visual Explanation — Request Lifecycle

```mermaid
flowchart TB
    subgraph Edge["Edge / CDN"]
        CDN{"Cached static response?"}
    end

    subgraph Server["Next.js Server - Node.js"]
        Cfg["next.config headers and redirects"]
        Proxy["proxy.ts"]
        Router{"Route resolution"}
        Static["Static asset handler"]
        RH["Route Handler"]
        SA["Server Action executor"]
        FRC{"Full Route Cache hit?"}
        Tree["Build segment tree: layouts, templates, boundaries, page"]
        RSC["RSC renderer: execute Server Components"]
        Caches["Request Memoization + Data Cache + use cache"]
        SSR["React DOM SSR: render Client Components to HTML"]
    end

    subgraph Browser["Browser"]
        Paint["Progressive paint of streamed HTML"]
        Chunks["Load client JS chunks"]
        Hydrate["Selective hydration"]
        NavRouter["Client router + Router Cache"]
    end

    DB[("Databases, APIs")]

    Req["HTTP request"] --> CDN
    CDN -->|"hit"| Paint
    CDN -->|"miss"| Cfg --> Proxy --> Router
    Router -->|"asset"| Static
    Router -->|"route.ts"| RH
    Router -->|"Next-Action POST"| SA
    SA --> Tree
    Router -->|"page"| FRC
    FRC -->|"hit"| Paint
    FRC -->|"miss or dynamic"| Tree
    Tree --> RSC
    RSC <--> Caches
    Caches <--> DB
    RSC -->|"Flight stream"| SSR
    SSR -->|"HTML stream + inlined payload"| Paint
    Paint --> Chunks --> Hydrate --> NavRouter
    NavRouter -->|"RSC: 1 requests for navigation"| Router
```

**Explanation:** Each layer can answer without involving the next. Static content may never reach the server; static routes may never render. When rendering is required, Server Components run first and produce a Flight stream, which the SSR layer converts to HTML while streaming. Server Actions are routed to an executor, and the result re-enters the render pipeline so the response carries both the action result and the updated UI. After hydration, the client router talks to the server with payload-only requests.

### 4. Sequence of a Dynamic Request with Streaming

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js
    participant R as RSC Renderer
    participant H as HTML Renderer
    participant D as Data

    B->>N: GET /orders
    N->>N: config rules, proxy.ts, route match
    N->>R: render tree for /orders
    R->>D: layout data, cached
    R->>D: page data, dynamic
    R-->>H: Flight rows for shell + Suspense placeholders
    H-->>B: HTML shell chunk with fallbacks
    D-->>R: slow data resolved
    R-->>H: Flight rows for resolved boundary
    H-->>B: HTML chunk + swap script + payload rows
    B->>B: hydrate shell, then boundary when ready
```

**Explanation:** The two renderers are pipelined: HTML generation starts as soon as the first Flight rows exist. Slow data never blocks the shell; it arrives as later chunks.

### 5. Practical Example — Observing the Pipeline

```ts
// instrumentation.ts — trace every request phase with OpenTelemetry
import { registerOTel } from '@vercel/otel';

export function register() {
  registerOTel({ serviceName: 'storefront' });
}
```

With OpenTelemetry enabled, Next.js emits spans such as `BaseServer.handleRequest`, `AppRender.getBodyResult`, `NextNodeServer.findPageComponents`, and `fetch` spans for each upstream call. That gives you a waterfall of the pipeline per request in Jaeger, Honeycomb, Datadog, etc.

```ts
// proxy.ts — measure time-to-route and tag requests
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  const requestId = crypto.randomUUID();
  const headers = new Headers(request.headers);
  headers.set('x-request-id', requestId);            // forwarded to the app
  const res = NextResponse.next({ request: { headers } });
  res.headers.set('x-request-id', requestId);        // returned to the client
  return res;
}
```

### 6. Code Explanation

- **`registerOTel`**: Instruments Next.js's built-in spans. `instrumentation.ts`'s `register()` runs once per server instance at startup.
- **Request ID propagation**: `NextResponse.next({ request: { headers } })` forwards modified **request** headers to the rendering layer (readable via `headers()`), while `res.headers` sets **response** headers. Correlating logs across proxy, render, and upstream services is crucial for production debugging.

### 7. Senior-Level Insights

- **Two render passes**: RSC then SSR. Expensive Client Components cost twice on first load (server + hydration). Keep them light.
- **Payload duplication**: On first load the RSC Payload is inlined alongside HTML; huge Client Component props double page weight.
- **Short-circuit layers** are where performance comes from: CDN → Full Route Cache → Data Cache → source.
- **Server Actions re-enter the render pipeline**: Revalidation inside an action returns fresh UI in the same response.
- **Streaming status codes**: Once the shell flushes, status and headers are fixed. Do auth redirects and 404 checks early (proxy or before the first Suspense boundary).
- **Runtime**: Since Next.js 16, `proxy.ts` runs on Node.js. Pages and handlers default to Node.js, and the Edge runtime is opt-in per route.

### 8. Common Mistakes

- Thinking every request renders React (static and cached routes don't).
- Doing heavy DB work in `proxy.ts`, which runs before every matched request, including prefetches.
- Assuming Client Components only run in the browser.
- Ignoring the cost of the inlined payload.

### 9. Interview Tip

Draw the pipeline as **"layers that can short-circuit"** and name the **two render phases (RSC → SSR)**. Connect it to operational concerns: tracing with OpenTelemetry, request IDs, and why proxy must stay cheap.

## Key Takeaways

- Requests pass through CDN → config rules → proxy → router → caches → RSC render → SSR → browser.
- Server Components execute once (RSC phase); Client Components execute in SSR and in the browser.
- HTML and RSC Payload are streamed; Suspense boundaries flush independently.
- Instrumentation (OpenTelemetry) exposes the pipeline for debugging.

## References

- [Next.js Docs: Server and Client Components — how they work](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js Docs: proxy.js](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
- [Next.js Docs: rewrites (order of execution)](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites)
- [Next.js Docs: OpenTelemetry](https://nextjs.org/docs/app/guides/open-telemetry)
