# 📙 Mini-Book 3 — CSS Media Queries, Responsive Design & Design Systems
### *A Crash Course Series — Web Design & Frontend Development*

---

> **Who this book is for:** Developers who know basic HTML and CSS and want to build truly responsive, professional-grade interfaces — without a framework doing all the heavy lifting.

> **What you'll build:** A complete design system from scratch, understand how Bootstrap 5 works under the hood, and master every responsive design technique used in real-world projects.

---

## Table of Contents

1. [Chapter 1 — Responsive Design: The Big Picture](#chapter-1)
2. [Chapter 2 — CSS Media Queries In Depth](#chapter-2)
3. [Chapter 3 — Responsive Units & Fluid Typography](#chapter-3)
4. [Chapter 4 — Breakpoints & Mobile-First Strategy](#chapter-4)
5. [Chapter 5 — Importing Fonts & Typography Systems](#chapter-5)
6. [Chapter 6 — Building a Design System from Scratch](#chapter-6)
7. [Chapter 7 — Spacing, Sizing & Utility Classes](#chapter-7)
8. [Chapter 8 — Color Palettes & CSS Custom Properties](#chapter-8)
9. [Chapter 9 — Border Radius, Shadows & Visual Tokens](#chapter-9)
10. [Chapter 10 — UI Components: Cards, Buttons, Badges & More](#chapter-10)
11. [Chapter 11 — Layout Systems: Grid & Flexbox in Practice](#chapter-11)
12. [Chapter 12 — Responsive Navigation Patterns](#chapter-12)
13. [Chapter 13 — Forms, Inputs & Validation Styling](#chapter-13)
14. [Chapter 14 — Bootstrap 5 Under the Hood](#chapter-14)
15. [Chapter 15 — Real-World Project: Putting It All Together](#chapter-15)
16. [Global Recap & What You Can Now Do](#global-recap)

---

<a name="chapter-1"></a>
## Chapter 1 — Responsive Design: The Big Picture

### 1.1 What Is Responsive Design?

Responsive design means your website **looks and works well on every screen size** — from a 320px phone to a 2560px desktop monitor — using the same HTML, without redirecting users to a different URL.

The term was coined by **Ethan Marcotte** in 2010. His original three ingredients were:

1. **Fluid grids** — layouts built with percentages, not fixed pixels
2. **Flexible images** — images that scale with their container
3. **Media queries** — CSS rules that apply only at certain screen sizes

Today, responsive design is the baseline expectation for every website. It is not optional.

---

### 1.2 Why It Matters

- Over **60% of web traffic** comes from mobile devices
- Google uses **mobile-first indexing** — it ranks your mobile version
- Users abandon non-mobile-friendly sites within seconds
- One codebase = less maintenance, faster delivery

---

### 1.3 The Viewport Meta Tag — The Foundation

Before any CSS works responsively, you must tell the browser to **respect the device width** instead of pretending it's a full desktop.

Without this tag, a phone will zoom out and render your page as if it were 980px wide, making everything tiny.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <!-- This is THE single most important responsive tag -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Responsive Site</title>
</head>
<body>
  <!-- Your content here -->
</body>
</html>
```

**Breakdown of the viewport meta tag:**

| Attribute | Meaning |
|---|---|
| `width=device-width` | Match the CSS width to the physical device width |
| `initial-scale=1.0` | No zoom on load — 1:1 pixel ratio |

> ⚠️ **Never add** `user-scalable=no` — it blocks accessibility and prevents users with visual impairments from zooming in.

---

### 1.4 Adaptive vs. Responsive — What's the Difference?

| Approach | How It Works | Example |
|---|---|---|
| **Responsive** | One fluid layout that stretches/reflows | Most modern sites |
| **Adaptive** | Multiple fixed layouts for specific widths | Older, less common |
| **Mobile app** | Native app, separate codebase | Instagram app |

We focus entirely on **responsive design** in this book.

---

### ✅ Chapter 1 Summary

- The viewport meta tag is mandatory for responsive design
- Responsive design adapts one layout to all screen sizes
- Mobile traffic dominates — building mobile-first is essential
- The three pillars: fluid grids, flexible images, media queries

### 🏋️ Exercise 1

Create a basic HTML document with the correct viewport tag. Open it on your phone using a tool like **VS Code Live Server** or **ngrok**. Notice how text fills the width correctly.

---

<a name="chapter-2"></a>
## Chapter 2 — CSS Media Queries In Depth

### 2.1 What Is a Media Query?

A **media query** is a CSS rule that says: *"Apply these styles ONLY when a specific condition is true."*

The condition can be:
- Screen width (most common)
- Screen height
- Orientation (portrait/landscape)
- Whether the device has a touch screen
- Whether the user prefers dark mode
- Print vs. screen

---

### 2.2 Basic Syntax

```css
@media [media-type] and ([condition]) {
  /* CSS rules that only apply when condition is met */
}
```

**Simplest example:**

```css
/* Default: red background */
body {
  background-color: red;
}

/* When screen is 768px or wider: blue background */
@media screen and (min-width: 768px) {
  body {
    background-color: blue;
  }
}
```

---

### 2.3 Media Types

| Type | Applies To |
|---|---|
| `screen` | Monitors, phones, tablets (most used) |
| `print` | Printed pages |
| `all` | Everything (default when omitted) |
| `speech` | Screen readers |

You can omit `screen and` and just write:

```css
@media (min-width: 768px) {
  /* Works exactly the same */
}
```

---

### 2.4 The Most Important Conditions

#### min-width — "at least this wide"

```css
/* Applies on screens 600px wide AND ABOVE */
@media (min-width: 600px) {
  .container {
    max-width: 960px;
    margin: 0 auto;
  }
}
```

#### max-width — "at most this wide"

```css
/* Applies on screens 599px wide AND BELOW */
@media (max-width: 599px) {
  .nav {
    display: none; /* Hide nav on mobile */
  }
}
```

#### min-width + max-width combined — "between these widths"

```css
/* Applies ONLY between 600px and 899px */
@media (min-width: 600px) and (max-width: 899px) {
  .sidebar {
    width: 200px;
  }
}
```

---

### 2.5 Orientation

```css
/* Portrait mode — phone held upright */
@media (orientation: portrait) {
  .hero {
    height: 60vh;
  }
}

/* Landscape mode — phone held sideways */
@media (orientation: landscape) {
  .hero {
    height: 100vh;
  }
}
```

---

### 2.6 Dark Mode with prefers-color-scheme

One of the most powerful modern media queries lets you detect if the user has enabled **dark mode** in their OS:

```css
/* Light mode (default) */
:root {
  --bg: #ffffff;
  --text: #111111;
}

/* Dark mode — applies automatically when OS is in dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1a1a2e;
    --text: #e0e0e0;
  }
}

body {
  background-color: var(--bg);
  color: var(--text);
}
```

---

### 2.7 Reduced Motion

Respect users who have vestibular disorders or motion sensitivity:

```css
/* Default animation */
.box {
  animation: spin 1s infinite;
}

/* Disable animation if user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  .box {
    animation: none;
  }
}
```

---

### 2.8 Print Styles

```css
/* Hide navigation and buttons when printing */
@media print {
  nav,
  .btn,
  footer {
    display: none;
  }

  body {
    font-size: 12pt;
    color: black;
  }

  a::after {
    content: " (" attr(href) ")"; /* Show URLs in print */
  }
}
```

---

### 2.9 Logical Operators

| Operator | Meaning | Example |
|---|---|---|
| `and` | Both conditions must be true | `(min-width: 600px) and (max-width: 900px)` |
| `,` (comma) | OR — either condition | `(max-width: 480px), (orientation: landscape)` |
| `not` | Negate the query | `not (min-width: 600px)` |
| `only` | Prevent old browsers from misreading | `only screen and (min-width: 600px)` |

```css
/* Apply when: small screen OR landscape */
@media (max-width: 480px), (orientation: landscape) {
  .menu {
    flex-direction: column;
  }
}
```

---

### 2.10 Container Queries (Modern CSS — 2023+)

**Container queries** are a newer and powerful feature that let you style an element based on **its parent's size**, not the viewport size.

```css
/* Declare a container */
.card-wrapper {
  container-type: inline-size;
  container-name: card;
}

/* Style card based on wrapper's width */
@container card (min-width: 400px) {
  .card {
    flex-direction: row; /* Side-by-side layout in wide containers */
  }
}

@container card (max-width: 399px) {
  .card {
    flex-direction: column; /* Stacked layout in narrow containers */
  }
}
```

> Container queries solve the problem where the same component is used in a narrow sidebar AND a wide main area — now the component adapts to its context, not just the screen.

---

### ✅ Chapter 2 Summary

- Media queries apply CSS conditionally based on device/browser conditions
- `min-width` is used for mobile-first (expanding up), `max-width` for desktop-first (narrowing down)
- Modern media features include `prefers-color-scheme`, `prefers-reduced-motion`, and `orientation`
- Container queries are the future of component-level responsiveness
- Logical operators (`and`, `,`, `not`) combine conditions

### 🏋️ Exercise 2

Write a stylesheet where:
- Background is white by default
- Background turns light-gray at 768px+
- Background turns dark-blue at 1200px+
- When dark mode is active, all backgrounds invert to dark tones
- Test with your browser's DevTools device emulator

---

<a name="chapter-3"></a>
## Chapter 3 — Responsive Units & Fluid Typography

### 3.1 Why Pixels Alone Break Responsiveness

Fixed pixels (`px`) don't scale with user preferences or screen sizes. If a user sets their browser font size to 20px (common for accessibility), your `font-size: 14px` overrides their preference.

Responsive units solve this — they **scale relative to something else**.

---

### 3.2 All the Units You Need to Know

#### Relative to Parent

| Unit | Relative To | Example |
|---|---|---|
| `%` | Parent element's size | `width: 50%` = half the parent |
| `em` | Parent's font-size | `padding: 1.5em` = 1.5× parent's font |

#### Relative to Root

| Unit | Relative To | Example |
|---|---|---|
| `rem` | Root (`<html>`) font-size | `font-size: 1.5rem` = 1.5× root font |

#### Relative to Viewport

| Unit | Relative To | Example |
|---|---|---|
| `vw` | 1% of viewport width | `width: 50vw` = 50% of screen width |
| `vh` | 1% of viewport height | `height: 100vh` = full screen height |
| `vmin` | Smaller of vw or vh | Good for squares |
| `vmax` | Larger of vw or vh | |

#### Modern Viewport Units (CSS 2022+)

| Unit | Meaning |
|---|---|
| `svh` | Small viewport height (mobile with browser chrome) |
| `lvh` | Large viewport height (mobile without browser chrome) |
| `dvh` | Dynamic viewport height (updates as chrome shows/hides) |

```css
/* Old way — broken on mobile browsers with address bar */
.hero {
  height: 100vh;
}

/* New way — actually works on mobile */
.hero {
  height: 100dvh;
}
```

---

### 3.3 The rem System — Best Practice

Set a base on the root, then everything else uses `rem`:

```css
/* Set root font size — 1rem = 16px (browser default) */
html {
  font-size: 16px; /* Or leave it at default */
}

h1 { font-size: 2.5rem; }   /* 40px */
h2 { font-size: 2rem; }     /* 32px */
h3 { font-size: 1.5rem; }   /* 24px */
p  { font-size: 1rem; }     /* 16px */
small { font-size: 0.875rem; } /* 14px */
```

**The 62.5% trick** — makes rem calculation easy (1rem = 10px):

```css
html {
  font-size: 62.5%; /* 1rem = 10px */
}

body {
  font-size: 1.6rem; /* 16px — restore normal size */
}

h1 { font-size: 3.2rem; } /* 32px — easy math! */
p  { font-size: 1.6rem; } /* 16px */
```

---

### 3.4 The em Unit — Use for Spacing Related to Text

`em` is useful when you want padding/margin to scale WITH the font size:

```css
.btn {
  font-size: 1rem;
  padding: 0.75em 1.5em; /* Scales with the button's own font-size */
}

.btn-large {
  font-size: 1.25rem;
  /* Padding automatically becomes larger — same em values */
}
```

---

### 3.5 Fluid Typography with clamp()

`clamp(minimum, preferred, maximum)` creates type that smoothly scales between breakpoints — **no media queries needed**:

```css
h1 {
  /* Minimum 1.5rem, preferred 5vw, maximum 3rem */
  font-size: clamp(1.5rem, 5vw, 3rem);
}

p {
  font-size: clamp(1rem, 2.5vw, 1.25rem);
}
```

**How clamp works:**
- On a tiny screen: font is `1.5rem` (the minimum)
- On a wide screen: font is `3rem` (the maximum)
- In between: font is `5vw` (smoothly scaling)

---

### 3.6 Fluid Spacing with clamp()

The same technique works for spacing:

```css
.section {
  padding: clamp(1.5rem, 5vw, 4rem);
}

.container {
  /* Wider on big screens, narrower on small */
  padding-inline: clamp(1rem, 5vw, 3rem);
}
```

---

### 3.7 The ch Unit — Great for Reading Width

`1ch` = the width of the "0" character in the current font. Useful for controlling **line length** (optimal reading is 45–75 characters):

```css
p {
  max-width: 65ch; /* Limit to ~65 characters per line */
}
```

---

### ✅ Chapter 3 Summary

- Use `rem` for font sizes and global spacing (consistent, accessible)
- Use `em` for component-level spacing that should scale with its own text
- Use `%`, `vw`, `vh` for layout dimensions
- Use `clamp()` for fluid typography and spacing without media queries
- Use `dvh` instead of `vh` for full-height sections on mobile
- `ch` is perfect for controlling text line length

### 🏋️ Exercise 3

Set up a typography scale using `rem` for all font sizes. Then convert your hero section's `height: 100vh` to use `clamp()` for padding and `dvh` for height. Test on mobile — notice the difference.

---

<a name="chapter-4"></a>
## Chapter 4 — Breakpoints & Mobile-First Strategy

### 4.1 What Are Breakpoints?

A **breakpoint** is the screen width at which your layout changes. They are the "widths" inside your media queries.

```css
/* Layout changes at these breakpoints */
@media (min-width: 576px)  { /* sm */ }
@media (min-width: 768px)  { /* md */ }
@media (min-width: 992px)  { /* lg */ }
@media (min-width: 1200px) { /* xl */ }
@media (min-width: 1400px) { /* xxl */ }
```

---

### 4.2 Standard Breakpoint Systems

#### Bootstrap 5 Breakpoints

| Name | Prefix | Min Width | Typical Device |
|---|---|---|---|
| Extra small | (none) | < 576px | Small phones |
| Small | `sm` | ≥ 576px | Large phones |
| Medium | `md` | ≥ 768px | Tablets |
| Large | `lg` | ≥ 992px | Laptops |
| Extra large | `xl` | ≥ 1200px | Desktops |
| XXL | `xxl` | ≥ 1400px | Wide monitors |

#### Tailwind CSS Breakpoints

| Name | Min Width |
|---|---|
| `sm` | 640px |
| `md` | 768px |
| `lg` | 1024px |
| `xl` | 1280px |
| `2xl` | 1536px |

#### Custom (Minimal) Breakpoints

For most projects, **3 breakpoints** is enough:

```css
/* Mobile: default (no media query needed) */
/* Tablet: 768px */
@media (min-width: 768px) { }

/* Desktop: 1024px */
@media (min-width: 1024px) { }
```

---

### 4.3 Mobile-First vs. Desktop-First

#### ❌ Desktop-First (older approach — avoid)

```css
/* Start wide, then shrink down */
.container {
  width: 1200px; /* Desktop default */
}

@media (max-width: 1024px) {
  .container {
    width: 900px;
  }
}

@media (max-width: 768px) {
  .container {
    width: 100%;
  }
}
```

**Problems:** CSS overrides pile up; more code; harder to maintain.

---

#### ✅ Mobile-First (modern approach — use this)

```css
/* Start with the smallest screen — no media query needed */
.container {
  width: 100%;
  padding: 0 1rem;
}

/* Expand for larger screens */
@media (min-width: 768px) {
  .container {
    max-width: 720px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 960px;
  }
}

@media (min-width: 1200px) {
  .container {
    max-width: 1140px;
  }
}
```

**Why mobile-first wins:**
- Less CSS (you add, not override)
- Faster on mobile (default styles are minimal)
- Matches Google's mobile-first indexing
- Forces you to prioritize content for small screens

---

### 4.4 A Complete Mobile-First Layout Pattern

```css
/* ============================
   MOBILE FIRST — Base styles
   ============================ */

/* Navigation */
.nav {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

/* Grid */
.grid {
  display: grid;
  grid-template-columns: 1fr; /* 1 column on mobile */
  gap: 1rem;
}

/* Text */
.section-title {
  font-size: 1.5rem;
}

/* ============================
   TABLET — 768px+
   ============================ */
@media (min-width: 768px) {
  .nav {
    flex-direction: row;
    justify-content: space-between;
  }

  .grid {
    grid-template-columns: repeat(2, 1fr); /* 2 columns */
  }

  .section-title {
    font-size: 2rem;
  }
}

/* ============================
   DESKTOP — 1024px+
   ============================ */
@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr); /* 3 columns */
  }

  .section-title {
    font-size: 2.5rem;
  }
}
```

---

### 4.5 CSS Custom Properties for Breakpoints

You can't store media query values in CSS variables (yet), but you CAN organize them as comments and use them consistently:

```css
/*
  Design System Breakpoints
  --sm:  576px
  --md:  768px
  --lg: 1024px
  --xl: 1200px
*/

/* Use consistently across all your CSS files */
@media (min-width: 768px) { /* md */ }
@media (min-width: 1024px) { /* lg */ }
```

---

### ✅ Chapter 4 Summary

- Breakpoints are the widths where your layout changes
- Mobile-first means writing base styles for mobile, then adding styles for larger screens using `min-width`
- Use `min-width` for mobile-first, `max-width` for desktop-first
- 3–5 breakpoints is enough for most projects
- Consistency is key — pick a system and stick to it

### 🏋️ Exercise 4

Take a 3-column card layout and make it fully responsive:
- 1 column on mobile
- 2 columns on tablet (768px+)
- 3 columns on desktop (1024px+)

Use CSS Grid and mobile-first `min-width` queries.

---

<a name="chapter-5"></a>
## Chapter 5 — Importing Fonts & Typography Systems

### 5.1 Why Custom Fonts Matter

The default browser fonts (Times New Roman, Arial) signal "I didn't try." Custom fonts are one of the fastest ways to make a project look professional and intentional.

---

### 5.2 Methods of Loading Fonts

#### Method 1: Google Fonts (HTML link — easiest)

```html
<head>
  <!-- Single font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Multiple fonts at once -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Playfair+Display:ital,wght@0,700;1,400&display=swap" rel="stylesheet">
</head>
```

```css
body {
  font-family: 'Inter', sans-serif;
}

h1, h2, h3 {
  font-family: 'Playfair Display', serif;
}
```

---

#### Method 2: Google Fonts via CSS @import (all in CSS)

```css
/* At the very top of your CSS file */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

/* Now use it */
body {
  font-family: 'Inter', sans-serif;
}
```

> ⚠️ `@import` is slightly slower than `<link>` because the browser must load the CSS before it can request the font. Prefer `<link>` in `<head>` for performance.

---

#### Method 3: Self-Hosted Fonts with @font-face

Self-hosting gives you **full control and privacy** (no third-party requests):

```css
/* Define the font */
@font-face {
  font-family: 'MyFont';
  src: url('/fonts/myfont.woff2') format('woff2'),
       url('/fonts/myfont.woff') format('woff');  /* Fallback */
  font-weight: 400;
  font-style: normal;
  font-display: swap; /* Show text immediately with fallback font */
}

@font-face {
  font-family: 'MyFont';
  src: url('/fonts/myfont-bold.woff2') format('woff2');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

/* Use it */
body {
  font-family: 'MyFont', sans-serif;
}
```

**font-display values:**

| Value | Behavior |
|---|---|
| `swap` | Show fallback font immediately, swap when loaded (best UX) |
| `block` | Hide text briefly, then show custom font |
| `fallback` | Short block period, then use fallback if not loaded |
| `optional` | Use only if already cached |

---

#### Method 4: Variable Fonts — One File, All Weights

Variable fonts are single files that contain the entire weight/style range:

```css
@font-face {
  font-family: 'InterVariable';
  src: url('/fonts/inter-variable.woff2') format('woff2-variations');
  font-weight: 100 900; /* Range, not a single value */
  font-display: swap;
}

body {
  font-family: 'InterVariable', sans-serif;
  font-weight: 400; /* Any value from 100–900 */
}

h1 {
  font-weight: 750; /* Not possible with traditional fonts! */
}
```

---

### 5.3 Font Stacks — Fallback Chains

Always provide fallbacks. The browser uses the first font it can find:

```css
/* System font stack — ultra fast, no download */
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
               Oxygen, Ubuntu, Cantarell, 'Open Sans', sans-serif;
}

/* Serif stack */
body {
  font-family: 'Playfair Display', Georgia, 'Times New Roman', serif;
}

/* Monospace stack — for code */
code {
  font-family: 'Fira Code', 'Cascadia Code', 'Source Code Pro',
               Consolas, Monaco, monospace;
}
```

---

### 5.4 Building a Complete Typography System

A **typography system** defines every text style your site uses, consistently:

```css
/* ============================
   TYPOGRAPHY SYSTEM
   ============================ */

@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:wght@700&family=JetBrains+Mono:wght@400;600&display=swap');

:root {
  /* Font families */
  --font-sans:  'Inter', system-ui, sans-serif;
  --font-serif: 'Playfair Display', Georgia, serif;
  --font-mono:  'JetBrains Mono', 'Courier New', monospace;

  /* Type scale (Major Third — 1.25x ratio) */
  --text-xs:   0.64rem;   /* 10.24px */
  --text-sm:   0.8rem;    /* 12.8px  */
  --text-base: 1rem;      /* 16px    */
  --text-md:   1.25rem;   /* 20px    */
  --text-lg:   1.563rem;  /* 25px    */
  --text-xl:   1.953rem;  /* 31.25px */
  --text-2xl:  2.441rem;  /* 39px    */
  --text-3xl:  3.052rem;  /* 48.8px  */

  /* Font weights */
  --weight-normal:    400;
  --weight-medium:    500;
  --weight-semibold:  600;
  --weight-bold:      700;

  /* Line heights */
  --leading-tight:  1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;

  /* Letter spacing */
  --tracking-tight:  -0.025em;
  --tracking-normal:  0;
  --tracking-wide:    0.025em;
  --tracking-wider:   0.05em;
  --tracking-widest:  0.1em;
}

/* Apply the system */
body {
  font-family: var(--font-sans);
  font-size: var(--text-base);
  font-weight: var(--weight-normal);
  line-height: var(--leading-normal);
  color: var(--color-text); /* Defined in Chapter 8 */
}

h1 {
  font-family: var(--font-serif);
  font-size: clamp(var(--text-2xl), 5vw, var(--text-3xl));
  font-weight: var(--weight-bold);
  line-height: var(--leading-tight);
  letter-spacing: var(--tracking-tight);
}

h2 {
  font-size: clamp(var(--text-xl), 4vw, var(--text-2xl));
  font-weight: var(--weight-bold);
  line-height: var(--leading-tight);
}

h3 {
  font-size: var(--text-lg);
  font-weight: var(--weight-semibold);
}

h4 {
  font-size: var(--text-md);
  font-weight: var(--weight-semibold);
}

p {
  font-size: var(--text-base);
  line-height: var(--leading-relaxed);
  max-width: 65ch; /* Optimal reading width */
}

small, .text-sm {
  font-size: var(--text-sm);
}

code, pre {
  font-family: var(--font-mono);
  font-size: var(--text-sm);
}

.label {
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  letter-spacing: var(--tracking-widest);
  text-transform: uppercase;
}
```

---

### 5.5 Great Font Pairings

| Display/Heading | Body | Vibe |
|---|---|---|
| Playfair Display | Inter | Editorial, elegant |
| Fraunces | DM Sans | Modern literary |
| Space Grotesk | IBM Plex Serif | Tech, editorial |
| Bebas Neue | Lato | Bold, sporty |
| Cormorant Garamond | Raleway | Luxury, fashion |
| Plus Jakarta Sans | Plus Jakarta Sans | Clean, modern |
| Syne | Syne | Futuristic, artistic |

---

### ✅ Chapter 5 Summary

- Load fonts via Google Fonts `<link>` (fastest), CSS `@import`, or self-hosted `@font-face`
- Always provide fallback fonts in your font stack
- Use `font-display: swap` to prevent invisible text
- Variable fonts are one file for all weights
- Build a complete typography system with CSS custom properties

### 🏋️ Exercise 5

Import two Google Fonts — one for headings, one for body. Create CSS variables for your type scale (`--text-sm` through `--text-3xl`) and apply them to all heading and paragraph elements.

---

<a name="chapter-6"></a>
## Chapter 6 — Building a Design System from Scratch

### 6.1 What Is a Design System?

A **design system** is a collection of reusable components, guided by clear standards, that helps teams build consistent UI at scale.

Think of it as the **source of truth** for:
- Colors
- Typography
- Spacing
- Components (buttons, cards, forms)
- Layout patterns

Even for a solo developer, a lightweight design system saves enormous time and creates professional results.

---

### 6.2 The Design Token Concept

**Design tokens** are named variables that store design decisions:

```
Instead of:       Use:
#3b82f6           --color-primary
16px              --text-base
1.5rem            --space-6
8px               --radius-md
```

When you change `--color-primary` from blue to green, every button, link, and highlight updates automatically.

---

### 6.3 Setting Up Your Design System File Structure

```
project/
├── css/
│   ├── tokens.css        ← Design tokens (colors, spacing, type)
│   ├── reset.css         ← CSS reset / normalization
│   ├── typography.css    ← Type system
│   ├── utilities.css     ← Utility classes
│   ├── components/
│   │   ├── buttons.css
│   │   ├── cards.css
│   │   ├── forms.css
│   │   ├── badges.css
│   │   └── nav.css
│   └── layout.css        ← Grid, container, spacing
├── index.html
└── app.js
```

Import them in order:

```html
<link rel="stylesheet" href="css/tokens.css">
<link rel="stylesheet" href="css/reset.css">
<link rel="stylesheet" href="css/typography.css">
<link rel="stylesheet" href="css/utilities.css">
<link rel="stylesheet" href="css/layout.css">
<!-- Components -->
<link rel="stylesheet" href="css/components/buttons.css">
<link rel="stylesheet" href="css/components/cards.css">
<link rel="stylesheet" href="css/components/forms.css">
```

---

### 6.4 The CSS Reset — Your Starting Point

A reset normalizes browser inconsistencies. Here is a modern minimal reset:

```css
/* reset.css */
*, *::before, *::after {
  box-sizing: border-box;  /* Include padding/border in width */
  margin: 0;
  padding: 0;
}

html {
  -webkit-text-size-adjust: 100%; /* Prevent font scaling on orientation change */
  scroll-behavior: smooth;
}

body {
  min-height: 100vh;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased; /* Smoother fonts on Mac */
}

img, picture, video, canvas, svg {
  display: block;
  max-width: 100%; /* Images never overflow their container */
}

input, button, textarea, select {
  font: inherit; /* Form elements inherit font settings */
}

p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word; /* Long words don't break layout */
}

ul, ol {
  list-style: none; /* Reset list styles — add back where needed */
}

a {
  color: inherit;
  text-decoration: none;
}

button {
  cursor: pointer;
  background: none;
  border: none;
}
```

---

### 6.5 Complete Design Token File

```css
/* tokens.css — The single source of truth */

:root {

  /* ==============================
     COLORS
     ============================== */

  /* Primary palette */
  --color-primary-50:  #eff6ff;
  --color-primary-100: #dbeafe;
  --color-primary-200: #bfdbfe;
  --color-primary-300: #93c5fd;
  --color-primary-400: #60a5fa;
  --color-primary-500: #3b82f6; /* Main */
  --color-primary-600: #2563eb;
  --color-primary-700: #1d4ed8;
  --color-primary-800: #1e40af;
  --color-primary-900: #1e3a8a;

  /* Neutral palette */
  --color-neutral-50:  #f9fafb;
  --color-neutral-100: #f3f4f6;
  --color-neutral-200: #e5e7eb;
  --color-neutral-300: #d1d5db;
  --color-neutral-400: #9ca3af;
  --color-neutral-500: #6b7280;
  --color-neutral-600: #4b5563;
  --color-neutral-700: #374151;
  --color-neutral-800: #1f2937;
  --color-neutral-900: #111827;

  /* Semantic colors */
  --color-success:    #16a34a;
  --color-success-bg: #dcfce7;
  --color-warning:    #d97706;
  --color-warning-bg: #fef3c7;
  --color-danger:     #dc2626;
  --color-danger-bg:  #fee2e2;
  --color-info:       #0284c7;
  --color-info-bg:    #e0f2fe;

  /* Text colors */
  --color-text:         var(--color-neutral-900);
  --color-text-muted:   var(--color-neutral-500);
  --color-text-subtle:  var(--color-neutral-400);
  --color-text-inverse: #ffffff;

  /* Background colors */
  --color-bg:           #ffffff;
  --color-bg-subtle:    var(--color-neutral-50);
  --color-bg-muted:     var(--color-neutral-100);

  /* Border colors */
  --color-border:       var(--color-neutral-200);
  --color-border-strong: var(--color-neutral-300);

  /* ==============================
     TYPOGRAPHY
     ============================== */

  --font-sans:  'Inter', system-ui, -apple-system, sans-serif;
  --font-serif: 'Playfair Display', Georgia, serif;
  --font-mono:  'JetBrains Mono', 'Fira Code', monospace;

  --text-xs:   0.75rem;    /* 12px */
  --text-sm:   0.875rem;   /* 14px */
  --text-base: 1rem;       /* 16px */
  --text-lg:   1.125rem;   /* 18px */
  --text-xl:   1.25rem;    /* 20px */
  --text-2xl:  1.5rem;     /* 24px */
  --text-3xl:  1.875rem;   /* 30px */
  --text-4xl:  2.25rem;    /* 36px */
  --text-5xl:  3rem;       /* 48px */

  --weight-normal:   400;
  --weight-medium:   500;
  --weight-semibold: 600;
  --weight-bold:     700;

  --leading-none:    1;
  --leading-tight:   1.25;
  --leading-snug:    1.375;
  --leading-normal:  1.5;
  --leading-relaxed: 1.625;
  --leading-loose:   2;

  /* ==============================
     SPACING
     ============================== */

  --space-0:  0;
  --space-1:  0.25rem;   /*  4px */
  --space-2:  0.5rem;    /*  8px */
  --space-3:  0.75rem;   /* 12px */
  --space-4:  1rem;      /* 16px */
  --space-5:  1.25rem;   /* 20px */
  --space-6:  1.5rem;    /* 24px */
  --space-8:  2rem;      /* 32px */
  --space-10: 2.5rem;    /* 40px */
  --space-12: 3rem;      /* 48px */
  --space-16: 4rem;      /* 64px */
  --space-20: 5rem;      /* 80px */
  --space-24: 6rem;      /* 96px */
  --space-32: 8rem;      /* 128px */

  /* ==============================
     BORDER RADIUS
     ============================== */

  --radius-none: 0;
  --radius-sm:   0.125rem;  /*  2px */
  --radius-md:   0.375rem;  /*  6px */
  --radius-lg:   0.5rem;    /*  8px */
  --radius-xl:   0.75rem;   /* 12px */
  --radius-2xl:  1rem;      /* 16px */
  --radius-3xl:  1.5rem;    /* 24px */
  --radius-full: 9999px;    /* Pill shape */

  /* ==============================
     SHADOWS
     ============================== */

  --shadow-sm:  0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md:  0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg:  0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-xl:  0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
  --shadow-2xl: 0 25px 50px -12px rgb(0 0 0 / 0.25);
  --shadow-inner: inset 0 2px 4px 0 rgb(0 0 0 / 0.05);

  /* ==============================
     TRANSITIONS
     ============================== */

  --transition-fast:   150ms ease;
  --transition-base:   200ms ease;
  --transition-slow:   300ms ease;
  --transition-slower: 500ms ease;

  /* ==============================
     LAYOUT
     ============================== */

  --container-sm:  640px;
  --container-md:  768px;
  --container-lg:  1024px;
  --container-xl:  1280px;
  --container-2xl: 1536px;

  /* Breakpoints (for reference in comments) */
  /* --bp-sm:  576px  */
  /* --bp-md:  768px  */
  /* --bp-lg:  1024px */
  /* --bp-xl:  1200px */
}

/* ==============================
   DARK MODE OVERRIDES
   ============================== */

@media (prefers-color-scheme: dark) {
  :root {
    --color-text:          var(--color-neutral-100);
    --color-text-muted:    var(--color-neutral-400);
    --color-text-subtle:   var(--color-neutral-500);

    --color-bg:            var(--color-neutral-900);
    --color-bg-subtle:     var(--color-neutral-800);
    --color-bg-muted:      var(--color-neutral-700);

    --color-border:        var(--color-neutral-700);
    --color-border-strong: var(--color-neutral-600);
  }
}
```

---

### ✅ Chapter 6 Summary

- A design system is a single source of truth for all visual decisions
- Design tokens are named CSS variables that store design values
- A CSS reset normalizes browser inconsistencies
- Separate your tokens, reset, typography, utilities, and components into different files
- Dark mode can be handled entirely through CSS variable overrides

### 🏋️ Exercise 6

Create a `tokens.css` file for your project using the template above. Customize the primary color to match a brand of your choice (a sports team, a local business, etc.). Adjust the font families. Link it to an HTML file and verify the variables work.

---

<a name="chapter-7"></a>
## Chapter 7 — Spacing, Sizing & Utility Classes

### 7.1 The Utility Class Philosophy

**Utility classes** are single-purpose CSS classes that do one thing each:

```html
<!-- Instead of writing custom CSS for this card: -->
<div class="mt-4 p-6 bg-white rounded-lg shadow-md">
  <h2 class="text-2xl font-bold mb-2">Card Title</h2>
  <p class="text-gray-500 text-sm">Card description text.</p>
</div>
```

This approach (popularized by Tailwind CSS) lets you style directly in HTML. We'll build our own version from scratch.

---

### 7.2 Spacing Utilities

Generate margin and padding utilities from your token scale:

```css
/* utilities.css — Spacing */

/* Margin — all sides */
.m-0  { margin: var(--space-0); }
.m-1  { margin: var(--space-1); }
.m-2  { margin: var(--space-2); }
.m-3  { margin: var(--space-3); }
.m-4  { margin: var(--space-4); }
.m-6  { margin: var(--space-6); }
.m-8  { margin: var(--space-8); }
.m-auto { margin: auto; }

/* Margin — top */
.mt-0  { margin-top: var(--space-0); }
.mt-1  { margin-top: var(--space-1); }
.mt-2  { margin-top: var(--space-2); }
.mt-3  { margin-top: var(--space-3); }
.mt-4  { margin-top: var(--space-4); }
.mt-6  { margin-top: var(--space-6); }
.mt-8  { margin-top: var(--space-8); }
.mt-12 { margin-top: var(--space-12); }
.mt-16 { margin-top: var(--space-16); }

/* Margin — bottom */
.mb-0  { margin-bottom: var(--space-0); }
.mb-1  { margin-bottom: var(--space-1); }
.mb-2  { margin-bottom: var(--space-2); }
.mb-3  { margin-bottom: var(--space-3); }
.mb-4  { margin-bottom: var(--space-4); }
.mb-6  { margin-bottom: var(--space-6); }
.mb-8  { margin-bottom: var(--space-8); }

/* Margin — left/right (inline) */
.ml-auto { margin-left: auto; }
.mr-auto { margin-right: auto; }
.mx-auto { margin-inline: auto; }
.mx-1    { margin-inline: var(--space-1); }
.mx-4    { margin-inline: var(--space-4); }

/* Margin — top/bottom (block) */
.my-2  { margin-block: var(--space-2); }
.my-4  { margin-block: var(--space-4); }
.my-8  { margin-block: var(--space-8); }

/* Padding — all sides */
.p-0  { padding: var(--space-0); }
.p-1  { padding: var(--space-1); }
.p-2  { padding: var(--space-2); }
.p-3  { padding: var(--space-3); }
.p-4  { padding: var(--space-4); }
.p-5  { padding: var(--space-5); }
.p-6  { padding: var(--space-6); }
.p-8  { padding: var(--space-8); }
.p-10 { padding: var(--space-10); }
.p-12 { padding: var(--space-12); }

/* Padding — horizontal */
.px-2 { padding-inline: var(--space-2); }
.px-4 { padding-inline: var(--space-4); }
.px-6 { padding-inline: var(--space-6); }
.px-8 { padding-inline: var(--space-8); }

/* Padding — vertical */
.py-2 { padding-block: var(--space-2); }
.py-4 { padding-block: var(--space-4); }
.py-6 { padding-block: var(--space-6); }
.py-8 { padding-block: var(--space-8); }
.py-12 { padding-block: var(--space-12); }
.py-16 { padding-block: var(--space-16); }

/* Gap (for flex/grid) */
.gap-1 { gap: var(--space-1); }
.gap-2 { gap: var(--space-2); }
.gap-3 { gap: var(--space-3); }
.gap-4 { gap: var(--space-4); }
.gap-6 { gap: var(--space-6); }
.gap-8 { gap: var(--space-8); }
```

---

### 7.3 Typography Utilities

```css
/* utilities.css — Typography */

/* Font sizes */
.text-xs   { font-size: var(--text-xs); }
.text-sm   { font-size: var(--text-sm); }
.text-base { font-size: var(--text-base); }
.text-lg   { font-size: var(--text-lg); }
.text-xl   { font-size: var(--text-xl); }
.text-2xl  { font-size: var(--text-2xl); }
.text-3xl  { font-size: var(--text-3xl); }
.text-4xl  { font-size: var(--text-4xl); }
.text-5xl  { font-size: var(--text-5xl); }

/* Font weights */
.font-normal   { font-weight: var(--weight-normal); }
.font-medium   { font-weight: var(--weight-medium); }
.font-semibold { font-weight: var(--weight-semibold); }
.font-bold     { font-weight: var(--weight-bold); }

/* Text alignment */
.text-left   { text-align: left; }
.text-center { text-align: center; }
.text-right  { text-align: right; }

/* Text colors */
.text-primary { color: var(--color-primary-500); }
.text-muted   { color: var(--color-text-muted); }
.text-subtle  { color: var(--color-text-subtle); }
.text-success { color: var(--color-success); }
.text-danger  { color: var(--color-danger); }
.text-warning { color: var(--color-warning); }
.text-white   { color: #ffffff; }

/* Text transform */
.uppercase   { text-transform: uppercase; }
.lowercase   { text-transform: lowercase; }
.capitalize  { text-transform: capitalize; }

/* Text decoration */
.underline      { text-decoration: underline; }
.no-underline   { text-decoration: none; }
.line-through   { text-decoration: line-through; }

/* Line heights */
.leading-tight   { line-height: var(--leading-tight); }
.leading-normal  { line-height: var(--leading-normal); }
.leading-relaxed { line-height: var(--leading-relaxed); }

/* Tracking */
.tracking-tight  { letter-spacing: -0.025em; }
.tracking-normal { letter-spacing: 0; }
.tracking-wide   { letter-spacing: 0.05em; }
.tracking-widest { letter-spacing: 0.1em; }
```

---

### 7.4 Display & Flexbox Utilities

```css
/* utilities.css — Layout */

/* Display */
.block        { display: block; }
.inline       { display: inline; }
.inline-block { display: inline-block; }
.flex         { display: flex; }
.inline-flex  { display: inline-flex; }
.grid         { display: grid; }
.hidden       { display: none; }

/* Flex direction */
.flex-row    { flex-direction: row; }
.flex-col    { flex-direction: column; }
.flex-wrap   { flex-wrap: wrap; }
.flex-nowrap { flex-wrap: nowrap; }

/* Flex alignment */
.items-start    { align-items: flex-start; }
.items-center   { align-items: center; }
.items-end      { align-items: flex-end; }
.items-stretch  { align-items: stretch; }

.justify-start   { justify-content: flex-start; }
.justify-center  { justify-content: center; }
.justify-end     { justify-content: flex-end; }
.justify-between { justify-content: space-between; }
.justify-around  { justify-content: space-around; }
.justify-evenly  { justify-content: space-evenly; }

/* Flex children */
.flex-1    { flex: 1; }
.flex-none { flex: none; }
.self-center { align-self: center; }
.self-end    { align-self: flex-end; }
```

---

### 7.5 Width, Height & Sizing Utilities

```css
/* utilities.css — Sizing */

.w-full    { width: 100%; }
.w-screen  { width: 100vw; }
.w-auto    { width: auto; }
.w-1\/2    { width: 50%; }
.w-1\/3    { width: 33.333%; }
.w-2\/3    { width: 66.666%; }
.w-1\/4    { width: 25%; }
.w-3\/4    { width: 75%; }

.h-full    { height: 100%; }
.h-screen  { height: 100vh; }
.h-auto    { height: auto; }

.min-h-screen { min-height: 100dvh; }
.max-w-sm   { max-width: var(--container-sm); }
.max-w-md   { max-width: var(--container-md); }
.max-w-lg   { max-width: var(--container-lg); }
.max-w-xl   { max-width: var(--container-xl); }
.max-w-prose { max-width: 65ch; }
```

---

### 7.6 Using Utilities Together

```html
<!-- A responsive card with utilities -->
<div class="p-6 bg-white rounded-xl shadow-md mt-4">
  <span class="text-xs font-semibold uppercase tracking-widest text-primary mb-2 block">
    Category
  </span>
  <h3 class="text-xl font-bold mb-2">Card Title Here</h3>
  <p class="text-sm text-muted leading-relaxed mb-4">
    Description text that explains what this card is about.
  </p>
  <div class="flex items-center justify-between">
    <span class="text-sm text-subtle">Jan 12, 2025</span>
    <a href="#" class="text-sm font-medium text-primary">Read more →</a>
  </div>
</div>
```

---

### ✅ Chapter 7 Summary

- Utility classes are single-purpose classes that compose into full designs in HTML
- Name them consistently: `m-`, `p-`, `text-`, `flex-`, `w-`, etc.
- Base them entirely on your design tokens for consistency
- Utilities speed up development enormously and reduce CSS bloat

---

<a name="chapter-8"></a>
## Chapter 8 — Color Palettes & CSS Custom Properties

### 8.1 Color Theory Basics for UI

Good color usage in UI follows a **60-30-10 rule**:
- **60%** — Neutral / background (white, light gray, dark gray)
- **30%** — Supporting color (secondary tone, muted brand)
- **10%** — Accent / primary (buttons, links, highlights)

---

### 8.2 Building a Multi-Theme System

CSS custom properties make theme switching trivial:

```css
/* tokens.css */

/* Default: Light theme */
:root {
  --color-bg:          #ffffff;
  --color-surface:     #f9fafb;
  --color-text:        #111827;
  --color-text-muted:  #6b7280;
  --color-primary:     #3b82f6;
  --color-primary-hover: #2563eb;
  --color-border:      #e5e7eb;
}

/* Dark theme — activated by class on <html> or <body> */
[data-theme="dark"] {
  --color-bg:          #0f172a;
  --color-surface:     #1e293b;
  --color-text:        #f1f5f9;
  --color-text-muted:  #94a3b8;
  --color-primary:     #60a5fa;
  --color-primary-hover: #93c5fd;
  --color-border:      #334155;
}

/* Also respond to OS preference */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --color-bg:          #0f172a;
    --color-surface:     #1e293b;
    --color-text:        #f1f5f9;
    --color-text-muted:  #94a3b8;
    --color-primary:     #60a5fa;
    --color-primary-hover: #93c5fd;
    --color-border:      #334155;
  }
}
```

Toggle with JavaScript:

```javascript
// Toggle dark/light theme
const toggle = document.getElementById('theme-toggle');
toggle.addEventListener('click', () => {
  const html = document.documentElement;
  const current = html.getAttribute('data-theme');
  html.setAttribute('data-theme', current === 'dark' ? 'light' : 'dark');
});
```

---

### 8.3 Background Utilities

```css
/* utilities.css — Backgrounds */

.bg-white    { background-color: #ffffff; }
.bg-base     { background-color: var(--color-bg); }
.bg-surface  { background-color: var(--color-surface); }
.bg-muted    { background-color: var(--color-bg-muted); }
.bg-primary  { background-color: var(--color-primary); }
.bg-success  { background-color: var(--color-success-bg); }
.bg-danger   { background-color: var(--color-danger-bg); }
.bg-warning  { background-color: var(--color-warning-bg); }
.bg-info     { background-color: var(--color-info-bg); }
.bg-dark     { background-color: var(--color-neutral-900); }
```

---

### 8.4 Gradients

```css
/* utilities.css — Gradients */

.bg-gradient-primary {
  background: linear-gradient(135deg, var(--color-primary-500), var(--color-primary-700));
}

.bg-gradient-warm {
  background: linear-gradient(135deg, #f97316, #ec4899);
}

.bg-gradient-cool {
  background: linear-gradient(135deg, #6366f1, #0ea5e9);
}

.bg-gradient-dark {
  background: linear-gradient(135deg, #1e293b, #0f172a);
}

/* Subtle section background */
.bg-section {
  background: linear-gradient(180deg, var(--color-bg) 0%, var(--color-surface) 100%);
}
```

---

### ✅ Chapter 8 Summary

- Follow the 60-30-10 color rule: neutral, support, accent
- Use CSS custom properties for all colors — never hardcode hex in components
- Build theme switching with `[data-theme]` attribute + JavaScript toggle
- Respond to `prefers-color-scheme` for automatic dark mode

---

<a name="chapter-9"></a>
## Chapter 9 — Border Radius, Shadows & Visual Tokens

### 9.1 Border Radius System

```css
/* utilities.css — Border Radius */

.rounded-none { border-radius: var(--radius-none); }
.rounded-sm   { border-radius: var(--radius-sm); }
.rounded      { border-radius: var(--radius-md); }
.rounded-lg   { border-radius: var(--radius-lg); }
.rounded-xl   { border-radius: var(--radius-xl); }
.rounded-2xl  { border-radius: var(--radius-2xl); }
.rounded-3xl  { border-radius: var(--radius-3xl); }
.rounded-full { border-radius: var(--radius-full); }

/* Partial rounding */
.rounded-t    { border-radius: var(--radius-md) var(--radius-md) 0 0; }
.rounded-b    { border-radius: 0 0 var(--radius-md) var(--radius-md); }
.rounded-l    { border-radius: var(--radius-md) 0 0 var(--radius-md); }
.rounded-r    { border-radius: 0 var(--radius-md) var(--radius-md) 0; }
```

---

### 9.2 Shadow System

```css
/* utilities.css — Shadows */

.shadow-none  { box-shadow: none; }
.shadow-sm    { box-shadow: var(--shadow-sm); }
.shadow       { box-shadow: var(--shadow-md); }
.shadow-lg    { box-shadow: var(--shadow-lg); }
.shadow-xl    { box-shadow: var(--shadow-xl); }
.shadow-2xl   { box-shadow: var(--shadow-2xl); }
.shadow-inner { box-shadow: var(--shadow-inner); }

/* Colored shadows */
.shadow-primary {
  box-shadow: 0 4px 14px 0 rgb(59 130 246 / 0.4);
}

.shadow-success {
  box-shadow: 0 4px 14px 0 rgb(22 163 74 / 0.4);
}
```

---

### 9.3 Border Utilities

```css
/* utilities.css — Borders */

.border        { border: 1px solid var(--color-border); }
.border-2      { border: 2px solid var(--color-border); }
.border-t      { border-top: 1px solid var(--color-border); }
.border-b      { border-bottom: 1px solid var(--color-border); }
.border-l      { border-left: 1px solid var(--color-border); }
.border-r      { border-right: 1px solid var(--color-border); }

.border-primary { border-color: var(--color-primary); }
.border-success { border-color: var(--color-success); }
.border-danger  { border-color: var(--color-danger); }
.border-none    { border: none; }
.border-0       { border-width: 0; }

/* Left accent border — common UI pattern */
.border-l-accent {
  border-left: 4px solid var(--color-primary);
  padding-left: var(--space-4);
}
```

---

### 9.4 Opacity & Visibility

```css
/* utilities.css — Opacity */

.opacity-0   { opacity: 0; }
.opacity-25  { opacity: 0.25; }
.opacity-50  { opacity: 0.5; }
.opacity-75  { opacity: 0.75; }
.opacity-100 { opacity: 1; }

.invisible { visibility: hidden; }
.visible   { visibility: visible; }
.sr-only   {
  /* Visually hidden but accessible to screen readers */
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

---

### ✅ Chapter 9 Summary

- Consistent border-radius tokens create visual harmony across components
- Shadows add depth hierarchy — use larger shadows for elements higher in the z-stack
- The `.sr-only` pattern is essential for accessibility
- Colored shadows are a modern trend for interactive elements

---

<a name="chapter-10"></a>
## Chapter 10 — UI Components: Cards, Buttons, Badges & More

### 10.1 Button Component

A complete button system from scratch:

```css
/* components/buttons.css */

/* Base button */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  padding: 0.625rem 1.25rem;
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  font-weight: var(--weight-semibold);
  line-height: 1;
  border-radius: var(--radius-lg);
  border: 2px solid transparent;
  cursor: pointer;
  white-space: nowrap;
  transition: all var(--transition-base);
  text-decoration: none;
  user-select: none;
}

.btn:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 2px;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

/* Variants */
.btn-primary {
  background-color: var(--color-primary-500);
  color: white;
  border-color: var(--color-primary-500);
}
.btn-primary:hover {
  background-color: var(--color-primary-600);
  border-color: var(--color-primary-600);
  box-shadow: var(--shadow-primary);
  transform: translateY(-1px);
}
.btn-primary:active {
  transform: translateY(0);
  box-shadow: none;
}

.btn-secondary {
  background-color: transparent;
  color: var(--color-primary-500);
  border-color: var(--color-primary-500);
}
.btn-secondary:hover {
  background-color: var(--color-primary-50);
}

.btn-ghost {
  background-color: transparent;
  color: var(--color-text);
  border-color: transparent;
}
.btn-ghost:hover {
  background-color: var(--color-bg-muted);
}

.btn-danger {
  background-color: var(--color-danger);
  color: white;
  border-color: var(--color-danger);
}
.btn-danger:hover {
  background-color: #b91c1c;
  border-color: #b91c1c;
}

.btn-success {
  background-color: var(--color-success);
  color: white;
  border-color: var(--color-success);
}

/* Sizes */
.btn-sm {
  padding: 0.375rem 0.875rem;
  font-size: var(--text-xs);
  border-radius: var(--radius-md);
}

.btn-lg {
  padding: 0.875rem 1.75rem;
  font-size: var(--text-base);
  border-radius: var(--radius-xl);
}

.btn-xl {
  padding: 1.125rem 2rem;
  font-size: var(--text-lg);
  border-radius: var(--radius-xl);
}

/* Full width */
.btn-block {
  width: 100%;
}

/* Icon only */
.btn-icon {
  padding: 0.625rem;
  aspect-ratio: 1;
}

/* Loading state */
.btn-loading {
  pointer-events: none;
  opacity: 0.8;
}
.btn-loading::after {
  content: '';
  width: 1em;
  height: 1em;
  border: 2px solid currentColor;
  border-right-color: transparent;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

**HTML usage:**

```html
<!-- Primary buttons -->
<button class="btn btn-primary">Get Started</button>
<button class="btn btn-primary btn-lg">Large Button</button>
<button class="btn btn-primary btn-sm">Small Button</button>

<!-- Variants -->
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-ghost">Ghost</button>
<button class="btn btn-danger">Delete</button>
<button class="btn btn-success">Confirm</button>

<!-- States -->
<button class="btn btn-primary" disabled>Disabled</button>
<button class="btn btn-primary btn-loading">Loading</button>

<!-- Block button -->
<button class="btn btn-primary btn-block">Full Width</button>
```

---

### 10.2 Badge / Pill Component

```css
/* components/badges.css */

.badge {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  padding: 0.2rem 0.6rem;
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  border-radius: var(--radius-full);
  line-height: 1.5;
  white-space: nowrap;
}

.badge-primary {
  background-color: var(--color-primary-100);
  color: var(--color-primary-700);
}

.badge-success {
  background-color: var(--color-success-bg);
  color: var(--color-success);
}

.badge-danger {
  background-color: var(--color-danger-bg);
  color: var(--color-danger);
}

.badge-warning {
  background-color: var(--color-warning-bg);
  color: var(--color-warning);
}

.badge-info {
  background-color: var(--color-info-bg);
  color: var(--color-info);
}

.badge-neutral {
  background-color: var(--color-bg-muted);
  color: var(--color-text-muted);
}

/* Dot badge */
.badge-dot::before {
  content: '';
  display: inline-block;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background-color: currentColor;
}

/* Solid variant */
.badge-solid-primary {
  background-color: var(--color-primary-500);
  color: white;
}

/* Outline variant */
.badge-outline {
  background-color: transparent;
  border: 1px solid currentColor;
}
```

```html
<span class="badge badge-success badge-dot">Active</span>
<span class="badge badge-danger">Urgent</span>
<span class="badge badge-primary">New</span>
<span class="badge badge-warning">Pending</span>
<span class="badge badge-neutral">Draft</span>
```

---

### 10.3 Card Component

```css
/* components/cards.css */

.card {
  background-color: var(--color-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-xl);
  overflow: hidden;
  transition: box-shadow var(--transition-base), transform var(--transition-base);
}

/* Interactive card */
.card-hover:hover {
  box-shadow: var(--shadow-lg);
  transform: translateY(-2px);
}

/* Card sections */
.card-img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.card-body {
  padding: var(--space-6);
}

.card-header {
  padding: var(--space-4) var(--space-6);
  border-bottom: 1px solid var(--color-border);
  font-weight: var(--weight-semibold);
}

.card-footer {
  padding: var(--space-4) var(--space-6);
  border-top: 1px solid var(--color-border);
  background-color: var(--color-bg-subtle);
}

/* Card variants */
.card-flat {
  border: none;
  background-color: var(--color-bg-subtle);
}

.card-elevated {
  border: none;
  box-shadow: var(--shadow-md);
}

.card-primary {
  border-left: 4px solid var(--color-primary-500);
}

/* Horizontal card */
.card-horizontal {
  display: flex;
  flex-direction: row;
}

.card-horizontal .card-img {
  width: 140px;
  height: auto;
  flex-shrink: 0;
}

/* Stat card */
.stat-card {
  padding: var(--space-6);
  background-color: var(--color-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-xl);
}

.stat-card__label {
  font-size: var(--text-sm);
  color: var(--color-text-muted);
  font-weight: var(--weight-medium);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.stat-card__value {
  font-size: var(--text-4xl);
  font-weight: var(--weight-bold);
  color: var(--color-text);
  line-height: 1.2;
  margin-top: var(--space-2);
}

.stat-card__change {
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  margin-top: var(--space-1);
}

.stat-card__change--up   { color: var(--color-success); }
.stat-card__change--down { color: var(--color-danger); }
```

```html
<!-- Basic Card -->
<div class="card card-hover">
  <img class="card-img" src="hero.jpg" alt="Card image">
  <div class="card-body">
    <span class="badge badge-primary mb-3">Tutorial</span>
    <h3 class="text-xl font-bold mb-2">Card Title</h3>
    <p class="text-sm text-muted leading-relaxed mb-4">
      Card description that explains what this is about.
    </p>
    <div class="flex items-center justify-between">
      <span class="text-xs text-subtle">5 min read</span>
      <a href="#" class="btn btn-primary btn-sm">Read more</a>
    </div>
  </div>
</div>

<!-- Stat Card -->
<div class="stat-card">
  <div class="stat-card__label">Monthly Revenue</div>
  <div class="stat-card__value">$48,200</div>
  <div class="stat-card__change stat-card__change--up">↑ 12% from last month</div>
</div>
```

---

### 10.4 Alert / Notification Component

```css
/* components/alerts.css */

.alert {
  display: flex;
  align-items: flex-start;
  gap: var(--space-3);
  padding: var(--space-4) var(--space-5);
  border-radius: var(--radius-lg);
  border: 1px solid transparent;
  font-size: var(--text-sm);
  line-height: var(--leading-relaxed);
}

.alert-icon {
  font-size: var(--text-lg);
  flex-shrink: 0;
  margin-top: 0.05em;
}

.alert-content {
  flex: 1;
}

.alert-title {
  font-weight: var(--weight-semibold);
  margin-bottom: var(--space-1);
}

.alert-success {
  background-color: var(--color-success-bg);
  color: var(--color-success);
  border-color: var(--color-success);
}

.alert-danger {
  background-color: var(--color-danger-bg);
  color: var(--color-danger);
  border-color: var(--color-danger);
}

.alert-warning {
  background-color: var(--color-warning-bg);
  color: var(--color-warning);
  border-color: var(--color-warning);
}

.alert-info {
  background-color: var(--color-info-bg);
  color: var(--color-info);
  border-color: var(--color-info);
}
```

```html
<div class="alert alert-success">
  <span class="alert-icon">✓</span>
  <div class="alert-content">
    <div class="alert-title">Success!</div>
    Your changes have been saved successfully.
  </div>
</div>

<div class="alert alert-danger">
  <span class="alert-icon">✕</span>
  <div class="alert-content">
    <div class="alert-title">Error</div>
    Something went wrong. Please try again.
  </div>
</div>
```

---

### 10.5 Avatar Component

```css
/* components/avatar.css */

.avatar {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-full);
  overflow: hidden;
  background-color: var(--color-primary-100);
  color: var(--color-primary-600);
  font-weight: var(--weight-semibold);
  flex-shrink: 0;
}

.avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Sizes */
.avatar-xs { width: 24px; height: 24px; font-size: var(--text-xs); }
.avatar-sm { width: 32px; height: 32px; font-size: var(--text-sm); }
.avatar-md { width: 40px; height: 40px; font-size: var(--text-base); }
.avatar-lg { width: 48px; height: 48px; font-size: var(--text-lg); }
.avatar-xl { width: 64px; height: 64px; font-size: var(--text-xl); }

/* Avatar group */
.avatar-group {
  display: flex;
}
.avatar-group .avatar {
  border: 2px solid var(--color-bg);
  margin-left: -8px;
}
.avatar-group .avatar:first-child {
  margin-left: 0;
}
```

---

### 10.6 Divider, Spacer & Separator

```css
/* utilities.css — Dividers */

.divider {
  border: none;
  border-top: 1px solid var(--color-border);
  margin-block: var(--space-6);
}

.divider-text {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  color: var(--color-text-muted);
  font-size: var(--text-sm);
  margin-block: var(--space-6);
}
.divider-text::before,
.divider-text::after {
  content: '';
  flex: 1;
  border-top: 1px solid var(--color-border);
}

.spacer-sm  { height: var(--space-4); }
.spacer-md  { height: var(--space-8); }
.spacer-lg  { height: var(--space-16); }
.spacer-xl  { height: var(--space-24); }
```

```html
<hr class="divider">

<div class="divider-text">or continue with</div>
```

---

### ✅ Chapter 10 Summary

- Build components on top of your token system — no hardcoded values
- Every component needs: a base class, variant classes, size classes, and state classes
- Use BEM (`card__body`, `card--elevated`) for component internals, utilities for one-off adjustments
- Always add `:focus-visible` styles for keyboard accessibility

---

<a name="chapter-11"></a>
## Chapter 11 — Layout Systems: Grid & Flexbox in Practice

### 11.1 The Container System

```css
/* layout.css */

.container {
  width: 100%;
  margin-inline: auto;
  padding-inline: var(--space-4);
}

@media (min-width: 576px) {
  .container { max-width: 540px; }
}

@media (min-width: 768px) {
  .container { max-width: 720px; padding-inline: var(--space-6); }
}

@media (min-width: 1024px) {
  .container { max-width: 960px; }
}

@media (min-width: 1200px) {
  .container { max-width: 1140px; }
}

@media (min-width: 1400px) {
  .container { max-width: 1320px; }
}

/* Fluid container — always full width with side padding */
.container-fluid {
  width: 100%;
  padding-inline: var(--space-4);
}

/* Narrow container for reading content */
.container-narrow {
  max-width: 720px;
  margin-inline: auto;
  padding-inline: var(--space-4);
}
```

---

### 11.2 The Grid System

```css
/* layout.css — 12-column Grid */

.row {
  display: flex;
  flex-wrap: wrap;
  margin-inline: calc(var(--space-3) * -1);
}

[class^="col"] {
  padding-inline: var(--space-3);
  width: 100%; /* Mobile: full width by default */
}

/* Column widths */
.col-1  { width: 8.333%; }
.col-2  { width: 16.666%; }
.col-3  { width: 25%; }
.col-4  { width: 33.333%; }
.col-5  { width: 41.666%; }
.col-6  { width: 50%; }
.col-7  { width: 58.333%; }
.col-8  { width: 66.666%; }
.col-9  { width: 75%; }
.col-10 { width: 83.333%; }
.col-11 { width: 91.666%; }
.col-12 { width: 100%; }

/* Responsive columns — tablet (md: 768px+) */
@media (min-width: 768px) {
  .col-md-1  { width: 8.333%; }
  .col-md-2  { width: 16.666%; }
  .col-md-3  { width: 25%; }
  .col-md-4  { width: 33.333%; }
  .col-md-6  { width: 50%; }
  .col-md-8  { width: 66.666%; }
  .col-md-12 { width: 100%; }
}

/* Responsive columns — desktop (lg: 1024px+) */
@media (min-width: 1024px) {
  .col-lg-1  { width: 8.333%; }
  .col-lg-2  { width: 16.666%; }
  .col-lg-3  { width: 25%; }
  .col-lg-4  { width: 33.333%; }
  .col-lg-6  { width: 50%; }
  .col-lg-8  { width: 66.666%; }
  .col-lg-9  { width: 75%; }
  .col-lg-12 { width: 100%; }
}
```

**Usage:**

```html
<!-- 1 column mobile → 2 columns tablet → 3 columns desktop -->
<div class="container">
  <div class="row gap-4">
    <div class="col-12 col-md-6 col-lg-4">Column 1</div>
    <div class="col-12 col-md-6 col-lg-4">Column 2</div>
    <div class="col-12 col-md-12 col-lg-4">Column 3</div>
  </div>
</div>
```

---

### 11.3 CSS Grid Utilities

```css
/* layout.css — CSS Grid utilities */

.grid-cols-1 { grid-template-columns: repeat(1, 1fr); }
.grid-cols-2 { grid-template-columns: repeat(2, 1fr); }
.grid-cols-3 { grid-template-columns: repeat(3, 1fr); }
.grid-cols-4 { grid-template-columns: repeat(4, 1fr); }
.grid-cols-6 { grid-template-columns: repeat(6, 1fr); }
.grid-cols-12{ grid-template-columns: repeat(12, 1fr); }

/* Auto-fit — responsive without media queries */
.grid-auto-sm {
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}

.grid-auto-md {
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}

.grid-auto-lg {
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
}

/* Span utilities */
.col-span-2  { grid-column: span 2; }
.col-span-3  { grid-column: span 3; }
.col-span-full { grid-column: 1 / -1; }
.row-span-2  { grid-row: span 2; }
```

---

### 11.4 Common Page Layouts

#### Holy Grail Layout (Header + Sidebar + Content + Sidebar + Footer)

```css
.holy-grail {
  display: grid;
  grid-template-areas:
    "header"
    "main"
    "sidebar-left"
    "sidebar-right"
    "footer";
  min-height: 100dvh;
}

@media (min-width: 768px) {
  .holy-grail {
    grid-template-areas:
      "header      header       header"
      "sidebar-left main        sidebar-right"
      "footer      footer       footer";
    grid-template-columns: 220px 1fr 220px;
    grid-template-rows: auto 1fr auto;
  }
}

.holy-grail > header       { grid-area: header; }
.holy-grail > main         { grid-area: main; }
.holy-grail > .sidebar-left  { grid-area: sidebar-left; }
.holy-grail > .sidebar-right { grid-area: sidebar-right; }
.holy-grail > footer       { grid-area: footer; }
```

#### Dashboard Layout

```css
.dashboard {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: 64px 1fr;
  min-height: 100dvh;
}

.dashboard__topbar  { grid-column: 1 / -1; }
.dashboard__sidebar { grid-row: 2; }
.dashboard__content { grid-row: 2; padding: var(--space-8); }

@media (max-width: 768px) {
  .dashboard {
    grid-template-columns: 1fr;
  }
  .dashboard__sidebar {
    display: none; /* Or replace with mobile drawer */
  }
  .dashboard__content {
    grid-column: 1;
    padding: var(--space-4);
  }
}
```

#### Card Masonry-Style (auto-fit)

```html
<div class="grid grid-auto-md gap-6">
  <div class="card">...</div>
  <div class="card">...</div>
  <div class="card">...</div>
  <div class="card">...</div>
</div>
```

No media queries needed — it auto-wraps based on available space!

---

### ✅ Chapter 11 Summary

- The container system controls max-width and centers content with `margin: auto`
- A 12-column flexbox grid gives the most flexibility
- CSS Grid `auto-fit` + `minmax()` creates inherently responsive grids without media queries
- Named grid areas (`grid-template-areas`) make complex layouts readable and maintainable

---

<a name="chapter-12"></a>
## Chapter 12 — Responsive Navigation Patterns

### 12.1 The Responsive Navigation Problem

A full horizontal nav with 8 links is perfect on desktop. On mobile, it's a disaster. The solution is to **transform the navigation** at different breakpoints.

---

### 12.2 Pattern 1: Collapsible Hamburger Menu

```html
<nav class="navbar">
  <div class="container">
    <div class="navbar__brand">
      <a href="/">Brand</a>
    </div>

    <!-- Hamburger button — visible on mobile only -->
    <button class="hamburger" id="menu-toggle" aria-label="Toggle menu" aria-expanded="false">
      <span class="hamburger__line"></span>
      <span class="hamburger__line"></span>
      <span class="hamburger__line"></span>
    </button>

    <!-- Nav links — hidden on mobile, visible on desktop -->
    <div class="navbar__menu" id="nav-menu">
      <ul class="navbar__links">
        <li><a href="#" class="navbar__link">Home</a></li>
        <li><a href="#" class="navbar__link">About</a></li>
        <li><a href="#" class="navbar__link">Services</a></li>
        <li><a href="#" class="navbar__link">Blog</a></li>
        <li><a href="#" class="navbar__link">Contact</a></li>
      </ul>
      <a href="#" class="btn btn-primary btn-sm">Get Started</a>
    </div>
  </div>
</nav>
```

```css
/* components/nav.css */

.navbar {
  position: sticky;
  top: 0;
  z-index: 1000;
  background-color: var(--color-bg);
  border-bottom: 1px solid var(--color-border);
  padding-block: var(--space-4);
}

.navbar .container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--space-4);
}

.navbar__brand a {
  font-size: var(--text-xl);
  font-weight: var(--weight-bold);
  color: var(--color-text);
}

/* Hamburger button */
.hamburger {
  display: flex;
  flex-direction: column;
  gap: 5px;
  padding: var(--space-2);
  cursor: pointer;
  background: none;
  border: none;
}

.hamburger__line {
  display: block;
  width: 24px;
  height: 2px;
  background-color: var(--color-text);
  border-radius: 2px;
  transition: all var(--transition-base);
}

/* Animated X when active */
.hamburger.active .hamburger__line:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}
.hamburger.active .hamburger__line:nth-child(2) {
  opacity: 0;
}
.hamburger.active .hamburger__line:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

/* ============================
   MOBILE: Hidden menu
   ============================ */
.navbar__menu {
  display: none;
  flex-direction: column;
  gap: var(--space-4);
  width: 100%;
  padding-block: var(--space-4);
  border-top: 1px solid var(--color-border);
}

.navbar__menu.open {
  display: flex;
}

.navbar__links {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.navbar__link {
  display: block;
  padding: var(--space-2) var(--space-3);
  font-weight: var(--weight-medium);
  color: var(--color-text);
  border-radius: var(--radius-md);
  transition: background-color var(--transition-fast);
}
.navbar__link:hover,
.navbar__link.active {
  background-color: var(--color-bg-muted);
  color: var(--color-primary-500);
}

/* ============================
   DESKTOP: Horizontal menu
   ============================ */
@media (min-width: 768px) {
  .hamburger {
    display: none; /* Hide hamburger */
  }

  .navbar__menu {
    display: flex !important; /* Always visible */
    flex-direction: row;
    align-items: center;
    width: auto;
    padding-block: 0;
    border-top: none;
  }

  .navbar__links {
    flex-direction: row;
    gap: var(--space-1);
  }

  .navbar__link {
    padding: var(--space-2) var(--space-3);
  }
}
```

```javascript
// Toggle mobile menu
const toggle = document.getElementById('menu-toggle');
const menu = document.getElementById('nav-menu');

toggle.addEventListener('click', () => {
  const isOpen = menu.classList.toggle('open');
  toggle.classList.toggle('active', isOpen);
  toggle.setAttribute('aria-expanded', isOpen);
});

// Close menu when a link is clicked
document.querySelectorAll('.navbar__link').forEach(link => {
  link.addEventListener('click', () => {
    menu.classList.remove('open');
    toggle.classList.remove('active');
    toggle.setAttribute('aria-expanded', 'false');
  });
});
```

---

### 12.3 Pattern 2: Bottom Tab Navigation (Mobile App Style)

```css
.bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: var(--color-bg);
  border-top: 1px solid var(--color-border);
  display: flex;
  justify-content: space-around;
  padding-block: var(--space-2);
  z-index: 1000;
  padding-bottom: env(safe-area-inset-bottom); /* iOS notch */
}

.bottom-nav__item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  color: var(--color-text-muted);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius-lg);
  transition: color var(--transition-fast);
}

.bottom-nav__item.active {
  color: var(--color-primary-500);
}

.bottom-nav__icon {
  font-size: 1.25rem;
}

/* Hide on desktop */
@media (min-width: 768px) {
  .bottom-nav {
    display: none;
  }
}
```

---

### ✅ Chapter 12 Summary

- Always provide keyboard-accessible navigation (toggle with Enter/Space, close with Escape)
- The hamburger button needs `aria-expanded` and `aria-label` for accessibility
- Bottom navigation is a mobile-only pattern — hide it on desktop
- `position: sticky` for the navbar keeps it in view without fixing it to the page

---

<a name="chapter-13"></a>
## Chapter 13 — Forms, Inputs & Validation Styling

### 13.1 Base Form Styles

```css
/* components/forms.css */

/* Form group */
.form-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

/* Label */
.form-label {
  font-size: var(--text-sm);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
}

.form-label.required::after {
  content: ' *';
  color: var(--color-danger);
}

/* All input types */
.form-control {
  width: 100%;
  padding: 0.625rem 0.875rem;
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  color: var(--color-text);
  background-color: var(--color-bg);
  border: 1.5px solid var(--color-border);
  border-radius: var(--radius-lg);
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
  outline: none;
  -webkit-appearance: none; /* Remove iOS default styling */
}

.form-control::placeholder {
  color: var(--color-text-subtle);
}

.form-control:focus {
  border-color: var(--color-primary-500);
  box-shadow: 0 0 0 3px rgb(59 130 246 / 0.15);
}

/* Textarea */
textarea.form-control {
  min-height: 120px;
  resize: vertical;
}

/* Select */
select.form-control {
  background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 20 20'%3e%3cpath stroke='%236b7280' stroke-linecap='round' stroke-linejoin='round' stroke-width='1.5' d='M6 8l4 4 4-4'/%3e%3c/svg%3e");
  background-position: right 0.5rem center;
  background-repeat: no-repeat;
  background-size: 1.5em 1.5em;
  padding-right: 2.5rem;
  cursor: pointer;
}

/* Validation states */
.form-control.is-valid {
  border-color: var(--color-success);
}
.form-control.is-valid:focus {
  box-shadow: 0 0 0 3px rgb(22 163 74 / 0.15);
}

.form-control.is-invalid {
  border-color: var(--color-danger);
}
.form-control.is-invalid:focus {
  box-shadow: 0 0 0 3px rgb(220 38 38 / 0.15);
}

/* Hint / error text */
.form-hint {
  font-size: var(--text-xs);
  color: var(--color-text-muted);
}

.form-error {
  font-size: var(--text-xs);
  color: var(--color-danger);
  display: flex;
  align-items: center;
  gap: var(--space-1);
}

/* Input with icon */
.input-wrapper {
  position: relative;
}

.input-wrapper .form-control {
  padding-left: 2.5rem;
}

.input-icon {
  position: absolute;
  left: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  color: var(--color-text-muted);
  pointer-events: none;
}

/* Input group (button attached to input) */
.input-group {
  display: flex;
}

.input-group .form-control {
  border-radius: var(--radius-lg) 0 0 var(--radius-lg);
  border-right: none;
}

.input-group .btn {
  border-radius: 0 var(--radius-lg) var(--radius-lg) 0;
  flex-shrink: 0;
}

/* Checkbox and Radio */
.form-check {
  display: flex;
  align-items: flex-start;
  gap: var(--space-3);
  cursor: pointer;
}

.form-check input[type="checkbox"],
.form-check input[type="radio"] {
  width: 18px;
  height: 18px;
  accent-color: var(--color-primary-500);
  cursor: pointer;
  flex-shrink: 0;
  margin-top: 2px;
}

.form-check__label {
  font-size: var(--text-sm);
  color: var(--color-text);
}

/* Toggle Switch */
.toggle {
  position: relative;
  width: 44px;
  height: 24px;
}

.toggle input {
  opacity: 0;
  width: 0;
  height: 0;
}

.toggle__slider {
  position: absolute;
  inset: 0;
  background-color: var(--color-neutral-300);
  border-radius: var(--radius-full);
  cursor: pointer;
  transition: background-color var(--transition-base);
}

.toggle__slider::before {
  content: '';
  position: absolute;
  height: 18px;
  width: 18px;
  left: 3px;
  bottom: 3px;
  background-color: white;
  border-radius: 50%;
  transition: transform var(--transition-base);
}

.toggle input:checked + .toggle__slider {
  background-color: var(--color-primary-500);
}

.toggle input:checked + .toggle__slider::before {
  transform: translateX(20px);
}

.toggle input:focus-visible + .toggle__slider {
  outline: 3px solid var(--color-primary-500);
  outline-offset: 2px;
}

/* Range input */
input[type="range"] {
  -webkit-appearance: none;
  width: 100%;
  height: 6px;
  background: var(--color-border);
  border-radius: var(--radius-full);
  outline: none;
  accent-color: var(--color-primary-500);
}
```

**HTML Usage:**

```html
<!-- Complete form example -->
<form novalidate>
  <!-- Text input with icon -->
  <div class="form-group">
    <label class="form-label required" for="email">Email</label>
    <div class="input-wrapper">
      <span class="input-icon">✉</span>
      <input type="email" id="email" class="form-control" placeholder="you@example.com">
    </div>
    <span class="form-hint">We'll never share your email.</span>
  </div>

  <!-- Input group -->
  <div class="form-group">
    <label class="form-label">Newsletter</label>
    <div class="input-group">
      <input type="email" class="form-control" placeholder="your@email.com">
      <button class="btn btn-primary" type="button">Subscribe</button>
    </div>
  </div>

  <!-- Select -->
  <div class="form-group">
    <label class="form-label" for="country">Country</label>
    <select id="country" class="form-control">
      <option value="">Select a country</option>
      <option value="dz">Algeria</option>
      <option value="fr">France</option>
      <option value="us">United States</option>
    </select>
  </div>

  <!-- Checkbox -->
  <label class="form-check">
    <input type="checkbox">
    <span class="form-check__label">I agree to the terms and conditions</span>
  </label>

  <!-- Toggle -->
  <div class="flex items-center gap-3">
    <label class="toggle">
      <input type="checkbox">
      <span class="toggle__slider"></span>
    </label>
    <span class="text-sm font-medium">Enable notifications</span>
  </div>

  <!-- Validation states -->
  <div class="form-group">
    <label class="form-label" for="username">Username</label>
    <input type="text" id="username" class="form-control is-invalid" value="a">
    <span class="form-error">⚠ Username must be at least 3 characters</span>
  </div>

  <button type="submit" class="btn btn-primary btn-block mt-6">Submit</button>
</form>
```

---

### ✅ Chapter 13 Summary

- Use `outline: none` on inputs but replace it with `box-shadow` ring on `:focus` for accessibility
- `accent-color` is a simple way to color native checkboxes and radios
- Input groups (input + attached button) are a common newsletter pattern
- Always include validation feedback states (`is-valid`, `is-invalid`) and visible error messages
- Toggle switches are custom `<label>` + `<input type="checkbox">` combinations

---

<a name="chapter-14"></a>
## Chapter 14 — Bootstrap 5 Under the Hood

### 14.1 What Bootstrap 5 Actually Is

Bootstrap 5 is a **pre-built version of everything we just built** — plus JavaScript components. Understanding your own design system means you now understand Bootstrap.

| Our System | Bootstrap 5 Equivalent |
|---|---|
| `tokens.css` | Sass variables (`$primary`, `$spacer`) |
| `.container` | `.container`, `.container-fluid` |
| `.row` + `col-*` | `.row` + `.col-*` |
| `.btn`, `.btn-primary` | `.btn`, `.btn-primary` |
| `.card`, `.card-body` | `.card`, `.card-body` |
| `.badge` | `.badge` |
| `.alert` | `.alert` |
| `.form-control` | `.form-control` |
| Media queries | `xs sm md lg xl xxl` grid tiers |

---

### 14.2 Bootstrap's Grid vs. Our Grid

Bootstrap 5 grid in HTML:

```html
<!-- Bootstrap 5 -->
<div class="container">
  <div class="row g-4">
    <div class="col-12 col-md-6 col-lg-4">
      <div class="card h-100">
        <div class="card-body">
          <h5 class="card-title">Card Title</h5>
          <p class="card-text">Description.</p>
        </div>
        <div class="card-footer">
          <a href="#" class="btn btn-primary btn-sm">Learn More</a>
        </div>
      </div>
    </div>
    <!-- Repeat... -->
  </div>
</div>
```

**Our equivalent (same result, same concept):**

```html
<!-- Our system -->
<div class="container">
  <div class="row gap-4">
    <div class="col-12 col-md-6 col-lg-4">
      <div class="card">
        <div class="card-body">
          <h5 class="text-lg font-semibold">Card Title</h5>
          <p class="text-sm text-muted mt-2">Description.</p>
        </div>
        <div class="card-footer">
          <a href="#" class="btn btn-primary btn-sm">Learn More</a>
        </div>
      </div>
    </div>
  </div>
</div>
```

The concepts are identical.

---

### 14.3 Bootstrap Spacing Utilities Explained

Bootstrap uses `{property}{side}-{size}` naming with sizes 0–5:

| Bootstrap | Our equivalent | Value |
|---|---|---|
| `m-0` | `.m-0` | 0 |
| `m-1` | `.m-1` | 4px |
| `m-2` | `.m-2` | 8px |
| `m-3` | `.m-3` | 16px |
| `m-4` | `.m-4` | 24px |
| `m-5` | — | 48px |
| `mt-3` | `.mt-3` | margin-top: 16px |
| `px-4` | `.px-4` | padding-inline: 24px |

Bootstrap's `$spacer` = 1rem (16px), and sizes multiply by 0, 0.25, 0.5, 1, 1.5, 3.

---

### 14.4 Bootstrap's Responsive Utilities

Bootstrap adds breakpoint suffixes to utilities:

```html
<!-- Hidden on mobile, visible from md (768px) upward -->
<div class="d-none d-md-block">Desktop only</div>

<!-- Visible on mobile only -->
<div class="d-block d-md-none">Mobile only</div>

<!-- Text aligned differently at breakpoints -->
<p class="text-center text-md-start">Centers on mobile, left-aligned on desktop</p>
```

**How to replicate this in our system:**

```css
/* Responsive display utilities */
@media (min-width: 768px) {
  .md\:hidden  { display: none; }
  .md\:block   { display: block; }
  .md\:flex    { display: flex; }
  .md\:grid    { display: grid; }
}

@media (max-width: 767px) {
  .mobile-only { display: block; }
  .desktop-only { display: none; }
}

@media (min-width: 768px) {
  .mobile-only  { display: none; }
  .desktop-only { display: block; }
}
```

---

### 14.5 When to Use Bootstrap vs. Custom

| Situation | Recommendation |
|---|---|
| Rapid prototype / internal tool | Bootstrap 5 — fast to set up |
| Custom brand / unique design | Custom design system |
| Learning how CSS works | Build custom (like this book!) |
| Team project with designers | Custom design system in tokens |
| Open-source project, no designer | Bootstrap or Tailwind |

---

### ✅ Chapter 14 Summary

- Bootstrap 5 is a pre-built design system — the concepts are identical to what we built
- Understanding your own system means you can use Bootstrap (or Tailwind) without being lost
- Bootstrap's grid uses the same 12-column flexbox approach
- Responsive utility suffixes (`-md-`, `-lg-`) add breakpoint logic to any class

---

<a name="chapter-15"></a>
## Chapter 15 — Real-World Project: Putting It All Together

### 15.1 Project Brief

Build a **responsive landing page** for a fictional SaaS product using our complete design system. The page includes:

- Sticky navigation with hamburger menu
- Hero section with CTA buttons
- Features section (3-column grid)
- Stats bar
- Testimonials (card grid)
- CTA section with email input
- Footer

---

### 15.2 Complete HTML Structure

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FlowApp — Manage your workflow</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Syne:wght@700;800&display=swap" rel="stylesheet">

  <!-- Design system -->
  <link rel="stylesheet" href="css/tokens.css">
  <link rel="stylesheet" href="css/reset.css">
  <link rel="stylesheet" href="css/utilities.css">
  <link rel="stylesheet" href="css/layout.css">
  <link rel="stylesheet" href="css/components/buttons.css">
  <link rel="stylesheet" href="css/components/cards.css">
  <link rel="stylesheet" href="css/components/forms.css">
  <link rel="stylesheet" href="css/components/nav.css">
  <link rel="stylesheet" href="css/components/badges.css">
  <link rel="stylesheet" href="css/page.css">
</head>
<body>

  <!-- NAVIGATION -->
  <nav class="navbar">
    <div class="container">
      <a href="/" class="navbar__brand">FlowApp</a>

      <button class="hamburger" id="menu-toggle" aria-label="Open menu" aria-expanded="false">
        <span class="hamburger__line"></span>
        <span class="hamburger__line"></span>
        <span class="hamburger__line"></span>
      </button>

      <div class="navbar__menu" id="nav-menu">
        <ul class="navbar__links">
          <li><a href="#features" class="navbar__link">Features</a></li>
          <li><a href="#stats"    class="navbar__link">Stats</a></li>
          <li><a href="#reviews"  class="navbar__link">Reviews</a></li>
          <li><a href="#pricing"  class="navbar__link">Pricing</a></li>
        </ul>
        <div class="flex gap-2 items-center">
          <button id="theme-toggle" class="btn btn-ghost btn-sm">🌙</button>
          <a href="#" class="btn btn-secondary btn-sm">Log in</a>
          <a href="#" class="btn btn-primary btn-sm">Get started free</a>
        </div>
      </div>
    </div>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <div class="container">
      <div class="hero__content">
        <span class="badge badge-primary badge-dot mb-4">Now in beta — Free forever</span>
        <h1 class="hero__title">
          The smarter way to<br>
          <span class="text-primary">manage your workflow</span>
        </h1>
        <p class="hero__subtitle">
          FlowApp brings your tasks, team, and timeline into one beautiful workspace.
          No more scattered tools. Just clarity.
        </p>
        <div class="hero__actions">
          <a href="#" class="btn btn-primary btn-lg">Start for free — no card needed</a>
          <a href="#" class="btn btn-ghost btn-lg">▶ Watch demo</a>
        </div>
        <p class="hero__note">Trusted by 12,000+ teams worldwide</p>
      </div>
    </div>
  </section>

  <!-- STATS -->
  <section class="stats-section" id="stats">
    <div class="container">
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-card__label">Active users</div>
          <div class="stat-card__value">12,000+</div>
          <div class="stat-card__change stat-card__change--up">↑ 32% this quarter</div>
        </div>
        <div class="stat-card">
          <div class="stat-card__label">Tasks completed</div>
          <div class="stat-card__value">2.4M</div>
          <div class="stat-card__change stat-card__change--up">↑ 18% this month</div>
        </div>
        <div class="stat-card">
          <div class="stat-card__label">Uptime</div>
          <div class="stat-card__value">99.9%</div>
          <div class="stat-card__change stat-card__change--up">↑ Always on</div>
        </div>
        <div class="stat-card">
          <div class="stat-card__label">NPS Score</div>
          <div class="stat-card__value">72</div>
          <div class="stat-card__change stat-card__change--up">↑ Top 5% SaaS</div>
        </div>
      </div>
    </div>
  </section>

  <!-- FEATURES -->
  <section class="section" id="features">
    <div class="container">
      <div class="section-header">
        <span class="label text-primary">Features</span>
        <h2 class="section-title">Everything you need, nothing you don't</h2>
        <p class="section-subtitle">
          Powerful tools designed for focus, not overwhelm.
        </p>
      </div>

      <div class="grid grid-auto-md gap-6 mt-12">
        <div class="card card-hover p-6">
          <div class="feature-icon">📋</div>
          <h3 class="text-lg font-semibold mt-4 mb-2">Smart Task Board</h3>
          <p class="text-sm text-muted leading-relaxed">
            Drag, drop, and organize with intelligent sorting that learns your priorities.
          </p>
        </div>
        <div class="card card-hover p-6">
          <div class="feature-icon">📊</div>
          <h3 class="text-lg font-semibold mt-4 mb-2">Live Analytics</h3>
          <p class="text-sm text-muted leading-relaxed">
            Real-time dashboards that show team performance without the noise.
          </p>
        </div>
        <div class="card card-hover p-6">
          <div class="feature-icon">🔗</div>
          <h3 class="text-lg font-semibold mt-4 mb-2">100+ Integrations</h3>
          <p class="text-sm text-muted leading-relaxed">
            Connect Slack, GitHub, Google Drive, and everything else in minutes.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section class="section bg-surface" id="reviews">
    <div class="container">
      <div class="section-header">
        <span class="label text-primary">Testimonials</span>
        <h2 class="section-title">Loved by teams everywhere</h2>
      </div>

      <div class="grid grid-auto-md gap-6 mt-12">
        <div class="card p-6">
          <div class="flex items-center gap-3 mb-4">
            <div class="avatar avatar-md bg-primary text-white">JD</div>
            <div>
              <div class="font-semibold text-sm">Jane Doe</div>
              <div class="text-xs text-muted">Product Manager, Acme Corp</div>
            </div>
          </div>
          <p class="text-sm text-muted leading-relaxed">
            "FlowApp cut our weekly planning meeting from 2 hours to 20 minutes.
            I can't imagine going back."
          </p>
          <div class="mt-3 text-warning">★★★★★</div>
        </div>
        <div class="card p-6">
          <div class="flex items-center gap-3 mb-4">
            <div class="avatar avatar-md bg-success text-white">MK</div>
            <div>
              <div class="font-semibold text-sm">Mark Kim</div>
              <div class="text-xs text-muted">CTO, Startup Labs</div>
            </div>
          </div>
          <p class="text-sm text-muted leading-relaxed">
            "The integrations are incredible. It plays nice with every tool we already use."
          </p>
          <div class="mt-3 text-warning">★★★★★</div>
        </div>
        <div class="card p-6">
          <div class="flex items-center gap-3 mb-4">
            <div class="avatar avatar-md bg-warning text-white">SR</div>
            <div>
              <div class="font-semibold text-sm">Sara Ramos</div>
              <div class="text-xs text-muted">Design Lead, StudioX</div>
            </div>
          </div>
          <p class="text-sm text-muted leading-relaxed">
            "Finally, a tool that feels designed by people who actually use it. Clean and fast."
          </p>
          <div class="mt-3 text-warning">★★★★★</div>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA / EMAIL SECTION -->
  <section class="section cta-section">
    <div class="container">
      <div class="cta-card">
        <h2 class="text-3xl font-bold text-white mb-3">Ready to get organized?</h2>
        <p class="text-white opacity-75 mb-8 max-w-prose mx-auto">
          Join 12,000+ teams using FlowApp to ship faster and stress less.
        </p>
        <div class="cta-form">
          <div class="input-group">
            <input type="email" class="form-control" placeholder="Enter your email...">
            <button class="btn btn-primary">Get started free</button>
          </div>
          <p class="text-xs text-white opacity-60 mt-3">No credit card required. Cancel anytime.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container">
      <div class="footer-grid">
        <div>
          <div class="font-bold text-lg mb-3">FlowApp</div>
          <p class="text-sm text-muted max-w-prose">
            The workflow management platform for modern teams.
          </p>
        </div>
        <div>
          <div class="font-semibold mb-3 text-sm uppercase tracking-wide">Product</div>
          <ul class="footer-links">
            <li><a href="#">Features</a></li>
            <li><a href="#">Pricing</a></li>
            <li><a href="#">Changelog</a></li>
          </ul>
        </div>
        <div>
          <div class="font-semibold mb-3 text-sm uppercase tracking-wide">Company</div>
          <ul class="footer-links">
            <li><a href="#">About</a></li>
            <li><a href="#">Blog</a></li>
            <li><a href="#">Careers</a></li>
          </ul>
        </div>
        <div>
          <div class="font-semibold mb-3 text-sm uppercase tracking-wide">Legal</div>
          <ul class="footer-links">
            <li><a href="#">Privacy</a></li>
            <li><a href="#">Terms</a></li>
            <li><a href="#">Security</a></li>
          </ul>
        </div>
      </div>
      <hr class="divider mt-10">
      <div class="flex justify-between items-center flex-wrap gap-4 mt-6 pb-6">
        <p class="text-xs text-muted">© 2025 FlowApp. All rights reserved.</p>
        <div class="flex gap-4">
          <a href="#" class="text-sm text-muted">Twitter</a>
          <a href="#" class="text-sm text-muted">GitHub</a>
          <a href="#" class="text-sm text-muted">LinkedIn</a>
        </div>
      </div>
    </div>
  </footer>

  <script src="app.js"></script>
</body>
</html>
```

---

### 15.3 Page-Specific Styles

```css
/* page.css — Page-specific styles for the landing page */

/* ============================
   HERO
   ============================ */

.hero {
  padding-block: clamp(var(--space-16), 10vw, var(--space-32));
  text-align: center;
  background: linear-gradient(180deg, var(--color-primary-50) 0%, var(--color-bg) 100%);
}

.hero__title {
  font-family: 'Syne', var(--font-sans);
  font-size: clamp(var(--text-3xl), 6vw, 4rem);
  font-weight: 800;
  line-height: 1.1;
  margin-bottom: var(--space-6);
  color: var(--color-text);
}

.hero__subtitle {
  font-size: clamp(var(--text-base), 2vw, var(--text-lg));
  color: var(--color-text-muted);
  max-width: 52ch;
  margin-inline: auto;
  margin-bottom: var(--space-8);
}

.hero__actions {
  display: flex;
  gap: var(--space-3);
  justify-content: center;
  flex-wrap: wrap;
}

.hero__note {
  font-size: var(--text-sm);
  color: var(--color-text-subtle);
  margin-top: var(--space-6);
}

/* ============================
   STATS
   ============================ */

.stats-section {
  padding-block: var(--space-12);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-4);
}

@media (min-width: 768px) {
  .stats-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

/* ============================
   SECTIONS
   ============================ */

.section {
  padding-block: clamp(var(--space-12), 8vw, var(--space-24));
}

.section-header {
  text-align: center;
  max-width: 52ch;
  margin-inline: auto;
}

.section-title {
  font-size: clamp(var(--text-2xl), 4vw, var(--text-4xl));
  font-weight: var(--weight-bold);
  margin-block: var(--space-3);
  color: var(--color-text);
}

.section-subtitle {
  color: var(--color-text-muted);
  font-size: var(--text-lg);
}

/* ============================
   FEATURES
   ============================ */

.feature-icon {
  font-size: 2.5rem;
  width: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--color-primary-50);
  border-radius: var(--radius-xl);
}

/* ============================
   CTA
   ============================ */

.cta-section {
  padding-block: var(--space-16);
}

.cta-card {
  background: linear-gradient(135deg, var(--color-primary-600), var(--color-primary-800));
  border-radius: var(--radius-3xl);
  padding: clamp(var(--space-8), 5vw, var(--space-16));
  text-align: center;
}

.cta-form {
  max-width: 480px;
  margin-inline: auto;
}

/* ============================
   FOOTER
   ============================ */

.site-footer {
  background-color: var(--color-bg-subtle);
  border-top: 1px solid var(--color-border);
  padding-top: var(--space-12);
}

.footer-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-8);
}

@media (min-width: 768px) {
  .footer-grid {
    grid-template-columns: 2fr 1fr 1fr 1fr;
  }
}

.footer-links {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.footer-links a {
  font-size: var(--text-sm);
  color: var(--color-text-muted);
  transition: color var(--transition-fast);
}

.footer-links a:hover {
  color: var(--color-primary-500);
}
```

---

### ✅ Chapter 15 Summary

- A complete landing page uses every part of the design system we built
- Page-specific styles layer on top of the system without breaking it
- `clamp()` for font sizes and padding creates fluid responsiveness throughout
- The same token system supports dark mode, different themes, and future updates

---

<a name="global-recap"></a>
## 🎓 Global Learning Recap

### What You Can Now Do

After completing Mini-Book 3, you are equipped to:

#### Responsive Design
- ✅ Write mobile-first CSS using `min-width` media queries
- ✅ Use `clamp()` for fluid typography and spacing without breakpoints
- ✅ Apply the viewport meta tag correctly and understand why it's essential
- ✅ Use modern units: `rem`, `em`, `vw`, `vh`, `dvh`, `ch`
- ✅ Implement dark mode with `prefers-color-scheme` and `[data-theme]` toggling
- ✅ Respond to reduced motion, print, and orientation media queries

#### Design Systems
- ✅ Build a complete token system (colors, spacing, type, radius, shadows)
- ✅ Write a modern CSS reset from scratch
- ✅ Create a full typography system with Google Fonts and `@font-face`
- ✅ Build utility classes for spacing, typography, layout, and display
- ✅ Create reusable UI components: buttons, cards, badges, alerts, forms, nav

#### Layout
- ✅ Build a 12-column responsive grid system with Flexbox
- ✅ Use CSS Grid `auto-fit` + `minmax()` for inherently responsive card grids
- ✅ Implement complex page layouts with named grid areas
- ✅ Build responsive navigation with hamburger menus

#### Professional Patterns
- ✅ Understand how Bootstrap 5 works and relate it to custom CSS
- ✅ Write accessible forms with validation states, labels, and focus styles
- ✅ Build a complete multi-section landing page from scratch
- ✅ Organize CSS into a maintainable file structure

---

### The Design System You Built

```
📁 Your Design System
├── 🎨 Tokens        → 50+ colors, type scale, spacing scale, radii, shadows
├── 🔄 Reset         → Normalized browser defaults
├── 🔤 Typography    → Font imports, type scale, heading styles
├── 🛠️ Utilities     → 100+ utility classes (margin, padding, flex, display, etc.)
├── 📐 Layout        → Container, 12-column grid, CSS Grid utilities
└── 🧩 Components
    ├── Buttons       → 5 variants, 4 sizes, loading/disabled states
    ├── Cards         → Basic, elevated, flat, horizontal, stat
    ├── Badges        → 6 colors, dot, solid, outline variants
    ├── Alerts        → 4 semantic variants with icons
    ├── Forms         → Input, select, textarea, checkbox, toggle, range
    ├── Navigation    → Sticky navbar with responsive hamburger menu
    └── Avatars       → 5 sizes, image/initials, avatar group
```

---

### What's Next?

| Goal | Next Step |
|---|---|
| Add interactivity | **Mini-Book 4 — JavaScript Fundamentals** |
| Use a CSS framework | Try Tailwind CSS (same utility concept) |
| Scale with a team | Learn CSS Modules or Styled Components |
| Go further with design systems | Study Storybook, Figma Tokens |
| Build a full application | Combine with Mini-Books 1, 2, and 4 |

---

> **You didn't just learn responsive design. You built the foundations of a professional-grade design system from scratch — the same concepts used by teams at Airbnb, GitHub, Stripe, and Linear.**

---

*📙 Mini-Book 3 — Web Design Principles, CSS Media Queries & Design Systems*
*Part of the Complete Web Development Crash Course Series*
*Mini-Book 1: HTML Fundamentals | Mini-Book 2: CSS in Depth | Mini-Book 3: Responsive Design & Design Systems | Mini-Book 4: JavaScript Fundamentals*
