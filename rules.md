# NO LABEL — WEBSITE BUILD BRIEF
## Strict Instructions for Coding Agent
### Version: 1.0 | Project: NO LABEL Streetwear eCommerce | Location: Nairobi, Kenya

---

> **READ THIS ENTIRE DOCUMENT BEFORE WRITING A SINGLE LINE OF CODE.**
> Every section is mandatory. Every specification is exact. Do not improvise design decisions. You are the engineer. The design is already decided. Your job is to execute it with zero deviation.

---

## 0. GOLDEN RULES (Non-Negotiable)

1. **DO NOT invent design decisions.** If a hex code is given, use it exactly. If a font is specified, use it exactly. If a spacing value is given, use it exactly.
2. **DO NOT use any CSS framework** (no Bootstrap, no Tailwind, no Bulma). Write raw, clean CSS only.
3. **DO NOT use any JavaScript framework** (no React, no Vue, no Angular). Write vanilla JS only.
4. **DO NOT use placeholder images.** All product images must be real Unsplash URLs as specified in the data layer. Images MUST load and display correctly.
5. **DO NOT use Lorem Ipsum.** All text is provided in this document.
6. **DO NOT add features not listed here.** Every feature is intentional. Adding unrequested features is a failure.
7. **Every breakpoint must be tested** before considering a section complete.
8. **Accessibility is mandatory:** All images need `alt` text, all interactive elements need `:focus` states, all colour contrast must meet WCAG AA minimum.
9. **The site is a single HTML file.** All CSS and JS must be embedded in `<style>` and `<script>` tags respectively. No external files except Google Fonts.
10. **Admin password is: `nolabel2024`** — do not hardcode it visibly, store it as a const in JS.

---

## 1. TECH STACK

```
- Single HTML file
- CSS custom properties (CSS variables) only
- Vanilla JavaScript (ES6+)
- Google Fonts via CDN link (Bebas Neue + Syne + DM Mono)
- Unsplash CDN for product images (URLs provided)
- localStorage for admin data persistence
- IntersectionObserver for scroll animations
- requestAnimationFrame for cursor animation
- No build tools. No npm. No bundlers.
```

---

## 2. DESIGN SYSTEM

### 2.1 Colour Palette

```css
:root {
  /* Core */
  --black:         #0A0A0A;
  --dark:          #161616;
  --grey-dark:     #2E2E2E;
  --grey-mid:      #6B6B6B;
  --grey-light:    #BEBEBE;
  --off-white:     #F2F0EB;
  --white:         #FDFCFA;

  /* Brand Accents */
  --red:           #C8102E;   /* Primary accent — stop-sign red */
  --red-faded:     #8A2030;   /* Darker red for hover states */
  --red-muted:     rgba(200,16,46,0.12);

  --green:         #1A3C2A;   /* Jungle green */
  --green-faded:   #3D6650;   /* Lighter jungle green */
  --green-muted:   rgba(26,60,42,0.15);

  /* Functional */
  --bg:            #F2F0EB;   /* Page background */
  --text:          #0A0A0A;   /* Body text */
  --text-muted:    #6B6B6B;
  --border:        rgba(10,10,10,0.10);
  --border-light:  rgba(10,10,10,0.05);

  /* Transitions */
  --t:             0.38s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  --tf:            0.18s ease;
}
```

**Rules:**
- Red (`#C8102E`) is used for: CTA buttons (primary hover fill), badges labelled "drop", the NO LABEL logo mark, accent lines, stat numbers in dark sections, newsletter section background.
- Green (`#1A3C2A`) is used for: cap spotlight section background, every other category card hover tint, secondary newsletter button hover.
- Black (`#0A0A0A`) is used for: nav background (after scroll), hero section, dark sections, product card quick-add bar.
- Grey-mid (`#6B6B6B`) is used exclusively for subtext, metadata, and ticker text.
- Off-white (`#F2F0EB`) is the page default background — NOT pure white.

### 2.2 Typography

```
Google Fonts CDN URL:
https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Syne:wght@400;500;600;700;800&family=DM+Mono:ital,wght@0,300;0,400;0,500;1,300&display=swap
```

**Usage rules — these are strict:**

