# Question 17: What Is the `public` Folder, and How Are Static Assets Served?

## Interview Question

What is the purpose of the `public` folder in Next.js? How is it different from importing assets into components, and how are static assets cached?

## Answer

### 1. Short Answer

The **`public/`** folder at the project root holds files that are served **as-is from the site root URL**: `public/logo.svg` becomes `https://site.com/logo.svg`. It's meant for files that need a stable, predictable URL (robots files, verification files, downloadable PDFs, some images). Assets **imported** in code (`import hero from './hero.jpg'`) are instead processed by the bundler and get **content-hashed URLs** under `/_next/static/`, which can be cached forever.

### 2. Detailed Explanation

| | `public/` folder | Imported asset |
|---|---|---|
| URL | Fixed: `/images/logo.png` | Hashed: `/_next/static/media/logo.a1b2c3.png` |
| Processing | None, copied as-is | Bundler handles it; images get width/height/blur metadata |
| Cache headers (`next start`) | `Cache-Control: public, max-age=0` (revalidated, since the file may change without the URL changing) | `public, max-age=31536000, immutable` |
| Use with `next/image` | `src="/images/logo.png"` + width/height | `src={logo}` (dimensions inferred) |
| Good for | `robots.txt`, `site.webmanifest`, verification files, downloads, assets referenced by external systems | Component images, icons, fonts via `next/font` |

Rules for `public/`:

- Files are served from `/`, so **don't** include `public` in the URL.
- Only files present **at build time** are served. Files added at runtime (for example user uploads) won't be served in production. Use object storage (S3, R2, etc.) for those.
- A file must not have the same name as a route (for example `public/about` and `app/about/page.tsx`).
- There is no hashing, so when you replace a file, browsers and CDNs might keep the old version. Rename the file (`logo-v2.png`) or set cache headers deliberately.

### 3. Why Does It Exist?

Some files need **exact, permanent URLs**:

- Search engines expect `/robots.txt` and `/favicon.ico`.
- Domain verification services expect `/google1234abcd.html`.
- Marketing emails link to `/brochure.pdf`.

Everything else benefits from going through the build pipeline (hashing, optimization, immutable caching).

### 4. How Does It Work?

```mermaid
flowchart LR
    subgraph Source["Project files"]
        P["public/brochure.pdf"]
        I["app/hero.jpg imported in page.tsx"]
    end

    subgraph Build["next build"]
        Copy["Copied unchanged"]
        Hash["Hashed and fingerprinted, metadata extracted"]
    end

    subgraph URLs["Served URLs"]
        U1["/brochure.pdf, short cache"]
        U2["/_next/static/media/hero.3f9a1c.jpg, immutable 1 year"]
    end

    P --> Copy --> U1
    I --> Hash --> U2
```

**Explanation:** Public files keep their names, so their caching must be conservative. Imported files get a content hash in their names, so any change produces a new URL. That allows aggressive "cache forever" headers without the risk of serving stale content.

### 5. Practical Example

```text
public/
├── robots.txt            → /robots.txt (or generate with app/robots.ts)
├── docs/
│   └── pricing-2026.pdf  → /docs/pricing-2026.pdf
└── images/
    └── partner-logo.png  → /images/partner-logo.png
```

```tsx
// app/page.tsx
import Image from 'next/image';
import heroImage from './_assets/hero.jpg'; // imported → hashed & optimized

export default function Home() {
  return (
    <main>
      <Image src={heroImage} alt="Mountain trail at sunrise" placeholder="blur" preload />

      {/* From public/: must specify dimensions */}
      <Image src="/images/partner-logo.png" alt="Partner logo" width={160} height={48} />

      <a href="/docs/pricing-2026.pdf" download>
        Download pricing (PDF)
      </a>
    </main>
  );
}
```

Custom cache headers for files in `public/`:

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/images/:path*',
        headers: [{ key: 'Cache-Control', value: 'public, max-age=86400, stale-while-revalidate=604800' }],
      },
    ];
  },
};

export default nextConfig;
```

### 6. Code Explanation

- **`import heroImage from './_assets/hero.jpg'`**: The `_assets` folder is private (not routable). The import returns an object with `src`, `width`, `height`, and `blurDataURL`.
- **`src="/images/partner-logo.png"`**: A plain string path to a public file. Next.js can't read dimensions from a string, so you must pass `width`/`height`.
- **`download` attribute**: Tells the browser to save the PDF instead of opening it.
- **`headers()`**: Adds a one-day cache with a week of stale-while-revalidate for public images. It's a compromise between freshness and performance, because the URLs aren't hashed.

### 7. Best Practices

- Prefer **imports** for images and assets used in components.
- Use `public/` only for files that need fixed URLs.
- Version file names in `public/` when content changes (`terms-2026-01.pdf`).
- Store user-generated content in object storage, not in `public/`.
- Consider `app/robots.ts`, `app/sitemap.ts`, and `app/icon.tsx` instead of static files when content is dynamic.

### 8. Common Mistakes

- Writing `src="/public/logo.png"`. The correct path is `/logo.png`.
- Saving uploaded files to `public/` at runtime. They won't be served in production, and they vanish on serverless or container redeploys.
- Expecting updated public files to show up immediately for users behind CDNs, without changing the file name.
- Putting secrets or private documents in `public/`. Everything in it is publicly downloadable.

### 9. Interview Tip

Explain the **hashed vs non-hashed URL** trade-off and its effect on caching. This turns a "trivial" question into one that shows real-world deployment knowledge.

## Key Takeaways

- `public/` files are served unchanged from the root URL.
- Imported assets get hashed URLs with immutable long-term caching.
- Only build-time files in `public/` are served; use object storage for uploads.
- Never place sensitive files in `public/`.

## References

- [Next.js Docs: public folder](https://nextjs.org/docs/app/api-reference/file-conventions/public-folder)
- [Next.js Docs: Image Optimization](https://nextjs.org/docs/app/getting-started/images)
- [Next.js Docs: headers in next.config](https://nextjs.org/docs/app/api-reference/config/next-config-js/headers)
