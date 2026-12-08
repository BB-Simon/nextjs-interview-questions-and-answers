# Question 18: How Do Environment Variables Work in Next.js?

## Interview Question

How do environment variables work in Next.js? What is the difference between server-only variables and variables prefixed with `NEXT_PUBLIC_`?

## Answer

### 1. Short Answer

Next.js loads environment variables from `.env*` files (and the real process environment) into `process.env`. **By default, variables are only available on the server.** Variables whose names start with **`NEXT_PUBLIC_`** are **inlined into the JavaScript bundle at build time**, so they're also available in the browser, and therefore **public**. Secrets (database URLs, API keys, signing secrets) must never use the `NEXT_PUBLIC_` prefix.

### 2. Detailed Explanation

#### Files and load order

Next.js reads these files from the project root (first match wins for a given variable):

1. `process.env` (real environment variables from the OS, CI, Docker, Vercel)
2. `.env.$(NODE_ENV).local` (e.g. `.env.production.local`)
3. `.env.local` (**not** loaded when `NODE_ENV=test`)
4. `.env.$(NODE_ENV)` (e.g. `.env.development`)
5. `.env`

`NODE_ENV` is `development` for `next dev`, `production` for `next build`/`next start`, and `test` for test runners.

Rules of thumb:

- Commit `.env` / `.env.development` / `.env.production` only if they contain **non-secret defaults**.
- Put secrets in `.env.local` (gitignored) or in your hosting platform's secret manager.
- Provide `.env.example` documenting required variables.

#### Server-only vs public

| | `DATABASE_URL` | `NEXT_PUBLIC_API_URL` |
|---|---|---|
| Available in Server Components, Server Actions, Route Handlers, proxy | Yes | Yes |
| Available in Client Components (browser) | **No** (`undefined`) | Yes |
| When value is resolved | At **runtime** (when read on the server) | At **build time** (string inlined into JS) |
| Visible to users | No | **Yes**, it is in the JS bundle |

> Because `NEXT_PUBLIC_` values are **inlined at build time**, changing them after the build has no effect on client code. A Docker image built once and promoted from staging to production keeps the staging value. For runtime-configurable public values, read a server-only variable in a Server Component and pass it down as a prop, or expose it through an API.

### 3. Why Is It Designed This Way?

- **Security by default**: Accidentally exposing a secret requires explicitly opting in with the prefix.
- **Performance**: Inlining public values allows dead-code elimination (`if (process.env.NEXT_PUBLIC_FEATURE_X === 'true')`).
- **12-factor apps**: Configuration lives in the environment, not in code.

### 4. How Does It Work?

```mermaid
flowchart TD
    Env[".env files + process environment"] --> Build["next build"]
    Build --> Check{"Name starts with NEXT_PUBLIC_?"}
    Check -->|"yes"| Inline["Value inlined as string literal into client JS bundle"]
    Check -->|"no"| ServerOnly["Not included in client bundle"]
    Inline --> Browser["Browser can read it, PUBLIC"]
    ServerOnly --> Runtime["Server reads process.env at runtime"]
    Runtime --> Secrets["Database, API keys, signing secrets stay private"]
```

**Explanation:** During the build, the compiler replaces `process.env.NEXT_PUBLIC_X` references with literal strings. Other variables are left as runtime lookups that only exist on the server, so they never reach the browser.

### 5. Practical Example

```bash
# .env.local (gitignored)
DATABASE_URL="postgres://app:secret@db.internal:5432/shop"
STRIPE_SECRET_KEY="sk_live_..."
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_live_..."
NEXT_PUBLIC_SITE_URL="https://shop.example.com"
```

**Validated, typed configuration with Zod:**

```ts
// lib/env.ts — server-only
import 'server-only';
import { z } from 'zod';

const serverSchema = z.object({
  DATABASE_URL: z.string().url(),
  STRIPE_SECRET_KEY: z.string().startsWith('sk_'),
  NODE_ENV: z.enum(['development', 'test', 'production']),
});

export const env = serverSchema.parse(process.env); // throws at startup if misconfigured
```

```ts
// lib/public-env.ts — safe for client and server
export const publicEnv = {
  // Must be referenced with the full literal name so the compiler can inline it
  stripePublishableKey: process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!,
  siteUrl: process.env.NEXT_PUBLIC_SITE_URL!,
};
```

```ts
// app/api/checkout/route.ts — server usage
import Stripe from 'stripe';
import { env } from '@/lib/env';

const stripe = new Stripe(env.STRIPE_SECRET_KEY);

export async function POST() {
  const session = await stripe.checkout.sessions.create({ /* ... */ mode: 'payment' });
  return Response.json({ url: session.url });
}
```

```tsx
// app/components/powered-by.tsx — client usage
'use client';

import { publicEnv } from '@/lib/public-env';

export function PoweredBy() {
  return <small>Payments via Stripe (key ends with {publicEnv.stripePublishableKey.slice(-4)})</small>;
}
```

### 6. Code Explanation

- **`.env.local`**: Holds secrets locally and is never committed.
- **`lib/env.ts`**:
  - `import 'server-only'` causes a build error if a Client Component imports this file.
  - Zod validates variables **once at startup**, which catches typos and missing config early instead of failing mid-request.
- **`lib/public-env.ts`**: Uses literal `process.env.NEXT_PUBLIC_*` references. **Dynamic lookups like `process.env[name]` are not inlined** and will be `undefined` in the browser.
- **Route Handler**: Reads the Stripe secret on the server only.
- **Client component**: Can use the publishable key because Stripe designed it to be public.

### 7. Best Practices

- Treat every `NEXT_PUBLIC_` variable as **public information**.
- Validate environment variables at startup (Zod, `@t3-oss/env-nextjs`).
- Keep secrets in your platform's secret manager for production.
- Use separate values per environment (development, preview, production).
- Rotate secrets that were ever committed or exposed with a `NEXT_PUBLIC_` prefix.

### 8. Common Mistakes

- Prefixing a secret with `NEXT_PUBLIC_` "because it was undefined on the client." The real fix is to move that logic to the server.
- Expecting a changed `NEXT_PUBLIC_` value to take effect without rebuilding.
- Accessing `process.env[dynamicKey]` in client code.
- Committing `.env.local` to Git.
- Expecting `.env.local` to load in tests (`NODE_ENV=test` skips it; use `.env.test`).

### 9. Interview Tip

The key phrase is **"`NEXT_PUBLIC_` variables are inlined at build time and are public; everything else is server-only and read at runtime."** Mentioning the Docker build-once-deploy-many pitfall shows production experience.

## Key Takeaways

- Variables are server-only by default; `NEXT_PUBLIC_` exposes them to the browser.
- Public variables are inlined at build time and cannot change at runtime.
- Use `.env.local` for local secrets and a secret manager in production.
- Validate configuration at startup and guard server modules with `server-only`.

## References

- [Next.js Docs: Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)
- [Next.js Docs: Data Security](https://nextjs.org/docs/app/guides/data-security)
- [The Twelve-Factor App: Config](https://12factor.net/config)
