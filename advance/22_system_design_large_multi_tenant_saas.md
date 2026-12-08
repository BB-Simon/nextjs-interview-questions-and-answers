# Question 22: System Design — How Would You Architect a Large Multi-Tenant SaaS Application with Next.js?

## Interview Question

Design a B2B project-management SaaS (think "Linear/Asana-like") built with Next.js. It must support thousands of organizations, custom subdomains (`acme.app.com`) and custom domains, SSO for enterprise customers, role-based permissions, per-tenant billing, an audit log, real-time updates, and strict tenant isolation. Explain the architecture, key decisions, and trade-offs.

## Answer

### 1. Short Answer

A pragmatic architecture:

- **Next.js App Router** as the web application and **BFF**: Server Components for reads through a **tenant-aware DAL**, Server Actions for mutations, Route Handlers for webhooks, the public API, and SSO callbacks.
- **Tenant resolution** in `proxy.ts` from host (subdomain/custom domain) → **rewrite** to `/[tenant]/...` routes. Membership is verified in the DAL (proxy only routes).
- **Data**: PostgreSQL with a **shared schema + `org_id` on every row + Row-Level Security**. Read replicas for heavy reads. An option to move large enterprise tenants to **dedicated databases** (cell-based) later.
- **Auth**: Server sessions (Redis), OIDC/SAML SSO per tenant (via an identity provider such as WorkOS/Auth0/Keycloak), SCIM provisioning, RBAC with permission checks in the DAL.
- **Async work**: Outbox → queue (SQS/Kafka/BullMQ) → workers for emails, webhooks, search indexing, exports, audit pipelines.
- **Real-time**: A separate WebSocket/SSE service (or managed Pusher/Ably/Liveblocks) subscribed to domain events; Next.js does not hold long-lived sockets in serverless.
- **Caching**: Per-tenant cache tags (`org:{id}:projects`), CDN for static/marketing, no shared caching of tenant HTML.
- **Billing**: Stripe with webhooks → entitlements table → feature gates in the DAL.
- **Observability and compliance**: OTel tracing, audit log (append-only), per-tenant rate limits, data residency options.

### 2. High-Level Architecture

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        Web["Browsers: acme.app.com, projects.customer.com"]
        APIc["API clients and integrations"]
    end

    subgraph Edge["Edge"]
        CDN["CDN + WAF: TLS for custom domains, static assets, bot protection"]
    end

    subgraph App["Next.js app - multiple regions or pods"]
        Proxy["proxy.ts: resolve host to tenant slug, rewrite, request ID"]
        RSC["Server Components: tenant-aware DAL reads"]
        SA["Server Actions: commands"]
        RH["Route Handlers: public API v1, SSO callbacks, Stripe webhooks"]
    end

    subgraph Core["Core services"]
        Auth["Identity: OIDC/SAML SSO, SCIM"]
        Realtime["Realtime gateway: WebSocket or SSE"]
        Workers["Workers: email, webhooks, search indexing, exports"]
        Queue["Queue / event bus"]
    end

    subgraph Data["Data"]
        PG[("PostgreSQL primary: shared schema + RLS")]
        RR[("Read replicas")]
        Redis[("Redis: sessions, cache handler, rate limits, pub/sub")]
        Search[("Search: OpenSearch or Typesense")]
        S3[("Object storage: attachments")]
        Audit[("Audit log store: append-only")]
    end

    Stripe["Stripe billing"]

    Web --> CDN --> Proxy
    APIc --> CDN
    Proxy --> RSC
    Proxy --> SA
    Proxy --> RH
    RSC --> RR
    RSC --> Redis
    SA --> PG
    SA -->|"outbox events"| Queue
    RH --> Auth
    Stripe -->|"webhooks"| RH
    Queue --> Workers
    Workers --> Search
    Workers --> Audit
    Queue --> Realtime
    Realtime -->|"push updates"| Web
    SA --> S3
