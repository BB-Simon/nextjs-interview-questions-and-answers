# Question 16: Design a Production-Grade Authentication System for Next.js (Sessions, JWT, Refresh Token Rotation, OAuth 2.0 / OIDC)

## Interview Question

Design the authentication architecture for a Next.js application that supports email/password and "Sign in with Google/Microsoft," calls a separate backend API that expects access tokens, and must support logout from all devices. Explain session management, JWT trade-offs, access/refresh tokens with rotation, OAuth 2.0 Authorization Code + PKCE, and OpenID Connect. Where do tokens live, and how do Server Components, Server Actions, and proxy use them?

## Answer

### 1. Short Answer

Use Next.js as a **confidential BFF client**:

- The browser holds only an **opaque, HttpOnly, Secure, SameSite=Lax session cookie** (or an encrypted session cookie). It **never** sees access or refresh tokens.
- The server keeps a **session record** (DB/Redis) with the user ID, **access token**, **refresh token**, expiry, and device metadata. This gives revocation, "log out everywhere," and visibility into active sessions.
- **OAuth 2.0 Authorization Code flow with PKCE** (+ `state` and `nonce`) handles social and enterprise login; **OIDC** adds the **ID token** (who the user is) on top of OAuth (what the app may access).
- **Access tokens are short-lived** (5–15 min). The server refreshes them with **refresh token rotation**: each refresh issues a new refresh token and invalidates the old one, and **reuse detection** revokes the whole token family.
- **`proxy.ts`** does optimistic cookie checks only. The **DAL** loads and validates the session, refreshes tokens if needed, and attaches the access token to backend calls.
- In practice, implement this with a vetted library or identity provider (Auth.js, Better Auth, Clerk, Auth0, WorkOS, Keycloak, Entra ID) and **understand** the mechanics described here.

### 2. Detailed Explanation

#### Session-based vs JWT

| | Server sessions (opaque ID) | Stateless JWT in cookie |
|---|---|---|
| Revocation | Immediate (delete row) | Requires denylist or short expiry |
| Payload size | Small cookie | Larger cookie (4 KB limit) |
| Per-request cost | Store lookup (use Redis) | Signature verification (cheap) |
| Data freshness | Always current | Stale claims until reissue |
| Best fit | Web apps needing revocation and device management | Short-lived service tokens, edge verification |

A common hybrid: an **opaque session cookie** for the browser, plus **JWT access tokens** between the BFF and backend services (verified with JWKS).

#### Tokens and their roles

| Token | Issued by | Audience | Lifetime | Where it lives |
|---|---|---|---|---|
| Session cookie | Next.js | Next.js | Days (sliding) | Browser cookie (HttpOnly) |
| ID token (OIDC) | IdP | Next.js (the client) | Minutes | Validated once at login, then discarded or kept server-side |
| Access token | IdP / auth server | Backend APIs | 5–15 min | Server-side session store |
| Refresh token | IdP / auth server | Auth server | Days–weeks, rotating | Server-side session store (encrypted at rest) |

#### OAuth 2.0 Authorization Code + PKCE (with OIDC)

1. User clicks "Sign in with Google." The server generates `state`, `nonce`, and a PKCE `code_verifier`, stores them in a short-lived encrypted cookie, and redirects to the IdP with `code_challenge = SHA256(code_verifier)`.
2. The user authenticates at the IdP, which redirects back to `/api/auth/callback?code=...&state=...`.
3. The callback **verifies `state`** (CSRF), exchanges `code` + `code_verifier` + client secret at the token endpoint (server-to-server), and receives the ID token, access token, and refresh token.
4. It **validates the ID token** (signature via JWKS, `iss`, `aud`, `exp`, `nonce`).
5. It upserts the user, links the account, **creates a session** (rotating the session ID), and sets the session cookie.

