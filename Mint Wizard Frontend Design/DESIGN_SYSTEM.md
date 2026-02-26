# Mint Wizard — Frontend Design System

**Date:** February 2026
**Source:** Extracted from original Mint Wizard prototype (Tauri 2.x + React 19 + Tailwind 4)

---

## 1. Brand Identity

Mint Wizard is a desktop AI copilot that draws premium animated highlights, arrows, and step callouts directly on top of the real interface. The visual identity is built around two contrasting themes — **Dark Mode** (default) and **Mint Mode** — with a glassmorphism aesthetic, the Copernicus serif typeface, and a signature mint-green accent color.

The wizard mascot is a stylized wizard face rendered in mint green (#5DE1B6) with white face details on a transparent background. All PNGs have transparent backgrounds unless they are the "mint-background" variant (which includes a dark backdrop).

---

## 2. Color System

### 2.1 Core Palette

| Token | Hex | Usage |
|-------|-----|-------|
| **Mint Primary** | `#5DE1B6` | Primary accent, highlights, glows, brand color |
| **Mint Bright** | `#7EECC9` | Hover states, lighter accents |
| **Mint Dark** | `#3DB897` | Active/pressed states, darker accents |
| **Mint Glow** | `rgba(93, 225, 182, 0.3)` | Box shadows, ambient glows |
| **Mint Accent (Mint Mode)** | `#EC4899` (Pink) | Accent in mint/light mode for contrast |

### 2.2 Dark Mode Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--bg-primary` | `rgba(0, 0, 0, 0.2)` | Semi-transparent black main background |
| `--bg-secondary` | `rgba(255, 255, 255, 0.05)` | Subtle secondary surfaces |
| `--text-primary` | `#ffffff` | Main text |
| `--text-secondary` | `#9ca3af` | Muted text |
| `--accent` | `#5DE1B6` | Mint accent |
| `--border-color` | `rgba(255, 255, 255, 0.1)` | Subtle borders |
| `--sidebar-bg` | `rgba(0, 0, 0, 0.6)` | Sidebar panels |
| `--dark-bg-primary` | `#0f0f0f` | Solid dark background fallback |
| `--dark-bg-secondary` | `#1a1a1a` | Solid secondary dark |
| `--dark-bg-glass` | `rgba(15, 15, 15, 0.85)` | Glass panel background |
| `--dark-border` | `rgba(255, 255, 255, 0.08)` | Glass panel borders |
| `--dark-text-primary` | `rgba(255, 255, 255, 0.95)` | High-emphasis text |
| `--dark-text-secondary` | `rgba(255, 255, 255, 0.6)` | Low-emphasis text |

**Body fallback:** `#0f0f0f`

### 2.3 Mint Mode (Light) Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--bg-primary` | `rgba(224, 247, 250, 0.6)` | Semi-transparent mint main background |
| `--bg-secondary` | `rgba(0, 128, 128, 0.05)` | Subtle teal tint surfaces |
| `--text-primary` | `#1a1a1a` | Main text (near-black) |
| `--text-secondary` | `#000000` | Secondary text (pure black) |
| `--accent` | `#EC4899` | Pink accent for contrast |
| `--border-color` | `rgba(0, 128, 128, 0.1)` | Teal-tinted borders |
| `--sidebar-bg` | `rgba(255, 255, 255, 0.7)` | More opaque sidebar |
| `--mint-bg-primary` | `#f0fdf9` | Solid mint background fallback |
| `--mint-bg-secondary` | `#ffffff` | Solid white secondary |
| `--mint-bg-glass` | `rgba(255, 255, 255, 0.75)` | Glass panel background |
| `--mint-border` | `rgba(93, 225, 182, 0.2)` | Mint-tinted borders |
| `--mint-text-primary` | `#1a1a1a` | High-emphasis text |
| `--mint-text-secondary` | `#4a5568` | Low-emphasis text |

**Body fallback:** `#5DE1B6`

---

## 3. Typography

### 3.1 Font Family: Copernicus

The primary typeface is **Copernicus** — a premium serif font that gives Mint Wizard its distinctive editorial, high-end feel.

| Family | CSS Name | Weights | Format | Usage |
|--------|----------|---------|--------|-------|
| Copernicus (Main) | `'Copernicus', serif` | 400 (Book), 500 (Medium), 600 (Semibold), 700 (Bold), 800 (Extrabold), 900 (Heavy) — each with italic | TTF | Body text, response text, all UI copy |
| Copernicus New Condensed | `'Copernicus New Cond', serif` | 100–600 (070 through 170 mapping) | OTF | Display headings, UI labels, status text |

### 3.2 Font Files

See `images/fonts/` for the complete set of 18 font files:

**Copernicus Trial (12 files, TTF):**
- Book (400), BookItalic (400i)
- Medium (500), MediumItalic (500i)
- Semibold (600), SemiboldItalic (600i)
- Bold (700), BoldItalic (700i)
- Extrabold (800), ExtraboldItalic (800i)
- Heavy (900), HeavyItalic (900i)

**Copernicus New Condensed Trial (6 files, OTF):**
- Weights 070 (100) through 170 (600)

### 3.3 Typography Scale

| Element | Font | Weight | Size | Line-height | Notes |
|---------|------|--------|------|-------------|-------|
| Default body | Copernicus | 400 (Book) | 12pt (24 half-points) | — | Set via Tailwind `@theme` |
| Response text | Copernicus | 400 | 15px | 1.7 | Used in AI response panels |
| Status/labels | Copernicus Condensed | 400 | 13px | — | Compact UI labels |
| CSS variable | `--font-copernicus` | — | — | — | `'Copernicus', serif` |
| CSS variable | `--font-copernicus-cond` | — | — | — | `'Copernicus New Cond', serif` |

---

## 4. Glassmorphism System

The entire UI is built on frosted glass panels. This is core to the Mint Wizard aesthetic.

### 4.1 Dark Mode Glass

```css
.glass-dark {
  background: rgba(15, 15, 15, 0.85);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.05),
    0 25px 50px rgba(0, 0, 0, 0.5);
}
```

### 4.2 Mint Mode Glass

```css
.glass-mint {
  background: rgba(255, 255, 255, 0.75);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(93, 225, 182, 0.2);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.8),
    0 25px 50px rgba(0, 0, 0, 0.1);
}
```

### 4.3 Response Window (Dark)

```css
.response-window-dark {
  background: rgba(15, 15, 15, 0.85);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(93, 225, 182, 0.15);
  border-radius: 16px;
  box-shadow:
    0 0 40px rgba(93, 225, 182, 0.1),
    0 25px 50px rgba(0, 0, 0, 0.5),
    inset 0 1px 0 rgba(255, 255, 255, 0.05);
}
```

### 4.4 Response Text Styling

```css
.response-text {
  font-family: 'Copernicus', Georgia, serif;
  font-size: 15px;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.9);
  text-shadow: 0 0 10px rgba(93, 225, 182, 0.2);
}
```

---

## 5. Theme System

### 5.1 Implementation

Two themes: `'dark'` (default) and `'mint'`. Stored in `localStorage` under `mint-wizard-theme`. Applied via CSS class on `<html>`:

- `theme-dark` → Dark mode variables
- `theme-mint` → Mint/light mode variables

The ThemeContext (`context/ThemeContext.tsx`) provides:
- `theme: 'dark' | 'mint'`
- `toggleTheme()` — switches between modes
- `setTheme(theme)` — sets a specific mode

### 5.2 CSS Variable Switching

```css
/* index.css */
:root {
  /* Dark mode defaults */
  --bg-primary: rgba(0, 0, 0, 0.2);
  --text-primary: #ffffff;
  --accent: #5DE1B6;
  /* ... */
}

.theme-mint {
  /* Mint mode overrides */
  --bg-primary: rgba(224, 247, 250, 0.6);
  --text-primary: #1a1a1a;
  --accent: #EC4899;
  /* ... */
}
```

### 5.3 Tailwind Integration

```css
@theme {
  --color-mint: #5DE1B6;
  --font-copernicus: 'Copernicus', serif;
  --font-copernicus-cond: 'Copernicus New Cond', serif;
}
```

---

## 6. Animation System

### 6.1 Keyframes

| Animation | Description | CSS Class |
|-----------|-------------|-----------|
| `fadeInUp` | Fade in + slide up 20px, 0.5s ease-out | `.animate-fade-in-up` |
| `spinSlow` | 360° rotation, 3s linear infinite | `.animate-spin-slow` |
| `dissolve` | Fade out + scale 1.5x + blur 10px, 0.5s ease-out | `.animate-dissolve` |
| `logo-spin` | 360° rotation, 20s linear infinite | Applied to logo on hover (respects `prefers-reduced-motion`) |

### 6.2 Transitions

| Property | Duration | Easing |
|----------|----------|--------|
| Theme switch (bg + color) | 300ms | ease |
| Logo filter | 300ms | — |
| Button hover | 200ms (all) | — |

### 6.3 Logo Hover Effects

```css
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.react:hover {
  filter: drop-shadow(0 0 2em #61dafbaa);
}
```

---

## 7. Scrollbar Styling

### Dark Mode
```css
::-webkit-scrollbar { width: 8px; height: 8px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: rgba(255, 255, 255, 0.1); border-radius: 4px; }
::-webkit-scrollbar-thumb:hover { background: rgba(255, 255, 255, 0.2); }
```

### Mint Mode
```css
.theme-mint ::-webkit-scrollbar-thumb { background: rgba(0, 0, 0, 0.1); }
.theme-mint ::-webkit-scrollbar-thumb:hover { background: rgba(0, 0, 0, 0.2); }
```

---

## 8. Interactive Elements

### 8.1 Mint Glow Button (Copy/Action)

```css
.copy-again-btn {
  background: rgba(93, 225, 182, 0.1);
  border: 1px solid rgba(93, 225, 182, 0.3);
  color: #5DE1B6;
  padding: 6px 12px;
  border-radius: 8px;
  font-size: 12px;
  transition: all 0.2s;
  cursor: pointer;
}
.copy-again-btn:hover {
  background: rgba(93, 225, 182, 0.2);
  box-shadow: 0 0 15px rgba(93, 225, 182, 0.3);
}
```

### 8.2 Status Text

```css
.status-copied {
  color: #5DE1B6;
  font-family: 'Copernicus Condensed', sans-serif;
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 6px;
}
```

---

## 9. Image Assets Reference

All images are in `images/` relative to this document.

### 9.1 Wizard Mascot — Transparent Variants (`images/transparent/`)

Two color sets, each in sizes 16px through 1024px:

| Prefix | Theme | Background | Usage |
|--------|-------|------------|-------|
| `wizard-black-*` | Dark mode | Transparent, dark wizard | Dark UI contexts |
| `wizard-mint-*` | Mint mode | Transparent, mint wizard | Light/mint UI contexts |

Available sizes: 16, 22, 24, 32, 44, 48, 64, 71, 89, 107, 128, 142, 150, 256, 284, 310, 512, 1024

### 9.2 Wizard on Background (`images/mint-background/`)

Wizard mascot on a dark mint-tinted background, suitable for splash screens and loading states.

| Prefix | Sizes |
|--------|-------|
| `wizard-black-bg-*` | 16–1024px (same set as transparent) |

### 9.3 App Icons (`images/icons/`)

Platform-ready icon set generated from the 1024×1024 source:

| File | Dimensions | Platform |
|------|------------|----------|
| `icon.ico` | Multi-res (16–256) | Windows |
| `icon.png` | 1024×1024 | Master source |
| `icon-16.png` through `icon-1024.png` | Various | General purpose |
| `128x128.png` / `128x128@2x.png` | 128 / 256 | Tauri standard |
| `32x32.png` | 32×32 | Tauri standard |
| `Square*.png` | 30–310px | Windows Store tiles |
| `StoreLogo.png` | 50×50 | Windows Store listing |
| `tray-icon-22.png` / `@2x` | 22 / 44 | macOS menu bar |

The `icon.iconset/` subdirectory contains macOS-format icons for `.icns` generation.

### 9.4 Logo Variants (`images/logo-variants/`)

Pre-sized logos for in-app use:

| File | Size | Theme |
|------|------|-------|
| `logo-dark-mode-32.png` | 32px | Dark mode variant |
| `logo-dark-mode-48.png` | 48px | Dark mode variant |
| `logo-dark-mode-128.png` | 128px | Dark mode variant |
| `logo-mint-mode-32.png` | 32px | Mint mode variant |
| `logo-mint-mode-48.png` | 48px | Mint mode variant |
| `logo-mint-mode-128.png` | 128px | Mint mode variant |
| `logo-badge-64.png` | 64px | Badge/notification icon |
| `logo.png` | 256px | Master in-app logo |

### 9.5 Hero / Background Images (root of `images/`)

| File | Description |
|------|-------------|
| `wizard-black-mint-bg.jpg` | JPG background — wizard on dark mint backdrop |
| `wizard-black-mint-bg.png` | PNG version (smaller, lower quality) |
| `wizard-mint-transparent.png` | Wizard on transparent background |
| `wizard-overlay.png` | Overlay-ready wizard image |
| `wizard-loading.png` | Loading state wizard artwork |
| `MINT WIZ BLACK MINT BG.png` | Full-resolution (1024×1024) master hero image |

---

## 10. Key UI Patterns from the Prototype

### 10.1 Selection Experience ("Picture Frame")

The overlay uses 4 semi-transparent mint divs surrounding the user's selection region, creating a "picture frame" effect. Displays width×height dimensions in a pill tag above the selection. Shows the Mint Wizard logo when no selection is active.

### 10.2 Preview Window

Fixed at 480×450. Glassmorphism "Send" button with mint glow. Displays captured thumbnail and AI chat interface.

### 10.3 Overlay Behavior

Always-on-top, transparent, multi-monitor, DPI-correct, click-through toggle. Fade in/out animations with proper render delays. Covers the entire desktop area across all screens.

### 10.4 System Tray

Options: "Capture Screenshot", "Preferences", "Quit". Left-click toggles the overlay.

---

## 11. Design Principles

1. **Glassmorphism everywhere** — frosted glass panels with blur, not flat solid backgrounds
2. **Mint green is the signature** — `#5DE1B6` is the brand, used for accents, glows, highlights
3. **Premium typography** — Copernicus serif gives an editorial, high-end feel (not a generic sans-serif)
4. **Two modes, one identity** — Dark and Mint modes feel like the same product, not two different apps
5. **Semi-transparent backgrounds** — the app lives on top of the user's real desktop, so transparency is structural
6. **Subtle glow effects** — mint glow on hover, text shadows, box shadows create depth
7. **Respect reduced motion** — animations honor `prefers-reduced-motion`
8. **The AI never draws pixels** — the overlay renderer uses deterministic procedural primitives, not AI-generated graphics

---

## 12. Overlay Renderer Primitives (Design Spec)

The overlay renders these 6 procedural primitives for on-screen guidance:

| Primitive | Description | Style |
|-----------|-------------|-------|
| `highlightRect` | Rounded rectangle outline with configurable corner radius, color, thickness, glow | Mint accent default |
| `maskCutout` | Full-screen dim overlay with transparent cutout hole at target | Dark translucent mask |
| `arrowBezier` | Curved bezier arrow with spring motion animation | Mint with overshoot settle |
| `calloutBubble` | Text bubble anchored to target with tail/pointer | Glass panel style |
| `stepNumber` | Numbered circle badge + breadcrumb trail | Mint filled circle |
| `pulseRing` | Expanding ring animation + attention glow | Mint expanding ripple |

---

## 13. CSS Files Reference

For the new project, these are the CSS patterns to replicate:

| Original File | Purpose | Key Contents |
|---------------|---------|--------------|
| `index.css` | Global styles + theme variables | Tailwind imports, CSS custom properties for both themes, animations, scrollbar styles |
| `styles/glass.css` | Glassmorphism components | Glass panel classes for dark + mint, response window, interactive element styles |
| `styles/fonts.css` | @font-face declarations | All 18 Copernicus font face rules |
| `App.css` | Component-specific styles | Logo animations, card padding |
