# SCHIZO — Design System Specification

> **Read this first (for LLMs):** This file is a complete, portable specification of the
> visual language used by this site. To make a different website look like part of this one,
> copy the CSS in [§2 Canonical CSS](#2-canonical-css) verbatim, load the four fonts in
> [§3 Typography](#3-typography), then compose pages using the component recipes in
> [§7 Components](#7-components). Do not round corners. Do not use soft/grey drop shadows.
> Use 2px solid borders and hard offset shadows. Accent colours are loud and used sparingly.

---

## 1. Design Philosophy

**Name:** *Spiderverse Brutalism* — comic-book ink, punk zine, technical terminal.

The site looks like a printed security zine that happens to run in a browser. It borrows:

| Influence | What is taken |
|---|---|
| **Neo-brutalism** | Zero border radius, 2px black borders, hard offset shadows, unapologetic blocks |
| **Comic books / Spider-Verse** | Halftone dots, Ben-Day dots, spot-colour accents, glitch slices, "panel" layering |
| **Terminals / CTF tooling** | Monospace labels, `>`, `▸`, `◆`, `→` glyph bullets, scanlines, blinking cursors |
| **Swiss poster** | Huge compressed display type, tight tracking, uppercase hierarchy, ruled section headers |

### Non-negotiable rules

1. **Nothing is rounded.** Every `border-radius` is `0`.
2. **Borders are 2px solid `--fg`.** Thin 1px borders only for de-emphasised tags.
3. **Shadows are hard, offset, and unblurred** — `4px 4px 0 var(--fg)`. Never blurred.
4. **Headings are uppercase**, display font, tight negative tracking.
5. **Body copy is sentence-case, sans, muted**, max ~68ch.
6. **Metadata is monospace, uppercase, tiny (10–12px), wide tracking (0.12–0.14em).**
7. **One accent colour per component.** Colour is semantic (type, category, platform), not decorative noise.
8. **Hover = physical press.** Elements translate *toward* the shadow and the shadow shrinks.
9. **Ink-on-paper contrast in both themes.** Light theme is warm off-white/black; dark theme is deep blue-black/off-white.
10. **Texture is subtle (2–6% opacity).** It should be felt, not seen.

---

## 2. Canonical CSS

Drop this into the global stylesheet. It is framework-agnostic (Tailwind v4 `@theme` syntax
shown; the raw custom properties work anywhere).

```css
/* ─── Fonts (loaded separately — see §3) ─── */
/* --font-clash-display, --font-syne, --font-space-mono, --font-press-start */

:root {
  color-scheme: light;

  /* Surfaces & text */
  --surf: #fafaf5;          /* warm paper */
  --surf-invert: #0a0a0a;   /* ink */
  --fg: #0a0a0a;
  --fg-muted: #555555;

  /* Light-mode accessible text versions of the accents */
  --pink-text: #d3257b;
  --blue-text: #0055ff;
  --yellow-text: #827000;
  --green-text: #008428;
  --orange-text: #c94300;
  --purple-text: #8800ff;
  --cyan-text: #007d8c;
  --teal-text: #007d8c;
  --red-text: #e00e3b;

  /* Raw spot colours — identical in both themes */
  --pink: #ff2d95;
  --blue: #0055ff;
  --yellow: #ffdd00;
  --green: #00dd44;
  --orange: #ff5500;
  --purple: #8800ff;
  --cyan: #00e5ff;
  --red: #ff1144;

  /* Type */
  --font-display: var(--font-clash-display, "Arial Black", sans-serif);
  --font-sans: var(--font-syne, system-ui, sans-serif);
  --font-mono: var(--font-space-mono, ui-monospace, monospace);
  --font-pixel: var(--font-press-start, monospace);

  /* Tracking */
  --tracking-display: -0.05em;
  --tracking-tight: -0.03em;
  --tracking-wide: 0.04em;
  --tracking-label: 0.14em;

  /* Hard shadows */
  --shadow-brutal-sm: 2px 2px 0 var(--fg);
  --shadow-brutal: 4px 4px 0 var(--fg);
  --shadow-brutal-lg: 8px 8px 0 var(--fg);
  --shadow-brutal-xl: 12px 12px 0 var(--fg);

  /* Radius is intentionally zero everywhere */
  --radius: 0px;
}

.dark {
  color-scheme: dark;
  --surf: #111118;          /* deep blue-black */
  --surf-invert: #f0f0f8;
  --fg: #f0f0f8;
  --fg-muted: #999999;

  /* Dark mode uses the raw accents directly for text */
  --pink-text: var(--pink);
  --blue-text: var(--blue);
  --yellow-text: var(--yellow);
  --green-text: var(--green);
  --orange-text: var(--orange);
  --purple-text: var(--purple);
  --cyan-text: var(--cyan);
  --teal-text: var(--teal);
  --red-text: var(--red);
}

/* ─── Base ─── */
html { scroll-behavior: smooth; }

body {
  background: var(--surf);
  color: var(--fg);
  font-family: var(--font-sans);
  font-size: 1rem;
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

h1, h2, h3, h4, h5, h6 {
  font-family: var(--font-display);
  font-weight: 700;
  letter-spacing: -0.02em;
  text-transform: uppercase;
  overflow-wrap: break-word;
}

::selection { background: var(--pink); color: var(--surf); }

/* ─── Brutalist scrollbars ─── */
* { scrollbar-width: auto; scrollbar-color: var(--fg) var(--surf); }

::-webkit-scrollbar { width: 10px; height: 10px; }
::-webkit-scrollbar-track { background: var(--surf); border-left: 2px solid var(--fg); }
::-webkit-scrollbar-thumb {
  background: var(--surf);
  border: 2px solid var(--fg);
  box-shadow: 2px 2px 0 var(--fg);
  min-height: 40px;
}
::-webkit-scrollbar-thumb:hover { background: var(--pink); border-color: var(--fg); }
::-webkit-scrollbar-thumb:active { background: var(--yellow); }
::-webkit-scrollbar-corner { background: var(--surf); border-left: 2px solid var(--fg); border-top: 2px solid var(--fg); }

/* ─── Ben-Day dots (paper texture) ─── */
.benday-dots {
  background-image: radial-gradient(circle, var(--fg) 0.5px, transparent 0.5px);
  background-size: 6px 6px;
}

/* ─── Halftone overlay (needs position:relative on parent) ─── */
.halftone::after {
  content: "";
  position: absolute;
  inset: 0;
  background-image: radial-gradient(circle, var(--fg) 1px, transparent 1px);
  background-size: 8px 8px;
  opacity: 0.03;
  pointer-events: none;
  z-index: 1;
}

/* ─── Double-accent comic panel shadow ─── */
.panel-comic {
  box-shadow: 8px 8px 0 var(--pink), 12px 12px 0 var(--blue);
}

/* ─── Buttons ─── */
.btn-brutal {
  font-family: var(--font-display);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  border: 2px solid var(--fg);
  background: var(--surf);
  color: var(--fg);
  box-shadow: 4px 4px 0 var(--fg);
  padding: 0.75rem 1.5rem;
  border-radius: 0;
  cursor: pointer;
  transition: all 0.2s ease;
  text-shadow: 1px 1px 0 rgba(0,0,0,0.15);
}
.btn-brutal:hover {
  background: var(--fg);
  color: var(--surf);
  box-shadow: 2px 2px 0 var(--fg);
  transform: translate(2px, 2px);
}
.btn-brutal:active {
  box-shadow: 0 0 0 var(--fg);
  transform: translate(4px, 4px);
}

.btn-brutal-accent {
  background: var(--pink);
  color: #0a0a0a;
  border-color: var(--pink);
  box-shadow: 4px 4px 0 var(--fg);
  text-shadow: none;
  font-weight: 800;
}
.btn-brutal-accent:hover { background: var(--fg); color: var(--surf); }

.btn-brutal-invert {
  background: var(--fg);
  color: var(--surf);
  border-color: var(--fg);
  box-shadow: 4px 4px 0 var(--pink);
  font-weight: 800;
}
.btn-brutal-invert:hover {
  background: var(--surf);
  color: var(--fg);
  box-shadow: 2px 2px 0 var(--pink);
  transform: translate(2px, 2px);
}
```

### Tailwind v4 theme bridge

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));

@theme inline {
  --color-spider-pink: var(--pink);
  --color-spider-blue: var(--blue);
  --color-spider-yellow: var(--yellow);
  --color-spider-green: var(--green);
  --color-spider-orange: var(--orange);
  --color-spider-purple: var(--purple);
  --color-spider-cyan: var(--cyan);
  --color-spider-red: var(--red);

  --color-surface: var(--surf);
  --color-surface-invert: var(--surf-invert);
  --color-fg: var(--fg);
  --color-fg-muted: var(--fg-muted);

  --color-brutal-pink-text: var(--pink-text);
  --color-brutal-blue-text: var(--blue-text);
  --color-brutal-yellow-text: var(--yellow-text);
  --color-brutal-green-text: var(--green-text);
  --color-brutal-orange-text: var(--orange-text);
  --color-brutal-purple-text: var(--purple-text);
  --color-brutal-cyan-text: var(--cyan-text);
  --color-brutal-red-text: var(--red-text);

  --radius-sm: 0; --radius-md: 0; --radius-lg: 0; --radius-xl: 0; --radius-2xl: 0;

  --shadow-brutal-sm: 2px 2px 0 var(--fg);
  --shadow-brutal: 4px 4px 0 var(--fg);
  --shadow-brutal-lg: 8px 8px 0 var(--fg);
  --shadow-brutal-xl: 12px 12px 0 var(--fg);

  --tracking-label: 0.14em;
  --tracking-tight: -0.03em;
  --tracking-display: -0.05em;

  --font-display: var(--font-clash-display, sans-serif);
  --font-mono: var(--font-space-mono, monospace);
  --font-sans: var(--font-syne, sans-serif);
}
```

---

## 3. Typography

### Fonts

| Role | Family | Weights | Where |
|---|---|---|---|
| **Display / headings / buttons** | **Clash Display** (variable) | 200–800 | `h1–h6`, buttons, nav logo, card titles, section headers |
| **Body / UI prose** | **Syne** | 400–800 | paragraphs, descriptions, form inputs, long copy |
| **Metadata / labels / code** | **Space Mono** | 400, 700 | labels, tags, dates, nav links, buttons-small, code, tables |
| **Pixel accent** | **Press Start 2P** | 400 | glitch effects only (hero glitch text, 404) |

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400..800&family=Space+Mono:wght@400;700&family=Press+Start+2P&display=swap" rel="stylesheet">
<!-- Clash Display: self-host the variable woff2 (200–800) -->
```

### Type scale (`globals.css` — authoritative for Tailwind `text-*`)

| Token | Size | Line-height |
|---|---|---|
| `text-2xs` | 0.625rem / 10px | 1 |
| `text-xs` | 0.75rem / 12px | 1.2 |
| `text-sm` | 0.875rem / 14px | 1.4 |
| `text-base` | 1rem / 16px | 1.6 |
| `text-lg` | 1.125rem / 18px | 1.5 |
| `text-xl` | 1.25rem / 20px | 1.4 |
| `text-2xl` | 1.5rem / 24px | 1.3 |
| `text-3xl` | 2rem / 32px | 1.2 |
| `text-4xl` | 2.5rem / 40px | 1.1 |
| `text-5xl` | 3.5rem / 56px | 1.05 |
| `text-6xl` | 5rem / 80px | 1 |

> The JS token file also exposes a larger poster scale (`--text-7xl: 9rem`) and a
> responsive scale (`h1`: 2.25→5.5rem, `hero`: 3→11rem). Use `clamp()` for hero type:
> `font-size: clamp(3.5rem, 12vw, 11rem)`.

### Hierarchy conventions

| Element | Recipe |
|---|---|
| **Hero title** | display, 800, uppercase, `letter-spacing:-0.05em`, `line-height:0.85`, `clamp(3.5rem, 12vw, 11rem)` |
| **Section heading** | display, 700–800, uppercase, `text-3xl md:text-5xl`, followed by a flexible **1px–4px horizontal rule** (`flex-1 h-1 bg-fg`) and optional count label on the right |
| **Card title** | display, 700, uppercase, `text-lg`–`text-2xl`, `leading-tight` |
| **Body** | sans, `text-sm`/`text-base`, `text-fg-muted`, `leading-relaxed`, max-width `68ch` |
| **Eyebrow / label** | mono, `text-2xs`/`text-xs`, uppercase, `letter-spacing:0.12–0.14em`, `text-fg-muted` or accent |
| **Meta / date** | mono, `text-2xs`, uppercase, muted |
| **Tags** | mono, `text-2xs`, uppercase, 1px border |

> **Never** use sentence-case for a heading. **Never** use the display font for body copy.

---

## 4. Colour System

### Core palette

| Name | Hex | Usage |
|---|---|---|
| **Paper (surface)** | `#fafaf5` | light background |
| **Ink (fg)** | `#0a0a0a` | light text, borders, shadows |
| **Night (dark surface)** | `#111118` | dark background |
| **Moon (dark fg)** | `#f0f0f8` | dark text |
| **Muted** | `#555` / `#999` | secondary text |

### Accents (identical in both themes)

| Token | Hex | Semantic use |
|---|---|---|
| `--pink` | `#ff2d95` | **primary accent** — links hover, primary CTA, selection, focus, main brand |
| `--blue` | `#0055ff` | secondary accent — data, maps, info |
| `--yellow` | `#ffdd00` | caution / highlight / search FAB / sun |
| `--green` | `#00dd44` | success / cheatsheets / DevOps / terminal prompt |
| `--orange` | `#ff5500` | labs / warnings / experience |
| `--purple` | `#8800ff` | deep dives / skills |
| `--cyan` / `--teal` | `#00e5ff` | roadmap / web experiments / tech |
| `--red` | `#ff1144` | errors / destructive / checklists / 404 |

### Light vs dark text colours

Raw accents fail contrast on paper. In **light mode** text uses the darkened variants
(`--pink-text #d3257b`, `--yellow-text #827000`, `--green-text #008428`, etc.). In **dark
mode** text uses the raw accent. Backgrounds/fills always use the raw accent.

**Rule for LLMs:** when colouring *text*, use `*-text` tokens; when colouring *fills,
borders, or stripes*, use the raw accent.

### Colour assignment by content type (keep if reusing the archive)

| Type | Colour | Label |
|---|---|---|
| Map / index | pink `#ff2d95` | MAP |
| Roadmap | cyan `#00e5ff` | Roadmap |
| Lab writeup | orange `#ff5500` | Labs |
| Cheatsheet | green `#00dd44` | Cheatsheets |
| Checklist | red `#ff1144` | Checklists |
| Byte-sized / TIL | blue `#0055ff` | Byte-Sized |
| Deep dive / blog | purple `#8800ff` | Deep Dives |

---

## 5. Layout, Spacing & Shape

### Container

```html
<div class="max-w-7xl mx-auto px-6 md:px-12 lg:px-20"><!-- content --></div>
```
- Max width: **80rem / 1280px**
- Horizontal padding: **24px → 48px → 80px**

### Section rhythm

```html
<section class="relative w-full py-20 md:py-32 bg-surface"><!-- ... --></section>
```
- Vertical padding: **80px mobile / 128px desktop**
- Sections stack with no gaps; separation comes from the ruled header and alternating texture.
- Sticky navbar height: **64px** (`h-16`), fixed top, 2px bottom border.

### Section header pattern

```html
<div class="flex items-center gap-4 mb-16">
  <h2 class="font-display text-3xl md:text-5xl font-extrabold uppercase text-fg">Featured Work</h2>
  <div class="flex-1 h-1 bg-fg"></div>
  <span class="font-mono text-xs uppercase text-fg-muted tracking-[0.14em] hidden sm:inline">6 Projects</span>
</div>
```

### Shape

| Property | Value |
|---|---|
| Border radius | **0** |
| Border width (primary) | **2px** |
| Border width (hairline tags) | **1px** |
| Border colour | `var(--fg)` or an accent |
| Card padding | `p-5` / `p-6` (20–24px) |
| Grid gap | `gap-1`–`gap-4` (4–16px); cards often use only **1px** gap to read as a comic panel sheet |

### Shadows

```css
--shadow-brutal-sm: 2px 2px 0 var(--fg);
--shadow-brutal:    4px 4px 0 var(--fg);
--shadow-brutal-lg: 8px 8px 0 var(--fg);
--shadow-brutal-xl: 12px 12px 0 var(--fg);
/* accent shadow: box-shadow: 4px 4px 0 var(--pink); */
/* comic double:  box-shadow: 8px 8px 0 var(--pink), 12px 12px 0 var(--blue); */
```

---

## 6. Texture, Effects & Motion

### Textures (all subtle)

| Class | Effect |
|---|---|
| `.benday-dots` | 6px-grid of 0.5px ink dots — use at **3–6% opacity** over the hero |
| `.halftone` | 8px-grid of 1px dots at 3% via `::after` — section overlay |
| Diagonal hatch | `repeating-linear-gradient(-3deg, var(--fg) 0 1px, transparent 1px 10px)` at **1–2.5% opacity** |
| `.glitch-scanlines` | horizontal 1px scanlines + a moving accent sweep — dark terminal panels only |
| `.signal-static` | animated vertical static bars — 404 page |

### Glitch treatment

- **Text glitch:** two absolutely-positioned coloured copies (cyan `#00e5ff`, pink), clipped
  into horizontal slices with `clip-path: inset(...)`, shifted a few px, animated in short
  `steps()` bursts. Only on hover/click or the 404 title.
- **Panel glitch:** `.glitch-panel` dark `#0a0a0e` box with an accent CSS variable driving
  border, dots, meter bars and copy button.

### Motion

**Framer Motion spring presets**

```ts
export const MOTION = {
  spring:  { type: "spring", stiffness: 170, damping: 26, mass: 0.6 },
  snappy:  { type: "spring", stiffness: 320, damping: 34, mass: 0.3 },
  smooth:  { type: "spring", stiffness: 120, damping: 20, mass: 0.8 },
  gentle:  { type: "spring", stiffness: 80,  damping: 16, mass: 1.2 },
  transition:     { duration: 0.25, ease: [0.25, 0.1, 0.25, 1] },
  slowTransition: { duration: 0.5,  ease: [0.25, 0.1, 0.25, 1] },
  stagger: (delay = 0.05) => ({ staggerChildren: delay, delayChildren: 0.1 }),
};
```

**Scroll reveals (GSAP)**

```js
gsap.fromTo(el,
  { opacity: 0, y: 30 },
  { opacity: 1, y: 0, duration: 0.7, delay: i * 0.08, ease: "power3.out",
    scrollTrigger: { trigger: el, start: "top 85%", toggleActions: "play none none reverse" } });
```

**Hero parallax:** on scroll the giant title scales `1 → 0.3`, fades `1 → 0.1`, and its
variable weight animates `800 → 200`, scrubbed over the hero.

**Hover physics (the signature interaction):**

```css
transform: translate(2px, 2px);          /* moves toward the shadow */
box-shadow: 2px 2px 0 var(--fg);         /* shadow shrinks */
/* active: translate(4px,4px); box-shadow:none; */
```

**Theme switching:** one compositor-driven View Transition cross-fade (450ms) on
`::view-transition-old/new(root)`; the toggle knob is its own `view-transition-name`
with a springy `cubic-bezier(0.34, 1.56, 0.64, 1)`. Disable all element transitions during
the swap to avoid full-page repaints.

**Always honour `prefers-reduced-motion`** — kill glitch, marquee, twinkle and view
transitions.

---

## 7. Components

### 7.1 Navbar

- Fixed top, full width, `h-16`, `bg-surface`, `border-b-2 border-fg`, `z-50`.
- **Hides on scroll down** after 120px (translateY -100%), returns on scroll up.
- Left: logo (image + display-font wordmark, uppercase, extrabold).
- Right: monospace uppercase links. Default state is borderless; hover adds
  `border-2 border-fg` + `shadow-brutal-sm`.
- Theme toggle at far right, separated by a `border-l-2`.
- Mobile: hamburger (3 bars animating to X) + full-screen overlay with diagonal accent
  stripes, floating out-lined squares, numbered links (`01 →`), stagger-in from the left.

```html
<header class="fixed inset-x-0 top-0 z-50 h-16 border-b-2 border-fg bg-surface">
  <nav class="mx-auto flex h-full max-w-7xl items-center justify-between px-6">
    <a class="font-display text-2xl font-extrabold uppercase tracking-tight text-fg">SCHIZO</a>
    <ul class="hidden items-center gap-2 md:flex">
      <li><a class="border-2 border-transparent px-4 py-2 font-mono text-sm uppercase text-fg transition-all hover:border-fg hover:shadow-[2px_2px_0_var(--fg)]">WORK</a></li>
    </ul>
  </nav>
</header>
```

### 7.2 Buttons

| Variant | Look |
|---|---|
| `.btn-brutal` | paper fill, ink border/text, `4px 4px 0` ink shadow |
| `.btn-brutal-accent` | **pink fill**, black text, ink shadow — the primary CTA |
| `.btn-brutal-invert` | ink fill, paper text, **pink shadow** |

```html
<a class="btn-brutal btn-brutal-accent text-lg px-8 py-4">Explore Work</a>
<a class="btn-brutal btn-brutal-invert text-lg px-8 py-4">Brain Dump</a>
```

Outline link-button (used for secondary actions):
```html
<a class="inline-block border-2 border-fg px-8 py-4 font-mono text-sm uppercase text-fg shadow-[2px_2px_0_var(--fg)] transition-all hover:-translate-y-0.5 hover:shadow-[4px_4px_0_var(--fg)]">View All →</a>
```

### 7.3 Cards

**Project card (Bento)**

- `border-2 border-fg`, `p-5/6`, accent offset shadow `4px 4px 0 var(--accent)`.
- **3px accent stripe** across the top; on hover it grows to 5px, adds a 4px left stripe,
  the card lifts `translate(-1px,-1px)` and the shadow grows to `8px 8px`.
- 2% accent wash over the surface, rising to 6% on hover.
- Category chip: 1px border, accent text, mono 10px uppercase.
- Tags: 1px `border-fg/40`, mono 10px.
- Whole card is one link (`absolute inset-0`) with a `span.sr-only` title.
- Bento spans: item 0 and 5 span 2 columns; item 2 spans 2 rows.

```html
<article class="group relative border-2 border-fg bg-surface p-6
                shadow-[4px_4px_0_var(--accent)] transition-all duration-300
                hover:-translate-x-1 hover:-translate-y-1 hover:shadow-[8px_8px_0_var(--accent)]"
         style="--accent:#ff5500">
  <div class="absolute left-0 top-0 h-[3px] w-full bg-[var(--accent)] transition-all group-hover:h-[5px]"></div>
  <span class="border border-fg-muted px-2 py-0.5 font-mono text-[10px] uppercase tracking-[0.14em] text-[var(--accent)]">AI Security</span>
  <h3 class="mt-3 font-display text-2xl font-bold uppercase leading-tight text-fg group-hover:text-[var(--accent)]">Local AI Security Agent</h3>
  <p class="mt-2 line-clamp-3 font-sans text-sm leading-relaxed text-fg-muted">Description…</p>
  <div class="mt-4 flex flex-wrap gap-1.5">
    <span class="border border-fg/40 px-2 py-0.5 font-mono text-[10px] uppercase text-fg-muted">Python</span>
  </div>
</article>
```

**Article / archive card**

- `border-2 border-fg`, `p-5`, `hover:shadow-brutal-lg`.
- Type badge (colour-coded), date, title (hover → pink), 2-line excerpt, up to 4 tags.
- Grid: 1 col → 2 → 3, `gap-3`.

**Stat tile**

- `border-2 border-fg`, `panel-comic` double shadow, centred.
- Huge display number + mono uppercase caption.
- Hovers up `-4px`.

### 7.4 Tags & chips

```html
<span class="border border-fg-muted px-2 py-0.5 font-mono text-[10px] uppercase tracking-wide text-fg-muted">#dns</span>
```
Active filter chip = `bg-fg text-surface border-fg`. Excluded = `bg-red text-black`.

### 7.5 Form inputs

- `border-2 border-fg`, `bg-surface`, `p-3`, **no radius**, sans 14px.
- Focus: `outline-none; border-color: var(--pink)`.
- Label above: mono 10px uppercase, wide tracking, muted.
- Placeholder: `text-fg-muted`.
- Submit: full-width `.btn-brutal .btn-brutal-accent`.

```html
<label class="mb-1 block font-mono text-[10px] uppercase tracking-[0.14em] text-fg-muted">Email</label>
<input class="w-full border-2 border-fg bg-surface p-3 font-sans text-sm text-fg
              placeholder:text-fg-muted focus:border-[var(--pink)] focus:outline-none" placeholder="you@example.com">
```

### 7.6 Code, tables, callouts (article/MDX styles)

**Code block**
- Outer `border-2 border-fg shadow-brutal`, no radius.
- Title bar: **ink background**, paper text, three colour dots (red/yellow/green), mono
  "CODE" label, copy button on the right.
- Body: monospace 14px, paper background, `p-5`, horizontal scroll.

**Inline code**
- Mono 14px, `1px` border, **inverted** fill (`--surf-invert`) with surface text, small padding.

**Table**
- `border-2` grid, mono 14px, ink header row (paper text, uppercase, 12px, wide tracking).
- Zebra rows at `fg/3.5%`; row hover `fg/6%`.

**Blockquote**
- `border-l-[6px] border-pink`, italic sans, `py-2 pl-4`.

**Lists**
- No bullets. Each item is `> ` in pink mono bold, then sans text.

**Horizontal rule**
- `border-0; height:2px; background:var(--fg)`.

**Image figure**
- `border-2 border-fg shadow-brutal overflow-hidden`.
- Hover shows an "Expand" chip; click opens a full-screen dark lightbox with the caption
  in the top bar and a spring-scale image.
- Caption below: mono 10px uppercase muted.

**Terminal block**
- Near-black `#0b0b0f`, `border-2 border-fg`.
- Bar `#14141b` with red/yellow/green dots, accent-coloured title, Run + Clear buttons.
- Prompt `user@schizo` in accent, `:~$` in grey `#8a8a95`, command `#e8e8ee`, output
  `#c8c8d2`, animated typing + blinking cursor in accent.

**Glitch readout box**
- `#0a0a0e` panel, accent border + glowing 8px dot + equaliser meter bars + copy button.
- Scanline overlay, faint accent sweep, rare clip-path "jump".

**Accordion**
- `border-2 border-fg`; header button with mono uppercase title and accent `▼` rotating 180°.
- Content opens with height/opacity spring; top border separates it.

**Tabs**
- `border-2 border-fg`; tab row separated by `border-b-2`; active tab = ink fill, paper text;
  inactive = muted, hover tint.

**Marquee**
- `border-y-2` accent, accent-tinted background (`accent + 0x16 alpha`), display-font
  uppercase content repeated 4×, `translateX(-50%)` infinite, pauses on hover.

### 7.7 Footer

- `border-t-2 border-fg`, `bg-surface`.
- Top edge: **8 equal segments**, one per accent colour, gently pulsing opacity.
- 3-column grid: brand + tagline, "Navigate" links with pink `▸`, "Connect" links with blue `◆`.
- Bottom bar: rotating glitch wordmark (`© 2026 SCHIZO` → punk quotes), and a
  `Press / to search` hint.

### 7.8 Theme toggle

- A 64×36 boxed switch, `border-2 border-fg`, no radius.
- Light: sky gradient, yellow sun orb left with rays.
- Dark: night gradient, twinkling stars, pale moon orb right.
- Orb moves via `left` inside a springy View Transition.

### 7.9 Floating search

- Fixed bottom-right, 56×56, `border-2`, **yellow** fill, black `?`, ink shadow.
- Hover scales 1.08; click opens a centred modal (`max-w-2xl`, ink shadow) with an
  oversized sans input, rotating placeholder, results grouped in bordered blocks.

### 7.10 Custom cursor (desktop only)

- Outer ring 36px, 2px border, **pink**; inner dot 8px pink.
- On hoverable `[data-cursor-label]`: ring turns **yellow**, grows/rotates; dot shrinks.
- On click: both turn **red**; ring scales down.
- A 9px mono uppercase label badge follows below-right.
- Hidden entirely on touch devices; native cursor hidden only while active.

---

## 8. Iconography

- **Font Awesome 7** solid + brands.
- Icons are small (10–16px) and accent-coloured, always paired with a mono uppercase label.
- Text glyphs are used as often as icons: `→`, `↗`, `▸`, `◆`, `>`, `▼`, `›`, `×`.
- No filled rounded icon buttons; icons sit inside square bordered chips.

---

## 9. Accessibility & Quality Rules

- Minimum contrast: use `*-text` accent tokens in light mode.
- Focus is visible: `:focus-visible { outline: 2px solid var(--pink); outline-offset: 2px; }`.
- Every icon-only control needs `aria-label`.
- Decorative glyphs get `aria-hidden="true"`.
- Cards that are links use one full-bleed anchor + `sr-only` text, never nested anchors.
- All motion respects `prefers-reduced-motion`.
- Alt text describes content; captions carry the visible description.
- Hit targets ≥ 40×40px, even when the visual box is smaller.

---

## 10. Quick "make it look like this site" checklist

1. Load Clash Display, Syne, Space Mono, Press Start 2P.
2. Paste §2 CSS; set `<html class="light">` / toggle `.dark`.
3. Set `border-radius: 0` globally.
4. Build pages as: fixed 64px nav → full-height hero with textured background and giant
   clap-type display headline → alternating `py-20 md:py-32` sections, each opened by a
   heading + expanding 1px rule.
5. Use the container `max-w-7xl px-6 md:px-12 lg:px-20`.
6. Buttons: pink accent primary, ink invert secondary, hard 4px shadows, press-on-hover.
7. Cards: 2px ink border, accent top stripe, accent hard shadow, mono chips, hover lift.
8. Labels/metadata: mono, uppercase, 10–12px, 0.12–0.14em tracking.
9. Body: Syne, 14–16px, muted, 1.6 line-height, max 68ch.
10. Add texture at 3–6%, glitch/scanline effects only in dark terminal panels, and a
    pink/yellow dot cursor on desktop.
11. Dark mode: `#111118` surface, `#f0f0f8` text, raw accents; cross-fade with a View
    Transition.
12. Verify: no rounded corners, no blurred shadows, no lowercase headings, no rainbow
    gradients, one accent per component.
