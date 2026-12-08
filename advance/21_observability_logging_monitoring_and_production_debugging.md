# Question 21: How Do You Implement Observability, Logging, Monitoring, and Production Debugging for Next.js?

## Interview Question

How would you instrument a production Next.js application so you can detect, diagnose, and fix issues quickly? Cover structured logging, distributed tracing with OpenTelemetry, error tracking (server and client), metrics and alerting, correlating requests across services, source maps, and debugging techniques for production-only problems.

## Answer

### 1. Short Answer

Build observability on **three pillars plus real-user data**:

1. **Traces**: Enable **OpenTelemetry** in `instrumentation.ts` (`@vercel/otel` or the OTel Node SDK). Next.js emits spans for request handling, rendering, route handlers, and `fetch`. Propagate **W3C `traceparent`** to downstream services.
2. **Logs**: **Structured JSON logs** (pino) with request ID, trace ID, user/tenant IDs (no PII or secrets), route, and duration. Ship them to a central store (Loki, Datadog, CloudWatch, Elastic).
3. **Metrics**: RED metrics per route (Rate, Errors, Duration), cache hit ratios, DB pool saturation, queue lag, plus **Web Vitals** from real users.
4. **Errors**: Server errors via **`onRequestError`** in `instrumentation.ts`; client errors via error boundaries and an SDK (Sentry etc.), correlated with the server through the error **`digest`**. Upload **source maps** privately.
5. **Alerting and SLOs** on user-facing symptoms (p95 latency, error rate, LCP/INP p75), with runbooks.

### 2. Detailed Explanation

#### What Next.js gives you

| Feature | Purpose |
|---|---|
| `instrumentation.ts` `register()` | Runs once per server instance at startup: initialize OTel, SDKs |
| `instrumentation.ts` `onRequestError` | Called for errors in rendering, Route Handlers, Server Actions, and proxy, with route context |
| `instrumentation-client.ts` | Runs before the app's client code: initialize client monitoring early (Next.js 15.3+) |
| Built-in OTel spans | `BaseServer.handleRequest`, `AppRender.getBodyResult`, `fetch`, Route Handler and render spans |
| Error `digest` | Correlates sanitized client-side errors with server logs |
| `useReportWebVitals` | Real-user Core Web Vitals |
| `after()` | Flush logs/metrics after the response without adding latency |

#### Correlation strategy

- Generate or accept a **request ID** in `proxy.ts` and forward it as a request header (`x-request-id`).
- OTel creates a **trace ID**; include it in every log line (log–trace correlation).
- Forward `traceparent` (automatic for instrumented `fetch`) to backend services so traces span the whole system.
- Return `x-request-id` in responses; show the error digest or request ID in error UIs for support tickets.

### 3. Architecture

```mermaid
flowchart TB
    subgraph Browser["Browser"]
        RUM["Web Vitals RUM"]
        CErr["Client error SDK + error boundaries"]
    end

    subgraph Next["Next.js instances"]
        Proxy["proxy.ts: request ID"]
        Instr["instrumentation.ts: OTel SDK + onRequestError"]
        Logs["pino structured logs with traceId, requestId"]
    end

    subgraph Backend["Backend services"]
        API["NestJS or Go APIs with OTel"]
        DB[("PostgreSQL")]
    end

    subgraph Platform["Observability platform"]
        Coll["OTel Collector"]
        Traces["Tracing: Tempo, Jaeger, Honeycomb, Datadog"]
        LogStore["Log store"]
        Metrics["Metrics: Prometheus or vendor"]
        ErrorT["Error tracking: Sentry"]
        Alerts["Alerting + SLO dashboards"]
    end

    Proxy --> Instr
    Instr -->|"OTLP spans"| Coll
    Logs --> LogStore
    Next -->|"traceparent header"| API
    API -->|"OTLP"| Coll
    API --> DB
    Coll --> Traces
    Coll --> Metrics
    Instr -->|"server errors with digest"| ErrorT
    CErr -->|"client errors with digest"| ErrorT
    RUM --> Metrics
    Traces --> Alerts
    Metrics --> Alerts
    ErrorT --> Alerts
```

**Explanation:** Every request gets a request ID and trace context at the proxy. Spans flow through an OpenTelemetry Collector to tracing and metrics backends; logs carry the same IDs so you can jump from a slow trace to its logs. Server and client errors meet in the error tracker, joined by the digest. Alerts fire on symptoms users feel.

### 4. Practical Example

#### `instrumentation.ts`

```ts
// src/instrumentation.ts
import type { Instrumentation } from 'next';

export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    const { registerOTel } = await import('@vercel/otel');
    registerOTel({
      serviceName: 'storefront-web',
      attributes: { 'deployment.environment': process.env.APP_ENV ?? 'dev', 'service.version': process.env.GIT_SHA ?? 'local' },
    });
  }
}

export const onRequestError: Instrumentation.onRequestError = async (error, request, context) => {
  const { logger } = await import('@/shared/server/logger');
  const err = error as Error & { digest?: string };
  logger.error(
    {
      err: { message: err.message, stack: err.stack, digest: err.digest },
      path: request.path,
      method: request.method,
      requestId: request.headers['x-request-id'],
      routePath: context.routePath,   // e.g. /products/[slug]
      routeType: context.routeType,   // render | route | action | proxy
      renderSource: context.renderSource,
    },
    'request_error',
  );
};
```

