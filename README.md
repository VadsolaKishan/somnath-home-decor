<div align="center">

<img src="public/images/logo/somnath-logo-dark.svg" alt="SOMNATH HOME DECOR" width="260" />

# SOMNATH HOME DECOR

**Official Manufacturer Website & Digital Tile Catalogue**

Morbi, Gujarat, India · **718 Real Tile Designs** · **3 Official PDF Catalogues** · **Interactive 3D Animations**

![Next.js](https://img.shields.io/badge/Next.js-15-171717?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-171717?style=for-the-badge&logo=react&logoColor=D6A52C)
![TypeScript](https://img.shields.io/badge/TypeScript-5-171717?style=for-the-badge&logo=typescript&logoColor=D6A52C)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-171717?style=for-the-badge&logo=tailwindcss&logoColor=D6A52C)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-171717?style=for-the-badge&logo=framer&logoColor=D6A52C)

</div>

---

## Overview

A modern B2B tiles manufacturer website and digital product catalogue built for **SOMNATH HOME DECOR**. Showcases **718 verified tile designs** extracted directly from official brochures, downloadable PDF catalogues, factory & warehouse photography, Google Maps location, and a branded **EmailJS** enquiry and manual reply workflow — with no database, cart, checkout, login, or admin panel.

---

## 3D Animations & Motion

Every interactive animation is GPU-composited, mobile-friendly, and respects `prefers-reduced-motion`:

| Effect | Component | Description |
| :--- | :--- | :--- |
| **3D Liquid Gold Intro** | `src/components/home/GoldenDropIntro.tsx` | Real-time WebGL GLSL molten-gold wave gliding across a floating beveled 3D marble tile slab on every fresh load/refresh (zero initial flash, adaptive mobile DPR). |
| **3D Continuous Tile Wall Hero** | `src/components/home/HeroBanner.tsx` | Pointer-reactive 3D perspective wall of real tiles scrolling seamlessly across 3 desktop columns and cross-angled 2 mobile columns. |
| **3D Ambient Watermark & Facets** | `src/components/home/BrandStatementSection.tsx` | Floating official brand emblem watermark, perspective grid, and drifting glass facets with subtle pointer parallax. |
| **3D Interactive Tilt Cards** | `src/components/common/TiltCard3D.tsx` | Spring-damped `rotateX` / `rotateY` hover tilt with top golden specular sheen across Home, About, Export, Products, and Catalogues (disabled on touch taps). |
| **3D Social Dock** | `src/components/layout/SocialDock3D.tsx` | LinkedIn, Instagram, and Facebook brand logos with 3D tilt, parallax offset, glow borders, and animated floating labels. |
| **Signature Back-to-Top Button** | `src/components/common/ScrollToTopButton.tsx` | Bespoke double-chevron gold emblem with live scroll-progress ring and calm ease-in-out glide back to top. |
| **Liquid Spring Navigation** | `src/components/layout/Header.tsx` | Floating dark smoked-glass header with spring hover pill, sliding active golden underline, and instant optimistic route switching. |
| **Unified Page & Scroll Reveals** | `src/components/common/Reveal.tsx`, `PageBanner.tsx` | Curtain-fade banners and smooth `[0.16, 1, 0.3, 1]` scroll-reveal entrances across every page. |

---

## Product Collections (718 Designs)

| Category | Designs | Sizes / Subcategories | Official PDF |
| :--- | :---: | :--- | :--- |
| **Golden-Silver Highlighter** | **309** | 12×24 Regular, Metallic & Highgloss, Vitrosa & Sugar · 12×18 Regular, Vitrosa & Sugar | `golden-silver-highlighter.pdf` (53.1 MB) |
| **Golden God Tiles** | **81** | 12×18 Golden God · 8×12 Golden God · 12×24 Calligraphy & Vitrosa | `golden-god-tiles.pdf` (20.0 MB) |
| **Golden-Silver Border** | **328** | 10×600, 20×600, 40×600, 20×1200 mm · 24×2, 24×2.5, 12×2.5, 24×4 | `golden-silver-border.pdf` (38.9 MB) |

All product data lives in `src/data/catalog-products.json` and is pre-indexed in `src/lib/products.ts` using `Map` lookups for O(1) route performance.

---

## Pages & Routes

| Route | Purpose |
| :--- | :--- |
| `/` | Home — 3D tile wall hero, craftsmanship pillars, spaces & 3-step ordering overview |
| `/about` | About Us — 4K cleaned kiln banner, story, mission & vision, differentiators, 5-step process |
| `/products` | Category landing page for all 3 official collections |
| `/products/[category]` | Category gallery with subcategory tabs, search, filters, and smart pagination |
| `/products/[category]/[subcategory]` | Filtered subcategory view |
| `/product/[slug]` | Full-tile gallery, zoom lightbox, packing specs, WhatsApp CTA, and inline enquiry form |
| `/export` | Export — 4K warehouse showcase, packing highlights, and global supply overview |
| `/catalogues` | Official PDF brochures with in-page preview modal and direct download |
| `/contact` | Contact details, branded EmailJS enquiry form, and verified Google Maps location embed |
| `/reply` | Unlisted standalone (`noindex`) reply composer to send branded HTML replies via EmailJS |

---

## EmailJS Enquiry & Reply Flow

```mermaid
flowchart LR
    A["Visitor submits /contact or /product form"] --> B["EmailJS Template 1 (Company Inbox)"]
    B --> C["Click Reply by Email button"]
    C --> D["Opens unlisted /reply page (pre-filled)"]
    D --> E["EmailJS Template 2 (Branded Customer Reply)"]
```

Create a `.env.local` file in the project root (copy from `.env.example`):

```env
NEXT_PUBLIC_EMAILJS_SERVICE_ID=
NEXT_PUBLIC_EMAILJS_TEMPLATE_ID=
NEXT_PUBLIC_EMAILJS_REPLY_TEMPLATE_ID=
NEXT_PUBLIC_EMAILJS_PUBLIC_KEY=
```

Restart `npm run dev` after editing `.env.local`. When deployed over HTTPS, `{{logo_url}}` and `{{reply_page_url}}` automatically resolve to your live domain.

---

## Project Structure

```text
src/
├── app/                 # Next.js App Router pages, layout, template, API route
├── components/
│   ├── catalogues/      # PDF card & portal preview modal
│   ├── common/          # PageBanner, Reveal, TiltCard3D, EnquiryForm, ScrollToTopButton
│   ├── contact/         # ManualReplyForm (/reply)
│   ├── export/          # ExportCards3D
│   ├── home/            # GoldenDropIntro, HeroBanner, BrandStatementSection, TrustedSpacesSection
│   ├── layout/          # Header, Footer, SocialDock3D, SiteChrome, DevRouteWarmup
│   └── products/        # CategoryCard, ProductCard, ProductGrid, ProductGallery, ProductDetails
├── data/                # company.ts, categories.ts, catalogues.ts, productCounts.ts, heroTiles.ts, catalog-products.json
├── lib/                 # Indexed O(1) product & cached catalogue loaders
└── types/               # Shared TypeScript interfaces

public/
├── catalogues/          # 3 official PDF catalogues
└── images/
    ├── export/          # 4K warehouse photograph
    ├── factory/         # 4K kiln & factory photographs
    ├── hero/tiles/      # 9 real tile textures for Hero wall & WebGL intro
    ├── logo/            # SVG & PNG brand marks (incl. somnath-email-logo.png)
    └── products/        # 718 real tile images + 8 studio/page banners
```

---

## Running Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

### Scripts

| Command | Action |
| :--- | :--- |
| `npm run dev` | Start development server (`next dev --turbopack`) |
| `npm run build` | Create optimized production build |
| `npm start` | Serve production build |
| `npm run lint` | Run ESLint checks |
| `npx tsc --noEmit` | Run TypeScript type checks |

---

## Company Details

- **Brand:** SOMNATH HOME DECOR
- **Location:** Survey No. 59,60, Plot No.1, Near Cefone Ceramic, Jetpar-Pipli Road, Morbi, Gujarat (INDIA)
- **Phone / WhatsApp:** +91 99788 45672 · +91 99788 45673
- **Email:** somnathhomedecor@gmail.com
- **Instagram:** [@somnath_home_decor](https://www.instagram.com/somnath_home_decor?knvt=OGZoZmhnYm5jcG53)
<div align="center">

<img src="public/images/logo/somnath-logo-dark.svg" alt="SOMNATH HOME DECOR" width="260" />

# SOMNATH HOME DECOR

**Official Manufacturer Website & Digital Tile Catalogue**

Morbi, Gujarat, India · **718 Real Tile Designs** · **3 Official PDF Catalogues** · **Interactive 3D Animations**

![Next.js](https://img.shields.io/badge/Next.js-15-171717?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-171717?style=for-the-badge&logo=react&logoColor=D6A52C)
![TypeScript](https://img.shields.io/badge/TypeScript-5-171717?style=for-the-badge&logo=typescript&logoColor=D6A52C)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-171717?style=for-the-badge&logo=tailwindcss&logoColor=D6A52C)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-171717?style=for-the-badge&logo=framer&logoColor=D6A52C)

</div>

---

## Overview

A modern B2B tiles manufacturer website and digital product catalogue built for **SOMNATH HOME DECOR**. Showcases **718 verified tile designs** extracted directly from official brochures, downloadable PDF catalogues, factory & warehouse photography, Google Maps location, and a branded **EmailJS** enquiry and manual reply workflow — with no database, cart, checkout, login, or admin panel.

---

## 3D Animations & Motion

Every interactive animation is GPU-composited, mobile-friendly, and respects `prefers-reduced-motion`:

| Effect | Component | Description |
| :--- | :--- | :--- |
| **3D Liquid Gold Intro** | `src/components/home/GoldenDropIntro.tsx` | Real-time WebGL GLSL molten-gold wave gliding across a floating beveled 3D marble tile slab on every fresh load/refresh (zero initial flash, adaptive mobile DPR). |
| **3D Continuous Tile Wall Hero** | `src/components/home/HeroBanner.tsx` | Pointer-reactive 3D perspective wall of real tiles scrolling seamlessly across 3 desktop columns and cross-angled 2 mobile columns. |
| **3D Ambient Watermark & Facets** | `src/components/home/BrandStatementSection.tsx` | Floating official brand emblem watermark, perspective grid, and drifting glass facets with subtle pointer parallax. |
| **3D Interactive Tilt Cards** | `src/components/common/TiltCard3D.tsx` | Spring-damped `rotateX` / `rotateY` hover tilt with top golden specular sheen across Home, About, Export, Products, and Catalogues (disabled on touch taps). |
| **3D Social Dock** | `src/components/layout/SocialDock3D.tsx` | LinkedIn, Instagram, and Facebook brand logos with 3D tilt, parallax offset, glow borders, and animated floating labels. |
| **Signature Back-to-Top Button** | `src/components/common/ScrollToTopButton.tsx` | Bespoke double-chevron gold emblem with live scroll-progress ring and calm ease-in-out glide back to top. |
| **Liquid Spring Navigation** | `src/components/layout/Header.tsx` | Floating dark smoked-glass header with spring hover pill, sliding active golden underline, and instant optimistic route switching. |
| **Unified Page & Scroll Reveals** | `src/components/common/Reveal.tsx`, `PageBanner.tsx` | Curtain-fade banners and smooth `[0.16, 1, 0.3, 1]` scroll-reveal entrances across every page. |

---

## Product Collections (718 Designs)

| Category | Designs | Sizes / Subcategories | Official PDF |
| :--- | :---: | :--- | :--- |
| **Golden-Silver Highlighter** | **309** | 12×24 Regular, Metallic & Highgloss, Vitrosa & Sugar · 12×18 Regular, Vitrosa & Sugar | `golden-silver-highlighter.pdf` (53.1 MB) |
| **Golden God Tiles** | **81** | 12×18 Golden God · 8×12 Golden God · 12×24 Calligraphy & Vitrosa | `golden-god-tiles.pdf` (20.0 MB) |
| **Golden-Silver Border** | **328** | 10×600, 20×600, 40×600, 20×1200 mm · 24×2, 24×2.5, 12×2.5, 24×4 | `golden-silver-border.pdf` (38.9 MB) |

All product data lives in `src/data/catalog-products.json` and is pre-indexed in `src/lib/products.ts` using `Map` lookups for O(1) route performance.

---

## Pages & Routes

| Route | Purpose |
| :--- | :--- |
| `/` | Home — 3D tile wall hero, craftsmanship pillars, spaces & 3-step ordering overview |
| `/about` | About Us — 4K cleaned kiln banner, story, mission & vision, differentiators, 5-step process |
| `/products` | Category landing page for all 3 official collections |
| `/products/[category]` | Category gallery with subcategory tabs, search, filters, and smart pagination |
| `/products/[category]/[subcategory]` | Filtered subcategory view |
| `/product/[slug]` | Full-tile gallery, zoom lightbox, packing specs, WhatsApp CTA, and inline enquiry form |
| `/export` | Export — 4K warehouse showcase, packing highlights, and global supply overview |
| `/catalogues` | Official PDF brochures with in-page preview modal and direct download |
| `/contact` | Contact details, branded EmailJS enquiry form, and verified Google Maps location embed |
| `/reply` | Unlisted standalone (`noindex`) reply composer to send branded HTML replies via EmailJS |

---

## EmailJS Enquiry & Reply Flow

```mermaid
flowchart LR
    A["Visitor submits /contact or /product form"] --> B["EmailJS Template 1 (Company Inbox)"]
    B --> C["Click Reply by Email button"]
    C --> D["Opens unlisted /reply page (pre-filled)"]
    D --> E["EmailJS Template 2 (Branded Customer Reply)"]
```

Create a `.env.local` file in the project root (copy from `.env.example`):

```env
NEXT_PUBLIC_EMAILJS_SERVICE_ID=
NEXT_PUBLIC_EMAILJS_TEMPLATE_ID=
NEXT_PUBLIC_EMAILJS_REPLY_TEMPLATE_ID=
NEXT_PUBLIC_EMAILJS_PUBLIC_KEY=
```

Restart `npm run dev` after editing `.env.local`. When deployed over HTTPS, `{{logo_url}}` and `{{reply_page_url}}` automatically resolve to your live domain.

---

## Project Structure

```text
src/
├── app/                 # Next.js App Router pages, layout, template, API route
├── components/
│   ├── catalogues/      # PDF card & portal preview modal
│   ├── common/          # PageBanner, Reveal, TiltCard3D, EnquiryForm, ScrollToTopButton
│   ├── contact/         # ManualReplyForm (/reply)
│   ├── export/          # ExportCards3D
│   ├── home/            # GoldenDropIntro, HeroBanner, BrandStatementSection, TrustedSpacesSection
│   ├── layout/          # Header, Footer, SocialDock3D, SiteChrome, DevRouteWarmup
│   └── products/        # CategoryCard, ProductCard, ProductGrid, ProductGallery, ProductDetails
├── data/                # company.ts, categories.ts, catalogues.ts, productCounts.ts, heroTiles.ts, catalog-products.json
├── lib/                 # Indexed O(1) product & cached catalogue loaders
└── types/               # Shared TypeScript interfaces

public/
├── catalogues/          # 3 official PDF catalogues
└── images/
    ├── export/          # 4K warehouse photograph
    ├── factory/         # 4K kiln & factory photographs
    ├── hero/tiles/      # 9 real tile textures for Hero wall & WebGL intro
    ├── logo/            # SVG & PNG brand marks (incl. somnath-email-logo.png)
    └── products/        # 718 real tile images + 8 studio/page banners
```

---

## Running Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

### Scripts

| Command | Action |
| :--- | :--- |
| `npm run dev` | Start development server (`next dev --turbopack`) |
| `npm run build` | Create optimized production build |
| `npm start` | Serve production build |
| `npm run lint` | Run ESLint checks |
| `npx tsc --noEmit` | Run TypeScript type checks |

---

## Company Details

- **Brand:** SOMNATH HOME DECOR
- **Location:** Survey No. 59,60, Plot No.1, Near Cefone Ceramic, Jetpar-Pipli Road, Morbi, Gujarat (INDIA)
- **Phone / WhatsApp:** +91 99788 45672 · +91 99788 45673
- **Email:** somnathhomedecor@gmail.com
- **Instagram:** [@somnath_home_decor](https://www.instagram.com/somnath_home_decor?knvt=OGZoZmhnYm5jcG53)