### 3. Architecture

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js BFF
    participant S as Session Store Redis or DB
    participant I as Identity Provider OIDC
    participant API as Backend API

    B->>N: GET /login/google
    N->>N: Create state, nonce, PKCE verifier
    N-->>B: 302 to IdP with code_challenge, temp encrypted cookie
    B->>I: Authenticate, consent
    I-->>B: 302 to /api/auth/callback with code and state
    B->>N: GET callback with code and state
    N->>N: Verify state matches cookie
    N->>I: POST token endpoint with code, verifier, client secret
    I-->>N: id_token, access_token, refresh_token
    N->>N: Validate id_token signature, iss, aud, exp, nonce
    N->>S: Create session with encrypted tokens
    N-->>B: Set-Cookie session HttpOnly Secure SameSite Lax
    B->>N: GET /dashboard with cookie
    N->>S: Load session
    alt Access token expired
        N->>I: Refresh with refresh_token
        I-->>N: New access + new refresh token, old one invalidated
        N->>S: Store rotated tokens atomically
    end
    N->>API: Call with Bearer access_token
    API-->>N: Data
    N-->>B: Rendered page, no tokens exposed
```

**Explanation:** The browser only ever carries a session cookie. Token exchange and refresh happen server-to-server, so tokens never touch client JavaScript, and XSS can't steal them. Refresh happens transparently in the DAL when a server request needs a valid access token.

### 4. Practical Example

#### Session loading with refresh rotation (DAL)

```ts
// src/shared/server/auth/session.ts
import 'server-only';
import { cache } from 'react';
import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';
import { sessionStore, type SessionRecord } from './session-store'; // Redis-backed, tokens encrypted at rest
import { refreshTokens, TokenReuseError } from './oidc-client';

const COOKIE = '__Host-session'; // __Host- prefix: Secure, Path=/, no Domain → harder to inject

export const getSession = cache(async (): Promise<SessionRecord | null> => {
  const sid = (await cookies()).get(COOKIE)?.value;
  if (!sid) return null;
  const session = await sessionStore.get(sid);
  if (!session || session.expiresAt < Date.now() || session.revoked) return null;
  return session;
});

export const verifySession = cache(async () => {
  const session = await getSession();
  if (!session) redirect('/login');
  return session;
});

/** Returns a valid access token for backend calls, refreshing if necessary. */
export async function getAccessToken(): Promise<string> {
  const session = await verifySession();
  if (session.accessTokenExpiresAt - 30_000 > Date.now()) return session.accessToken;

  // Distributed lock prevents parallel refreshes from racing and triggering reuse detection
  return sessionStore.withLock(`refresh:${session.id}`, async () => {
    const fresh = await sessionStore.get(session.id); // re-read inside the lock
    if (fresh && fresh.accessTokenExpiresAt - 30_000 > Date.now()) return fresh.accessToken;

    try {
      const tokens = await refreshTokens(session.refreshToken);
      await sessionStore.update(session.id, {
        accessToken: tokens.access_token,
        accessTokenExpiresAt: Date.now() + tokens.expires_in * 1000,
        refreshToken: tokens.refresh_token ?? session.refreshToken, // rotated
      });
      return tokens.access_token;
    } catch (err) {
      if (err instanceof TokenReuseError) {
        await sessionStore.revokeAllForUser(session.userId); // possible theft: kill the token family
      }
      await sessionStore.revoke(session.id);
      redirect('/login?reason=session_expired');
    }
  });
}
```

#### Backend API client using the token

```ts
// src/shared/server/api-client.ts
import 'server-only';
import { getAccessToken } from './auth/session';

