# Question 27: How Would You Deploy and Scale a Next.js Application to Millions of Users?

## Interview Question

Design the production deployment architecture for a Next.js application expected to serve millions of users. Compare deployment targets (Vercel/managed platforms, containers on Kubernetes, serverless), and explain the roles of the CDN, application servers, Redis, the database, CI/CD, zero-downtime deployments, version skew, and horizontal scaling.

## Answer

### 1. Short Answer

Scaling Next.js is mostly about **not doing work per request**:

- A **global CDN** serves hashed static assets (immutable), prerendered pages and PPR shells, and optimized images. It absorbs most traffic.
- **Stateless Next.js instances** (managed platform functions or containers) render dynamic content and run Server Actions and Route Handlers. Scale them horizontally; put them **in the region of the primary database**.
- **Shared state lives outside instances**: Redis for the Next.js cache handler (ISR/Data Cache/`'use cache'`), sessions, rate limits, and pub/sub; PostgreSQL (with a pooler and read replicas) for data; object storage for files.
- **Consistent builds**: Build **once**, run the same artifact everywhere, with a shared build ID / `deploymentId` and `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`.
- **Safe releases**: CI/CD with tests and performance checks, preview environments, blue/green or canary rollouts, **version-skew protection**, and instant rollback.
- **Observability and capacity**: OTel tracing, RED metrics, RUM, autoscaling on concurrency/latency, load testing, and SLO-based alerting.

### 2. Deployment Targets

| Target | Strengths | Watch-outs |
|---|---|---|
| **Vercel** (native platform) | Zero-config, global CDN, ISR/PPR/cache integration, skew protection, preview deployments | Cost at very high scale, vendor coupling, function limits |
| **Other managed platforms** (Netlify, AWS Amplify, Cloudflare via OpenNext adapters) | Managed infrastructure | Feature parity varies by adapter; verify ISR, PPR, and image support |
| **Containers** (Kubernetes, ECS, Cloud Run) with `output: 'standalone'` | Full control, predictable cost, long-running processes (SSE), private networking | You operate the CDN integration, cache handler, scaling, and skew handling |
| **Static export** (`output: 'export'`) | Cheapest, any static host | No server features |

> Next.js 16 continues work on a stable **Build Adapters API** so platforms can integrate deeply without forking. Check the current docs for adapter status.

### 3. Reference Architecture (Self-Hosted on Kubernetes)

```mermaid
flowchart TB
    Users["Millions of users"] --> DNS["DNS + Anycast"]
    DNS --> CDN["Global CDN + WAF: static assets, HTML shells, images, bot and DDoS protection"]

    subgraph Region["Primary region"]
        LB["Load balancer / Ingress"]
        subgraph K8s["Kubernetes: Next.js standalone pods, HPA autoscaling"]
            Pod1["Pod 1"]
            Pod2["Pod 2"]
            PodN["Pod N"]
        end
        Redis[("Redis cluster: cache handler, sessions, rate limits, pub/sub")]
        Pooler["PgBouncer"]
        PG[("PostgreSQL primary")]
        RR[("Read replicas")]
        Queue["Queue + workers: emails, exports, webhooks"]
    end

    Assets[("Object storage: static assets of current + previous builds, user uploads")]
    Obs["Observability: OTel collector, logs, metrics, alerts"]

    CDN -->|"dynamic or miss"| LB
    CDN -->|"/_next/static"| Assets
    LB --> Pod1
    LB --> Pod2
    LB --> PodN
    Pod1 --> Redis
    Pod2 --> Redis
    PodN --> Redis
    Pod1 --> Pooler
    Pod2 --> Pooler
    PodN --> Pooler
    Pooler --> PG
    Pooler --> RR
    Pod1 --> Queue
    Pod1 -.-> Obs
    Pod2 -.-> Obs
    PodN -.-> Obs
```

