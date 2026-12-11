---
name: 3d-website
description: Build a scroll-driven 3D parallax website with Claude Code and Google Nano Banana 3 (gemini-nano-banana-3). Generates one cohesive master hero photograph, decomposes it into pixel-aligned inpainted background + native transparent RGBA foreground layers, converts layers to optimized WebP, sandwiches live SEO HTML typography between the layers, and enforces a mobile-safe responsive breakpoint.
---

# `/3d-website` — Nano Banana 3 + Claude Code 3D Parallax Skill

Use this skill whenever the user asks to build a high-end, scroll-driven **3D parallax landing page** using **Nano Banana 3 (`gemini-nano-banana-3`)** and **Claude Code**.

---

## Prerequisites

1. A Google AI Studio API key saved in `.env` at the project root:
   ```env
   GEMINI_API_KEY=your_google_ai_studio_key
   ```
2. The `gemini-api` CLI installed (or the Google GenAI SDK).

---

## 5-Step Production Workflow

### Step 1: Design One Cohesive Scene (Never Paste Unrelated Objects)
Always start from **one cohesive editorial photograph** where the foreground subject, ground/ledge, and distant background naturally belong together (e.g., an electric hypercar on a wet alpine pass, architecture on a coastal cliff, a studio sculpture on a travertine plinth). Leave clean open atmospheric space in the upper half for giant headline typography.

```sh
gemini-api image "<cohesive editorial scene prompt, wide 16:9, clean open upper sky, zero text>" \
  -m gemini-nano-banana-3 --aspect-ratio 16:9 --image-size 2K \
  --output-mime-type image/jpeg --out ./assets/hero-master.jpg
```

### Step 2: Native Layer Decomposition (Pixel-Aligned Inpaint + Transparent Cutout)
Pass `-i ./assets/hero-master.jpg` into both calls so lighting, perspective, and pixel geometry stay 100% locked:

1. **Inpainted Background Plate (remove foreground subject, preserve mountains/sky):**
   ```sh
   gemini-api image "Remove the foreground subject completely from this exact photograph and cleanly inpaint the background behind it. Keep the exact same camera angle, framing, lighting, and horizon pixel-for-pixel identical. Zero text." \
     -m gemini-nano-banana-3 -i ./assets/hero-master.jpg \
     --aspect-ratio 16:9 --image-size 2K \
     --output-mime-type image/jpeg --out ./assets/hero-bg.jpg
   ```

2. **Native Transparent RGBA Foreground Cutout (zero Photoshop masking):**
   ```sh
   gemini-api image "Keep ONLY the foreground subject and its immediate supporting ground/ledge from this exact photograph in their exact original pixel positions, scale, and lighting. Remove the entire sky and distant background and replace them with a completely transparent background. Crisp clean edges, zero halos." \
     -m gemini-nano-banana-3 -i ./assets/hero-master.jpg \
     --aspect-ratio 16:9 --image-size 2K \
     --background transparent --output-mime-type image/png --out ./assets/hero-fg.png
   ```

### Step 3: Optimize Layers to WebP Before Shipping
Never deploy raw 4K/2K uncompressed PNGs (which easily exceed 15–25 MB). Convert both layers to **WebP** (`quality=88–90`, preserving alpha on the foreground layer) so the full 3D hero loads in under 400 ms.

### Step 4: Build the Typography Sandwich (60 FPS GPU `transform3d`)
Stack the three depth planes cleanly using CSS `z-index` and a throttled `requestAnimationFrame` scroll listener (never jittery raw `window.onscroll` layout shifts):

- **`z-index: 10` — Background Plate (`0.18x` scroll speed):** Slow atmospheric drift + subtle scale.
- **`z-index: 20` — Live HTML `<h1>` Headline (`0.55x` scroll speed):** Real, crisp, Google-SEO-readable typography that physically tucks *behind* the foreground object as the visitor scrolls.
- **`z-index: 30` — Transparent Foreground Cutout (`-0.12x` counter-drift):** Moves crisply over the headline for unmistakable 3D depth.

### Step 5: Enforce Mobile Breakpoint & Brand Hex Lock
- **Mobile Breakpoint (`@media (max-width: 768px)`):** Disable heavy vertical parallax velocity on narrow viewports and adjust foreground `z-index` / offset so the foreground object **never covers the primary Call-to-Action button**.
- **Brand Consistency:** Lock all UI accents, surfaces, and subsequent sections to a strict Vercel-style dark or editorial palette (hairline `1px` borders, crisp contrast, restrained accent color).
