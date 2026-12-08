# Question 15: How Does Font Optimization Work in Next.js?

## Interview Question

What is `next/font`? How does it optimize Google Fonts and local fonts, and what problems does it solve?

## Answer

### 1. Short Answer

`next/font` is a built-in module that **downloads font files at build time and self-hosts them** with your static assets. It automatically adds `font-display: swap` behavior, preloads the needed files, and generates **fallback font metrics** (`size-adjust`) so that text doesn't jump when the web font loads. Result: no requests to Google from the browser (better privacy and performance) and near-zero **layout shift (CLS)** caused by fonts.

### 2. Detailed Explanation

Loading fonts the traditional way:

```html
<link href="https://fonts.googleapis.com/css2?family=Inter&display=swap" rel="stylesheet" />
```

has several costs:

1. **Extra connections**: DNS + TLS to `fonts.googleapis.com`, then another to `fonts.gstatic.com`.
2. **Render-blocking CSS**: The stylesheet must load before text can render with the font.
3. **Layout shift**: The fallback font (e.g. Arial) has different metrics from the web font, so text reflows when the font swaps in.
4. **Privacy**: Each visitor's IP is sent to a third party, which matters for GDPR in some jurisdictions.

`next/font` solves these:

| Problem | `next/font` solution |
|---|---|
| Third-party requests | Fonts downloaded at build time and served from your domain (`/_next/static/media/...`) |
| Slow discovery | Automatic `<link rel="preload">` for the font files the route uses |
| Layout shift | Generates a fallback `@font-face` with `size-adjust`, `ascent-override`, etc., to match the web font's metrics |
| Large files | `subsets` limits the characters included (e.g. only `latin`) |
| Many weight files | Prefers **variable fonts** (one file for all weights) |

### 3. How Does It Work?

```mermaid
flowchart LR
    subgraph Build["next build"]
        A["Your code: Inter from next/font/google"] --> B["Download font files from Google once"]
        B --> C["Store in .next/static/media"]
        B --> D["Generate @font-face CSS + metric-adjusted fallback"]
        D --> E["Return unique className and CSS variable"]
    end

    subgraph Runtime["Browser"]
        F["HTML with preload link for font"] --> G["Fetch font from YOUR domain"]
        G --> H["Text renders with fallback, then swaps with no visible shift"]
    end

    E --> F
```

**Explanation:** All work with Google's servers happens once during the build. At runtime the browser only talks to your domain. The generated fallback font is adjusted to the web font's metrics, so the swap is visually almost seamless.

### 4. Practical Example

**Google font with CSS variables (works well with Tailwind):**

```tsx
// app/fonts.ts
import { Inter, JetBrains_Mono } from 'next/font/google';
import localFont from 'next/font/local';

export const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
});

export const mono = JetBrains_Mono({
  subsets: ['latin'],
  variable: '--font-mono',
  weight: ['400', '700'], // required only for non-variable fonts
});

export const brand = localFont({
  src: [
    { path: './fonts/Brand-Regular.woff2', weight: '400', style: 'normal' },
    { path: './fonts/Brand-Bold.woff2', weight: '700', style: 'normal' },
  ],
  variable: '--font-brand',
});
```

```tsx
// app/layout.tsx
import { inter, mono, brand } from './fonts';
import './globals.css';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={`${inter.variable} ${mono.variable} ${brand.variable}`}>
      <body className="font-sans">{children}</body>
    </html>
  );
}
```

```css
/* app/globals.css (Tailwind CSS v4) */
@import 'tailwindcss';

@theme inline {
  --font-sans: var(--font-inter);
  --font-mono: var(--font-mono);
  --font-brand: var(--font-brand);
}
```

```tsx
// Usage anywhere
<h1 className="font-brand text-4xl">Acme</h1>
<code className="font-mono">npm run build</code>
```

### 5. Code Explanation

- **`Inter({...})`**: This is a **function call evaluated at build time**. Next.js's compiler replaces it with generated CSS and a unique class name. Options must be literal values (no runtime variables).
- **`subsets: ['latin']`**: Only Latin characters are included and preloaded, which reduces file size. Add `latin-ext`, `cyrillic`, etc. as needed.
- **`variable: '--font-inter'`**: Exposes the font as a CSS custom property, so you can reference it in CSS or Tailwind instead of applying a class directly.
- **`weight`**: Needed only for non-variable fonts; Inter is variable, so it is omitted.
- **`localFont`**: The same optimizations for your own font files (path relative to the file that calls it).
- **Root layout**: Applying the variables on `<html>` makes them available everywhere. Fonts are preloaded only on routes where they're used.

### 6. Best Practices

- Define fonts **once** in a shared module (`app/fonts.ts`) and import them. Each call to a font loader creates a separate instance.
- Prefer **variable fonts** to reduce the number of files.
- Limit `subsets` and weights to what you actually use.
- Use `display: 'swap'` (the default) so text is visible immediately.
- Use the `variable` option for flexible integration with Tailwind or CSS Modules.

### 7. Common Mistakes

- Still adding `<link>` tags to Google Fonts in addition to `next/font`, which downloads fonts twice.
- Calling `Inter()` inside a component. Font loaders must be called at module scope.
- Loading many fonts and weights "just in case," which increases preload weight and slows LCP.
- Passing dynamic values to font options (they're evaluated at build time).

### 8. Interview Tip

Mention the three wins: **self-hosting (privacy and fewer connections), preloading (speed), and fallback metric adjustment (no CLS)**. Saying that the font is downloaded *at build time* shows you understand how it works internally.

## Key Takeaways

- `next/font` self-hosts Google and local fonts by downloading them at build time.
- It preloads fonts and generates metric-matched fallbacks to prevent layout shift.
- Use `subsets`, variable fonts, and CSS variables for efficient integration.
- Define fonts once at module scope and reuse them.

## References

- [Next.js Docs: Font Optimization](https://nextjs.org/docs/app/getting-started/fonts)
- [Next.js Docs: Font API Reference](https://nextjs.org/docs/app/api-reference/components/font)
- [web.dev: Best practices for fonts](https://web.dev/articles/font-best-practices)
