# Question 3: Understanding the Next.js Project Structure

## Interview Question

Walk me through the structure of a typical Next.js App Router project. What are the important folders and special files?

## Answer

### 1. Short Answer

A Next.js App Router project is organized around the **`app/` directory**, where folders define URL routes and **special files** (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, `route.ts`) define the UI and behavior of each route. Around it sit the `public/` folder for static assets, configuration files (`next.config.ts`, `tsconfig.json`), and optional top-level files such as `proxy.ts` and `instrumentation.ts`.

### 2. Detailed Explanation

A typical project created with `npx create-next-app@latest` (TypeScript, Tailwind, `src/` directory, App Router):

```text
my-app/
├── public/                    # Static files served from the site root (/logo.svg)
├── src/
│   ├── app/                   # App Router: routes, layouts, special files
│   │   ├── layout.tsx         # Root layout (required): <html> and <body>
│   │   ├── page.tsx           # Home page → "/"
│   │   ├── globals.css        # Global styles imported in root layout
│   │   ├── favicon.ico        # Auto-detected metadata file
│   │   ├── not-found.tsx      # Global 404 UI
│   │   ├── dashboard/
│   │   │   ├── layout.tsx     # Layout shared by /dashboard/*
│   │   │   ├── page.tsx       # → "/dashboard"
│   │   │   ├── loading.tsx    # Suspense fallback for this segment
│   │   │   └── error.tsx      # Error boundary for this segment
│   │   ├── blog/[slug]/page.tsx   # Dynamic route → "/blog/:slug"
│   │   └── api/health/route.ts    # Route Handler → GET /api/health
│   ├── components/            # Shared UI components (not routes)
│   ├── lib/                   # Utilities, DB client, data access functions
│   ├── proxy.ts               # Runs before requests (was middleware.ts before v16)
│   └── instrumentation.ts     # Observability hooks (OpenTelemetry, error reporting)
├── next.config.ts             # Next.js configuration
├── tsconfig.json              # TypeScript config, incl. "@/*" path alias
├── package.json
├── .env.local                 # Local secrets (never commit)
└── next-env.d.ts              # Generated Next.js type references
```

#### Special files in `app/`

| File | Purpose |
|---|---|
| `layout.tsx` | Shared UI that wraps a segment and its children; persists across navigations |
| `page.tsx` | Makes a route publicly accessible; the unique UI for that URL |
| `loading.tsx` | Loading UI, automatically wrapped in a React `<Suspense>` boundary |
| `error.tsx` | Error UI, automatically wrapped in a React Error Boundary (must be a Client Component) |
| `global-error.tsx` | Error UI for errors in the root layout |
| `not-found.tsx` | UI for `notFound()` calls and unmatched URLs |
| `template.tsx` | Like a layout but remounts on every navigation |
| `default.tsx` | Fallback for parallel route slots |
| `route.ts` | Server-side HTTP endpoint (Route Handler); cannot coexist with `page.tsx` in the same folder |

#### Folder conventions

| Convention | Example | Meaning |
|---|---|---|
| Plain folder | `app/about/` | URL segment `/about` |
| `[param]` | `app/blog/[slug]/` | Dynamic segment |
| `[...param]` | `app/docs/[...path]/` | Catch-all segment |
| `[[...param]]` | `app/shop/[[...filters]]/` | Optional catch-all |
| `(group)` | `app/(marketing)/` | Route group, organizes files without affecting the URL |
| `_folder` | `app/_components/` | Private folder, excluded from routing |
| `@slot` | `app/@modal/` | Parallel route slot |
| `(.)folder` | `app/(.)photo/` | Intercepting route |

#### Metadata files

`favicon.ico`, `icon.png`, `apple-icon.png`, `opengraph-image.tsx`, `robots.ts`, and `sitemap.ts` placed in `app/` are detected automatically and generate the right `<head>` tags or endpoints.

### 3. Why Does This Structure Exist?

