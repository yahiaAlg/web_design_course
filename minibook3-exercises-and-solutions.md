# 📙 Mini-Book 3 — Exercise Book with Full Solutions
### *CSS Media Queries, Responsive Design & Design Systems*

---

> **How to use this book:**
> Each exercise builds on the last. Try every exercise yourself first — even if you get it wrong. The hints give you a direction, the steps break it down, and the solution explains not just **what** to write but **why it works** that way.
>
> 🟢 **Easy** — Builds direct intuition  
> 🟡 **Medium** — Combines two concepts  
> 🔴 **Challenge** — Requires thinking through a real problem

---

## Table of Contents

- [Chapter 1 Exercises — Responsive Design Basics](#ch1)
- [Chapter 2 Exercises — Media Queries](#ch2)
- [Chapter 3 Exercises — Responsive Units & Fluid Typography](#ch3)
- [Chapter 4 Exercises — Breakpoints & Mobile-First](#ch4)
- [Chapter 5 Exercises — Fonts & Typography Systems](#ch5)
- [Chapter 6 Exercises — Design System Setup](#ch6)
- [Chapter 7 Exercises — Spacing & Utility Classes](#ch7)
- [Chapter 8 Exercises — Colors & Themes](#ch8)
- [Chapter 9 Exercises — Radius, Shadows & Borders](#ch9)
- [Chapter 10 Exercises — UI Components](#ch10)
- [Chapter 11 Exercises — Layout Systems](#ch11)
- [Chapter 12 Exercises — Navigation](#ch12)
- [Chapter 13 Exercises — Forms & Inputs](#ch13)
- [Chapter 14 Exercises — Bootstrap 5 Concepts](#ch14)
- [Chapter 15 Exercises — Full Page Project](#ch15)

---

<a name="ch1"></a>
## Chapter 1 — Responsive Design Basics

---

### 🟢 Exercise 1.1 — The Viewport Tag

**Goal:** Understand why the viewport tag matters by seeing the difference with and without it.

**Task:**
Create two HTML files. In the first, include the viewport meta tag. In the second, leave it out. Add a `<h1>` and a paragraph of text to both. Open both on a mobile device or use Chrome DevTools device emulator.

**Hints:**
- The viewport tag goes inside `<head>`
- The attribute is `name="viewport"` and the content is `"width=device-width, initial-scale=1.0"`
- Use Chrome DevTools: press F12 → click the phone/tablet icon to switch to device emulation

**Steps:**
1. Create `with-viewport.html`
2. Add the correct `<meta>` tag in `<head>`
3. Create `without-viewport.html` — identical but without the meta tag
4. Open both in DevTools with iPhone SE selected
5. Notice the difference in how text renders

---

#### ✅ Solution 1.1

**with-viewport.html:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <!-- This line is the key difference -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>With Viewport</title>
  <style>
    body { font-family: sans-serif; padding: 1rem; }
    h1 { font-size: 2rem; }
  </style>
</head>
<body>
  <h1>With Viewport Meta Tag</h1>
  <p>
    This text fills the screen width naturally. The browser knows the
    page should be as wide as the actual device screen.
  </p>
</body>
</html>
```

**without-viewport.html:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <!-- NO viewport tag here -->
  <title>Without Viewport</title>
  <style>
    body { font-family: sans-serif; padding: 1rem; }
    h1 { font-size: 2rem; }
  </style>
</head>
<body>
  <h1>Without Viewport Meta Tag</h1>
  <p>
    Without the tag, the browser pretends the screen is 980px wide
    and zooms out. Everything looks tiny and you have to pinch-zoom.
  </p>
</body>
</html>
```

**Why this works:**

Without the viewport tag, mobile browsers assume the page was designed for a ~980px desktop and scale the whole page down to fit the phone screen. The viewport tag says: *"No — treat 1 CSS pixel as 1 physical pixel on this device."* After that, your CSS measurements actually correspond to the device's real screen width.

`initial-scale=1.0` means "don't zoom in or out on load" — show the page at 100% scale.

---

### 🟢 Exercise 1.2 — The Three Pillars

**Goal:** See fluid grids, flexible images, and the concept of media queries in one simple page.

**Task:**
Create a page with:
- A `<div>` that is always 80% of its parent's width (fluid)
- An `<img>` that never overflows its container (flexible)
- A `<p>` that changes color based on screen width (media query preview)

**Hints:**
- `width: 80%` makes an element 80% of its parent
- `max-width: 100%` on images prevents overflow
- `@media (min-width: 768px) { p { color: blue; } }` is your first media query

---

#### ✅ Solution 1.2

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Three Pillars</title>
  <style>
    body {
      font-family: sans-serif;
      padding: 2rem;
      background: #f5f5f5;
    }

    /* PILLAR 1: Fluid grid — width in % not px */
    .fluid-box {
      width: 80%;          /* Always 80% of the page, not a fixed 800px */
      background: white;
      padding: 1rem;
      border: 2px solid #ccc;
      margin: 0 auto 2rem; /* Center it */
    }

    /* PILLAR 2: Flexible image — never wider than its box */
    img {
      max-width: 100%; /* The magic rule — image shrinks with its container */
      height: auto;    /* Keep the correct aspect ratio */
      display: block;
    }

    /* PILLAR 3: Media query preview */
    .responsive-text {
      color: tomato;       /* Mobile: red */
      font-size: 1rem;
    }

    @media (min-width: 768px) {
      .responsive-text {
        color: steelblue;  /* Tablet+: blue */
        font-size: 1.25rem;
      }
    }
  </style>
</head>
<body>
  <div class="fluid-box">
    <h2>Fluid Box — always 80% wide</h2>
    <img src="https://picsum.photos/800/400" alt="A sample landscape photo">
    <p class="responsive-text">
      I am red on mobile and blue on screens wider than 768px.
      Resize your browser to see me change!
    </p>
  </div>
</body>
</html>
```

**Why each part works:**

- `width: 80%` — percentage widths are relative to the parent. If the screen is 400px wide, the box is 320px. If the screen is 1200px wide, the box is 960px. It *flows* with the space available.
- `max-width: 100%` on `img` — the image has its own natural width (e.g., 800px). Without this, it would overflow a 400px-wide phone. `max-width: 100%` caps it at the container's width while `height: auto` keeps proportions correct.
- The `@media` rule is a conditional block. The browser reads it as: *"Only apply these styles when the screen is at least 768px wide."*

---

<a name="ch2"></a>
## Chapter 2 — CSS Media Queries

---

### 🟢 Exercise 2.1 — Your First Three Breakpoints

**Goal:** Write media queries that change the background color at three screen widths.

**Task:**
Make the `<body>` background:
- `#fff5f5` (light pink) on mobile (default)
- `#f0f9ff` (light blue) at 768px and wider
- `#f0fdf4` (light green) at 1200px and wider

Also show a `<p>` label that tells the user which breakpoint is active.

**Hints:**
- Start with the mobile style outside any media query
- Add `min-width` queries for the bigger screens
- You can use the `::before` pseudo-element, or just three `<p>` tags you show/hide

**Steps:**
1. Set the body background in regular CSS (no media query)
2. Write a `@media (min-width: 768px)` block and change the background
3. Write a `@media (min-width: 1200px)` block and change it again
4. Add visible labels so you can see which is active

---

#### ✅ Solution 2.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Three Breakpoints</title>
  <style>
    body {
      font-family: sans-serif;
      padding: 2rem;
      /* MOBILE DEFAULT — no media query needed */
      background-color: #fff5f5;
      transition: background-color 0.3s ease; /* Smooth visual feedback */
    }

    /* TABLET AND UP */
    @media (min-width: 768px) {
      body {
        background-color: #f0f9ff;
      }
    }

    /* DESKTOP AND UP */
    @media (min-width: 1200px) {
      body {
        background-color: #f0fdf4;
      }
    }

    /* Labels — show only the relevant one */
    .label-mobile,
    .label-tablet,
    .label-desktop {
      display: none; /* Hide all by default */
      font-size: 1.25rem;
      font-weight: bold;
      padding: 1rem;
      border-radius: 8px;
      border: 2px dashed currentColor;
    }

    /* Mobile: only show mobile label */
    .label-mobile {
      display: block;
      color: #e11d48;
    }

    @media (min-width: 768px) {
      .label-mobile  { display: none; }  /* Hide mobile label */
      .label-tablet  { display: block; color: #0284c7; } /* Show tablet */
    }

    @media (min-width: 1200px) {
      .label-tablet  { display: none; }  /* Hide tablet label */
      .label-desktop { display: block; color: #16a34a; } /* Show desktop */
    }
  </style>
</head>
<body>
  <p class="label-mobile">📱 Mobile view — screen is less than 768px</p>
  <p class="label-tablet">💻 Tablet view — screen is 768px to 1199px</p>
  <p class="label-desktop">🖥️ Desktop view — screen is 1200px or wider</p>
</body>
</html>
```

**Why this works:**

CSS reads top to bottom. When the screen is 500px wide, only the base styles apply (pink background, mobile label shown). When the screen grows to 900px, the `min-width: 768px` block activates — it *overrides* the background and hides the mobile label. When the screen reaches 1200px, the third block overrides everything again. This layering is the entire logic of mobile-first responsive design.

---

### 🟡 Exercise 2.2 — Dark Mode with prefers-color-scheme

**Goal:** Make a page that automatically switches to dark mode based on the user's OS setting.

**Task:**
Create a card with a title and text. It should look good in both light and dark modes automatically, with no JavaScript and no toggle button.

**Hints:**
- Define your colors as CSS variables in `:root`
- Override those variables inside `@media (prefers-color-scheme: dark)`
- Use the variables everywhere instead of hardcoded colors
- You can test dark mode in Chrome DevTools → Rendering tab → "Emulate CSS media feature"

---

#### ✅ Solution 2.2

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Auto Dark Mode</title>
  <style>
    /* Step 1: Define colors as variables — light mode is the default */
    :root {
      --bg:      #f9fafb;
      --surface: #ffffff;
      --text:    #111827;
      --muted:   #6b7280;
      --border:  #e5e7eb;
      --primary: #3b82f6;
    }

    /*
      Step 2: Override the SAME variables for dark mode.
      Because everything else uses the variables, colors
      automatically update — we only change values in ONE place.
    */
    @media (prefers-color-scheme: dark) {
      :root {
        --bg:      #111827;
        --surface: #1f2937;
        --text:    #f9fafb;
        --muted:   #9ca3af;
        --border:  #374151;
        --primary: #60a5fa;
      }
    }

    /* Step 3: Use variables everywhere — never a hardcoded color */
    body {
      background-color: var(--bg);
      color: var(--text);
      font-family: sans-serif;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 2rem;
    }

    .card {
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2rem;
      max-width: 400px;
      width: 100%;
    }

    .card h2 {
      color: var(--text);
      margin-bottom: 0.5rem;
    }

    .card p {
      color: var(--muted);
      line-height: 1.6;
    }

    .badge {
      display: inline-block;
      background-color: var(--primary);
      color: white;
      font-size: 0.75rem;
      padding: 0.2rem 0.6rem;
      border-radius: 999px;
      margin-bottom: 1rem;
    }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">Auto Dark Mode</span>
    <h2>Adaptive Card</h2>
    <p>
      This card reads your operating system's theme preference.
      Set your OS to dark mode and reload — no JavaScript needed.
    </p>
  </div>
</body>
</html>
```

**Why this works:**

The key insight is the separation between *what a color is used for* (variable name like `--surface`) and *what the actual color value is* (e.g., `#ffffff` or `#1f2937`). By only changing the variable values inside the dark mode media query, every element that uses those variables updates automatically. You are not rewriting component styles — you are just swapping the "palette."

---

### 🟡 Exercise 2.3 — Orientation & Print Queries

**Goal:** Write media queries that respond to phone orientation and produce a clean printed page.

**Task:**
Create a page with a nav bar, article content, and a sidebar. In landscape orientation, show the sidebar beside the content. In portrait, stack them. When printing, hide the nav and sidebar, and show only the article in black text.

---

#### ✅ Solution 2.3

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Orientation & Print</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: sans-serif; }

    nav {
      background: #1d4ed8;
      color: white;
      padding: 1rem;
      font-weight: bold;
    }

    .layout {
      display: flex;
      flex-direction: column; /* Portrait: stack vertically */
      min-height: calc(100vh - 50px);
    }

    article {
      padding: 1.5rem;
      flex: 1;
    }

    aside {
      background: #f3f4f6;
      padding: 1.5rem;
      border-top: 1px solid #e5e7eb;
    }

    /* Landscape orientation: put sidebar beside content */
    @media (orientation: landscape) {
      .layout {
        flex-direction: row; /* Side by side */
      }

      aside {
        width: 250px;
        flex-shrink: 0;
        border-top: none;
        border-left: 1px solid #e5e7eb;
      }
    }

    /* Print styles — only what matters */
    @media print {
      /* Hide navigation and sidebar */
      nav, aside {
        display: none;
      }

      /* Reset layout for print */
      .layout {
        display: block;
        min-height: auto;
      }

      /* Clean reading styles */
      body {
        font-size: 12pt;
        color: black;
        background: white;
      }

      article {
        padding: 0;
      }

      /* Show URLs after links — useful in print */
      a::after {
        content: " (" attr(href) ")";
        font-size: 10pt;
        color: #555;
      }
    }
  </style>
</head>
<body>
  <nav>My Website</nav>
  <div class="layout">
    <article>
      <h1>Article Title</h1>
      <p>
        This is the main content. On a phone held upright (portrait),
        the sidebar appears below. Rotate the phone sideways (landscape)
        and the sidebar moves to the right. When you print, only this
        article appears — nav and sidebar are hidden.
      </p>
      <p>
        Try printing this page (Ctrl+P or Cmd+P) and look at the print preview.
        Visit <a href="https://example.com">example.com</a> to see URLs in print.
      </p>
    </article>
    <aside>
      <h3>Sidebar</h3>
      <p>This sidebar appears beside the article in landscape orientation.</p>
    </aside>
  </div>
</body>
</html>
```

**Why this works:**

The layout defaults to `flex-direction: column` — portrait layout. The orientation query fires when the device is wider than it is tall, switching to `flex-direction: row`. Print styles form a completely separate layer — you think of print as its own "theme." The browser loads print styles only when rendering to a printer or PDF, so they don't affect the screen version.

---

<a name="ch3"></a>
## Chapter 3 — Responsive Units & Fluid Typography

---

### 🟢 Exercise 3.1 — px vs rem vs em

**Goal:** See the concrete difference between `px`, `rem`, and `em` in one controlled experiment.

**Task:**
Create three boxes. Each contains a heading and a paragraph. Style them with `px`, `rem`, and `em` respectively. Then change the browser's default font size to 20px in DevTools (or set `html { font-size: 20px }`) and observe which boxes respond.

**Hints:**
- `rem` is relative to the `<html>` element's font size
- `em` is relative to the *current element's* font size (or inherited one)
- `px` never changes — it's always exactly that many pixels

---

#### ✅ Solution 3.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>px vs rem vs em</title>
  <style>
    /*
      Default root font size is 16px.
      Change this to 20px to see rem and em respond,
      while px stays fixed.
    */
    html {
      font-size: 16px; /* Try changing this to 20px */
    }

    body {
      font-family: sans-serif;
      padding: 2rem;
      display: flex;
      flex-direction: column;
      gap: 2rem;
    }

    /* Box 1: Everything in px — rigid, never responds to root changes */
    .box-px {
      border: 2px solid tomato;
      padding: 16px;        /* Always 16px */
      border-radius: 8px;
    }
    .box-px h2 { font-size: 24px; }   /* Always 24px */
    .box-px p  { font-size: 14px; }   /* Always 14px */

    /* Box 2: Everything in rem — scales with root font size */
    .box-rem {
      border: 2px solid steelblue;
      padding: 1rem;        /* 1 × root = 16px (or 20px if root changes) */
      border-radius: 0.5rem;
    }
    .box-rem h2 { font-size: 1.5rem; }  /* 1.5 × root */
    .box-rem p  { font-size: 0.875rem; } /* 0.875 × root */

    /*
      Box 3: Padding and spacing in em — scales with the ELEMENT's font size.
      If h2 is 1.5rem and its padding is 0.5em, the padding is 0.5 × (1.5rem).
      em compounds from the current element's size, not the root.
    */
    .box-em {
      border: 2px solid seagreen;
      padding: 1em;         /* 1 × THIS element's font size */
      border-radius: 0.5em;
      font-size: 1rem;      /* Set a base here for children to inherit */
    }
    .box-em h2 {
      font-size: 1.5em;     /* 1.5 × parent (.box-em) = 1.5rem */
      padding-bottom: 0.5em; /* 0.5 × 1.5rem = 0.75rem */
    }
    .box-em p {
      font-size: 0.875em;   /* 0.875 × parent = 14px */
    }
  </style>
</head>
<body>
  <div class="box-px">
    <h2>Pixel Box</h2>
    <p>I use px. Change the root font size — I won't budge. I'm rigid.</p>
  </div>

  <div class="box-rem">
    <h2>REM Box</h2>
    <p>I use rem. Change html font-size and I scale proportionally.</p>
  </div>

  <div class="box-em">
    <h2>EM Box</h2>
    <p>I use em. My sizes compound from my parent's font size.</p>
  </div>
</body>
</html>
```

**Why this works:**

- `px` is absolute — it doesn't care about any font size setting. Users who set their browser to large text for accessibility get no benefit from px-based layouts.
- `rem` (root em) always looks at `html { font-size }`. If the user's browser is set to 20px base, 1rem = 20px everywhere. This respects user preferences.
- `em` compounds. If `.box-em` has `font-size: 1rem` and the `<h2>` inside has `font-size: 1.5em`, the h2 is 1.5 × 1rem = 24px. If you then give the h2 `padding: 0.5em`, that padding is 0.5 × 24px = 12px — not 0.5 × the root. This is what makes `em` powerful for component-level spacing.

---

### 🟡 Exercise 3.2 — Fluid Typography with clamp()

**Goal:** Create text that smoothly scales between mobile and desktop sizes without any media queries.

**Task:**
Style a hero heading and body paragraph using `clamp()` so that:
- The heading is never smaller than `1.5rem` and never larger than `3.5rem`
- The paragraph is never smaller than `1rem` and never larger than `1.25rem`
- Both scale smoothly as you resize the browser

Add a visible "current font size" label using JavaScript to watch the size change live.

**Hints:**
- `clamp(min, preferred, max)` — the preferred value is usually something like `5vw`
- The preferred value scales with the viewport width (`vw`)
- `getComputedStyle(el).fontSize` in JavaScript gives you the current computed size

---

#### ✅ Solution 3.2

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Fluid Typography</title>
  <style>
    body {
      font-family: sans-serif;
      padding: clamp(1rem, 5vw, 4rem); /* Even the padding is fluid! */
      max-width: 900px;
      margin: 0 auto;
    }

    /*
      clamp(minimum, preferred, maximum)

      For the heading:
      - On a 320px phone: 5vw = 16px — too small, so minimum 1.5rem (24px) kicks in
      - On a 768px tablet: 5vw = 38.4px — within range, so it uses 38.4px
      - On a 1400px desktop: 5vw = 70px — too big, so maximum 3.5rem (56px) kicks in
      - In between: completely smooth, no jump
    */
    h1 {
      font-size: clamp(1.5rem, 5vw, 3.5rem);
      line-height: 1.2;
      margin-bottom: 1rem;
    }

    p {
      font-size: clamp(1rem, 2.5vw, 1.25rem);
      line-height: 1.7;
      max-width: 65ch;
    }

    /* Live size display */
    .size-display {
      margin-top: 2rem;
      padding: 1rem;
      background: #f3f4f6;
      border-radius: 8px;
      font-size: 0.875rem;
      font-family: monospace;
      color: #374151;
    }
  </style>
</head>
<body>
  <h1 id="heading">Fluid Heading — Resize Me!</h1>
  <p id="paragraph">
    This paragraph also scales smoothly. Notice how both the heading
    and paragraph grow gradually as you widen the browser — no sudden
    jumps, no media queries needed.
  </p>

  <div class="size-display">
    <div>h1 computed size: <strong id="h1-size">—</strong></div>
    <div>p computed size: <strong id="p-size">—</strong></div>
    <div>Viewport width: <strong id="vw">—</strong>px</div>
  </div>

  <script>
    // Show the live computed size so you can watch it change
    function updateSizes() {
      const h1 = document.getElementById('heading');
      const p  = document.getElementById('paragraph');

      document.getElementById('h1-size').textContent =
        getComputedStyle(h1).fontSize;

      document.getElementById('p-size').textContent =
        getComputedStyle(p).fontSize;

      document.getElementById('vw').textContent =
        window.innerWidth;
    }

    updateSizes();
    window.addEventListener('resize', updateSizes);
  </script>
</body>
</html>
```

**Why this works:**

`clamp()` is like a smart version of setting `min-width` and `max-width` but for any CSS property. The middle value (`5vw`) is the "ideal" — it's what the browser *wants* to use. But `clamp` puts a floor and a ceiling on it. Below a certain viewport width, the font would become too small, so the minimum kicks in. Above a certain width, it would become too large, so the maximum kicks in. In between, it scales linearly — completely smooth, completely automatic.

---

### 🟡 Exercise 3.3 — The dvh Fix for Mobile

**Goal:** Fix the common "100vh breaks on mobile" problem.

**Task:**
Create a hero section that takes the full screen height. Test it using Chrome DevTools with a mobile device. Notice how `100vh` can be too tall (the address bar hides part of the content). Fix it with `100dvh`.

**Hints:**
- In Chrome DevTools, the device toolbar shows the "small viewport" (with browser chrome)
- `vh` measures from the absolute top to bottom, ignoring the browser UI
- `dvh` (dynamic viewport height) adjusts as the browser's UI shows/hides

---

#### ✅ Solution 3.3

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>dvh Fix</title>
  <style>
    * { box-sizing: border-box; margin: 0; }
    body { font-family: sans-serif; }

    /* The problem */
    .hero-broken {
      height: 100vh;  /* On mobile, this is taller than the visible area */
      background: #fee2e2;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 1rem;
      padding: 2rem;
      text-align: center;
    }

    /* The fix */
    .hero-fixed {
      /*
        dvh = dynamic viewport height.
        It equals the visible area AFTER accounting for the browser's
        address bar and bottom navigation. As the user scrolls and the
        browser chrome hides, dvh updates to fill the new space.

        Fallback for older browsers that don't support dvh:
      */
      height: 100vh;    /* Fallback for old browsers */
      height: 100dvh;   /* Modern fix — overrides the fallback */

      background: #dcfce7;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 1rem;
      padding: 2rem;
      text-align: center;
    }

    h2 { font-size: 1.5rem; }
    p  { color: #555; max-width: 40ch; }
  </style>
</head>
<body>
  <div class="hero-broken">
    <h2>Broken (100vh)</h2>
    <p>
      On mobile with a browser address bar, this section is slightly
      too tall. The bottom content gets hidden behind the device chrome.
    </p>
  </div>

  <div class="hero-fixed">
    <h2>Fixed (100dvh)</h2>
    <p>
      This section uses dvh. It precisely fills the visible viewport,
      accounting for the browser address bar and bottom nav.
    </p>
  </div>
</body>
</html>
```

**Why this works:**

When Safari on iPhone shows the address bar at the top and navigation at the bottom, the visible area is shorter than the full screen. `100vh` is calculated from the full screen height — so it overflows. `100dvh` dynamically updates to reflect the *currently visible* height. As the user scrolls down and the browser UI slides away, `dvh` expands to fill that extra space. This is the correct unit for any "full screen" section on modern sites.

---

<a name="ch4"></a>
## Chapter 4 — Breakpoints & Mobile-First Strategy

---

### 🟢 Exercise 4.1 — Rewrite Desktop-First as Mobile-First

**Goal:** Practice converting a desktop-first stylesheet to mobile-first.

**Task:**
You're given the desktop-first code below. Convert it to mobile-first using `min-width` queries instead of `max-width`.

**Given desktop-first code:**
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

@media (max-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
  }
}

@media (max-width: 768px) {
  .card-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
}
```

**Hints:**
- In mobile-first, the default (no query) is the smallest screen
- You add styles for bigger screens using `min-width`
- Start with 1 column and *build up* to 3 columns

---

#### ✅ Solution 4.1

```css
/*
  MOBILE-FIRST VERSION
  Start with the smallest layout — 1 column on mobile.
  No media query needed for the base.
*/

.card-grid {
  display: grid;
  grid-template-columns: 1fr;  /* 1 column — mobile */
  gap: 1rem;
}

/*
  At 768px (tablet), expand to 2 columns.
  We ADD to the layout, not subtract from it.
*/
@media (min-width: 768px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr); /* 2 columns */
    gap: 1.5rem;
  }
}

/*
  At 1024px (desktop), expand to 3 columns.
  Each query only overrides what needs to change.
*/
@media (min-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(3, 1fr); /* 3 columns */
    gap: 2rem;
  }
}
```

**Why this is better:**

In the desktop-first version, the browser loads the 3-column grid styles first, then overrides them with 2-column styles, then again with 1-column styles for small screens. That's extra work and extra code for mobile devices — which is where performance matters most.

In the mobile-first version, a phone-sized browser loads just the base styles (1 column, 1rem gap) and nothing else. The media queries for 768px and 1024px are *ignored* — they simply don't match. This means less CSS processed on the devices that need speed most.

---

### 🟡 Exercise 4.2 — Responsive Text and Layout Together

**Goal:** Build a "page hero" section that is stacked on mobile and side-by-side on desktop, with text that scales between them.

**Task:**
- On mobile: image on top, text below, centered
- On desktop (1024px+): image on the left (40% width), text on the right (60%), left-aligned
- Heading should be `1.5rem` on mobile and `2.5rem` on desktop

**Hints:**
- Use Flexbox with `flex-direction`
- Change `text-align` at the breakpoint
- Change the image `width` at the breakpoint

---

#### ✅ Solution 4.2

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive Hero</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: sans-serif; padding: 2rem; }

    /* MOBILE FIRST — stacked, centered */
    .hero {
      display: flex;
      flex-direction: column;   /* Stack: image on top, text below */
      align-items: center;
      gap: 1.5rem;
      text-align: center;       /* Center text on mobile */
    }

    .hero__image {
      width: 100%;              /* Full width on mobile */
      max-width: 400px;         /* Don't let it get too big */
      aspect-ratio: 16 / 9;
      object-fit: cover;
      border-radius: 12px;
    }

    .hero__text {
      width: 100%;
    }

    .hero__title {
      font-size: 1.5rem;        /* Small on mobile */
      line-height: 1.2;
      margin-bottom: 1rem;
    }

    .hero__description {
      color: #6b7280;
      line-height: 1.6;
      margin-bottom: 1.5rem;
    }

    .btn {
      display: inline-block;
      padding: 0.75rem 1.5rem;
      background: #3b82f6;
      color: white;
      border-radius: 8px;
      font-weight: 600;
      text-decoration: none;
    }

    /* DESKTOP — side by side */
    @media (min-width: 1024px) {
      .hero {
        flex-direction: row;    /* Side by side */
        align-items: center;
        text-align: left;       /* Left-align text */
        gap: 3rem;
      }

      .hero__image {
        width: 40%;             /* Take up 40% of the row */
        max-width: none;        /* Remove the mobile cap */
        flex-shrink: 0;         /* Don't let flexbox shrink the image */
      }

      .hero__text {
        width: 60%;             /* Take up 60% */
      }

      .hero__title {
        font-size: 2.5rem;      /* Larger on desktop */
      }
    }
  </style>
</head>
<body>
  <section class="hero">
    <img
      class="hero__image"
      src="https://picsum.photos/800/450"
      alt="Hero image"
    >
    <div class="hero__text">
      <h1 class="hero__title">Build something great today</h1>
      <p class="hero__description">
        A short, compelling description of what your product or service does.
        Keep it focused — one idea per sentence.
      </p>
      <a href="#" class="btn">Get started free</a>
    </div>
  </section>
</body>
</html>
```

**Why this works:**

The base styles define the mobile view — flex column, centered, small text. The desktop media query (`min-width: 1024px`) changes only what needs to change: the flex direction becomes row, text aligns left, font size grows, and widths are set. We're not rewriting the component — we're layering additions on top of a solid mobile base.

---

<a name="ch5"></a>
## Chapter 5 — Fonts & Typography Systems

---

### 🟢 Exercise 5.1 — Import and Pair Two Fonts

**Goal:** Load two Google Fonts and apply them correctly.

**Task:**
Import `Playfair Display` (for headings) and `Inter` (for body text) from Google Fonts. Create a small article layout using both, with different weights.

**Hints:**
- Go to fonts.google.com, select both fonts, choose the weights you need
- Copy the `<link>` tags into your `<head>`
- Apply them with `font-family` in CSS

---

#### ✅ Solution 5.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Font Pairing</title>

  <!--
    Google Fonts: Load both fonts in ONE link tag.
    This is more efficient than two separate requests.
    We request:
    - Inter at weights 400 (regular) and 600 (semibold)
    - Playfair Display at weight 700 (bold)

    display=swap means the browser shows fallback text immediately
    while the font loads, then swaps it in — no invisible text.
  -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&family=Playfair+Display:wght@700&display=swap"
    rel="stylesheet"
  >

  <style>
    /*
      Best practice: define the font family in a variable
      so you only have to change it in one place if you switch fonts later.
    */
    :root {
      --font-body:    'Inter', system-ui, sans-serif;
      --font-display: 'Playfair Display', Georgia, serif;
    }

    body {
      font-family: var(--font-body);  /* Inter for everything by default */
      font-size: 1rem;
      line-height: 1.6;
      color: #1f2937;
      padding: 2rem;
      max-width: 700px;
      margin: 0 auto;
    }

    /* Apply display font to headings */
    h1, h2, h3 {
      font-family: var(--font-display);
    }

    h1 {
      font-size: 2.5rem;
      font-weight: 700;
      line-height: 1.2;
      margin-bottom: 0.5rem;
    }

    h2 {
      font-size: 1.5rem;
      font-weight: 700;
      margin-top: 2rem;
      margin-bottom: 0.5rem;
    }

    .byline {
      font-size: 0.875rem;
      color: #6b7280;
      margin-bottom: 1.5rem;
    }

    p {
      margin-bottom: 1rem;
      max-width: 65ch; /* Optimal line length */
    }

    /* Demonstrate font weight difference */
    .highlight {
      font-family: var(--font-body);
      font-weight: 600; /* Semibold Inter */
    }
  </style>
</head>
<body>
  <article>
    <h1>The Art of Font Pairing</h1>
    <p class="byline">By Design Student · January 2025</p>

    <p>
      A <span class="highlight">serif heading font</span> paired with a
      clean sans-serif body font is one of the most timeless combinations
      in typography. The contrast creates visual hierarchy naturally.
    </p>

    <h2>Why This Pairing Works</h2>
    <p>
      Playfair Display has high contrast between thick and thin strokes —
      it commands attention. Inter is designed for screen readability at
      small sizes with generous spacing. Together, they guide the eye from
      headline to body copy effortlessly.
    </p>
  </article>
</body>
</html>
```

**Why this works:**

`rel="preconnect"` tells the browser to establish a connection to Google's servers early — before the browser has even read the `<link>` for the fonts. This saves 100–200ms on the first request. The `display=swap` parameter in the URL instructs Google to add `font-display: swap` to the font CSS — so your text is visible immediately in a fallback font while the custom font downloads. Without this, users could see invisible text (FOIT — flash of invisible text).

---

### 🟡 Exercise 5.2 — Build a Type Scale

**Goal:** Create a complete, consistent type scale using CSS variables.

**Task:**
Define CSS variables for 7 font sizes (xs through 3xl) and apply them to a page that demonstrates every size. Then check: does the visual hierarchy feel clear? Can you tell what's a heading vs. a label vs. body text just by size?

**Hints:**
- A type scale uses a consistent multiplier (e.g., 1.25×) between each step
- With a 16px base and 1.25× ratio: 16, 20, 25, 31.25, 39, 48.8...
- Round to clean values for readability

---

#### ✅ Solution 5.2

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Type Scale</title>
  <style>
    :root {
      /*
        Major Third scale: each step × 1.25
        Base = 16px (1rem)

        xs:   12px  = 0.75rem
        sm:   14px  = 0.875rem  (between xs and base — manual addition)
        base: 16px  = 1rem
        lg:   20px  = 1.25rem   (16 × 1.25)
        xl:   25px  = 1.5625rem (20 × 1.25, rounded to 1.563)
        2xl:  31px  = 1.953rem  (25 × 1.25)
        3xl:  39px  = 2.441rem  (31 × 1.25)
      */
      --text-xs:   0.75rem;
      --text-sm:   0.875rem;
      --text-base: 1rem;
      --text-lg:   1.25rem;
      --text-xl:   1.563rem;
      --text-2xl:  1.953rem;
      --text-3xl:  2.441rem;

      --font-body: 'Inter', system-ui, sans-serif;
    }

    body {
      font-family: var(--font-body);
      padding: 2rem;
      max-width: 600px;
      line-height: 1.5;
      color: #1f2937;
    }

    /* Apply the scale visually */
    .scale-demo { margin-bottom: 0.5rem; display: flex; align-items: baseline; gap: 1rem; }
    .scale-label {
      font-size: var(--text-xs);
      color: #9ca3af;
      width: 60px;
      flex-shrink: 0;
    }
  </style>
</head>
<body>
  <h1 style="font-size: var(--text-3xl); font-weight: 700; margin-bottom: 2rem;">
    Type Scale Demo
  </h1>

  <div class="scale-demo">
    <span class="scale-label">3xl</span>
    <span style="font-size: var(--text-3xl); font-weight: 700;">
      Page Hero Title
    </span>
  </div>
  <div class="scale-demo">
    <span class="scale-label">2xl</span>
    <span style="font-size: var(--text-2xl); font-weight: 700;">
      Section Heading
    </span>
  </div>
  <div class="scale-demo">
    <span class="scale-label">xl</span>
    <span style="font-size: var(--text-xl); font-weight: 600;">
      Sub-heading
    </span>
  </div>
  <div class="scale-demo">
    <span class="scale-label">lg</span>
    <span style="font-size: var(--text-lg); font-weight: 500;">
      Large Body / Lead Text
    </span>
  </div>
  <div class="scale-demo">
    <span class="scale-label">base</span>
    <span style="font-size: var(--text-base);">
      Regular body text — comfortable for reading paragraphs
    </span>
  </div>
  <div class="scale-demo">
    <span class="scale-label">sm</span>
    <span style="font-size: var(--text-sm); color: #4b5563;">
      Small text — captions, helper text, metadata
    </span>
  </div>
  <div class="scale-demo">
    <span class="scale-label">xs</span>
    <span style="font-size: var(--text-xs); color: #6b7280; text-transform: uppercase; letter-spacing: 0.05em; font-weight: 600;">
      LABEL — tags, badges, overlines
    </span>
  </div>
</body>
</html>
```

**Why this works:**

A type scale based on a consistent ratio creates **visual harmony** — every size feels like it belongs in the same family because they're mathematically related. When you see a heading vs. body vs. label, the brain instantly understands the hierarchy without having to read the content. This is the same system used by Tailwind CSS, Material Design, and most professional design systems. The key advantage of CSS variables is that changing `--text-base` from `1rem` to `1.125rem` would cascade through the entire scale automatically.

---

<a name="ch6"></a>
## Chapter 6 — Design System Setup

---

### 🟢 Exercise 6.1 — Write a CSS Reset from Memory

**Goal:** Understand what each reset rule does by writing it from scratch.

**Task:**
Without looking at the mini-book, try to write a minimal CSS reset that fixes these five common browser inconsistencies:
1. Elements don't include padding/border in their width
2. Images can overflow their containers
3. Form elements don't inherit the page font
4. Headings and paragraphs have default margins that differ between browsers
5. Links have a default blue color and underline

**Hints:**
- Problem 1: `box-sizing`
- Problem 2: `max-width` on media elements
- Problem 3: `font: inherit` on form elements
- Problem 4: set `margin: 0` on headings and paragraphs
- Problem 5: `color: inherit; text-decoration: none` on `a`

---

#### ✅ Solution 6.1

```css
/*
  MINIMAL CSS RESET — Understanding Each Rule

  Why we need this: browsers apply their own default "user agent stylesheet."
  These defaults differ between Chrome, Firefox, and Safari, causing
  inconsistencies. A reset normalizes them.
*/

/*
  Rule 1: box-sizing
  By default, browsers use box-sizing: content-box, which means:
    width: 200px + padding: 20px = actual rendered width of 240px (surprise!)
  With border-box:
    width: 200px WITH padding inside = still 200px total. Predictable.
*/
*, *::before, *::after {
  box-sizing: border-box;
}

/*
  Rule 2: Remove default margin and padding
  Browsers add margin to headings (h1-h6), paragraphs, and ul/ol.
  These differ slightly between browsers. Start from zero, add intentionally.
*/
*, *::before, *::after {
  margin: 0;
  padding: 0;
}

/*
  Rule 3: Flexible images
  Without this, a 1200px image inside a 400px card overflows.
  max-width: 100% caps the image at its container's width.
  height: auto keeps the correct aspect ratio.
  display: block removes the mysterious 4px gap under images
  (caused by images being inline elements with a text baseline).
*/
img, video, canvas, svg {
  display: block;
  max-width: 100%;
  height: auto;
}

/*
  Rule 4: Form elements inherit font
  By default, <button>, <input>, <select>, and <textarea> use the browser's
  own font (often a different one from your body text). `font: inherit`
  makes them match the page font.
*/
input, button, textarea, select {
  font: inherit;
}

/*
  Rule 5: Tame links
  Default browser links are blue and underlined. We reset this so we can
  style links intentionally. color: inherit makes them match surrounding text.
*/
a {
  color: inherit;
  text-decoration: none;
}

/*
  Rule 6: Long words don't break layouts
  Without this, a URL or long word can force the page to scroll horizontally.
*/
p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}

/*
  Rule 7: Consistent body baseline
  Ensures the body fills the full height and has a reasonable line-height.
*/
body {
  min-height: 100vh;
  line-height: 1.5;
}
```

**Why this works:**

A reset isn't about removing all styles — it's about removing *inconsistent* styles. Every rule targets a specific browser behavior that causes bugs in layouts. Notice that each rule fixes one distinct problem. After writing a reset from scratch, you understand exactly why each line is there, which means you can confidently modify or extend it for your project.

---

### 🟡 Exercise 6.2 — Design Token File

**Goal:** Create your own `tokens.css` file for a fictional coffee shop brand called "Roast."

**Task:**
The brand colors are: warm brown (`#7c5c45`), cream (`#f5ede0`), dark espresso (`#2c1a0e`). Create a token file with:
- A complete color palette (primary + neutral)
- 6 spacing steps
- 4 border radius steps
- 2 shadow levels
- Font families (pick from Google Fonts)

**Hints:**
- Build color shades by imagining lighter/darker versions of the main color
- For spacing: start at 4px (0.25rem) and double each step
- Name tokens by their role, not their value: `--color-primary` not `--color-brown`

---

#### ✅ Solution 6.2

```css
/* tokens.css — Roast Coffee Brand */

@import url('https://fonts.googleapis.com/css2?family=Fraunces:wght@700&family=DM+Sans:wght@400;500;600&display=swap');

:root {

  /* ==============================
     COLORS
     ============================== */

  /*
    Primary: Warm brown — used for buttons, links, accents.
    We create a range from light (50) to dark (900).
    Think of 50 as "almost white tinted with the color"
    and 900 as "almost black tinted with the color."
  */
  --color-primary-50:  #fdf6f0;  /* Cream tinted with brown */
  --color-primary-100: #f5ede0;  /* The brand cream */
  --color-primary-200: #e8d5c0;
  --color-primary-300: #d4b08a;
  --color-primary-400: #b58a60;
  --color-primary-500: #7c5c45;  /* Main brand brown */
  --color-primary-600: #6b4d38;
  --color-primary-700: #573d2d;
  --color-primary-800: #3e2b1e;
  --color-primary-900: #2c1a0e;  /* Espresso dark */

  /*
    Neutral: Warm grays (slightly brown-tinted to stay on-brand)
    Used for text, borders, backgrounds.
  */
  --color-neutral-50:  #faf9f7;
  --color-neutral-100: #f2f0ec;
  --color-neutral-200: #e4e0d8;
  --color-neutral-300: #cbc5b8;
  --color-neutral-400: #a09890;
  --color-neutral-500: #7a7268;
  --color-neutral-600: #5c5650;
  --color-neutral-700: #403c38;
  --color-neutral-800: #2a2724;
  --color-neutral-900: #1a1816;

  /*
    Semantic: Named by purpose, not color.
    These reference the palette above.
  */
  --color-text:         var(--color-neutral-900);
  --color-text-muted:   var(--color-neutral-500);
  --color-text-subtle:  var(--color-neutral-400);
  --color-text-inverse: #fffaf5;

  --color-bg:           #fffaf5;          /* Warm off-white — the "paper" */
  --color-bg-subtle:    var(--color-primary-100);
  --color-bg-muted:     var(--color-neutral-100);

  --color-border:       var(--color-neutral-200);
  --color-border-strong: var(--color-neutral-300);

  --color-primary:      var(--color-primary-500);
  --color-primary-hover: var(--color-primary-600);

  /* ==============================
     TYPOGRAPHY
     ============================== */

  /*
    Fraunces: an expressive display serif — great for coffee brand headings.
    DM Sans: modern, readable, pairs well with expressive serifs.
  */
  --font-display: 'Fraunces', Georgia, serif;
  --font-body:    'DM Sans', system-ui, sans-serif;

  --text-xs:   0.75rem;    /* 12px */
  --text-sm:   0.875rem;   /* 14px */
  --text-base: 1rem;       /* 16px */
  --text-lg:   1.25rem;    /* 20px */
  --text-xl:   1.563rem;   /* 25px */
  --text-2xl:  1.953rem;   /* 31px */
  --text-3xl:  2.441rem;   /* 39px */

  /* ==============================
     SPACING
     ============================== */

  /*
    Starting at 4px, each step doubles (4, 8, 16, 32, 64, 96).
    This creates a clear, harmonious rhythm.
  */
  --space-1: 0.25rem;   /*  4px */
  --space-2: 0.5rem;    /*  8px */
  --space-4: 1rem;      /* 16px */
  --space-8: 2rem;      /* 32px */
  --space-16: 4rem;     /* 64px */
  --space-24: 6rem;     /* 96px */

  /* ==============================
     BORDER RADIUS
     ============================== */

  /*
    A coffee brand is warm and organic — softer radii feel right.
    The scale goes from subtle (sm) to very rounded (full = pill).
  */
  --radius-sm:   0.25rem;   /* Barely rounded — for small tags */
  --radius-md:   0.5rem;    /* Standard — cards, inputs */
  --radius-lg:   1rem;      /* Friendly — buttons, larger cards */
  --radius-full: 9999px;    /* Pill — price tags, badges */

  /* ==============================
     SHADOWS
     ============================== */

  /*
    Two levels: subtle and prominent.
    Using rgba with 0.08 opacity keeps shadows warm and subtle —
    not harsh black shadows.
  */
  --shadow-sm: 0 1px 3px 0 rgba(44, 26, 14, 0.08),
               0 1px 2px -1px rgba(44, 26, 14, 0.06);

  --shadow-md: 0 4px 12px -2px rgba(44, 26, 14, 0.12),
               0 2px 6px -2px rgba(44, 26, 14, 0.08);

}
```

**Why this works:**

Notice that the brand's dark color (`#2c1a0e`, espresso) is used as the base for shadows instead of pure black. This is a subtle but important detail — it keeps shadows warm and on-brand rather than cold. The naming strategy separates the *palette* (numbered `--color-primary-500`) from *purpose* (semantic `--color-primary`). This separation means if you rebrand from brown to teal, you only update the palette numbers — all the component styles using semantic names stay unchanged.

---

<a name="ch7"></a>
## Chapter 7 — Spacing & Utility Classes

---

### 🟢 Exercise 7.1 — Build a Spacing Scale in Action

**Goal:** See your spacing scale working visually.

**Task:**
Create a column of boxes, each with a different margin-bottom from your spacing scale. Label each box with the space below it. This makes the scale tangible.

---

#### ✅ Solution 7.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spacing Scale</title>
  <style>
    :root {
      --space-1:  0.25rem;
      --space-2:  0.5rem;
      --space-3:  0.75rem;
      --space-4:  1rem;
      --space-6:  1.5rem;
      --space-8:  2rem;
      --space-12: 3rem;
      --space-16: 4rem;
    }

    body { font-family: monospace; padding: 2rem; background: #f9fafb; }

    .box {
      background: #3b82f6;
      color: white;
      padding: 0.75rem 1rem;
      border-radius: 6px;
      font-size: 0.8rem;
    }

    /* Each box shows the spacing below it visually */
    .gap-demo {
      display: flex;
      flex-direction: column;
    }

    .gap-item {
      position: relative;
    }

    /* The space visualizer — shows the gap between boxes */
    .gap-item::after {
      content: attr(data-label);
      display: block;
      height: var(--h);  /* Set by inline style */
      background: repeating-linear-gradient(
        45deg,
        #fef3c7,
        #fef3c7 4px,
        #fde68a 4px,
        #fde68a 8px
      );
      font-size: 0.7rem;
      color: #92400e;
      display: flex;
      align-items: center;
      padding-left: 0.5rem;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <h2 style="font-family: sans-serif; margin-bottom: 1.5rem;">Spacing Scale</h2>

  <div class="gap-demo">
    <div class="gap-item" data-label="--space-1 = 4px" style="--h: var(--space-1)">
      <div class="box">Box 1</div>
    </div>
    <div class="gap-item" data-label="--space-2 = 8px" style="--h: var(--space-2)">
      <div class="box">Box 2</div>
    </div>
    <div class="gap-item" data-label="--space-4 = 16px" style="--h: var(--space-4)">
      <div class="box">Box 3</div>
    </div>
    <div class="gap-item" data-label="--space-6 = 24px" style="--h: var(--space-6)">
      <div class="box">Box 4</div>
    </div>
    <div class="gap-item" data-label="--space-8 = 32px" style="--h: var(--space-8)">
      <div class="box">Box 5</div>
    </div>
    <div class="gap-item" data-label="--space-12 = 48px" style="--h: var(--space-12)">
      <div class="box">Box 6</div>
    </div>
    <div class="gap-item" data-label="--space-16 = 64px" style="--h: var(--space-16)">
      <div class="box">Box 7</div>
    </div>
    <div class="box">Final Box</div>
  </div>
</body>
</html>
```

**Why this works:**

Making the spacing scale *visible* is one of the most effective ways to internalize it. The striped yellow areas represent the space token — you can literally see the difference between `--space-1` (4px, barely a gap) and `--space-16` (64px, a generous section break). Once you've seen the scale visually, you develop an intuition for which token to reach for: tight UI elements get `--space-1` or `--space-2`, cards get `--space-4` or `--space-6` padding, sections get `--space-16` or more between them.

---

### 🟡 Exercise 7.2 — Build 10 Utility Classes and Use Them

**Goal:** Write your own utility classes and build a UI card using only them in HTML.

**Task:**
Write utility classes for:
- `mt-4`, `mb-2`, `p-4`, `p-6`
- `text-sm`, `text-lg`, `font-semibold`, `text-muted`
- `flex`, `items-center`, `justify-between`
- `rounded-lg`, `shadow`
- `bg-white`, `border`

Then build a notification card in HTML using only these classes.

---

#### ✅ Solution 7.2

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Utility Classes</title>
  <style>
    :root {
      --space-2: 0.5rem;
      --space-4: 1rem;
      --space-6: 1.5rem;
    }

    /* Spacing */
    .mt-4  { margin-top: var(--space-4); }
    .mb-2  { margin-bottom: var(--space-2); }
    .p-4   { padding: var(--space-4); }
    .p-6   { padding: var(--space-6); }

    /* Typography */
    .text-sm      { font-size: 0.875rem; }
    .text-lg      { font-size: 1.125rem; }
    .font-semibold { font-weight: 600; }
    .text-muted   { color: #6b7280; }

    /* Layout */
    .flex         { display: flex; }
    .items-center { align-items: center; }
    .justify-between { justify-content: space-between; }
    .gap-3        { gap: 0.75rem; }
    .flex-1       { flex: 1; }

    /* Visual */
    .rounded-lg   { border-radius: 0.5rem; }
    .shadow        { box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); }
    .bg-white      { background-color: #ffffff; }
    .border        { border: 1px solid #e5e7eb; }

    /* Page setup */
    body {
      font-family: sans-serif;
      background: #f3f4f6;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 2rem;
    }

    .max-w-sm { max-width: 400px; width: 100%; }
  </style>
</head>
<body>
  <!--
    The card is built entirely from utility classes.
    No custom CSS needed for the card itself.
    This is how Tailwind CSS works.
  -->
  <div class="max-w-sm">
    <!-- Notification item 1 -->
    <div class="bg-white border rounded-lg shadow p-4 flex items-center gap-3">
      <div style="font-size: 1.5rem; flex-shrink: 0;">🔔</div>
      <div class="flex-1">
        <p class="font-semibold text-sm mb-2">New comment on your post</p>
        <p class="text-sm text-muted">Alex replied to your article about CSS.</p>
      </div>
      <span class="text-sm text-muted">2m</span>
    </div>

    <!-- Notification item 2 -->
    <div class="bg-white border rounded-lg shadow p-4 flex items-center gap-3 mt-4">
      <div style="font-size: 1.5rem; flex-shrink: 0;">❤️</div>
      <div class="flex-1">
        <p class="font-semibold text-sm mb-2">Maria liked your photo</p>
        <p class="text-sm text-muted">Your recent upload got a like.</p>
      </div>
      <span class="text-sm text-muted">5m</span>
    </div>

    <!-- Header above notifications -->
    <div class="flex items-center justify-between p-4 mt-4">
      <span class="text-lg font-semibold">Notifications</span>
      <button style="background:none; border:none; cursor:pointer;"
              class="text-sm text-muted">Mark all read</button>
    </div>
  </div>
</body>
</html>
```

**Why this works:**

Each utility class does exactly one thing. When you compose them in HTML, you're building UI by combining small, predictable pieces. This is the core philosophy of utility-first CSS: instead of writing `.notification-card { ... }` with 15 properties inside, you write the properties as separate classes and assemble them directly in the HTML. The benefit is that every class is reusable, composable, and you never have to name components that aren't really components — just a div with some padding and a shadow.

---

<a name="ch8"></a>
## Chapter 8 — Colors & Themes

---

### 🟡 Exercise 8.1 — Build a Manual Dark Mode Toggle

**Goal:** Create a page with a button that toggles between light and dark mode by changing the `data-theme` attribute.

**Task:**
- Define light and dark color variables using `[data-theme]` selectors
- Build a simple card page
- Add a toggle button that switches themes
- Persist the preference to `localStorage` so it survives a page refresh

---

#### ✅ Solution 8.1

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dark Mode Toggle</title>
  <style>
    /* Light theme — default */
    [data-theme="light"] {
      --bg:       #f9fafb;
      --surface:  #ffffff;
      --text:     #111827;
      --muted:    #6b7280;
      --border:   #e5e7eb;
      --primary:  #3b82f6;
      --toggle-bg: #e5e7eb;
    }

    /* Dark theme */
    [data-theme="dark"] {
      --bg:       #111827;
      --surface:  #1f2937;
      --text:     #f9fafb;
      --muted:    #9ca3af;
      --border:   #374151;
      --primary:  #60a5fa;
      --toggle-bg: #4b5563;
    }

    /* All elements use variables */
    body {
      background-color: var(--bg);
      color: var(--text);
      font-family: sans-serif;
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 1.5rem;
      padding: 2rem;
      transition: background-color 0.3s ease, color 0.3s ease;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2rem;
      max-width: 380px;
      width: 100%;
      transition: background-color 0.3s ease, border-color 0.3s ease;
    }

    .card h2 { font-size: 1.25rem; margin-bottom: 0.5rem; }
    .card p  { color: var(--muted); font-size: 0.875rem; line-height: 1.6; }

    /* Toggle button */
    .theme-toggle {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      padding: 0.5rem 1rem;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.875rem;
      color: var(--text);
      transition: all 0.2s ease;
    }

    .theme-toggle:hover {
      background: var(--toggle-bg);
    }

    .toggle-icon { font-size: 1.1rem; }
  </style>
</head>
<body>

  <button class="theme-toggle" id="toggle">
    <span class="toggle-icon" id="toggle-icon">🌙</span>
    <span id="toggle-label">Switch to Dark Mode</span>
  </button>

  <div class="card">
    <h2>Adaptive Theme Card</h2>
    <p>
      This card reads the theme from the <code>data-theme</code> attribute
      on the <code>&lt;html&gt;</code> element. Click the button above to toggle.
      Your preference is saved to localStorage.
    </p>
  </div>

  <script>
    const html   = document.documentElement; // The <html> element
    const toggle = document.getElementById('toggle');
    const icon   = document.getElementById('toggle-icon');
    const label  = document.getElementById('toggle-label');

    // On load: restore saved preference
    // localStorage is like a tiny database in the browser
    const saved = localStorage.getItem('theme') || 'light';
    setTheme(saved);

    toggle.addEventListener('click', () => {
      const current = html.getAttribute('data-theme');
      const next    = current === 'dark' ? 'light' : 'dark';
      setTheme(next);
      localStorage.setItem('theme', next); // Save for next visit
    });

    function setTheme(theme) {
      html.setAttribute('data-theme', theme);
      if (theme === 'dark') {
        icon.textContent  = '☀️';
        label.textContent = 'Switch to Light Mode';
      } else {
        icon.textContent  = '🌙';
        label.textContent = 'Switch to Dark Mode';
      }
    }
  </script>
</body>
</html>
```

**Why this works:**

By putting the theme variables on `[data-theme="dark"]` instead of in a media query, we give the user *explicit control* — they can choose regardless of their OS setting. The JavaScript simply flips the `data-theme` attribute on the root `<html>` element, and CSS does the rest automatically because all components use variables. `localStorage.setItem()` stores a string in the browser's local storage — it persists across page refreshes but not across different browsers or devices.

---

<a name="ch9"></a>
## Chapter 9 — Radius, Shadows & Borders

---

### 🟢 Exercise 9.1 — Shadow Depth Hierarchy

**Goal:** Build a "stacking" visual that demonstrates how shadows create depth.

**Task:**
Create 4 cards side by side. Apply no shadow, small shadow, medium shadow, and large shadow to each. Label them. Notice how the shadow makes cards appear to "float" higher.

---

#### ✅ Solution 9.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shadow Depth</title>
  <style>
    :root {
      --shadow-none: none;
      --shadow-sm:  0 1px 2px 0 rgba(0,0,0,0.05);
      --shadow-md:  0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -2px rgba(0,0,0,0.1);
      --shadow-lg:  0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.1);
      --shadow-xl:  0 20px 25px -5px rgba(0,0,0,0.15), 0 8px 10px -6px rgba(0,0,0,0.1);
    }

    body {
      font-family: sans-serif;
      background: #e5e7eb;
      min-height: 100dvh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 4rem 2rem;
    }

    .shadow-demo {
      display: flex;
      flex-wrap: wrap;
      gap: 2rem;
      justify-content: center;
    }

    .card {
      width: 160px;
      height: 140px;
      background: white;
      border-radius: 12px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      /* Smooth transition when hovering */
      transition: box-shadow 0.2s ease, transform 0.2s ease;
    }

    .card:hover {
      transform: translateY(-4px);
    }

    .card-label {
      font-size: 0.75rem;
      color: #6b7280;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    .card-name {
      font-weight: 700;
      font-size: 0.875rem;
    }

    /* Shadow levels */
    .shadow-none { box-shadow: var(--shadow-none); border: 1px solid #e5e7eb; }
    .shadow-sm   { box-shadow: var(--shadow-sm); }
    .shadow-md   { box-shadow: var(--shadow-md); }
    .shadow-lg   { box-shadow: var(--shadow-lg); }
    .shadow-xl   { box-shadow: var(--shadow-xl); }
  </style>
</head>
<body>
  <div class="shadow-demo">
    <div class="card shadow-none">
      <div class="card-label">Flat</div>
      <div class="card-name">No shadow</div>
    </div>
    <div class="card shadow-sm">
      <div class="card-label">sm</div>
      <div class="card-name">Subtle lift</div>
    </div>
    <div class="card shadow-md">
      <div class="card-label">md</div>
      <div class="card-name">Card level</div>
    </div>
    <div class="card shadow-lg">
      <div class="card-label">lg</div>
      <div class="card-name">Modal level</div>
    </div>
    <div class="card shadow-xl">
      <div class="card-label">xl</div>
      <div class="card-name">Dropdown level</div>
    </div>
  </div>
</body>
</html>
```

**Why this works:**

Shadows communicate **elevation** — how "high above the page" an element appears to float. Flat UI (no shadow) feels like content is part of the page surface. `shadow-sm` gives the slightest lift — ideal for default cards. `shadow-md` is the typical interactive card shadow. `shadow-lg` and `shadow-xl` are for overlays, modals, and dropdowns — elements that sit *above* the page content. Using shadows consistently creates a spatial logic that users intuitively understand, even without reading any text.

---

<a name="ch10"></a>
## Chapter 10 — UI Components

---

### 🟡 Exercise 10.1 — Build a Complete Button System

**Goal:** Create all 5 button variants at 3 sizes with hover and disabled states.

**Task:**
Using only CSS from your design system, build:
- Variants: primary, secondary, ghost, danger, success
- Sizes: sm, md (default), lg
- States: normal, hover, disabled

Display them in a grid so you can see the full system at a glance.

---

#### ✅ Solution 10.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Button System</title>
  <style>
    :root {
      --primary:     #3b82f6;
      --primary-h:   #2563eb;
      --success:     #16a34a;
      --success-h:   #15803d;
      --danger:      #dc2626;
      --danger-h:    #b91c1c;
      --font:        system-ui, sans-serif;
      --radius-md:   0.5rem;
      --radius-lg:   0.75rem;
    }

    body {
      font-family: var(--font);
      padding: 2rem;
      background: #f9fafb;
    }

    h2 { font-size: 1.1rem; color: #374151; margin: 1.5rem 0 0.75rem; }

    /* ==========================
       BASE BUTTON
       ========================== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      font-family: var(--font);
      font-weight: 600;
      border-radius: var(--radius-md);
      border: 2px solid transparent;
      cursor: pointer;
      transition: all 0.15s ease;
      white-space: nowrap;
      text-decoration: none;
      line-height: 1;
      /* Default/medium size */
      font-size: 0.875rem;
      padding: 0.625rem 1.25rem;
    }

    /* Keyboard focus — critical for accessibility */
    .btn:focus-visible {
      outline: 3px solid var(--primary);
      outline-offset: 3px;
    }

    /* Disabled — works on both <button disabled> and .btn[disabled] */
    .btn:disabled,
    .btn[aria-disabled="true"] {
      opacity: 0.45;
      cursor: not-allowed;
      pointer-events: none;
    }

    /* ==========================
       VARIANTS
       ========================== */
    .btn-primary {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
    }
    .btn-primary:hover {
      background: var(--primary-h);
      border-color: var(--primary-h);
      transform: translateY(-1px);
      box-shadow: 0 4px 12px rgba(59,130,246,0.4);
    }
    .btn-primary:active { transform: translateY(0); box-shadow: none; }

    .btn-secondary {
      background: transparent;
      color: var(--primary);
      border-color: var(--primary);
    }
    .btn-secondary:hover {
      background: #eff6ff;
      transform: translateY(-1px);
    }

    .btn-ghost {
      background: transparent;
      color: #374151;
      border-color: transparent;
    }
    .btn-ghost:hover { background: #f3f4f6; }

    .btn-danger {
      background: var(--danger);
      color: white;
      border-color: var(--danger);
    }
    .btn-danger:hover {
      background: var(--danger-h);
      border-color: var(--danger-h);
      transform: translateY(-1px);
    }

    .btn-success {
      background: var(--success);
      color: white;
      border-color: var(--success);
    }
    .btn-success:hover {
      background: var(--success-h);
      border-color: var(--success-h);
      transform: translateY(-1px);
    }

    /* ==========================
       SIZES
       ========================== */
    .btn-sm {
      font-size: 0.75rem;
      padding: 0.375rem 0.75rem;
      border-radius: 0.375rem;
    }

    .btn-lg {
      font-size: 1rem;
      padding: 0.875rem 1.75rem;
      border-radius: var(--radius-lg);
    }

    /* ==========================
       DEMO LAYOUT
       ========================== */
    .btn-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.75rem;
      margin-bottom: 0.5rem;
    }
  </style>
</head>
<body>
  <h1 style="font-size: 1.5rem; margin-bottom: 0.5rem;">Button System</h1>
  <p style="color: #6b7280; font-size: 0.875rem; margin-bottom: 2rem;">
    5 variants × 3 sizes + disabled states
  </p>

  <h2>Variants (Medium size)</h2>
  <div class="btn-row">
    <button class="btn btn-primary">Primary</button>
    <button class="btn btn-secondary">Secondary</button>
    <button class="btn btn-ghost">Ghost</button>
    <button class="btn btn-danger">Danger</button>
    <button class="btn btn-success">Success</button>
  </div>

  <h2>Sizes (Primary variant)</h2>
  <div class="btn-row">
    <button class="btn btn-primary btn-sm">Small</button>
    <button class="btn btn-primary">Medium (default)</button>
    <button class="btn btn-primary btn-lg">Large</button>
  </div>

  <h2>Disabled States</h2>
  <div class="btn-row">
    <button class="btn btn-primary" disabled>Primary</button>
    <button class="btn btn-secondary" disabled>Secondary</button>
    <button class="btn btn-ghost" disabled>Ghost</button>
    <button class="btn btn-danger" disabled>Danger</button>
  </div>

  <h2>With Icons</h2>
  <div class="btn-row">
    <button class="btn btn-primary">⬆ Upload</button>
    <button class="btn btn-secondary">🔗 Share</button>
    <button class="btn btn-danger">🗑 Delete</button>
    <button class="btn btn-success">✓ Confirm</button>
  </div>
</body>
</html>
```

**Why this works:**

The key is the layered structure: **base → variant → size → state**. The base class (`.btn`) handles everything that's common: layout, cursor, transition, focus ring. Variants only handle what differs: background color and border. Sizes only override what's size-related: padding and font-size. States only override what's state-related: opacity and pointer-events. This layering means you never repeat yourself — changing the transition on `.btn` updates every button variant and size automatically.

---

<a name="ch11"></a>
## Chapter 11 — Layout Systems

---

### 🟡 Exercise 11.1 — The auto-fit Grid

**Goal:** Build a card grid that needs zero media queries and adapts to any screen size.

**Task:**
Build a grid of 6 cards using `repeat(auto-fit, minmax(280px, 1fr))`. Resize the browser from 320px to 1400px and watch the grid adapt automatically: 1 column on phones, 2 on tablets, 3 on small desktops, potentially 4+ on wide screens.

Add a range input that changes the `minmax` value live with JavaScript.

---

#### ✅ Solution 11.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>auto-fit Grid</title>
  <style>
    body {
      font-family: sans-serif;
      padding: 2rem;
      background: #f3f4f6;
    }

    .controls {
      background: white;
      padding: 1rem 1.5rem;
      border-radius: 10px;
      margin-bottom: 2rem;
      display: flex;
      align-items: center;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .controls label { font-weight: 600; font-size: 0.875rem; }
    .controls input  { flex: 1; min-width: 150px; }
    #min-value { font-family: monospace; font-size: 0.875rem; color: #3b82f6; }

    /*
      This is the magic line.
      auto-fit: create as many columns as will fit
      minmax(280px, 1fr): each column is at least 280px, at most equal share
      Result: no media queries needed at all!
    */
    .auto-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background: white;
      border-radius: 12px;
      padding: 1.5rem;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
    }

    .card-num {
      font-size: 2rem;
      font-weight: 700;
      color: #3b82f6;
      margin-bottom: 0.5rem;
    }

    .card h3 { font-size: 1rem; margin-bottom: 0.5rem; }
    .card p  { font-size: 0.875rem; color: #6b7280; line-height: 1.5; }
  </style>
</head>
<body>
  <h1 style="font-size:1.5rem; margin-bottom:0.5rem;">auto-fit Grid Demo</h1>
  <p style="color:#6b7280; font-size:0.875rem; margin-bottom:1.5rem;">
    No media queries — the grid adapts automatically.
  </p>

  <div class="controls">
    <label for="min-width">Min card width:</label>
    <input type="range" id="min-width" min="150" max="500" value="280" step="10">
    <span id="min-value">280px</span>
  </div>

  <div class="auto-grid" id="grid">
    <div class="card"><div class="card-num">01</div><h3>Smart Dashboard</h3><p>Real-time insights with no setup required.</p></div>
    <div class="card"><div class="card-num">02</div><h3>Team Collaboration</h3><p>Work together across time zones seamlessly.</p></div>
    <div class="card"><div class="card-num">03</div><h3>File Management</h3><p>Organize, share, and access files anywhere.</p></div>
    <div class="card"><div class="card-num">04</div><h3>Automation</h3><p>Set it once, let it run forever.</p></div>
    <div class="card"><div class="card-num">05</div><h3>Integrations</h3><p>Connect 100+ tools in minutes.</p></div>
    <div class="card"><div class="card-num">06</div><h3>Analytics</h3><p>Understand your data without a data scientist.</p></div>
  </div>

  <script>
    const slider   = document.getElementById('min-width');
    const display  = document.getElementById('min-value');
    const grid     = document.getElementById('grid');

    slider.addEventListener('input', () => {
      const val = slider.value + 'px';
      display.textContent = val;
      // Update the grid's column template live
      grid.style.gridTemplateColumns = `repeat(auto-fit, minmax(${val}, 1fr))`;
    });
  </script>
</body>
</html>
```

**Why this works:**

`auto-fit` tells CSS Grid to create as many columns as will fit in the available space. `minmax(280px, 1fr)` tells each column to be *at least* 280px wide and *at most* an equal fraction of the space. So on a 600px-wide screen: 600 ÷ 280 ≈ 2 columns. On a 900px screen: 900 ÷ 280 ≈ 3 columns. The browser does this math automatically. The interactive slider in the exercise lets you feel this intuitively — as you lower the minimum, more columns appear; as you raise it, fewer fit and they stack.

---

<a name="ch12"></a>
## Chapter 12 — Navigation

---

### 🔴 Exercise 12.1 — Full Responsive Navbar

**Goal:** Build a complete, accessible, animated responsive navbar from scratch.

**Task:**
Create a navbar with:
- Logo on the left
- Links in the middle (hidden on mobile)
- CTA button on the right (always visible)
- Hamburger button that animates into an X
- Full-width dropdown menu on mobile
- Smooth open/close animation
- Close on outside click
- Close on Escape key press

---

#### ✅ Solution 12.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Full Responsive Navbar</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body { font-family: system-ui, sans-serif; }

    /* ============================
       NAVBAR STRUCTURE
       ============================ */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: white;
      border-bottom: 1px solid #e5e7eb;
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      max-width: 1140px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
    }

    /* Logo */
    .nav-logo {
      font-size: 1.25rem;
      font-weight: 700;
      color: #111827;
      text-decoration: none;
      flex-shrink: 0;
    }

    /* Right side: contains links + button */
    .nav-right {
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    /* ============================
       DESKTOP LINKS (hidden on mobile)
       ============================ */
    .nav-links {
      list-style: none;
      display: none; /* Hidden on mobile by default */
      align-items: center;
      gap: 0.25rem;
      margin-right: 1rem;
    }

    .nav-links a {
      display: block;
      padding: 0.5rem 0.75rem;
      color: #374151;
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 500;
      border-radius: 6px;
      transition: background 0.15s, color 0.15s;
    }
    .nav-links a:hover { background: #f3f4f6; color: #111827; }

    /* ============================
       CTA BUTTON
       ============================ */
    .nav-cta {
      display: inline-flex;
      padding: 0.5rem 1.125rem;
      background: #3b82f6;
      color: white;
      border-radius: 8px;
      font-size: 0.875rem;
      font-weight: 600;
      text-decoration: none;
      white-space: nowrap;
      transition: background 0.15s;
    }
    .nav-cta:hover { background: #2563eb; }

    /* ============================
       HAMBURGER BUTTON
       ============================ */
    .hamburger {
      display: flex;
      flex-direction: column;
      justify-content: center;
      gap: 5px;
      width: 40px;
      height: 40px;
      padding: 8px;
      background: none;
      border: none;
      cursor: pointer;
      border-radius: 6px;
      transition: background 0.15s;
    }
    .hamburger:hover { background: #f3f4f6; }

    .hamburger span {
      display: block;
      width: 100%;
      height: 2px;
      background: #374151;
      border-radius: 2px;
      /*
        We animate each line to form an X.
        transform-origin sets where the rotation pivots from.
      */
      transition: transform 0.25s ease, opacity 0.25s ease;
    }

    /* Active state: animate into X */
    .hamburger[aria-expanded="true"] span:nth-child(1) {
      transform: translateY(7px) rotate(45deg);
    }
    .hamburger[aria-expanded="true"] span:nth-child(2) {
      opacity: 0;
      transform: scaleX(0);
    }
    .hamburger[aria-expanded="true"] span:nth-child(3) {
      transform: translateY(-7px) rotate(-45deg);
    }

    /* ============================
       MOBILE MENU DROPDOWN
       ============================ */
    .mobile-menu {
      /* Hidden by default — uses height animation for smooth open/close */
      overflow: hidden;
      max-height: 0;
      transition: max-height 0.3s ease;
      border-bottom: 1px solid transparent;
      background: white;
    }

    .mobile-menu.open {
      max-height: 400px; /* Enough to show all links */
      border-bottom-color: #e5e7eb;
    }

    .mobile-menu-inner {
      padding: 0.75rem 1.5rem 1.25rem;
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
    }

    .mobile-menu a {
      display: block;
      padding: 0.625rem 0.75rem;
      color: #374151;
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 500;
      border-radius: 6px;
      transition: background 0.15s;
    }
    .mobile-menu a:hover { background: #f3f4f6; }

    /* ============================
       DESKTOP: Show links, hide hamburger
       ============================ */
    @media (min-width: 768px) {
      .hamburger        { display: none; }
      .nav-links        { display: flex; } /* Show horizontal links */
      .mobile-menu      { display: none; } /* Never show mobile menu */
    }

    /* ============================
       PAGE CONTENT (for demo)
       ============================ */
    .page-content {
      max-width: 1140px;
      margin: 4rem auto;
      padding: 0 1.5rem;
      text-align: center;
      color: #6b7280;
    }
  </style>
</head>
<body>

  <nav class="navbar">
    <!-- Main bar -->
    <div class="nav-inner">
      <a href="/" class="nav-logo">Brand</a>

      <div class="nav-right">
        <!-- Desktop links -->
        <ul class="nav-links">
          <li><a href="#">Features</a></li>
          <li><a href="#">Pricing</a></li>
          <li><a href="#">About</a></li>
          <li><a href="#">Blog</a></li>
        </ul>

        <!-- CTA — always visible -->
        <a href="#" class="nav-cta">Get started</a>

        <!-- Hamburger — mobile only -->
        <button
          class="hamburger"
          id="hamburger"
          aria-label="Open navigation menu"
          aria-expanded="false"
          aria-controls="mobile-menu"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>

    <!-- Mobile dropdown -->
    <div class="mobile-menu" id="mobile-menu" role="navigation">
      <div class="mobile-menu-inner">
        <a href="#">Features</a>
        <a href="#">Pricing</a>
        <a href="#">About</a>
        <a href="#">Blog</a>
      </div>
    </div>
  </nav>

  <div class="page-content">
    <h1>Resize the window to see the navbar respond.</h1>
    <p>On mobile, click the hamburger. On desktop, links appear automatically.</p>
  </div>

  <script>
    const hamburger  = document.getElementById('hamburger');
    const mobileMenu = document.getElementById('mobile-menu');

    function openMenu() {
      mobileMenu.classList.add('open');
      hamburger.setAttribute('aria-expanded', 'true');
      hamburger.setAttribute('aria-label', 'Close navigation menu');
    }

    function closeMenu() {
      mobileMenu.classList.remove('open');
      hamburger.setAttribute('aria-expanded', 'false');
      hamburger.setAttribute('aria-label', 'Open navigation menu');
    }

    function toggleMenu() {
      const isOpen = mobileMenu.classList.contains('open');
      isOpen ? closeMenu() : openMenu();
    }

    // Toggle on hamburger click
    hamburger.addEventListener('click', toggleMenu);

    // Close when a menu link is clicked
    mobileMenu.querySelectorAll('a').forEach(link => {
      link.addEventListener('click', closeMenu);
    });

    // Close on Escape key
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeMenu();
    });

    // Close when clicking outside the navbar
    document.addEventListener('click', (e) => {
      const navbar = document.querySelector('.navbar');
      if (!navbar.contains(e.target)) closeMenu();
    });
  </script>
</body>
</html>
```

**Why this works:**

The animation uses `max-height: 0` → `max-height: 400px` with a CSS transition. You can't animate `height: auto` directly in CSS, but `max-height` works because it's a numeric value. Setting `overflow: hidden` hides the content when max-height is 0 and reveals it as it grows. The accessibility attributes (`aria-expanded`, `aria-controls`, `aria-label`) tell screen readers the state of the button and what it controls — a screen reader user hears "Open navigation menu, collapsed" and knows what the button does. Updating these on toggle is essential.

---

<a name="ch13"></a>
## Chapter 13 — Forms & Inputs

---

### 🟡 Exercise 13.1 — Real-Time Form Validation

**Goal:** Build a registration form with live JavaScript validation that shows visual feedback as the user types.

**Task:**
Create a form with: name, email, password, and confirm password fields. For each field:
- Show a green border when valid
- Show a red border + error message when invalid
- Validate on the `blur` event (when the user leaves the field)
- Don't show errors before the user interacts with a field

---

#### ✅ Solution 13.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Form Validation</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }

    body {
      font-family: system-ui, sans-serif;
      background: #f3f4f6;
      min-height: 100dvh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 2rem;
    }

    .form-card {
      background: white;
      border-radius: 16px;
      padding: 2rem;
      width: 100%;
      max-width: 420px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    }

    h2 { font-size: 1.25rem; margin-bottom: 0.25rem; }
    .subtitle { color: #6b7280; font-size: 0.875rem; margin-bottom: 1.5rem; }

    /* Form group */
    .field {
      margin-bottom: 1.25rem;
    }

    label {
      display: block;
      font-size: 0.875rem;
      font-weight: 600;
      color: #374151;
      margin-bottom: 0.375rem;
    }

    input {
      width: 100%;
      padding: 0.625rem 0.875rem;
      font-size: 0.875rem;
      border: 1.5px solid #d1d5db;
      border-radius: 8px;
      outline: none;
      font-family: inherit;
      transition: border-color 0.15s, box-shadow 0.15s;
      background: white;
      color: #111827;
    }

    input:focus {
      border-color: #3b82f6;
      box-shadow: 0 0 0 3px rgba(59,130,246,0.15);
    }

    /* Validation states — added by JavaScript */
    input.valid {
      border-color: #16a34a;
      box-shadow: none;
    }
    input.valid:focus {
      box-shadow: 0 0 0 3px rgba(22,163,74,0.15);
    }

    input.invalid {
      border-color: #dc2626;
      box-shadow: none;
    }
    input.invalid:focus {
      box-shadow: 0 0 0 3px rgba(220,38,38,0.15);
    }

    /* Error message */
    .error-msg {
      font-size: 0.75rem;
      color: #dc2626;
      margin-top: 0.375rem;
      display: none; /* Hidden until invalid */
      align-items: center;
      gap: 0.25rem;
    }

    .error-msg.visible {
      display: flex;
    }

    /* Submit button */
    .btn-submit {
      width: 100%;
      padding: 0.75rem;
      background: #3b82f6;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 0.875rem;
      font-weight: 600;
      cursor: pointer;
      margin-top: 0.5rem;
      transition: background 0.15s;
    }
    .btn-submit:hover { background: #2563eb; }
  </style>
</head>
<body>
  <div class="form-card">
    <h2>Create an account</h2>
    <p class="subtitle">Fill in the fields below to get started.</p>

    <form id="reg-form" novalidate>

      <div class="field">
        <label for="name">Full name</label>
        <input type="text" id="name" placeholder="Jane Doe">
        <p class="error-msg" id="name-error">⚠ Name must be at least 2 characters</p>
      </div>

      <div class="field">
        <label for="email">Email address</label>
        <input type="email" id="email" placeholder="you@example.com">
        <p class="error-msg" id="email-error">⚠ Please enter a valid email address</p>
      </div>

      <div class="field">
        <label for="password">Password</label>
        <input type="password" id="password" placeholder="At least 8 characters">
        <p class="error-msg" id="password-error">⚠ Password must be at least 8 characters</p>
      </div>

      <div class="field">
        <label for="confirm">Confirm password</label>
        <input type="password" id="confirm" placeholder="Repeat your password">
        <p class="error-msg" id="confirm-error">⚠ Passwords do not match</p>
      </div>

      <button type="submit" class="btn-submit">Create account</button>
    </form>
  </div>

  <script>
    /*
      Validation logic.
      Each field has:
      1. A validation function that returns true/false
      2. A blur event that triggers validation
    */

    // Helper: mark field valid
    function setValid(input, errorEl) {
      input.classList.remove('invalid');
      input.classList.add('valid');
      errorEl.classList.remove('visible');
    }

    // Helper: mark field invalid
    function setInvalid(input, errorEl) {
      input.classList.remove('valid');
      input.classList.add('invalid');
      errorEl.classList.add('visible');
    }

    // Validation rules
    function validateName() {
      const input = document.getElementById('name');
      const error = document.getElementById('name-error');
      // Valid if at least 2 non-space characters
      if (input.value.trim().length >= 2) {
        setValid(input, error);
        return true;
      } else {
        setInvalid(input, error);
        return false;
      }
    }

    function validateEmail() {
      const input = document.getElementById('email');
      const error = document.getElementById('email-error');
      // Simple email pattern: must have @ and a dot after it
      const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (pattern.test(input.value)) {
        setValid(input, error);
        return true;
      } else {
        setInvalid(input, error);
        return false;
      }
    }

    function validatePassword() {
      const input = document.getElementById('password');
      const error = document.getElementById('password-error');
      if (input.value.length >= 8) {
        setValid(input, error);
        return true;
      } else {
        setInvalid(input, error);
        return false;
      }
    }

    function validateConfirm() {
      const password = document.getElementById('password');
      const input    = document.getElementById('confirm');
      const error    = document.getElementById('confirm-error');
      if (input.value === password.value && input.value !== '') {
        setValid(input, error);
        return true;
      } else {
        setInvalid(input, error);
        return false;
      }
    }

    // Attach blur events — validate when user leaves a field
    document.getElementById('name').addEventListener('blur', validateName);
    document.getElementById('email').addEventListener('blur', validateEmail);
    document.getElementById('password').addEventListener('blur', validatePassword);
    document.getElementById('confirm').addEventListener('blur', validateConfirm);

    // Re-validate confirm when password changes (in case confirm was filled first)
    document.getElementById('password').addEventListener('input', () => {
      const confirm = document.getElementById('confirm');
      if (confirm.classList.contains('valid') || confirm.classList.contains('invalid')) {
        validateConfirm();
      }
    });

    // On submit: validate all fields
    document.getElementById('reg-form').addEventListener('submit', (e) => {
      e.preventDefault(); // Stop the form from actually submitting
      const allValid = [
        validateName(),
        validateEmail(),
        validatePassword(),
        validateConfirm()
      ].every(Boolean); // .every(Boolean) = true only if all are true

      if (allValid) {
        alert('✅ Form is valid! Submitting...');
      }
    });
  </script>
</body>
</html>
```

**Why this works:**

Using `blur` (instead of `input`) for validation is a UX best practice — it avoids showing errors while the user is still typing. The helper functions `setValid` and `setInvalid` separate the *display logic* from the *validation logic*, so each validation function (`validateEmail`, etc.) only needs to decide true/false — not how to show the error. The `.every(Boolean)` pattern on submit is a clean way to run all validations and check that every one passes.

---

<a name="ch14"></a>
## Chapter 14 — Bootstrap 5 Concepts

---

### 🟡 Exercise 14.1 — Recreate a Bootstrap Component from Scratch

**Goal:** Take a Bootstrap 5 component and recreate it using your own design system CSS — no Bootstrap required.

**Task:**
Bootstrap's Card component:
```html
<!-- Bootstrap version -->
<div class="card" style="width: 18rem;">
  <img src="..." class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Card title</h5>
    <p class="card-text">Some text as introduction.</p>
    <a href="#" class="btn btn-primary">Go somewhere</a>
  </div>
</div>
```

Recreate this exact look with your own CSS, using the same class names so the HTML doesn't need to change.

---

#### ✅ Solution 14.1

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bootstrap Card — Scratch Version</title>
  <style>
    /*
      We are recreating the Bootstrap Card component.
      The HTML is exactly what Bootstrap uses.
      The CSS is entirely ours — no Bootstrap loaded.
    */

    *, *::before, *::after { box-sizing: border-box; }
    body {
      font-family: system-ui, sans-serif;
      background: #f8f9fa;
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      padding: 2rem;
      gap: 2rem;
      flex-wrap: wrap;
    }

    /* ==========================
       .card — Bootstrap equivalent
       ========================== */
    .card {
      position: relative;
      background-color: #ffffff;
      border: 1px solid rgba(0,0,0,0.125); /* Bootstrap uses a very subtle border */
      border-radius: 0.375rem;             /* Bootstrap's default = 6px */
      overflow: hidden;
    }

    /* ==========================
       .card-img-top
       ========================== */
    .card-img-top {
      width: 100%;
      height: 200px;
      object-fit: cover;
      display: block;
      /* Bootstrap clips image to card top corners with overflow:hidden on .card */
    }

    /* ==========================
       .card-body
       ========================== */
    .card-body {
      padding: 1rem;
      display: flex;
      flex-direction: column;
    }

    /* ==========================
       .card-title
       ========================== */
    .card-title {
      font-size: 1.25rem;
      font-weight: 500;
      margin-bottom: 0.5rem;
      color: #212529;  /* Bootstrap's body color */
    }

    /* ==========================
       .card-text
       ========================== */
    .card-text {
      font-size: 1rem;
      color: #212529;
      margin-bottom: 1rem;
      line-height: 1.5;
    }

    /* ==========================
       .btn.btn-primary
       Bootstrap uses a specific blue: #0d6efd
       ========================== */
    .btn {
      display: inline-block;
      padding: 0.375rem 0.75rem;
      font-size: 1rem;
      font-weight: 400;
      line-height: 1.5;
      text-align: center;
      text-decoration: none;
      cursor: pointer;
      border-radius: 0.375rem;
      border: 1px solid transparent;
      transition: color 0.15s ease-in-out,
                  background-color 0.15s ease-in-out,
                  border-color 0.15s ease-in-out;
    }

    .btn-primary {
      background-color: #0d6efd; /* Bootstrap's primary blue */
      color: white;
      border-color: #0d6efd;
    }
    .btn-primary:hover {
      background-color: #0b5ed7;
      border-color: #0a58ca;
    }
  </style>
</head>
<body>
  <!--
    Exact Bootstrap HTML — but our CSS makes it look the same.
    This proves you understand what Bootstrap is doing under the hood.
  -->
  <div class="card" style="width: 18rem;">
    <img src="https://picsum.photos/300/200" class="card-img-top" alt="Card image">
    <div class="card-body">
      <h5 class="card-title">Card title</h5>
      <p class="card-text">
        Some quick example text to build on the card title and make up the bulk of the card's content.
      </p>
      <a href="#" class="btn btn-primary">Go somewhere</a>
    </div>
  </div>
</body>
</html>
```

**Why this works:**

The exercise reveals that Bootstrap is "just CSS" — very well-organized, thoroughly tested CSS, but CSS nonetheless. By recreating a Bootstrap component from scratch, you see exactly what each class does: `.card` is a white box with a border and border-radius; `.card-body` is padding; `.card-title` is a heading with a margin. Once you understand this, Bootstrap stops being a black box and becomes a reference implementation you can learn from, customize, or replace.

---

<a name="ch15"></a>
## Chapter 15 — Full Page Project

---

### 🔴 Exercise 15.1 — Build a Portfolio Page

**Goal:** Apply every concept from the mini-book to build a responsive personal portfolio page.

**Task:**
Build a portfolio page with:
1. Responsive navbar (hamburger on mobile)
2. Hero section with your name and a CTA (fluid typography with `clamp`)
3. A skills section (3-column grid using `auto-fit`)
4. A "projects" section (card grid, 1→2→3 columns)
5. A contact form with validation styling
6. Footer
7. Dark mode toggle

This is a free-form exercise — use what feels right from the book.

---

#### ✅ Solution 15.1 — Annotated Key Sections

Below is the annotated code for the most instructive parts. Build the rest yourself using the mini-book as reference.

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <style>

    /* =====================================================
       1. DESIGN TOKENS — Single source of truth
       ===================================================== */
    :root {
      --bg:       #ffffff;
      --surface:  #f9fafb;
      --text:     #111827;
      --muted:    #6b7280;
      --border:   #e5e7eb;
      --primary:  #6366f1; /* Indigo — distinctive portfolio color */
      --font-h:   'Syne', sans-serif;
      --font-b:   'Inter', sans-serif;
    }

    [data-theme="dark"] {
      --bg:      #0f172a;
      --surface: #1e293b;
      --text:    #f1f5f9;
      --muted:   #94a3b8;
      --border:  #334155;
    }

    /* =====================================================
       2. RESET
       ===================================================== */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    img { display: block; max-width: 100%; }
    a { color: inherit; text-decoration: none; }
    body {
      font-family: var(--font-b);
      background: var(--bg);
      color: var(--text);
      transition: background 0.3s, color 0.3s;
      line-height: 1.6;
    }

    /* =====================================================
       3. LAYOUT UTILITIES
       ===================================================== */
    .container {
      width: 100%;
      max-width: 1100px;
      margin-inline: auto;
      padding-inline: clamp(1rem, 5vw, 2rem); /* Fluid padding! */
    }

    /* =====================================================
       4. HERO — Fluid typography + mobile-first layout
       ===================================================== */
    .hero {
      padding-block: clamp(4rem, 10vw, 8rem);
      text-align: center;
    }

    /*
      clamp() explanation for this heading:
      - Minimum: 2rem (32px) — never smaller than this on tiny phones
      - Preferred: 6vw — scales with viewport (600px wide = 36px, 1000px = 60px)
      - Maximum: 4rem (64px) — never larger than this
      No media queries needed for this text scaling!
    */
    .hero h1 {
      font-family: var(--font-h);
      font-size: clamp(2rem, 6vw, 4rem);
      font-weight: 800;
      line-height: 1.1;
      margin-bottom: 1rem;
    }

    .hero p {
      font-size: clamp(1rem, 2.5vw, 1.25rem);
      color: var(--muted);
      max-width: 52ch;
      margin-inline: auto;
      margin-bottom: 2rem;
    }

    .hero-cta {
      display: flex;
      gap: 1rem;
      justify-content: center;
      flex-wrap: wrap; /* Stack on very small screens */
    }

    /* =====================================================
       5. SKILLS SECTION — auto-fit grid, no breakpoints needed
       ===================================================== */
    .skills-grid {
      /*
        auto-fit + minmax: creates as many columns as will fit.
        At 280px minimum, a phone gets 1 column, tablet 2, desktop 3+.
        We don't need a single @media query for this.
      */
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.5rem;
    }

    .skill-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .skill-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 8px 20px rgba(0,0,0,0.08);
    }

    /* =====================================================
       6. PROJECTS SECTION — Mobile-first with @media
       ===================================================== */
    /*
      Here we DO use media queries because we want specific
      column counts at specific breakpoints.
      auto-fit would give us too many columns on wide screens.
    */
    .projects-grid {
      display: grid;
      grid-template-columns: 1fr;  /* 1 column on mobile */
      gap: 1.5rem;
    }

    @media (min-width: 640px) {
      .projects-grid {
        grid-template-columns: repeat(2, 1fr); /* 2 on tablet */
      }
    }

    @media (min-width: 1024px) {
      .projects-grid {
        grid-template-columns: repeat(3, 1fr); /* 3 on desktop */
      }
    }

    /* Project card */
    .project-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .project-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 28px rgba(0,0,0,0.1);
    }

    .project-img {
      width: 100%;
      height: 180px;
      object-fit: cover;
    }

    .project-body {
      padding: 1.25rem;
    }

    .project-tag {
      font-size: 0.7rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--primary);
      margin-bottom: 0.5rem;
    }

    /* =====================================================
       7. SECTION COMMON STYLES
       ===================================================== */
    .section {
      padding-block: clamp(3rem, 8vw, 6rem); /* Fluid section spacing */
    }

    .section-label {
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--primary);
      margin-bottom: 0.75rem;
    }

    .section-title {
      font-family: var(--font-h);
      font-size: clamp(1.5rem, 4vw, 2.5rem);
      font-weight: 800;
      margin-bottom: 1rem;
    }

    /* =====================================================
       8. BUTTONS
       ===================================================== */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.75rem 1.5rem;
      font-size: 0.9rem;
      font-weight: 600;
      border-radius: 8px;
      border: 2px solid transparent;
      cursor: pointer;
      transition: all 0.15s ease;
      font-family: inherit;
    }
    .btn-primary {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
    }
    .btn-primary:hover { opacity: 0.9; transform: translateY(-1px); }
    .btn-outline {
      background: transparent;
      color: var(--text);
      border-color: var(--border);
    }
    .btn-outline:hover { background: var(--surface); }

    /* =====================================================
       9. NAVBAR (simplified — see full version in Ch12)
       ===================================================== */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--bg);
      border-bottom: 1px solid var(--border);
      padding-block: 1rem;
    }
    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .nav-logo { font-family: var(--font-h); font-weight: 800; font-size: 1.25rem; }
    .nav-actions { display: flex; gap: 0.75rem; align-items: center; }

    /* =====================================================
       10. FOOTER
       ===================================================== */
    footer {
      border-top: 1px solid var(--border);
      padding-block: 2rem;
      text-align: center;
      color: var(--muted);
      font-size: 0.875rem;
    }

  </style>
</head>
<body>

  <!-- NAVBAR -->
  <nav class="navbar">
    <div class="container nav-inner">
      <span class="nav-logo">YourName</span>
      <div class="nav-actions">
        <button
          id="theme-btn"
          onclick="toggleTheme()"
          class="btn btn-outline"
          style="padding: 0.5rem 0.75rem;"
        >🌙</button>
        <a href="#contact" class="btn btn-primary">Hire me</a>
      </div>
    </div>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <div class="container">
      <p class="section-label">Available for freelance</p>
      <h1>Hi, I'm a<br><span style="color: var(--primary);">Frontend Developer</span></h1>
      <p>
        I design and build responsive, accessible, beautiful web experiences
        from scratch — using HTML, CSS, and JavaScript.
      </p>
      <div class="hero-cta">
        <a href="#projects" class="btn btn-primary">View my work</a>
        <a href="#contact"  class="btn btn-outline">Get in touch</a>
      </div>
    </div>
  </section>

  <!-- SKILLS — auto-fit grid -->
  <section class="section" style="background: var(--surface);">
    <div class="container">
      <p class="section-label">What I do</p>
      <h2 class="section-title">Skills</h2>
      <div class="skills-grid" style="margin-top: 2rem;">
        <div class="skill-card">
          <div style="font-size: 2rem; margin-bottom: 0.75rem;">🎨</div>
          <h3 style="margin-bottom: 0.5rem;">UI Design</h3>
          <p style="color: var(--muted); font-size: 0.875rem;">
            Design systems, component libraries, Figma prototypes.
          </p>
        </div>
        <div class="skill-card">
          <div style="font-size: 2rem; margin-bottom: 0.75rem;">💻</div>
          <h3 style="margin-bottom: 0.5rem;">Frontend Development</h3>
          <p style="color: var(--muted); font-size: 0.875rem;">
            Semantic HTML, modern CSS, vanilla JavaScript.
          </p>
        </div>
        <div class="skill-card">
          <div style="font-size: 2rem; margin-bottom: 0.75rem;">📱</div>
          <h3 style="margin-bottom: 0.5rem;">Responsive Design</h3>
          <p style="color: var(--muted); font-size: 0.875rem;">
            Mobile-first, accessible, fast-loading interfaces.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- PROJECTS — breakpoint-based grid -->
  <section class="section" id="projects">
    <div class="container">
      <p class="section-label">Portfolio</p>
      <h2 class="section-title">Recent Projects</h2>
      <div class="projects-grid" style="margin-top: 2rem;">
        <div class="project-card">
          <img class="project-img" src="https://picsum.photos/400/300?1" alt="Project 1">
          <div class="project-body">
            <p class="project-tag">Web App</p>
            <h3 style="margin-bottom: 0.5rem;">Dashboard UI</h3>
            <p style="color: var(--muted); font-size: 0.875rem; margin-bottom: 1rem;">
              A clean analytics dashboard with dark mode and responsive layout.
            </p>
            <a href="#" class="btn btn-outline" style="font-size:0.8rem; padding: 0.5rem 1rem;">
              View project →
            </a>
          </div>
        </div>
        <div class="project-card">
          <img class="project-img" src="https://picsum.photos/400/300?2" alt="Project 2">
          <div class="project-body">
            <p class="project-tag">Landing Page</p>
            <h3 style="margin-bottom: 0.5rem;">SaaS Marketing Site</h3>
            <p style="color: var(--muted); font-size: 0.875rem; margin-bottom: 1rem;">
              Fully responsive landing page with animations and a contact form.
            </p>
            <a href="#" class="btn btn-outline" style="font-size:0.8rem; padding: 0.5rem 1rem;">
              View project →
            </a>
          </div>
        </div>
        <div class="project-card">
          <img class="project-img" src="https://picsum.photos/400/300?3" alt="Project 3">
          <div class="project-body">
            <p class="project-tag">Design System</p>
            <h3 style="margin-bottom: 0.5rem;">Component Library</h3>
            <p style="color: var(--muted); font-size: 0.875rem; margin-bottom: 1rem;">
              Built from scratch: tokens, utilities, and 10 reusable components.
            </p>
            <a href="#" class="btn btn-outline" style="font-size:0.8rem; padding: 0.5rem 1rem;">
              View project →
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section class="section" id="contact" style="background: var(--surface);">
    <div class="container" style="max-width: 600px;">
      <p class="section-label">Get in touch</p>
      <h2 class="section-title">Let's work together</h2>
      <form style="margin-top: 2rem; display: flex; flex-direction: column; gap: 1rem;">
        <div>
          <label style="display:block; font-size:0.875rem; font-weight:600; margin-bottom:0.375rem;">
            Your name
          </label>
          <input type="text" placeholder="Jane Doe"
            style="width:100%; padding:0.625rem 0.875rem; border:1.5px solid var(--border);
                   border-radius:8px; background:var(--bg); color:var(--text);
                   font-size:0.875rem; font-family:inherit; outline:none;">
        </div>
        <div>
          <label style="display:block; font-size:0.875rem; font-weight:600; margin-bottom:0.375rem;">
            Email
          </label>
          <input type="email" placeholder="jane@example.com"
            style="width:100%; padding:0.625rem 0.875rem; border:1.5px solid var(--border);
                   border-radius:8px; background:var(--bg); color:var(--text);
                   font-size:0.875rem; font-family:inherit; outline:none;">
        </div>
        <div>
          <label style="display:block; font-size:0.875rem; font-weight:600; margin-bottom:0.375rem;">
            Message
          </label>
          <textarea rows="5" placeholder="Tell me about your project..."
            style="width:100%; padding:0.625rem 0.875rem; border:1.5px solid var(--border);
                   border-radius:8px; background:var(--bg); color:var(--text);
                   font-size:0.875rem; font-family:inherit; outline:none; resize:vertical;">
          </textarea>
        </div>
        <button type="submit" class="btn btn-primary" style="align-self: flex-start;">
          Send message ✉
        </button>
      </form>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="container">
      <p>© 2025 YourName · Built from scratch with HTML & CSS</p>
    </div>
  </footer>

  <script>
    function toggleTheme() {
      const html = document.documentElement;
      const btn  = document.getElementById('theme-btn');
      const isDark = html.getAttribute('data-theme') === 'dark';
      html.setAttribute('data-theme', isDark ? 'light' : 'dark');
      btn.textContent = isDark ? '🌙' : '☀️';
      localStorage.setItem('theme', isDark ? 'light' : 'dark');
    }

    // Restore saved theme
    const saved = localStorage.getItem('theme');
    if (saved) {
      document.documentElement.setAttribute('data-theme', saved);
      document.getElementById('theme-btn').textContent = saved === 'dark' ? '☀️' : '🌙';
    }
  </script>

</body>
</html>
```

**Why this is the right final exercise:**

This portfolio page uses *every technique from the book*:
- Design tokens for theming
- `clamp()` for fluid typography on the hero, section titles, and container padding
- `auto-fit` grid for the skills section (no media queries)
- `min-width` media queries for the projects grid (explicit column control)
- Dark mode with `[data-theme]` and `localStorage`
- Sticky navbar, semantic HTML, accessible forms
- CSS custom properties that cascade through the entire page

---

## 🎓 Final Learning Recap

After completing these 25 exercises, you have:

| Skill | What you practiced |
|---|---|
| **Media Queries** | Breakpoints, orientation, dark mode, print, reduced motion |
| **Responsive Units** | px vs rem vs em, clamp(), dvh, ch |
| **Mobile-First** | Converting desktop-first CSS, building up from mobile |
| **Font Systems** | Google Fonts, font-face, font stacks, type scales |
| **Design Tokens** | Color palettes, spacing scale, branded design systems |
| **CSS Resets** | Writing from scratch, understanding each rule |
| **Utility Classes** | Spacing, layout, typography — composing in HTML |
| **Dark Mode** | prefers-color-scheme, data-theme toggle, localStorage |
| **Shadows & Depth** | Elevation hierarchy with box-shadow |
| **UI Components** | Buttons, badges, cards, alerts, avatars |
| **Grid Systems** | auto-fit, 12-column flexbox, named areas |
| **Navigation** | Hamburger, mobile menu, accessibility attributes |
| **Form Validation** | blur events, visual states, multi-field validation |
| **Bootstrap** | Understanding it from the inside out |
| **Full Projects** | Putting everything together in a real page |

**You are now equipped to build any static website** — responsive, accessible, professionally styled — without relying on any framework.

---

*📙 Mini-Book 3 Exercise Book — CSS Media Queries, Responsive Design & Design Systems*
*Companion to the Complete Web Development Crash Course Series*