```

**Explanation:** The CDN terminates TLS (including customer custom domains) and serves static assets. `proxy.ts` maps the host to a tenant and rewrites to tenant routes. Reads go through a tenant-aware DAL (replicas and cache); writes go to the primary and emit events via an outbox, so side effects (search, audit, realtime, webhooks) happen asynchronously and reliably. Real-time pushes come from a dedicated gateway, not from Next.js functions.

### 3. Key Design Decisions

#### 3.1 Tenancy model

| Option | Isolation | Cost/ops | When |
|---|---|---|---|
| **Shared DB, shared schema, `org_id` + RLS** | Logical | Lowest | Default for most SaaS |
| Schema per tenant | Better | Migrations × N | Few, large tenants |
| Database per tenant (cells) | Strongest | Highest | Enterprise, data residency, noisy neighbors |

Start with a shared schema + RLS, and design the DAL so the **connection is chosen per tenant** (`getDb(tenant)`). That makes moving a large tenant to its own cell a configuration change.

#### 3.2 Routing and custom domains

```ts
// src/proxy.ts
import { NextResponse, type NextRequest } from 'next/server';
import { resolveTenantByHost } from '@/shared/server/tenancy/resolve'; // Redis/edge-config lookup, cached

const ROOT_DOMAIN = process.env.ROOT_DOMAIN!; // app.com

export async function proxy(req: NextRequest) {
  const host = req.headers.get('host')!.toLowerCase();
  const url = req.nextUrl;

  if (host === ROOT_DOMAIN || host === `www.${ROOT_DOMAIN}`) {
    return NextResponse.next(); // marketing site and login
  }

  const tenantSlug = host.endsWith(`.${ROOT_DOMAIN}`)
    ? host.slice(0, -(`.${ROOT_DOMAIN}`.length))
    : await resolveTenantByHost(host); // custom domain mapping

  if (!tenantSlug) return NextResponse.rewrite(new URL('/tenant-not-found', req.url));

  // /projects → /t/acme/projects (internal route; URL in the browser stays the same)
  return NextResponse.rewrite(new URL(`/t/${tenantSlug}${url.pathname}${url.search}`, req.url));
}

export const config = { matcher: ['/((?!_next/|api/webhooks|favicon.ico).*)'] };
```

```text
src/app/
├── (marketing)/page.tsx                 # app.com
├── t/[tenant]/(workspace)/layout.tsx    # tenant shell
├── t/[tenant]/(workspace)/projects/[projectId]/page.tsx
└── api/
    ├── v1/[...path]/route.ts            # public REST API (token auth, per-tenant rate limit)
    ├── auth/sso/callback/route.ts
    └── webhooks/stripe/route.ts
```

#### 3.3 Tenant-aware DAL (authorization + isolation)

```ts
// src/shared/server/tenancy/context.ts
import 'server-only';
import { cache } from 'react';
import { notFound } from 'next/navigation';
import { verifySession } from '@/shared/server/auth/session';
import { getControlDb } from '@/shared/server/db/control';
import { getTenantDb } from '@/shared/server/db/router'; // shared cluster or dedicated cell

export const getTenant = cache(async (slug: string) => {
  const session = await verifySession();
  const membership = await getControlDb().query.memberships.findFirst({
    where: (m, { and, eq }) => and(eq(m.userId, session.userId), eq(m.orgSlug, slug)),
    with: { org: { columns: { id: true, plan: true, cell: true, region: true } } },
  });
  if (!membership) notFound();
  return {
    userId: session.userId,
    role: membership.role,
    org: membership.org,
    db: getTenantDb(membership.org.cell), // connection routing for cell-based scaling
  };
});
```

#### 3.4 Entitlements (billing → features)

```ts
// src/shared/server/billing/entitlements.ts
import 'server-only';
const PLAN_LIMITS = {
  free: { projects: 3, sso: false, auditLogDays: 7 },
  pro: { projects: 100, sso: false, auditLogDays: 90 },
  enterprise: { projects: Infinity, sso: true, auditLogDays: 365 },
} as const;