**Explanation:** The CDN handles assets (served straight from object storage, which keeps old builds' assets for skew protection), cached pages, and images. Only dynamic work reaches the region. Pods are stateless and autoscaled. All shared state (cache entries, tag invalidations, sessions, rate-limit counters) is in Redis, and database connections go through a pooler with replicas for read scaling. Background work is offloaded to queues.

### 4. Practical Example

#### Dockerfile (standalone output)

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

FROM node:22-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ARG GIT_SHA
ENV GIT_SHA=$GIT_SHA NEXT_TELEMETRY_DISABLED=1
RUN corepack enable && pnpm build   # next build with output: 'standalone'

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production PORT=3000 HOSTNAME=0.0.0.0
RUN addgroup -S nodejs && adduser -S nextjs -G nodejs
COPY --from=build --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=build --chown=nextjs:nodejs /app/.next/static ./.next/static
COPY --from=build --chown=nextjs:nodejs /app/public ./public
USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

#### `next.config.ts` for multi-instance production

```ts
import path from 'node:path';
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'standalone',
  generateBuildId: async () => process.env.GIT_SHA!,
  deploymentId: process.env.GIT_SHA,                          // version-skew protection
  assetPrefix: process.env.ASSET_PREFIX,                      // e.g. https://static.example.com
  cacheHandler: path.resolve('./cache/redis-handler.mjs'),    // shared ISR/Data Cache
  cacheMaxMemorySize: 0,
  poweredByHeader: false,
  compress: false,                                            // let the CDN/ingress compress (br/gzip)
};

export default nextConfig;
```

#### Kubernetes autoscaling and health checks (excerpt)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web }
spec:
  replicas: 6
  strategy: { type: RollingUpdate, rollingUpdate: { maxUnavailable: 0, maxSurge: 25% } }
  template:
    spec:
      containers:
        - name: web
          image: registry.example.com/web:3f2c9e1
          resources:
            requests: { cpu: "500m", memory: "768Mi" }
            limits: { memory: "1536Mi" }
          env:
            - { name: NODE_OPTIONS, value: "--max-old-space-size=1200" }
            - name: NEXT_SERVER_ACTIONS_ENCRYPTION_KEY
              valueFrom: { secretKeyRef: { name: next-secrets, key: actions-key } }
          readinessProbe: { httpGet: { path: /api/health, port: 3000 }, periodSeconds: 5 }
          livenessProbe: { httpGet: { path: /api/health, port: 3000 }, periodSeconds: 15 }
          lifecycle:
            preStop: { exec: { command: ["sh", "-c", "sleep 10"] } }  # drain in-flight/streaming requests
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: web }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: web }
  minReplicas: 6
  maxReplicas: 60
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
```

#### CI/CD pipeline

```mermaid
flowchart LR
    PR["Pull request"] --> CI["Lint, typecheck, unit tests"]
    CI --> Build["next build once: image tagged with Git SHA"]
    Build --> Checks["Build output check: static routes, bundle budgets, Lighthouse CI"]
    Checks --> Preview["Preview environment + E2E tests, Playwright"]
    Preview --> Merge["Merge to main"]
    Merge --> Assets["Upload static assets to object storage, keep previous versions"]
    Assets --> Canary["Canary 5 percent, watch error rate and p95"]
    Canary -->|"healthy"| Full["Roll out 100 percent"]
    Canary -->|"regression"| Rollback["Automatic rollback"]
    Full --> Migrate["Contract phase of DB migrations later"]
```

**Explanation:** The image is built once and promoted through environments unchanged. Static assets are uploaded before the rollout and old ones are kept, so clients still running the previous version can load their chunks (version skew). A canary validates real traffic before full rollout. Database migrations follow expand/contract, so old and new code both work during the transition.

### 5. Code Explanation

- **Standalone Docker image**: Only traced dependencies are included, the process runs as a non-root user, and the static folder is copied alongside (or uploaded to a CDN and referenced via `assetPrefix`).
- **`generateBuildId` + `deploymentId`**: Identical across pods; `deploymentId` lets Next.js detect clients on old deployments and fall back to hard navigation instead of failing on missing chunks.
- **Shared cache handler + `cacheMaxMemorySize: 0`**: Consistent caches across pods.
- **`maxUnavailable: 0` + readiness probes + `preStop` sleep**: Zero-downtime rolling updates that let long streaming responses finish.
- **`NODE_OPTIONS` heap size** aligned with container memory limits to avoid OOM kills.
- **HPA**: Scales on CPU (or better, on concurrency/latency via custom metrics).

### 6. Scaling to Millions: Checklist

- **CDN hit ratio > 90%** for anonymous traffic (static/PPR shells, images, assets).
- **Per-request work budget**: Cache data (`'use cache'`, tags), avoid waterfalls, stream.
- **Database**: Pooler, read replicas, indexes, query timeouts, caching hot reads in Redis, and eventually partitioning or sharding by tenant/region.
- **Async everything non-critical**: Queues for emails, webhooks, analytics (`after()`).
- **Multi-region** when latency or residency requires it: replicate read paths, route writes to the primary (or adopt regional cells).
- **Load testing** at 2–3× expected peak, including cache-cold scenarios.
- **Security at scale**: WAF, bot management, rate limiting, DDoS protection at the edge.
- **Cost controls**: Watch function/compute duration per route; accidental dynamic routes are the most common cost spike.

### 7. Common Mistakes

- Building the app separately on each server.
- Default per-instance caches behind a load balancer.
- Deleting old static assets on deploy (`ChunkLoadError` for active users).
- Serving static assets through Node instead of the CDN.
- No connection pooling with autoscaling (DB connection storms).
- Scaling on CPU alone for I/O-bound workloads.

### 8. Interview Tip

Anchor your answer on **"push work to the CDN and caches, keep instances stateless, centralize shared state, and deploy one immutable build safely."** Mention version skew, the Server Actions encryption key, and cache handlers. Those details separate people who've run Next.js at scale from those who haven't.

## Key Takeaways

- The CDN absorbs most traffic; stateless Next.js instances handle only dynamic work.
- Shared Redis caches, pooled databases with replicas, and queues enable horizontal scaling.
- Build once; share build ID, deployment ID, and the Server Actions key; keep old assets for skew.
- Use canary releases, health checks, autoscaling, and SLO-based monitoring.

## References

- [Next.js Docs: Deploying](https://nextjs.org/docs/app/getting-started/deploying)
- [Next.js Docs: Self-hosting](https://nextjs.org/docs/app/guides/self-hosting)
- [Next.js Docs: output (standalone)](https://nextjs.org/docs/app/api-reference/config/next-config-js/output)
- [Next.js Docs: deploymentId](https://nextjs.org/docs/app/api-reference/config/next-config-js/deploymentId)
- [Kubernetes: Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