#### Structured logger with trace correlation

```ts
// src/shared/server/logger.ts
import 'server-only';
import pino from 'pino';
import { trace } from '@opentelemetry/api';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  base: { service: 'storefront-web', version: process.env.GIT_SHA },
  redact: { paths: ['req.headers.cookie', 'req.headers.authorization', '*.password', '*.token'], censor: '[redacted]' },
  mixin() {
    const span = trace.getActiveSpan();
    const ctx = span?.spanContext();
    return ctx ? { traceId: ctx.traceId, spanId: ctx.spanId } : {};
  },
});
```

#### Custom spans around business operations

```ts
// src/features/checkout/server/place-order.ts
import 'server-only';
import { trace, SpanStatusCode } from '@opentelemetry/api';
import { logger } from '@/shared/server/logger';

const tracer = trace.getTracer('checkout');

export async function placeOrder(cartId: string, userId: string) {
  return tracer.startActiveSpan('checkout.placeOrder', async (span) => {
    span.setAttributes({ 'cart.id': cartId, 'user.id': userId });
    const started = performance.now();
    try {
      const order = await createOrderInDb(cartId, userId);
      span.setAttribute('order.id', order.id);
      logger.info({ orderId: order.id, ms: Math.round(performance.now() - started) }, 'order_placed');
      return order;
    } catch (e) {
      span.recordException(e as Error);
      span.setStatus({ code: SpanStatusCode.ERROR });
      throw e;
    } finally {
      span.end();
    }
  });
}

async function createOrderInDb(cartId: string, userId: string) {
  return { id: `ord_${cartId}_${userId}` }; // placeholder for the real transaction
}
```

#### Client-side initialization

```ts
// src/instrumentation-client.ts — runs before app code in the browser
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
  environment: process.env.NEXT_PUBLIC_APP_ENV,
});
```

### 5. Code Explanation

- **`register()`**: Loads OTel only in the Node.js runtime (dynamic import keeps it out of other bundles). Resource attributes (environment, version) let you compare releases.
- **`onRequestError`**: Gives route-aware context (`routePath`, `routeType`) for every server error, including Server Actions. The `digest` links to what the user saw.
- **pino `redact`**: Prevents cookies, tokens, and passwords from reaching logs (security and compliance).
- **`mixin`**: Adds the active trace and span IDs to every log line, which is the key to log–trace correlation.
- **Custom span**: Business-level visibility ("how long does placeOrder take, and how often does it fail?") beyond framework spans.
- **Client SDK in `instrumentation-client.ts`**: Captures early errors and navigation performance. Sampling controls cost.

### 6. Production Debugging Playbook

1. **Symptom** (alert, user report with digest or request ID) → find the trace or log by ID.
2. **Trace waterfall**: Identify the slow or failing span (DB query, upstream API, render).
3. **Compare releases**: Did `service.version` change? Use deployment markers on dashboards.
4. **Reproduce** with production build locally (`next build && next start`) and the same env flags. Many issues (caching, static/dynamic, prefetching) don't happen in dev.
5. **Debug Next.js internals**: `NEXT_PRIVATE_DEBUG_CACHE=1` for cache decisions (self-hosted); `next build --debug` for build details; `--inspect` with Node DevTools/heap snapshots for memory leaks.
6. **Feature flags / kill switches** to mitigate quickly before a full fix.
7. **Postmortem**: Add a test, alert, or guardrail so it can't silently regress.

### 7. Best Practices

- Use **structured logs** only; no free-text `console.log` in production code paths.
- Never log secrets, tokens, or full PII; use redaction and hashing.
- Use **head sampling** for traces and keep 100% of errors.
- Define **SLOs** (e.g. 99.9% of requests < 800 ms, error rate < 0.5%) and alert on burn rate.
- Upload source maps to the error tracker, but **don't serve them publicly** (`productionBrowserSourceMaps: false`).
- Add deployment markers and include the Git SHA everywhere.

### 8. Common Mistakes

- Debugging production issues with `next dev`.
- Logs without request or trace IDs, which makes them impossible to correlate.
- Alerting on CPU instead of user-facing symptoms.
- Logging full request bodies (PII leak).
- Missing client-side error tracking (hydration errors, chunk load failures after deploys).

### 9. Interview Tip

Describe the **correlation chain**: request ID in proxy → OTel trace → logs with trace IDs → `onRequestError` with digest → client error with the same digest. That shows you can debug real incidents end to end.

## Key Takeaways

- Use `instrumentation.ts` for OpenTelemetry and `onRequestError`, and `instrumentation-client.ts` for client monitoring.
- Correlate everything with request IDs, trace IDs, and error digests.
- Structured, redacted logs plus RED metrics and Web Vitals give full visibility.
- Debug with production builds, traces, and deployment comparisons.

## References

- [Next.js Docs: OpenTelemetry](https://nextjs.org/docs/app/guides/open-telemetry)
- [Next.js Docs: instrumentation.js](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation)
- [Next.js Docs: instrumentation-client.js](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation-client)
- [OpenTelemetry: JavaScript](https://opentelemetry.io/docs/languages/js/)
- [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
