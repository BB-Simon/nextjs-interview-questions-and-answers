# Question 18: How Do You Secure a Next.js Application Against CSRF, XSS, SQL Injection, Insecure Uploads, and Abuse?

## Interview Question

Perform a security design review of a Next.js App Router application. How do you protect Server Actions and Route Handlers, prevent CSRF, XSS (including a Content Security Policy with nonces), SQL injection, SSRF, and insecure file uploads, implement rate limiting, secure cookies, and protect environment variables and sensitive data from leaking into the client?

## Answer

### 1. Short Answer

Security in Next.js is **layered**:

| Threat | Primary defenses |
|---|---|
| **CSRF** | SameSite=Lax/Strict cookies; Server Actions are POST-only with **Origin/Host verification** (`serverActions.allowedOrigins` for proxies); Route Handlers that mutate with cookies need Origin checks or CSRF tokens; never mutate on GET |
| **XSS** | React auto-escaping; avoid `dangerouslySetInnerHTML` or sanitize (DOMPurify); validate URLs (`javascript:`); **CSP with nonces** set in `proxy.ts`; HttpOnly cookies |
| **SQL injection** | Parameterized queries via ORM/query builders or tagged templates; never string-concatenate SQL; least-privilege DB roles |
| **Authorization bypass / IDOR** | DAL checks on every entry point; tenant/ownership scoping |
| **SSRF** | Allowlist outbound hosts; no user-controlled URLs in server `fetch`; restrict `images.remotePatterns` |
| **Uploads** | Size/type validation (magic bytes), random keys, private object storage + signed URLs, malware scanning, separate domain for user content |
| **Abuse / brute force** | Rate limiting (Redis sliding window) per IP + account + route; CAPTCHA for high-risk flows |
| **Secrets leakage** | No `NEXT_PUBLIC_` secrets; `server-only`; DTOs; taint APIs; sanitized production errors |
| **Clickjacking, MIME sniffing** | `frame-ancestors` / `X-Frame-Options`, `X-Content-Type-Options: nosniff`, HSTS |
| **Dependencies** | Keep Next.js/React patched (security releases), lockfiles, audits, SCA tooling |

### 2. Detailed Explanation

#### 2.1 Server Actions security model

What Next.js provides:

- Actions are invoked only via **POST**.
- The `Origin` header is compared with `Host`/`X-Forwarded-Host`, and mismatches are rejected (CSRF mitigation). Behind reverse proxies or on multiple domains, configure `serverActions.allowedOrigins`.
- **Action IDs** are non-deterministic and recalculated per build; **unused actions are removed** from the server bundle.
- **Closed-over variables** in inline actions are **encrypted**.

What **you** must do: authentication, authorization, input validation, rate limiting, and returning minimal data. Treat every action exactly like a public API endpoint.

#### 2.2 Route Handlers

No automatic CSRF protection. For cookie-authenticated mutating handlers:

- Require `Content-Type: application/json` (cross-site form posts can't send it without a CORS preflight), **and/or**
- Verify `Origin`/`Sec-Fetch-Site`, **and/or**
- Use double-submit or synchronizer CSRF tokens.

For token-authenticated APIs (Bearer), CSRF doesn't apply in the same way, but CORS must be configured narrowly.

#### 2.3 XSS in React/Next.js

React escapes text content, but XSS still happens through:

- `dangerouslySetInnerHTML` with untrusted HTML.
- `href={userInput}` with `javascript:` URLs.
- Injecting JSON into inline `<script>` without escaping `</script>`.
- Third-party scripts (supply chain).

A **strict CSP with nonces** reduces the blast radius when something slips through.

### 3. Defense-in-Depth Architecture

```mermaid
flowchart TB
    Client["Browser"] --> WAF["CDN / WAF: bot rules, DDoS protection, geo limits"]
    WAF --> Proxy["proxy.ts: CSP nonce, security headers, coarse rate limit, optimistic auth"]
    Proxy --> Entry["Server Actions and Route Handlers and Server Components"]
    Entry --> Validate["Zod validation + size limits"]
    Validate --> RL["Fine-grained rate limit: per user and per action, Redis"]
    RL --> Authz["DAL: authentication + authorization + tenant scope"]
    Authz --> Data["Parameterized queries, least-privilege DB role, RLS"]
    Authz --> Out["Outbound fetch allowlist: SSRF guard"]
    Authz --> Store["Private object storage + signed URLs"]
    Data --> DTO["DTO mapping + taint: no secrets to client"]
    DTO --> Client
```

**Explanation:** Each layer catches different failures. The edge stops volumetric abuse, the proxy sets browser-enforced protections (CSP, headers), entry points validate and rate-limit, the DAL enforces authorization, the data layer prevents injection and cross-tenant reads, and DTO mapping prevents data leakage in responses.

### 4. Practical Examples

#### A) CSP with nonces in `proxy.ts`

```ts
// src/proxy.ts
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString('base64');
  const isDev = process.env.NODE_ENV === 'development';

  const csp = [
    `default-src 'self'`,
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'${isDev ? " 'unsafe-eval'" : ''}`,
    `style-src 'self' 'nonce-${nonce}'`,
    `img-src 'self' blob: data: https://images.example-cdn.com`,
    `font-src 'self'`,
    `connect-src 'self' https://api.example.com`,
    `object-src 'none'`,
    `base-uri 'self'`,
    `form-action 'self'`,
    `frame-ancestors 'none'`,
    `upgrade-insecure-requests`,
  ].join('; ');

  const requestHeaders = new Headers(request.headers);
  requestHeaders.set('x-nonce', nonce); // Next.js reads the nonce from the CSP header and applies it to its scripts
  requestHeaders.set('Content-Security-Policy', csp);

  const response = NextResponse.next({ request: { headers: requestHeaders } });
  response.headers.set('Content-Security-Policy', csp);
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  response.headers.set('Strict-Transport-Security', 'max-age=63072000; includeSubDomains; preload');
  response.headers.set('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');
  return response;
}