export function entitlementsFor(plan: keyof typeof PLAN_LIMITS) {
  return PLAN_LIMITS[plan];
}
// Stripe webhook → update org.plan → updateTag/revalidateTag(`org:${id}`) → gates re-evaluated
```

#### 3.5 Reliable side effects with the outbox pattern

```ts
// Inside a command (Server Action → service)
await db.transaction(async (tx) => {
  const task = await tx.insert(tasks).values({ orgId, projectId, title }).returning();
  await tx.insert(outbox).values({ orgId, type: 'task.created', payload: task[0] }); // same transaction
});
// A relay process reads the outbox → publishes to the queue → realtime, search, audit, webhooks
```

### 4. Code Explanation

- **Proxy rewrite**: Keeps clean customer-facing URLs while routing internally by tenant slug. Tenant lookup for custom domains must be **fast and cached** (Redis or edge config), because proxy runs on every request.
- **`getTenant`**: Membership is verified from the session; non-members get 404. It returns a **tenant-routed DB handle**, so the code doesn't care whether the tenant lives in the shared cluster or a dedicated cell.
- **Entitlements**: Plan limits checked server-side in the DAL (not just hidden UI). Billing webhooks update plans and invalidate caches.
- **Outbox**: Guarantees that every committed write produces its event (no "DB updated but notification lost"), while keeping requests fast.

### 5. Scaling and Reliability

- **Stateless Next.js pods** (or serverless) behind the CDN; shared cache handler in Redis; build once and deploy many.
- **Read scaling**: replicas plus caching (per-tenant tags); **write scaling**: cells/sharding by tenant when necessary.
- **Noisy neighbors**: per-tenant rate limits, query timeouts, per-tenant queue partitions, and cells for very large customers.
- **Multi-region**: Start single-region near the DB with a global CDN; add regional cells for data residency (EU tenants in an EU cell).
- **Zero-downtime migrations**: expand → migrate → contract; backward-compatible deploys.

### 6. Trade-offs to Discuss

| Decision | Benefit | Cost |
|---|---|---|
| Next.js as BFF (not a separate API for the web) | Fewer hops, type safety, faster iteration | Public API needs a separate, versioned surface (Route Handlers or a dedicated service) |
| Shared schema + RLS | Simple ops, cheap | Strict discipline; RLS performance tuning |
| Separate realtime service | Scales independently, works with serverless | Extra infrastructure |
| Outbox + queue | Reliable side effects | Eventual consistency in search, notifications |
| Managed identity provider for SSO/SCIM | Months of work saved, compliance | Vendor cost and lock-in |

### 7. Common Mistakes

- Trusting the subdomain alone for authorization (a user from tenant A requesting `b.app.com`).
- Caching tenant pages at the CDN.
- Running WebSockets inside serverless Next.js functions.
- Synchronous side effects in Server Actions (email, search indexing) that slow requests and fail partially.
- No path to isolate a large tenant (everything hard-wired to one DB).

### 8. Interview Tip

Structure your answer as **request path → tenancy → data → auth → async → real-time → scaling → trade-offs**. Explicitly separate **routing (proxy)** from **authorization (DAL)**, and show you've planned a migration path to cells.

## Key Takeaways

- Resolve tenants in proxy (routing) and authorize in the DAL (security).
- Shared schema + `org_id` + RLS is a good default; design for moving big tenants to cells.
- Use outbox + queue for reliable side effects; use a dedicated service for real-time.
- Cache per tenant, never share tenant HTML at the CDN, and enforce entitlements server-side.

## References

- [Next.js Docs: Multi-tenant guide](https://nextjs.org/docs/app/guides/multi-tenant)
- [Next.js Docs: proxy.js (rewrites)](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
- [Vercel Platforms Starter Kit (multi-tenant reference)](https://github.com/vercel/platforms)
- [microservices.io: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [PostgreSQL: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