| Role | Font | Weight | Size | Letter-spacing | Transform |
|---|---|---|---|---|---|
| Hero title | Bebas Neue | 400 | clamp(5.5rem, 14vw, 15rem) | 0.02em | none |
| Section titles | Bebas Neue | 400 | clamp(2.5rem, 5vw, 5rem) | 0.02em | none |
| Product card name | Syne | 600 | 0.87rem | 0.02em | none |
| Body copy | Syne | 400 | 1rem | none | none |
| Labels / eyebrows | DM Mono | 400 | 0.63–0.67rem | 0.18–0.22em | uppercase |
| Prices | DM Mono | 400 | 0.78rem–1.1rem | 0.06em | none |
| Nav links | DM Mono | 400 | 0.67rem | 0.16em | uppercase |
| Button text | DM Mono | 400 | 0.68–0.72rem | 0.18–0.20em | uppercase |
| Table cells | DM Mono | 400 | 0.70rem | 0.06em | none |
| Table headers | DM Mono | 400 | 0.58rem | 0.20em | uppercase |

**Rules:**
- NEVER use Inter, Roboto, Arial, or system-ui.
- Bebas Neue is for display text ONLY. Never use it for body copy or labels.
- DM Mono is for all metadata, prices, labels, nav, and buttons.
- Syne is for body copy and product names.

### 2.3 Spacing System

Use multiples of `0.5rem`:
- `0.5rem`, `1rem`, `1.5rem`, `2rem`, `2.5rem`, `3rem`, `4rem`, `5rem`, `6rem`, `8rem`, `10rem`

Section padding: `6rem 0` minimum. Hero-style sections: `8rem 0` to `10rem 0`.

### 2.4 The NO LABEL Logo

The logo is an **SVG stop-sign (octagon)** with a diagonal line through it and the word "label" in small DM Mono text inside.

**Exact SVG construction (60×60 viewBox):**
```svg
<svg width="30" height="30" viewBox="0 0 60 60" fill="none">
  <polygon points="18 2, 42 2, 58 18, 58 42, 42 58, 18 58, 2 42, 2 18"
    fill="#C8102E" stroke="#C8102E" stroke-width="1"/>
  <line x1="8" y1="52" x2="52" y2="8" stroke="white" stroke-width="2.5"/>
  <text x="30" y="34" text-anchor="middle"
    font-family="DM Mono, monospace" font-size="9"
    fill="white" letter-spacing="1.5" font-weight="400">label</text>
</svg>
```