export const config = {
  matcher: [{ source: '/((?!api|_next/static|_next/image|favicon.ico).*)', missing: [{ type: 'header', key: 'next-router-prefetch' }] }],
};
```

> Nonce-based CSP requires **dynamic rendering** (a new nonce per request), so pages using it can't be fully static or CDN-cached. For static sites, use hash-based CSP or Subresource Integrity (experimental `sri` option) instead.

#### B) Sanitizing user HTML

```tsx
// src/features/posts/components/post-body.tsx (Server Component)
import DOMPurify from 'isomorphic-dompurify';

export function PostBody({ html }: { html: string }) {
  const clean = DOMPurify.sanitize(html, { USE_PROFILES: { html: true }, FORBID_ATTR: ['style'] });
  return <div className="prose" dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

```ts
// Safe user-supplied links
export function safeHref(url: string): string | undefined {
  try {
    const u = new URL(url);
    return u.protocol === 'https:' || u.protocol === 'http:' ? u.toString() : undefined; // blocks javascript:, data:
  } catch {
    return undefined;
  }
}
```

#### C) SQL injection: safe vs unsafe

```ts
// UNSAFE: string concatenation
await sql.unsafe(`SELECT * FROM users WHERE email = '${email}'`);

// SAFE: tagged template → parameterized ($1)
await sql`SELECT id, email FROM users WHERE email = ${email}`;

// SAFE: dynamic ORDER BY must use an allowlist (identifiers can't be parameterized)
const SORTABLE = { created: 'created_at', name: 'name' } as const;
const column = SORTABLE[sortParam as keyof typeof SORTABLE] ?? 'created_at';
await sql`SELECT id, name FROM projects ORDER BY ${sql(column)} DESC LIMIT 50`;
```

#### D) Rate limiting a Server Action (Redis sliding window)

```ts
// src/shared/server/rate-limit.ts
import 'server-only';
import { redis } from '@/shared/server/redis';

export async function rateLimit(key: string, limit: number, windowSec: number) {
  const now = Date.now();
  const windowStart = now - windowSec * 1000;
  const k = `rl:${key}`;
  const [, , count] = (await redis
    .multi()
    .zremrangebyscore(k, 0, windowStart)
    .zadd(k, now, `${now}-${crypto.randomUUID()}`)
    .zcard(k)
    .expire(k, windowSec)
    .exec())!.map(([, v]) => v) as [unknown, unknown, number, unknown];
  return { allowed: count <= limit, remaining: Math.max(0, limit - count) };
}
```

```ts
// src/app/(auth)/login/actions.ts
'use server';
import { headers } from 'next/headers';
import { rateLimit } from '@/shared/server/rate-limit';

export async function login(_: unknown, formData: FormData) {
  const h = await headers();
  const ip = h.get('x-real-ip') ?? h.get('x-forwarded-for')?.split(',')[0]?.trim() ?? 'unknown'; // trust only your proxy's header
  const email = String(formData.get('email') ?? '').toLowerCase();

  const [byIp, byAccount] = await Promise.all([
    rateLimit(`login:ip:${ip}`, 20, 60),
    rateLimit(`login:acct:${email}`, 5, 300),
  ]);
  if (!byIp.allowed || !byAccount.allowed) return { error: 'Too many attempts. Try again later.' };

  // …validate, verify password hash (constant-time), create session…
  return { error: 'Invalid email or password.' };
}
```

#### E) Secure uploads with presigned URLs

```ts
// src/app/(app)/files/actions.ts
'use server';
import { z } from 'zod';
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';
import { authorize } from '@/shared/server/authz/tenant';

const s3 = new S3Client({ region: process.env.AWS_REGION });
const Input = z.object({
  orgSlug: z.string(),
  contentType: z.enum(['image/png', 'image/jpeg', 'application/pdf']),
  size: z.number().int().positive().max(10 * 1024 * 1024),
});

export async function createUploadUrl(raw: unknown) {
  const { orgSlug, contentType, size } = Input.parse(raw);
  const ctx = await authorize(orgSlug, 'file:upload');
  const key = `quarantine/${ctx.orgId}/${crypto.randomUUID()}`; // never use client filenames as keys

  const url = await getSignedUrl(
    s3,
    new PutObjectCommand({ Bucket: process.env.UPLOAD_BUCKET, Key: key, ContentType: contentType, ContentLength: size }),
    { expiresIn: 60 },
  );
  return { url, key }; // a scanner moves clean files from quarantine/ to files/ asynchronously
}
```

#### F) SSRF guard for server-side fetches

```ts
const ALLOWED_HOSTS = new Set(['api.partner.com', 'hooks.slack.com']);

export async function safeServerFetch(rawUrl: string, init?: RequestInit) {
  const url = new URL(rawUrl);
  if (url.protocol !== 'https:' || !ALLOWED_HOSTS.has(url.hostname)) {
    throw new Error('Outbound host not allowed');
  }
  return fetch(url, { ...init, redirect: 'error', signal: AbortSignal.timeout(5000) });
}
```

### 5. Code Explanation

- **CSP**: `'nonce-…'` + `'strict-dynamic'` allows only scripts carrying the per-request nonce (Next.js applies it automatically to its own scripts when it finds the nonce in the CSP header) and scripts they load. `frame-ancestors 'none'` prevents clickjacking. The matcher skips prefetch requests and static assets for performance.
- **DOMPurify**: Removes scripts, event handlers, and dangerous URLs from user HTML before rendering. `safeHref` blocks `javascript:` links.
- **SQL**: Tagged templates send values as parameters. Identifiers (columns) come from an **allowlist** because they can't be parameterized.
- **Rate limiting**: A Redis sorted set implements a sliding window. Limits apply per IP **and** per account, which defeats both credential stuffing and distributed brute force. Only trust forwarded IP headers set by your own proxy or CDN.
- **Presigned uploads**: The browser uploads directly to private storage (no large bodies through Next.js). Type and size are bound into the signature, the key is random, and files land in a **quarantine** prefix for scanning. Serve user files from a **separate domain** or with `Content-Disposition: attachment` to avoid stored XSS.
- **SSRF guard**: Allowlisted hosts, HTTPS only, no redirects (redirects could reach internal IPs), timeouts.

### 6. Protecting Secrets and Sensitive Data

- Only `NEXT_PUBLIC_*` variables reach the client. Audit them in CI.
- `import 'server-only'` in modules touching secrets or the DB.
- Return **DTOs**; enable `experimental.taint` and taint sensitive values (`experimental_taintUniqueValue` for tokens).
- Production errors from Server Components are sanitized (digest only). Don't return raw errors from actions.
- Set `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` consistently across instances.
- Rotate secrets and use a secret manager. Never bake secrets into Docker images.

### 7. Common Mistakes

- Believing Server Actions are "internal" and skipping auth/validation.
- Mutating state on GET Route Handlers (CSRF via `<img src>`).
- `dangerouslySetInnerHTML` with CMS/user HTML unsanitized.
- Trusting `x-forwarded-for` from the internet.
- Storing uploads in `public/` or using client-supplied filenames as paths.
- Leaving Next.js unpatched after security advisories.

### 8. Interview Tip

Organize the answer by **threat → Next.js-specific defense → general defense**, and stress that **Server Actions and Route Handlers are public endpoints**. Showing a nonce-based CSP in `proxy.ts` and keyset-style safe SQL demonstrates hands-on depth.

## Key Takeaways

- Server Actions get POST-only + Origin checks + encrypted closures; you still own auth, validation, and rate limits.
- Prevent XSS with React escaping, sanitization, URL validation, and a nonce-based CSP.
- Use parameterized queries, allowlisted identifiers, and least-privilege DB roles.
- Secure uploads with presigned URLs, quarantine scanning, and private storage; guard outbound fetches against SSRF.

## References

- [Next.js Docs: Data Security](https://nextjs.org/docs/app/guides/data-security)
- [Next.js Docs: Content Security Policy](https://nextjs.org/docs/app/guides/content-security-policy)
- [Next.js Docs: serverActions config (allowedOrigins, bodySizeLimit)](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [Next.js Blog: How to Think About Security in Next.js](https://nextjs.org/blog/security-nextjs-server-components-actions)