export async function backendFetch<T>(path: string, init: RequestInit = {}): Promise<T> {
  const token = await getAccessToken();
  const res = await fetch(`${process.env.BACKEND_URL}${path}`, {
    ...init,
    headers: { ...init.headers, Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' },
    cache: 'no-store', // user-specific: never in the shared Data Cache
    signal: AbortSignal.timeout(5_000),
  });
  if (res.status === 401) throw new Error('Unauthorized at backend');
  if (!res.ok) throw new Error(`Backend ${res.status}`);
  return res.json() as Promise<T>;
}
```

#### Logout everywhere

```ts
// src/app/(app)/settings/security/actions.ts
'use server';
import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';
import { verifySession } from '@/shared/server/auth/session';
import { sessionStore } from '@/shared/server/auth/session-store';
import { revokeAtIdp } from '@/shared/server/auth/oidc-client';

export async function logoutEverywhere() {
  const session = await verifySession();
  await sessionStore.revokeAllForUser(session.userId);
  await revokeAtIdp(session.refreshToken).catch(() => {}); // best effort (RFC 7009)
  (await cookies()).delete('__Host-session');
  redirect('/login');
}
```

#### Proxy: optimistic check only

```ts
// src/proxy.ts
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(req: NextRequest) {
  if (!req.cookies.has('__Host-session') && req.nextUrl.pathname.startsWith('/app')) {
    return NextResponse.redirect(new URL(`/login?next=${encodeURIComponent(req.nextUrl.pathname)}`, req.url));
  }
  return NextResponse.next();
}

export const config = { matcher: ['/app/:path*'] };
```

### 5. Code Explanation

- **`__Host-` cookie prefix**: The browser enforces `Secure`, `Path=/`, and no `Domain`, which prevents subdomains from overwriting the cookie (session fixation).
- **`getSession` with `React.cache`**: One store lookup per request, however many components ask.
- **30-second skew** before expiry avoids using a token that expires mid-request.
- **Distributed lock + re-read**: Concurrent requests (parallel RSC fetches, multiple tabs) would otherwise refresh simultaneously. With rotation, the second refresh would present an already-rotated token, which looks like **reuse** and would revoke the session. The lock serializes refresh per session.
- **Reuse detection**: If the IdP reports reuse of an old refresh token, the token was likely stolen, so revoke every session for the user.
- **`cache: 'no-store'`** for user-specific backend calls keeps them out of shared caches.
- **Logout everywhere**: Deletes all session records (immediate effect thanks to server sessions) and revokes the refresh token at the IdP.

### 6. Security Checklist

- PKCE + `state` + `nonce` on every OAuth flow; exact redirect URI matching at the IdP.
- Validate ID tokens fully (signature/JWKS, `iss`, `aud`, `exp`, `nonce`).
- Rotate the session ID on login and privilege changes.
- Encrypt refresh tokens at rest; restrict session store access.
- Short access-token TTL; refresh rotation with reuse detection.
- Rate-limit login, MFA, and password-reset endpoints; use generic error messages.
- Support MFA/passkeys (WebAuthn) for sensitive apps.
- Validate `next`/`returnTo` redirects (relative paths only) to prevent open redirects.

### 7. Common Mistakes

- Storing access or refresh tokens in `localStorage` or non-HttpOnly cookies.
- Using the **implicit flow** (deprecated) or skipping PKCE.
- Relying on `proxy.ts` for authorization.
- Long-lived JWT sessions with no revocation path.
- Refresh races causing random logouts (no locking).
- Caching user-specific backend responses in the shared Data Cache.

### 8. Interview Tip

Describe the **BFF token-handler pattern**: the browser holds an opaque session cookie, and the server holds the tokens. Then walk through **Auth Code + PKCE**, **OIDC ID token validation**, and **refresh rotation with reuse detection and locking**. Close with "proxy is optimistic, the DAL is authoritative."

## Key Takeaways

- Keep tokens server-side; give the browser only an HttpOnly session cookie.
- Use OAuth 2.0 Authorization Code + PKCE; OIDC adds a verifiable identity (ID token).
- Short-lived access tokens + rotating refresh tokens with reuse detection and refresh locking.
- Server sessions enable immediate revocation and "log out everywhere."

## References

- [Next.js Docs: Authentication](https://nextjs.org/docs/app/guides/authentication)
- [IETF: OAuth 2.0 Security Best Current Practice (RFC 9700)](https://datatracker.ietf.org/doc/html/rfc9700)
- [IETF: OAuth 2.0 for Browser-Based Apps (BFF pattern)](https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OWASP: Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