**Four logo variants that must appear in the "The Mark" section:**
1. **Primary (Red fill):** Red octagon, white diagonal line, white "label" text — used on dark/hero backgrounds
2. **Outline (Light BG):** Black octagon outline only (fill:none), red diagonal line, black "label" text — used on light backgrounds
3. **Green colourway:** Green (#1A3C2A) fill, red diagonal line, white "label" text
4. **Ghost (Dark BG):** No fill, 65% white stroke, 65% white line, 60% white "label" text — used as watermark

Use the 80×80 viewBox version for the logo variants display section.

---

## 3. SECTION-BY-SECTION SPECIFICATIONS

### 3.1 Navigation (Fixed, Full-Width)

**Behaviour:**
- Fixed to top of viewport at all times
- On scroll past 60px: add class `.scrolled` → background becomes `rgba(242,240,235,0.94)` with `backdrop-filter: blur(14px)` and a bottom border `1px solid var(--border)`
- Before scroll: fully transparent

**Left:** Logo mark (SVG, 30×30) + "NO LABEL" wordmark in Bebas Neue 1.5rem 0.12em tracking
**Centre:** Nav links — Shop, Caps, Drops, Brand, Sizing (DM Mono, 0.67rem, 0.16em, uppercase). Each link has an underline that animates width 0→100% on hover.
**Right:** Search icon (SVG), Cart button with animated count badge, Hamburger (mobile only, hidden above 768px)

**Cart badge:** Red (`#C8102E`) circle, white text. Scale(0) by default, scales to 1 when cart has items.

**Admin trigger:** Clicking the logo 5 times in under 2 seconds opens the admin panel. Also triggered by `Ctrl+Shift+A`.

### 3.2 Mobile Menu

- Full-viewport overlay, background `#0A0A0A`
- Slides in from top (`translateY(-100%)` → `translateY(0)`) on 0.5s cubic-bezier
- Nav links in Bebas Neue, `clamp(3rem, 8vw, 5rem)`, white, red on hover
- Hamburger animates to X when menu is open (top/bottom lines rotate ±45°, middle fades out)

### 3.3 Hero Section

**Height:** `100svh`
**Background:** Black (`#0A0A0A`) with a real photo behind it at `opacity: 0.35` + `filter: grayscale(30%)`
**Image:** `https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=1600&q=80`
**Overlay:** `linear-gradient(to top, rgba(10,10,10,0.88) 0%, rgba(10,10,10,0.20) 60%, transparent 100%)`
**Grain texture:** SVG noise overlay at `opacity: 0.035`

**Content (bottom-left, z-index:2, padding 4rem 2.5rem):**
- Eyebrow: `"Collection 001 — Now Available in Nairobi"` — DM Mono 0.67rem, 0.22em tracking, grey-light, animates up with delay
- H1: `"NO"` line 1, `"LABEL"` line 2 (LABEL is coloured `#C8102E`). Bebas Neue clamp(5.5rem, 14vw, 15rem). Line-height 0.88.
- Subtitle: `"Anti-hype. Anti-logo. Every piece carries only one mark — the mark of nothing. That's the point."` — Syne 1rem, grey-light
- Two CTAs: "Shop The Drop" (filled white, red fill on hover) and "Our Philosophy" (outlined, ghost)

**Scroll indicator (bottom-right):** Vertical "Scroll" text in DM Mono + animated line (top-to-bottom sweep)

**Entrance animations:** All hero content items stagger-animate up from translateY(30px) → 0 with opacity 0→1. Delays: eyebrow 0.3s, H1 0.5s, subtitle 0.9s, CTAs 1.1s, scroll indicator 1.6s.

### 3.4 Ticker / Marquee

**Background:** `#0A0A0A`
**Text:** DM Mono, 0.63rem, 0.22em, uppercase, `#6B6B6B`
**Separator:** `◆` in `#C8102E` (red)

Content: `NO LABEL ◆ DROP 001 ◆ Anti-Brand. Anti-Hype. ◆ Fitted Caps — Nairobi ◆ Free Delivery Over KES 5,000`

**Animation:** CSS `animation: tickerScroll 28s linear infinite` using `translateX(0) → translateX(-50%)`. Content must be duplicated so the loop is seamless.

### 3.5 Logo Variants Section ("The Mark")

**Background:** `#FDFCFA` (white)
**Border-bottom:** `1px solid var(--border)`

Section header: label "Identity" + title "The Mark" + right-side description paragraph in DM Mono 0.67rem.

4-column grid (2-column on mobile) with 2px gaps on a `var(--border)` background (creates a hairline grid effect).

Each card: `padding: 2.5rem 1.5rem`, centred content (SVG above, label below in DM Mono 0.58rem, 0.20em, uppercase).

Background colours per card:
1. `#C8102E` (red) — "Primary Mark — Red"
2. `#FDFCFA` (white) — "Outline Mark — Light BG"  
3. `#1A3C2A` (green) — "Green Colourway"
4. `#0A0A0A` (black) — "Ghost Mark — Dark BG"

### 3.6 Featured Drop

**Background:** `#F2F0EB`

2-column grid (left: main hero product, right: two stacked smaller products). 2px gaps, `var(--border-light)` background.

Left item: `aspect-ratio: 4/5`. Right items: each `flex: 1`, `min-height: 200px`.

Each item:
- Real product photo (see product data below) with `object-fit: cover`
- On hover: image scales to `scale(1.04)` over 0.8s
- Gradient overlay: `linear-gradient(to top, rgba(10,10,10,0.72) 0%, transparent 55%)`
- Bottom-left info: red pill badge, product name in Bebas Neue, price in DM Mono grey-light

Products shown:
- Main: `cap-001` (FITTED CAP 001, KES 12,500)
- Top-right: `tee-001` (NL CIRCLE TEE, KES 8,200)
- Bottom-right: `hoodie-001` (TACTICAL HOODIE, KES 17,800)

### 3.7 Categories Grid

**Background:** `#0A0A0A`, text white
5-column grid (3 on tablet, 2 on mobile). 1px gaps on `rgba(255,255,255,0.05)` background.

Each category card:
- `min-height: 260px`
- `flex-direction: column`, `justify-content: space-between`
- Number: DM Mono 0.58rem 0.20em, `rgba(255,255,255,0.25)`
- Name: Bebas Neue 2rem
- Count: DM Mono 0.62rem, `rgba(255,255,255,0.30)`

**Hover state:** Red tinted background overlay (opacity 0→0.08). Name letter-spacing animates from default to 0.06em.

Alternating cards (02, 04) use green tint instead of red on hover.

Categories: 01 Caps, 02 Tees, 03 Hoodies, 04 Sweats, 05 Jeans

Each category click: calls `filterP('caps')` etc. and scrolls to the shop section.

### 3.8 Shop Grid

**Background:** `#F2F0EB`

**Filter bar:** Flex row, `border: 1px solid var(--border)`, no gaps (border-right dividers between buttons). Buttons: DM Mono 0.63rem 0.18em uppercase. Active/hover: background becomes `#0A0A0A`, text becomes white.

**Product grid:** 4 columns (3 on tablet, 2 on mobile). 2px gaps on `var(--border-light)`.

**Product card structure:**
```
.product-card (white bg)
  .card-img-wrap (aspect-ratio: 3/4, grey-light bg)
    img (object-fit: cover, scales on hover)
    .badge (absolute, top-left)
    .quick-add (absolute, bottom, slides up on hover)
  .card-info
    .product-name (Syne 600)
    .product-sub (DM Mono muted)
    .product-price (DM Mono)
    .swatches (small coloured circles)
```

**Quick-add bar:** `background: #0A0A0A`, white text, `transform: translateY(100%)` default, `translateY(0)` on parent hover. 0.38s cubic-bezier transition.

**Badge types:**
- `drop` → red background (`#C8102E`), white text
- `new` → black background, white text
- `sold` → grey-light background, white text
- `green` → green background (`#1A3C2A`), white text

### 3.9 Cap Spotlight Section

**Background:** `#1A3C2A` (jungle green)
**Text:** White

2-column grid with 6rem gap (single column on mobile, hide image column).

**Left column:**
- Label: "Signature Piece" — DM Mono 0.63rem, 0.25em, `rgba(255,255,255,0.40)`
- Headline: "THE FITTED CAP" — Bebas Neue clamp(4rem, 8vw, 9rem), line-height 0.88. "CAP" is coloured `#C8102E`
- Description: Syne 0.95rem, line-height 1.75, `rgba(255,255,255,0.60)`
- Feature list: 5 items. Each: red dot (4px, `#C8102E`) + DM Mono 0.68rem 0.12em uppercase, `rgba(255,255,255,0.50)`
- CTA button: "Shop All Caps" — DM Mono 0.70rem, outlined (`rgba(255,255,255,0.30)` border), red border + red tint on hover

**Right column:**
- Product image: `https://images.unsplash.com/photo-1576871337622-98d48d1cf531?auto=format&fit=crop&w=900&q=80`
- `aspect-ratio: 4/5`, `object-fit: cover`
- Floating info card (absolute, bottom-left, extends outside): `background: #0A0A0A`, padding 1.5rem, width 170px. Label "From" in DM Mono, price "KES 12,500" in Bebas Neue 2rem white.

### 3.10 Brand Story Section

**Background:** `#0A0A0A`
**Text:** White

2-column grid (1fr + 2fr). Single column on mobile.

**Left sidebar:**
- "Identity" label in DM Mono, `rgba(255,255,255,0.25)`
- Ghost logo SVG (80×80, outline only variant)
- Short logo philosophy text: DM Mono 0.63rem, `rgba(255,255,255,0.30)`, line-height 1.85

**Right main:**
- Manifesto: `"WEAR NOTHING LOUDER"` — Bebas Neue clamp(2.8rem, 5vw, 5.5rem), line-height 0.92. "LOUDER" is `#C8102E`.
- Two paragraphs of body copy in Syne 1rem, line-height 1.8, `rgba(255,255,255,0.55)`
- Stats grid (3 columns, 2px gaps on `rgba(255,255,255,0.05)` bg):
  - `001` / Drop Released
  - `26` / Pieces  
  - `0` / Collaborations
  - Numbers: Bebas Neue 3.5rem, `#C8102E`. Labels: DM Mono 0.60rem uppercase, `rgba(255,255,255,0.30)`

### 3.11 Sizing Section

**Background:** `#FDFCFA`

Tab switcher: 4 tabs (Tees/Sweats, Hoodies, Caps, Jeans). Same style as filter bar.

Active tab: black background, white text.

Table: Full-width, `border-collapse: collapse`. DM Mono for all text. Headers: 0.58rem uppercase, muted. Cells: 0.70rem, 1rem 1.5rem padding. Rows: bottom border `var(--border-light)`. Row hover: subtle background `rgba(10,10,10,0.025)`.

**Sizing data to implement — Tees/Sweats:**
```
XS | 96–100 | 68 | 44 | 62 | Oversized | 175cm → XS
S  | 100–104| 70 | 46 | 63 | Oversized | 180cm → S
M  | 106–110| 73 | 48 | 64 | Oversized | 183cm → M
L  | 112–116| 76 | 51 | 65 | Oversized | 186cm → L
XL | 118–122| 78 | 53 | 66 | Oversized | 190cm → XL
XXL| 124–130| 81 | 56 | 67 | Oversized | —
```

**Caps:**
```
S/M  | 54–57 | 8cm   | 7cm   | Fitted | Smaller head shapes
M/L  | 57–60 | 8.5cm | 7cm   | Fitted | Model size
L/XL | 60–63 | 9cm   | 7.5cm | Fitted | Wider crown profile
```

Note at bottom: DM Mono 0.60rem italic, muted: `"* All NL pieces are cut oversized by design. If you prefer a closer fit, size down one."`

### 3.12 Newsletter Section

**Background:** `#C8102E` (red)
**Text:** White

2-column grid. Left: Big headline "FIRST TO KNOW" in Bebas Neue, subtitle "Drop alerts. No spam. No label." in DM Mono.

Right: Email form row (`border: 1.5px solid rgba(255,255,255,0.30)`). Input: transparent background, white text and placeholder. Submit button: black bg → green bg on hover. DM Mono 0.63rem uppercase.

On valid email submit: button text changes to "Subscribed ✓", background becomes `#1A3C2A`, resets after 3 seconds.

### 3.13 Footer

**Background:** `#0A0A0A`
**4-column grid** (1fr + 2fr + 2fr + 2fr) collapses to 2-col on tablet, 1-col on mobile.

Column 1: Logo + "NO LABEL" + brand description paragraph.
Columns 2–4: "Shop", "Brand", "Support" with link lists.

Bottom bar: border-top `rgba(255,255,255,0.05)`. Left: copyright. Right: Instagram, TikTok, X links.

---

## 4. INTERACTIVE COMPONENTS

### 4.1 Custom Cursor

Implement a custom cursor with two elements: a small dot and a larger ring.

- Dot: 6px, filled `var(--text)`, follows mouse at 100% speed via `requestAnimationFrame`.
- Ring: 34px, border `1.5px solid var(--text)`, follows mouse with lag (lerp: `rx += (mx - rx) * 0.12`), opacity 0.45.
- On hover of interactive elements (links, buttons, product cards): add class `cursor-hover` to body → ring expands to 52px, opacity 1, both change colour to `#C8102E`.
- Set `cursor: none` on `body`.

### 4.2 Cart Sidebar

Slides in from the right on button click. Dark overlay behind it.

Structure:
- Header: "YOUR BAG" title + close X button
- Items list: scrollable
- Footer: subtotal + "Proceed to Checkout" button + free delivery note

Each cart item: 3-column grid (image 80px | product info | price). Product info includes name, metadata (size/colour), qty controls (+/− buttons).

Qty controls: 24×24 buttons with border. On hover: black bg, white text.

Checkout button: black bg → red bg on hover.

All prices in `KES X,XXX` format (Kenyan Shillings with comma separator).

### 4.3 Product Modal

Centred overlay modal. Two-column layout: left gallery image, right product info.

Left (50%): Full product photo, `aspect-ratio: 3/4`.

Right (50%): Scrollable panel with:
- Category tag (DM Mono, muted)
- Product name (Bebas Neue 2.8rem)
- Price (DM Mono 1.05rem)
- Size selector: grid of square buttons (44×44px). Active/hover: black bg, white text.
- Colour swatches: 26px circles, red/green border on active.
- "Add to Bag" button: full width, black bg → red bg on hover.
- 3 accordion items: Details, Materials & Care, Shipping & Returns. Toggle by clicking header. `+` changes to `−` when open.

Close button: absolute top-right, 38×38px. Black bg on hover.

Clicking overlay closes modal.

### 4.4 Admin Panel

Triggered by: clicking logo 5× in 2 seconds OR `Ctrl+Shift+A`.

Opens a centred modal overlay. Initially shows a **password screen**:
- "Admin Access" heading in Bebas Neue
- Password input (type=password)
- Submit button: "Enter"
- Error message (display:none by default, shows "Incorrect password" on wrong attempt)

Correct password: `nolabel2024`

After correct password, shows **product management panel:**

For each product, render a row with:
- Product thumbnail (60×72px)
- Product name + category info
- Price input (type=number, step=100, min=0) — pre-filled with current price
- "📷 Upload Photo" label triggering hidden `<input type="file" accept="image/*">`. On file select: reads as base64 DataURL, updates the thumbnail preview inline.

"Save All Changes" button at the bottom:
- Saves price and image overrides to `localStorage` key `nl_products` as JSON
- Re-renders the product grid with new data
- Updates hero product prices inline
- Shows "✓ Changes saved successfully" confirmation text for 3 seconds

**localStorage schema:**
```json
[
  { "id": "cap-001", "price": 12500, "img": "https://..." },
  { "id": "tee-001", "price": 8200, "img": "https://..." }
]
```

On page load: check localStorage. If data exists, merge price/img overrides into the default product array.

---

## 5. PRODUCT DATA

All products with exact details. Prices in KES (integer, no formatting in JS variables).

```javascript
const defaultProducts = [
  {
    id: 'cap-001', name: 'FITTED CAP 001',
    sub: '6-Panel Structured Wool-Blend', cat: 'caps',
    price: 12500, badge: 'drop',
    colors: ['#0A0A0A', '#3D3D28', '#18223A', '#C8102E'],
    sizes: ['S/M', 'M/L', 'L/XL'],
    img: 'https://images.unsplash.com/photo-1588850561407-ed78c282e89b?auto=format&fit=crop&w=800&q=80',
    details: 'Structured 6-panel fitted cap. Embroidered NO LABEL stop-sign mark, front-centre. Metal buckle back strap.',
    materials: '60% Wool / 40% Nylon. Spot clean only. Do not machine wash.'
  },
  {
    id: 'cap-002', name: 'FITTED CAP 002',
    sub: 'Low-Profile Unstructured', cat: 'caps',
    price: 12500, badge: 'new',
    colors: ['#0A0A0A', '#C8102E', '#3D3D28'],
    sizes: ['S/M', 'M/L', 'L/XL'],
    img: 'https://images.unsplash.com/photo-1534215754734-18e55d13e346?auto=format&fit=crop&w=800&q=80',
    details: 'Low-profile 6-panel. Soft unstructured crown. Tonal embroidery.',
    materials: '100% Cotton twill. Spot clean only.'
  },
  {
    id: 'cap-003', name: 'TACTICAL CAP',
    sub: 'Nylon-Ripstop Shell', cat: 'caps',
    price: 14500, badge: 'new',
    colors: ['#3D3D28', '#1A3C2A', '#0A0A0A'],
    sizes: ['S/M', 'M/L', 'L/XL'],
    img: 'https://images.unsplash.com/photo-1521369967216-a5200e47d478?auto=format&fit=crop&w=800&q=80',
    details: 'Technical nylon ripstop. D-ring side loop. Adjustable snapback.',
    materials: '100% Nylon ripstop shell. Wipe clean.'
  },
  {
    id: 'tee-001', name: 'NL CIRCLE TEE',
    sub: 'Oversized Heavyweight Cotton', cat: 'tees',
    price: 8200, badge: 'drop',
    colors: ['#0A0A0A', '#F2F0EB', '#3D3D28'],
    sizes: ['XS', 'S', 'M', 'L', 'XL', 'XXL'],
    img: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=800&q=80',
    details: 'Heavyweight 280gsm cotton. Oversized boxy fit. Chest-print NO LABEL stop-sign mark.',
    materials: '100% Combed cotton. Machine wash cold, inside out.'
  },
  {
    id: 'tee-002', name: 'VOID TEE',
    sub: 'Cotton-Modal Blend', cat: 'tees',
    price: 8200, badge: 'new',
    colors: ['#0A0A0A', '#18223A', '#1A3C2A'],
    sizes: ['XS', 'S', 'M', 'L', 'XL'],
    img: 'https://images.unsplash.com/photo-1583743814966-8936f5b7be1a?auto=format&fit=crop&w=800&q=80',
    details: 'Soft cotton-modal blend. Relaxed oversized silhouette. Tone-on-tone back print.',
    materials: '60% Cotton / 40% Modal. Machine wash cold.'
  },
  {
    id: 'tee-003', name: 'UTILITY LONG-SLEEVE',
    sub: 'Heavyweight Drop-Shoulder', cat: 'tees',
    price: 9500, badge: '',
    colors: ['#0A0A0A', '#3D3D28', '#BEBEBE'],
    sizes: ['XS', 'S', 'M', 'L', 'XL'],
    img: 'https://images.unsplash.com/photo-1618354691373-d851c5c3a990?auto=format&fit=crop&w=800&q=80',
    details: 'Drop-shoulder long sleeve. Ribbed cuffs. Woven label replaced with stamp print.',
    materials: '100% Heavyweight cotton. Machine wash cold.'
  },
  {
    id: 'hoodie-001', name: 'TACTICAL HOODIE',
    sub: '400gsm French Terry', cat: 'hoodies',
    price: 17800, badge: 'drop',
    colors: ['#0A0A0A', '#3D3D28', '#18223A', '#3D6650'],
    sizes: ['XS', 'S', 'M', 'L', 'XL'],
    img: 'https://images.unsplash.com/photo-1556821840-3a63f15732ce?auto=format&fit=crop&w=800&q=80',
    details: '400gsm French terry. Oversized fit. Kangaroo pocket. Embossed stop-sign mark on chest.',
    materials: '80% Cotton / 20% Polyester. Machine wash cold, inside out.'
  },
  {
    id: 'hoodie-002', name: 'VOID PULLOVER',
    sub: 'Heavyweight Loopback Terry', cat: 'hoodies',
    price: 17800, badge: 'new',
    colors: ['#0A0A0A', '#1A3C2A'],
    sizes: ['XS', 'S', 'M', 'L', 'XL', 'XXL'],
    img: 'https://images.unsplash.com/photo-1578768079052-aa76e52ff9ea?auto=format&fit=crop&w=800&q=80',
    details: 'Heavy loopback terry. Raglan sleeves. Minimalist cross-out print.',
    materials: '100% Heavyweight cotton. Machine wash 30°C.'
  },
  {
    id: 'sweat-001', name: 'NL CREW SWEAT',
    sub: '360gsm French Terry', cat: 'sweats',
    price: 14200, badge: 'new',
    colors: ['#0A0A0A', '#3D3D28', '#F2F0EB'],
    sizes: ['XS', 'S', 'M', 'L', 'XL'],
    img: 'https://images.unsplash.com/photo-1620799140408-edc6dcb6d633?auto=format&fit=crop&w=800&q=80',
    details: 'Crew neck sweatshirt. 360gsm French terry. Dropped shoulder. Ribbed hem and cuffs.',
    materials: '80% Cotton / 20% Polyester. Machine wash cold.'
  },
  {
    id: 'sweat-002', name: 'TACTICAL SWEATPANT',
    sub: 'Tapered Cotton-Nylon', cat: 'sweats',
    price: 16500, badge: 'drop',
    colors: ['#0A0A0A', '#3D3D28', '#18223A'],
    sizes: ['XS', 'S', 'M', 'L', 'XL'],
    img: 'https://images.unsplash.com/photo-1591195853828-11db59a44f43?auto=format&fit=crop&w=800&q=80',
    details: 'Tapered sweatpant. Zippered ankle. Two side pockets, one rear pocket. Tonal stop-sign mark.',
    materials: '70% Cotton / 30% Nylon. Machine wash cold.'
  },
  {
    id: 'jean-001', name: 'NL RELAXED JEAN',
    sub: '12oz Japanese Selvedge', cat: 'jeans',
    price: 21500, badge: 'new',
    colors: ['#18223A', '#0A0A0A', '#BEBEBE'],
    sizes: ['28', '30', '32', '34', '36'],
    img: 'https://images.unsplash.com/photo-1542272604-787c3835535d?auto=format&fit=crop&w=800&q=80',
    details: 'Relaxed straight cut. 12oz Japanese selvedge denim. Stop-sign leather back patch.',
    materials: '100% Cotton selvedge denim. Machine wash cold, inside out.'
  },
  {
    id: 'jean-002', name: 'UTILITY CARGO PANT',
    sub: 'Ripstop Cotton', cat: 'jeans',
    price: 19500, badge: '',
    colors: ['#3D3D28', '#0A0A0A', '#1A3C2A'],
    sizes: ['28', '30', '32', '34', '36'],
    img: 'https://images.unsplash.com/photo-1624378439575-d8705ad7ae80?auto=format&fit=crop&w=800&q=80',
    details: '4-pocket cargo. Ripstop cotton. Adjustable hem. Rubberised stop-sign tag.',
    materials: '100% Cotton ripstop. Machine wash cold.'
  }
];
```

**Price formatting function — mandatory:**
```javascript
function fmt(price) {
  return 'KES ' + Number(price).toLocaleString('en-KE');
}
// Output: "KES 12,500" — NOT "KES12500" or "12,500 KES"
```

---

## 6. SCROLL ANIMATIONS

Use `IntersectionObserver` with `threshold: 0.08` and `rootMargin: '0px 0px -50px 0px'`.

All `.reveal` class elements start at `opacity: 0; transform: translateY(36px)`.
On intersection: add class `.v` which transitions to `opacity: 1; transform: translateY(0)`.
Transition: `0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94)`.

Stagger delays (add to HTML): `.d1` → `0.1s`, `.d2` → `0.2s`, `.d3` → `0.3s`, `.d4` → `0.4s`.

**Do NOT use scroll animations on hero content** — hero uses `animation:` keyframes with delays instead.

---

## 7. RESPONSIVE BREAKPOINTS

```
1400px+  → Max-width container
1024px   → Tablet breakpoint
768px    → Mobile breakpoint  
480px    → Small mobile
```

**Grid collapse rules:**
- Product grid: 4→3→2 columns
- Category grid: 5→3→2 columns
- Drop grid: 2→1 column (sidebar becomes horizontal row)
- Footer grid: 4→2→1 column
- Brand section: 2→1 column
- Logo variants: 4→2 columns
- Cap spotlight: 2→1 column (hide image on mobile)
- Newsletter: 2→1 column

**Mobile-only:** Show hamburger, hide nav-links.

---

## 8. PERFORMANCE RULES

- All images: `loading="lazy"` (except hero image which uses `loading="eager"`)
- Add `onerror` fallback on all product images: `onerror="this.src='https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=800&q=80'"`
- Prefer CSS transitions over JS animations wherever possible
- Do not use `setInterval` — use `requestAnimationFrame` for the cursor
- Debounce the scroll event listener (use `requestAnimationFrame` throttle or passive listener flag)

---

## 9. WHAT TO DO WHEN YOU DON'T KNOW

If a specification isn't covered in this document:
1. Look at the closest similar component described here and match its style exactly.
2. Use the colour palette and typography rules to guide you.
3. Do NOT make up new colours, fonts, or layouts.
4. If truly uncertain, leave a `/* TODO: clarify with designer */` comment and continue.

---

## 10. QUALITY CHECKLIST

Before considering the build complete, verify every item:

### Visual
- [ ] All 12 product images load correctly (not broken)
- [ ] Hero background image loads
- [ ] Cap spotlight image loads
- [ ] All 4 logo SVG variants render correctly in the "The Mark" section
- [ ] Red (`#C8102E`) appears in: logo, nav cart badge, hero title "LABEL", ticker separators, drop tags, red stat numbers, newsletter background, "LOUDER" in manifesto
- [ ] Green (`#1A3C2A`) appears in: cap spotlight section background, alternating category hover
- [ ] Fonts loaded: Bebas Neue (display), Syne (body), DM Mono (labels)

### Functionality
- [ ] Custom cursor follows mouse with lag on ring element
- [ ] Cursor changes to red on hover of interactive elements
- [ ] Nav becomes opaque on scroll past 60px
- [ ] Hamburger opens/closes mobile menu correctly
- [ ] Product filter buttons filter the grid and scroll to shop
- [ ] Product card opens product modal on click
- [ ] Product modal shows correct image, name, price (KES formatted), sizes, colours
- [ ] Size and colour selection highlights correctly
- [ ] "Add to Bag" adds item to cart
- [ ] Cart sidebar opens/closes
- [ ] Cart shows correct items, qty controls work, subtotal updates
- [ ] Sizing table tabs switch correctly
- [ ] Newsletter submit works (valid email check)
- [ ] Scroll reveal animations trigger on scroll
- [ ] Admin panel opens on logo 5× click OR Ctrl+Shift+A
- [ ] Wrong admin password shows error message
- [ ] Correct password (`nolabel2024`) unlocks product management
- [ ] Admin price edit + save updates product grid prices
- [ ] Admin photo upload previews in admin panel and saves to grid
- [ ] localStorage saves and restores admin changes on page reload
- [ ] ESC key closes open modal/cart/menu

### Responsive
- [ ] Site looks correct at 1400px, 1200px, 1024px, 768px, 480px, 375px
- [ ] No horizontal scroll at any breakpoint
- [ ] Touch targets ≥ 44px on mobile
- [ ] Hamburger menu works on mobile

### Code Quality
- [ ] No inline styles (except dynamic JS-set styles and bg overrides in data)
- [ ] No `!important` unless absolutely necessary for specificity
- [ ] All CSS uses `var()` for colours, never hardcoded hex in CSS properties
- [ ] JS uses `const` and `let`, never `var`
- [ ] No `console.log` left in production code

---

## 11. WHAT NOT TO DO (HARD BANS)

- ❌ DO NOT add a popup/cookie banner
- ❌ DO NOT add a loading spinner
- ❌ DO NOT add a "back to top" button
- ❌ DO NOT use a CSS gradient for the primary button bg (use solid red)
- ❌ DO NOT make product images have rounded corners
- ❌ DO NOT add box-shadows to product cards (use the 2px gap grid for separation)
- ❌ DO NOT add a sidebar navigation
- ❌ DO NOT use `vh` for anything other than hero height (use `svh`)
- ❌ DO NOT put the admin panel in a separate HTML file
- ❌ DO NOT use emoji in product names or descriptions (only the 📷 in admin upload label is permitted)
- ❌ DO NOT change the font stack
- ❌ DO NOT invent a loyalty points system, review system, wishlist, or any feature not in this spec
- ❌ DO NOT write the checkout as a real page — the checkout button just needs to exist functionally (no payment integration required in this build)

---

*End of Brief. If you've read this far and understand every section, you're ready to build. Take it section by section. Test each section before moving to the next. This is a premium brand — every pixel matters.*