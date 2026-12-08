# Question 23: What Do `next dev`, `next build`, and `next start` Do, and What Is `next.config`?

## Interview Question

Explain the main Next.js CLI commands and the purpose of `next.config.ts`. How do you read the output of `next build`?

## Answer

### 1. Short Answer

- **`next dev`**: Starts a development server with **Fast Refresh** and on-demand compilation. Pages render on every request, and prefetching and many caches are disabled.
- **`next build`**: Creates an optimized **production build** in `.next/`. It compiles, type-checks, prerenders static routes, and prints a route summary.
- **`next start`**: Runs the production server from the build output (requires `next build` first).
- **`next.config.ts`** (or `.js`/`.mjs`): The project configuration file for images, redirects, headers, rewrites, experimental features, output mode, and more.

Since **Next.js 16, Turbopack is the default bundler** for both `next dev` and `next build` (use `--webpack` to opt out), and the `next lint` command was removed (run ESLint or Biome directly).

### 2. Detailed Explanation

#### Common commands

| Command | Purpose |
|---|---|
| `npx create-next-app@latest` | Scaffold a new project |
| `next dev` | Development server (`--port`, `--hostname`, `--experimental-https`) |
| `next build` | Production build (`--webpack` to use webpack, `--debug` for verbose output) |
| `next start` | Serve the production build |
| `next info` | Print environment info for bug reports |
| `next typegen` | Generate route types (`PageProps`, `LayoutProps`) without a full build |

#### Common `next.config.ts` options

| Option | Purpose |
|---|---|
| `images.remotePatterns` | Allowlist of remote image sources |
| `redirects()` / `rewrites()` / `headers()` | URL rules and response headers |
| `output: 'standalone'` | Minimal self-contained server output for Docker |
| `output: 'export'` | Static HTML export (no server features) |
| `basePath`, `assetPrefix` | Serve under a sub-path or from a CDN |
| `cacheComponents: true` | Enable Cache Components / `'use cache'` (Next.js 16) |
| `typedRoutes: true` | Type-checked `<Link href>` (stable in Next.js 16) |
| `reactCompiler: true` | Enable the React Compiler (stable support in Next.js 16, opt-in) |
| `serverExternalPackages` | Packages to load with Node's `require` instead of bundling |
| `experimental.*` | Version-specific experimental flags; check docs for your version |

### 3. Why Does It Matter?

- Interviewers want to know that you understand **dev vs production** differences. Many caching and performance behaviors only show up in production builds.
- `next.config` is where production concerns (security headers, image domains, output mode) are handled.
- Reading the build output helps you verify static vs dynamic rendering and bundle sizes.

### 4. How Does It Work? — Build Pipeline

```mermaid
flowchart LR
    Src["Source code: app/, components/, lib/"] --> Compile["Turbopack compiles server and client bundles"]
    Compile --> TS["Type checking + route type generation"]
    TS --> Analyze["Analyze each route: static or dynamic"]
    Analyze --> Pre["Prerender static routes: HTML + RSC Payload"]
    Pre --> Out[".next/ output: server chunks, static assets, manifests"]
    Out --> Start["next start or deploy platform"]
```

**Explanation:** The build compiles separate bundles for the server and the browser, type-checks, determines for each route whether it can be prerendered, prerenders the static ones, and writes everything to `.next/`. `next start` (or a hosting platform) serves this output.

### 5. Practical Example

```ts
// next.config.ts
import type { NextConfig } from 'next';

const securityHeaders = [
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'X-Frame-Options', value: 'DENY' },
];

const nextConfig: NextConfig = {
  output: 'standalone',
  typedRoutes: true,
  images: {
    remotePatterns: [{ protocol: 'https', hostname: 'cdn.example.com' }],
  },
  async redirects() {
    return [{ source: '/old-blog/:slug', destination: '/blog/:slug', permanent: true }];
  },
  async headers() {
    return [{ source: '/:path*', headers: securityHeaders }];
  },
};

export default nextConfig;
```

```json
// package.json (scripts)
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint ."
  }
}
```

**Example `next build` output (abbreviated):**

```text
Route (app)                    Revalidate  Expire
┌ ○ /
├ ○ /about
├ ● /blog/[slug]                  5m        1y
│ ├ /blog/hello-world
│ └ /blog/nextjs-16
├ ƒ /dashboard
└ ƒ /api/checkout

○  (Static)   prerendered as static content
●  (SSG)      prerendered as static HTML (uses generateStaticParams)
ƒ  (Dynamic)  server-rendered on demand
```

With Cache Components enabled, routes can also show **◐ (Partial Prerender)**, which means a static shell with streamed dynamic parts.

### 6. Code Explanation

- **`output: 'standalone'`**: Copies only the necessary files and `node_modules` into `.next/standalone`, which makes small Docker images possible.
- **`typedRoutes`**: TypeScript reports errors for links to routes that don't exist.
- **`redirects()`**: `permanent: true` sends 308 (permanent) redirects, which preserves SEO when URLs change.
- **`headers()`**: Adds basic security headers to every response. (A Content Security Policy with nonces is usually set in `proxy.ts`.)
- **`"lint": "eslint ."`**: Since `next lint` was removed in Next.js 16, ESLint is invoked directly (with `eslint-config-next`).
- **Build output symbols**: `○` static, `●` SSG with params, `ƒ` dynamic. The `Revalidate`/`Expire` columns show ISR timing.

### 7. Best Practices

- **Test performance and caching with `next build && next start`**, never with `next dev`.
- Check the route table in CI to catch pages that accidentally became dynamic.
- Keep `next.config` typed (`next.config.ts` with `NextConfig`).
- Treat `experimental` flags carefully; they can change between minor versions.

### 8. Common Mistakes

- Judging performance in `next dev`, where compilation happens on demand and is much slower.
- Expecting ISR or prefetching to work in development.
- Committing the `.next/` folder.
- Using `output: 'export'` and then trying to use Server Actions, cookies, or ISR. These need a server.

### 9. Interview Tip

Mention the **build output legend (○ ● ƒ)** and that you use it to verify rendering strategies. Also mention the Next.js 16 changes (Turbopack by default, `next lint` removed) to show you are current.

## Key Takeaways

- `next dev` is for development; `next build` + `next start` reflect production behavior.
- `next.config.ts` controls images, routing rules, headers, output mode, and feature flags.
- The build output shows whether each route is static, SSG, dynamic, or partially prerendered.
- Next.js 16 uses Turbopack by default and removed `next lint`.

## References

- [Next.js Docs: CLI](https://nextjs.org/docs/app/api-reference/cli/next)
- [Next.js Docs: next.config.js](https://nextjs.org/docs/app/api-reference/config/next-config-js)
- [Next.js 16 release blog](https://nextjs.org/blog/next-16)
- [Next.js Docs: Deploying](https://nextjs.org/docs/app/getting-started/deploying)