- **Convention over configuration**: The folder tree is the route tree, so a new developer can find the code for any URL.
- **Colocation**: Components, tests, and styles can live next to the route that uses them. Only `page.tsx` and `route.ts` are publicly routable, so other files in a route folder are safe.
- **Granular boundaries**: Each segment can have its own layout, loading state, and error boundary, which makes UIs resilient and streamable.

### 4. How Does It Work?

At build time, Next.js scans `app/` and builds a **route tree**. For a URL like `/dashboard/settings`, it composes:

```tsx
<RootLayout>
  <DashboardLayout>
    <ErrorBoundary fallback={<DashboardError />}>
      <Suspense fallback={<DashboardLoading />}>
        <SettingsPage />
      </Suspense>
    </ErrorBoundary>
  </DashboardLayout>
</RootLayout>
```

Each special file maps to a React primitive (layout → wrapper, loading → Suspense, error → Error Boundary).

### 5. Practical Example — The Required Root Layout

```tsx
// src/app/layout.tsx
import type { Metadata } from 'next';
import { Inter } from 'next/font/google';
import './globals.css';

const inter = Inter({ subsets: ['latin'] });

export const metadata: Metadata = {
  title: { default: 'Acme', template: '%s | Acme' },
  description: 'Acme online store',
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className={inter.className}>{children}</body>
    </html>
  );
}
```

### 6. Code Explanation

- The **root layout is required** and must render `<html>` and `<body>`. Next.js does not add them for you.
- `globals.css` is imported once here so styles apply app-wide.
- `metadata` is a static export read by Next.js to generate `<title>` and `<meta>` tags. The `template` lets child pages set `title: 'Cart'` → "Cart | Acme".
- `next/font` downloads the font at build time and self-hosts it, so there are no layout shifts and no requests to Google at runtime.
- `children` is the active page or nested layout.

### 7. Visual Explanation — How Files Become a Route

```mermaid
flowchart TD
    A["app/layout.tsx - Root Layout"] --> B["app/dashboard/layout.tsx - Dashboard Layout"]
    B --> C["app/dashboard/error.tsx - Error Boundary"]
    C --> D["app/dashboard/loading.tsx - Suspense Fallback"]
    D --> E["app/dashboard/settings/page.tsx - Page UI"]
    E --> F["URL: /dashboard/settings"]
```

**Explanation:** Next.js nests the special files of every matching segment from the root down. Layouts wrap error boundaries, which wrap Suspense boundaries, which wrap the page. Because of this, an error in the settings page only replaces the content inside the dashboard layout, and the navigation stays visible.

### 8. Best Practices

- Use the `src/` directory to separate app code from config files.
- Keep `app/` focused on routing. Put reusable logic in `lib/` or feature folders, or use `_private` folders.
- Use the `@/` path alias instead of deep relative imports.
- Use route groups `(marketing)`, `(app)` to give sections different layouts without changing URLs.
- Never commit `.env.local`. Commit a `.env.example` instead.

### 9. Common Mistakes

- Putting `page.tsx` and `route.ts` in the same folder. This is a conflict and the build fails.
- Forgetting `<html>`/`<body>` in the root layout.
- Mixing `pages/` and `app/` routes with the same path, which causes conflicts.
- Placing large client-side providers in the root layout without need, which turns big parts of the tree into client code.
- Using `middleware.ts` in new Next.js 16 projects. It is deprecated in favor of `proxy.ts`.

### 10. Interview Tip

Mention that **folders define routes and files define UI**, and list the special files with their React equivalents (layout = persistent wrapper, loading = Suspense, error = Error Boundary). That shows you understand the "why", not just the names.

## Key Takeaways

- `app/` folders map to URL segments; only `page.tsx` and `route.ts` are publicly routable.
- Special files map to React concepts: layouts, Suspense, and Error Boundaries.
- `public/` holds static files; `proxy.ts` and `instrumentation.ts` live at the project or `src` root.
- Route groups, private folders, and colocation keep large projects organized.

## References

- [Next.js Docs: Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js Docs: File-system conventions](https://nextjs.org/docs/app/api-reference/file-conventions)
