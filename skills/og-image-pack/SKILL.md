---
name: og-image-pack
description: Generate OG image variants (Twitter/LinkedIn/Hacker News/Product Hunt sizes) for every product in a Next.js project's product list. Uses @vercel/og-style dynamic image generation; outputs commits-ready .tsx files.
---

# /og-image-pack

When invoked, ask the user for:
1. Path to the Next.js project root
2. The product-list file (e.g., `data/products.json` or `lib/products.ts`)

## Steps

1. Read the product list. Extract `slug`, `title`, optional `pitch`,
   optional `category`.

2. Determine the existing OG-image route convention (look for
   `opengraph-image.tsx` already in the project). If none, scaffold one.

3. For each product, generate or update the OG image route file at:
   ```
   app/products/[slug]/opengraph-image.tsx
   ```
   The route uses `next/og`'s `ImageResponse` and renders a 1200×630
   product-specific image with:
   - The `openclaw` (or project name) tagline at top
   - The product title (large, bold, max 2 lines)
   - The pitch (smaller, 2-3 lines)
   - A footer line with the site URL + product count

4. ALSO generate Twitter / LinkedIn variants if requested:
   - Twitter: 1200×675 (slightly different aspect, same composition)
   - LinkedIn: 1200×627 (very close to 1200×630)
   - Square (Instagram, Pinterest): 1200×1200

5. Verify: run `next build` and confirm each `/products/<slug>/opengraph-image`
   route returns 200 with `Content-Type: image/png`.

## Template (the route file)

```tsx
import { ImageResponse } from "next/og";
import { loadProduct } from "@/lib/products";

export const runtime = "edge";
export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

export default async function Image({ params }: { params: { slug: string } }) {
  const p = loadProduct(params.slug);
  return new ImageResponse(
    <div style={{ ... }}>
      <div>{PROJECT_NAME}</div>
      <div>{p.title}</div>
      <div>{p.pitch}</div>
    </div>,
    size
  );
}
```

## Constraints

- DON'T change existing branding/colors without asking — read the
  project's existing layout.tsx for the palette.
- @vercel/og uses Edge runtime — make sure the file imports work with
  Edge (no Node-only modules like `fs` at module scope).
- Each route is dynamically rendered per-request and cached by Vercel
  for 1 year — efficient.

## Tools needed

- Read (project root + product-list file)
- Write (one .tsx per product, or one shared route)
- Bash (run `next build` to verify)
