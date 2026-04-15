# CSS Positioning: A Complete Beginner's Tutorial

> **Who is this for?** Someone comfortable with basic CSS (margins, padding, colors) who wants to truly understand how positioning works — not just copy-paste until it accidentally works. By the end, you'll know *exactly* what every position value does and why.

---

## Table of Contents

1. [The Problem Positioning Solves](#1-the-problem-positioning-solves)
2. [Normal Flow — The Baseline You're Escaping From](#2-normal-flow)
3. [The `position` Property — An Overview](#3-the-position-property)
4. [The Offset Properties: `top`, `right`, `bottom`, `left`](#4-the-offset-properties)
5. [`position: static` — The Default](#5-position-static)
6. [`position: relative` — Nudging Without Disrupting](#6-position-relative)
7. [`position: absolute` — Precise Placement](#7-position-absolute)
8. [The Containing Block — The Most Important Concept](#8-the-containing-block)
9. [`position: fixed` — Pinned to the Viewport](#9-position-fixed)
10. [`position: sticky` — Scroll-Aware Positioning](#10-position-sticky)
11. [`z-index` — Controlling Depth](#11-z-index)
12. [Stacking Contexts — Why z-index Sometimes Breaks](#12-stacking-contexts)
13. [Common Real-World Patterns](#13-common-real-world-patterns)
14. [Positioning vs Grid vs Flexbox — When to Use What](#14-positioning-vs-grid-vs-flexbox)
15. [Tips, Tricks & Gotchas](#15-tips-tricks--gotchas)
16. [Quick Reference Cheat Sheet](#16-quick-reference-cheat-sheet)

---

## 1. The Problem Positioning Solves

By default, every HTML element sits in the document's **normal flow** — block elements stack vertically, inline elements sit side by side. This is perfectly fine for reading text, but real UIs need things like:

- A dropdown menu that floats **over** other content
- A navbar that **stays at the top** as you scroll
- A badge/notification dot sitting in the **corner of an icon**
- A modal that appears **centered over everything**
- A "Back to Top" button **pinned to the bottom-right**

None of these are possible with margins and padding alone. That's what `position` is for.

---

## 2. Normal Flow

Before escaping it, you need to understand it.

### Block Elements
Stack vertically, each on its own line, take up full width:
```
┌─────────────────────────────────┐
│ <div> (block)                   │
├─────────────────────────────────┤
│ <p> (block)                     │
├─────────────────────────────────┤
│ <div> (block)                   │
└─────────────────────────────────┘
```

### Inline Elements
Sit side by side within a line, only as wide as their content:
```
[<span>] [<a>] [<strong>] [more text...]
```

### The Key Insight
Every positioned element (anything that isn't `static`) is **removed from normal flow** to varying degrees. The remaining elements behave as if the positioned element doesn't exist — which is both the power and the trap of positioning.

---

## 3. The `position` Property

```css
position: static;    /* Default — normal flow */
position: relative;  /* Nudge from its natural spot, stays in flow */
position: absolute;  /* Placed relative to nearest positioned ancestor */
position: fixed;     /* Placed relative to the viewport */
position: sticky;    /* Normal flow until scroll threshold, then sticks */
```

Along with `position`, you use **offset properties** to control *where* the element actually goes.

---

## 4. The Offset Properties

`top`, `right`, `bottom`, and `left` specify how far an element moves from a reference point.

```css
.box {
  position: absolute;
  top: 20px;    /* 20px from the top of the reference */
  left: 30px;   /* 30px from the left of the reference */
}
```

**Important rules:**
- Offsets do **nothing** on `position: static` elements
- The "reference point" depends on which `position` value you use (this is the whole game)
- You don't need all four — use only the ones you need
- `top` and `bottom` together, or `left` and `right` together, can be used to define size

```css
/* This stretches an element to fill its container horizontally */
.stretch {
  position: absolute;
  left: 0;
  right: 0;
}
```

---

## 5. `position: static`

The default. Every element starts here unless you change it.

```css
.box {
  position: static; /* Same as not writing position at all */
}
```

- Element is in normal flow
- `top`, `right`, `bottom`, `left` have **no effect**
- `z-index` has **no effect**
- You almost never write this explicitly — it's used to *reset* positioning on an element that inherited it

```css
/* Resetting positioning from a parent's rule */
.override {
  position: static;
}
```

---

## 6. `position: relative`

The element stays in its normal flow position, but you can **nudge it** with offsets. The space it originally occupied is **preserved** — other elements don't move to fill the gap.

```css
.nudged {
  position: relative;
  top: 10px;   /* Moves DOWN 10px from where it would naturally be */
  left: 20px;  /* Moves RIGHT 20px from where it would naturally be */
}
```

### Visual Diagram

```
Before:                    After (with top: 20px; left: 20px):

┌─────────┐                ┌─────────┐
│  Box A  │                │  Box A  │
└─────────┘                └─────────┘
┌─────────┐                [ghost space]
│  Box B  │                      ┌─────────┐
└─────────┘                      │  Box B  │  ← visually moved
┌─────────┐                └─────────┘
│  Box C  │                ┌─────────┐
└─────────┘                │  Box C  │  ← stays in same place
```

Box C does NOT move up to fill the gap. The ghost space remains.

### The Two Uses of `position: relative`

**Use 1: Minor visual adjustments** (aligning an icon with text, etc.)

```css
.icon {
  position: relative;
  top: 2px; /* Nudge down 2px to optically align with text */
}
```

**Use 2: Creating a containing block for absolutely positioned children** ← this is the *main* use

```css
.card {
  position: relative; /* Makes .card the reference point for children */
}

.card__badge {
  position: absolute;
  top: 8px;
  right: 8px; /* Positions relative to .card, not the whole page */
}
```

> **💡 Tip:** You'll write `position: relative` on parent containers far more often than you'll use its nudging ability. It's primarily a setup tool.

---

## 7. `position: absolute`

The element is **removed from normal flow entirely**. Other elements act as if it doesn't exist. It's then placed relative to its **containing block** (covered in depth next).

```css
.tooltip {
  position: absolute;
  top: 0;
  right: 0;
}
```

### Removed from Flow

```
Without absolute:          With absolute on Box B:

┌─────────┐                ┌─────────┐
│  Box A  │                │  Box A  │
└─────────┘                └─────────┘
┌─────────┐                ┌─────────┐    ┌─────────┐
│  Box B  │                │  Box C  │    │  Box B  │ ← floats above
└─────────┘                └─────────┘    └─────────┘
┌─────────┐
│  Box C  │
└─────────┘
```

Box C moves up because Box B vacated its space.

### Default Position Without Offsets

If you apply `position: absolute` with no `top`/`left`/etc., the element stays exactly where it would have been in normal flow — but it's now floating above everything else and can overlap content.

---

## 8. The Containing Block

This is the **single most important concept** in CSS positioning. Get this right and everything clicks.

**The containing block is the box that an absolutely positioned element uses as its coordinate system.**

### The Rule

An absolutely positioned element searches up the DOM tree for the **nearest ancestor that has a `position` value other than `static`**. That ancestor becomes its containing block.

```
DOM Tree:                    Which is the containing block for .tooltip?

<body>                       position: static ✗
  <section>                  position: static ✗
    <div class="card">       position: relative ✓ ← FOUND IT
      <div class="tooltip">  position: absolute (this is the element)
```

```css
.card {
  position: relative; /* ← Makes .card the reference box */
  width: 300px;
  height: 200px;
}

.tooltip {
  position: absolute;
  top: 10px;    /* 10px from the TOP of .card */
  right: 10px;  /* 10px from the RIGHT of .card */
}
```

### What If No Ancestor Is Positioned?

If the search reaches `<html>` without finding a positioned ancestor, **the `<html>` element (the initial containing block) is used.** This means the element positions itself relative to the entire page.

```css
/* NO positioned ancestor anywhere */
.popup {
  position: absolute;
  top: 50px;
  left: 50px;
  /* Positions 50px from the top-left of the entire PAGE */
}
```

### The Classic Mistake

```css
/* ❌ WRONG — forgot position: relative on parent */
.card { width: 300px; }
.badge { position: absolute; top: 0; right: 0; }
/* badge ends up in the corner of the PAGE, not the card */

/* ✅ CORRECT */
.card { width: 300px; position: relative; }
.badge { position: absolute; top: 0; right: 0; }
/* badge sits in the corner of the card */
```

> **💡 Tip:** Every time you write `position: absolute`, immediately ask yourself: "What should my containing block be?" Then put `position: relative` on that ancestor.

---

## 9. `position: fixed`

The element is removed from normal flow and positioned relative to the **viewport** (the browser window) — always. Scrolling has **no effect** on it.

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;      /* Stretch across the full viewport width */
  z-index: 1000;    /* Ensure it stays above other content */
}

.back-to-top {
  position: fixed;
  bottom: 24px;
  right: 24px;
}
```

### Fixed vs Absolute — The Key Difference

| | `absolute` | `fixed` |
|---|---|---|
| Reference point | Nearest positioned ancestor | Viewport (always) |
| Affected by scroll? | Yes (scrolls with page) | No (stays put) |
| Affected by transforms on ancestor? | Yes | Usually not* |

*A `transform`, `filter`, or `perspective` on an ancestor will make `fixed` behave like `absolute`. This is a notorious gotcha covered in [Section 15](#15-tips-tricks--gotchas).

### Compensating for Fixed Elements

Fixed elements overlap content. If you have a `60px` fixed navbar, give your content a matching top margin:

```css
.navbar {
  position: fixed;
  top: 0;
  height: 60px;
}

body {
  padding-top: 60px; /* Push content down so navbar doesn't cover it */
}
```

---

## 10. `position: sticky`

The **most misunderstood** position value. Think of it as a hybrid:

- **Before the threshold:** Behaves like `position: relative` — it's in normal flow
- **At the threshold:** Sticks to that position as you scroll, like `fixed`
- **After its container ends:** Gets pushed out of view and unsticks

```css
.section-header {
  position: sticky;
  top: 0; /* Sticks when it reaches 0px from the top of the viewport */
}
```

### You MUST Set an Offset

`position: sticky` does **nothing** without at least one offset (`top`, `bottom`, `left`, or `right`). Without it, the element just acts like `relative`.

```css
/* ❌ Does nothing — no threshold defined */
.header { position: sticky; }

/* ✅ Sticks when scrolled to 0px from top */
.header { position: sticky; top: 0; }

/* ✅ Sticks 20px from the top (useful if you have a fixed navbar) */
.header { position: sticky; top: 70px; }
```

### How Sticky Interacts With Its Container

A sticky element is always confined to its **parent container**. Once the parent scrolls out of view, the sticky element goes with it.

```
Scrolling down:

[Normal]         [Sticking]       [Parent gone, unstuck]
┌──────────┐     ┌──────────┐     ┌──────────┐
│ Parent   │     │ HEADER ← │     │          │
│ ┌──────┐ │     │ sticking │     │  (next   │
│ │Header│ │     ├──────────┤     │  section)│
│ ├──────┤ │     │ content  │     │          │
│ │ ...  │ │     │          │     └──────────┘
│ └──────┘ │     └──────────┘
└──────────┘
```

### Common Sticky Pitfalls

**Pitfall 1 — Parent is too short.** If the sticky element's parent is the same height as the sticky element itself, it never actually sticks — there's no scroll distance.

**Pitfall 2 — Parent has `overflow: hidden`.** This breaks sticky completely.

```css
/* ❌ BREAKS sticky */
.parent { overflow: hidden; }
.child  { position: sticky; top: 0; }

/* ✅ Use overflow: clip instead if you need clipping */
.parent { overflow: clip; }
.child  { position: sticky; top: 0; }
```

**Pitfall 3 — Expecting it to break out of the parent.** Sticky stays inside its parent. If you want something to stick to the viewport forever, use `fixed` instead.

> **💡 Tip:** Sticky is perfect for table headers, section labels in a long page, and sidebars that follow you partway down an article.

---

## 11. `z-index`

When positioned elements overlap, which one appears on top? That's what `z-index` controls.

```css
.modal-overlay {
  position: fixed;
  z-index: 100;
}

.modal {
  position: fixed;
  z-index: 101; /* Appears above the overlay */
}
```

### The Rules

1. `z-index` only works on **positioned elements** (`relative`, `absolute`, `fixed`, `sticky`) — it does nothing on `static` elements
2. Higher number = closer to the viewer (on top)
3. Negative values are allowed — they push elements behind normal flow content
4. Without `z-index`, positioned elements stack in DOM order (later elements on top)

```css
/* Without z-index: DOM order decides */
.box-a { position: absolute; }    /* Below box-b */
.box-b { position: absolute; }    /* Above box-a (comes later in DOM) */

/* With z-index: explicit control */
.box-a { position: absolute; z-index: 2; }  /* Now above box-b */
.box-b { position: absolute; z-index: 1; }
```

### A Practical Scale

Instead of using arbitrary numbers like `9999`, use a defined scale:

```css
:root {
  --z-below:   -1;
  --z-base:     0;
  --z-raised:   10;   /* Dropdowns, tooltips */
  --z-modal:    100;  /* Modal overlays */
  --z-toast:    200;  /* Notifications, toasts */
  --z-top:      999;  /* Absolute top (dev tools overlays, etc.) */
}

.dropdown { z-index: var(--z-raised); }
.modal    { z-index: var(--z-modal);  }
```

---

## 12. Stacking Contexts

This is why `z-index: 9999` sometimes still doesn't bring an element to the top. It's the most confusing part of positioning, but it's completely logical once you understand it.

### What Is a Stacking Context?

A **stacking context** is an isolated layer in the page. Elements inside a stacking context are stacked relative to each other, but the entire context competes as a single unit with other contexts.

**Analogy:** Think of paper stacked on a desk. Each sheet of paper is a stacking context. You can draw on the back of a sheet (z-index: -1 inside the context), but that drawing still lives on the sheet. The sheet itself is what determines if it's above or below other sheets.

### What Creates a Stacking Context?

The most common triggers:

```css
/* 1. The root element <html> */

/* 2. position + z-index (not auto) */
.box { position: relative; z-index: 1; }

/* 3. opacity less than 1 */
.box { opacity: 0.99; } /* Even this creates a stacking context! */

/* 4. transform */
.box { transform: translateX(0); }

/* 5. filter */
.box { filter: blur(0); } /* Even a no-op filter */

/* 6. will-change */
.box { will-change: transform; }

/* 7. isolation */
.box { isolation: isolate; } /* Explicitly creates a context */
```

### The Classic z-index Trap

```html
<div class="parent-a">          <!-- z-index: 1 → stacking context -->
  <div class="child-a">         <!-- z-index: 999 inside parent-a's context -->
</div>
<div class="parent-b">          <!-- z-index: 2 → stacking context -->
  <div class="child-b">         <!-- z-index: 1 inside parent-b's context -->
</div>
```

```css
.parent-a { position: relative; z-index: 1; }
.child-a  { position: relative; z-index: 999; } /* Seems high... */

.parent-b { position: relative; z-index: 2; }
.child-b  { position: relative; z-index: 1; }
```

**Result:** `child-b` appears above `child-a`, despite `child-a` having `z-index: 999`.

**Why?** Because `parent-b` (z-index: 2) is above `parent-a` (z-index: 1). No matter what `child-a`'s z-index is, it can never escape `parent-a`'s stacking context. The entire `parent-a` layer (including all its children) loses to `parent-b`.

### The Fix

Move the modal/dropdown/tooltip to the `<body>` level if you need it above everything, or ensure its stacking context ancestor has a high enough z-index.

### Using `isolation: isolate`

This is a handy tool to intentionally create a stacking context to **contain** z-index values inside a component, preventing them from accidentally going above other things:

```css
.card {
  isolation: isolate; /* z-index values inside .card don't compete with outside elements */
}
```

---

## 13. Common Real-World Patterns

### Pattern 1: Badge / Notification Dot on an Icon

```html
<div class="icon-wrapper">
  <img src="bell.svg" />
  <span class="badge">3</span>
</div>
```

```css
.icon-wrapper {
  position: relative;
  display: inline-block;
}

.badge {
  position: absolute;
  top: -4px;
  right: -4px;
  background: red;
  color: white;
  border-radius: 50%;
  width: 18px;
  height: 18px;
  font-size: 11px;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

---

### Pattern 2: Fixed Navbar with Content Offset

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 64px;
  background: white;
  z-index: 100;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

body {
  padding-top: 64px; /* Prevent content from hiding under navbar */
}
```

---

### Pattern 3: Centered Modal Overlay

```css
.overlay {
  position: fixed;
  inset: 0; /* Shorthand for top:0, right:0, bottom:0, left:0 */
  background: rgba(0, 0, 0, 0.5);
  z-index: 100;
  display: grid;
  place-items: center; /* Center the modal box */
}

.modal {
  position: relative; /* For any absolutely positioned children inside */
  background: white;
  border-radius: 12px;
  padding: 32px;
  z-index: 101;
  width: min(500px, 90vw);
}

.modal__close {
  position: absolute;
  top: 16px;
  right: 16px;
}
```

---

### Pattern 4: Tooltip on Hover

```html
<div class="tooltip-wrapper">
  Hover me
  <div class="tooltip">This is a tooltip!</div>
</div>
```

```css
.tooltip-wrapper {
  position: relative;
  display: inline-block;
}

.tooltip {
  position: absolute;
  bottom: calc(100% + 8px); /* 8px above the element */
  left: 50%;
  transform: translateX(-50%); /* Center horizontally */
  white-space: nowrap;
  background: #333;
  color: white;
  padding: 6px 12px;
  border-radius: 4px;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.2s;
}

.tooltip-wrapper:hover .tooltip {
  opacity: 1;
}
```

---

### Pattern 5: Sticky Table Header

```css
table {
  border-collapse: collapse;
}

thead th {
  position: sticky;
  top: 0;
  background: white; /* Must have background or rows show through */
  z-index: 1;
  box-shadow: 0 1px 0 rgba(0,0,0,0.15);
}
```

---

### Pattern 6: Image with Overlaid Caption

```html
<figure class="card">
  <img src="photo.jpg" />
  <figcaption class="caption">Mountain at Sunset</figcaption>
</figure>
```

```css
.card {
  position: relative;
  overflow: hidden;
  border-radius: 12px;
}

.caption {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 24px 16px 16px;
  background: linear-gradient(transparent, rgba(0,0,0,0.7));
  color: white;
}
```

---

### Pattern 7: Sticky Sidebar That Stops at Footer

```css
.layout {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 32px;
  align-items: start;
}

.sidebar {
  position: sticky;
  top: 80px; /* Offset for fixed navbar */
  max-height: calc(100vh - 80px);
  overflow-y: auto;
}
```

---

### Pattern 8: "Full Cover" Pseudo-Element Link

Making an entire card clickable using an absolutely positioned `::after` pseudo-element:

```css
.card {
  position: relative;
}

.card__title a::after {
  content: '';
  position: absolute;
  inset: 0; /* top:0, right:0, bottom:0, left:0 */
}
```

---

## 14. Positioning vs Grid vs Flexbox — When to Use What

| Scenario | Best Tool |
|---|---|
| Page-level layout (header/sidebar/main) | Grid |
| Card/item grids | Grid |
| Navigation links in a row | Flexbox |
| Centering a single item | Grid (`place-items: center`) |
| Overlay (modal, tooltip, dropdown) | `position: absolute/fixed` |
| Fixed navbar | `position: fixed` |
| Sticky section headers | `position: sticky` |
| Badge on an icon | `position: absolute` on `relative` parent |
| Two-dimensional layout with overlap | `position: absolute` |
| Sequential content with no overlap | Grid or Flexbox |

> **Core principle:** Use Grid/Flexbox to lay things out. Use Positioning to **escape the layout** — to overlap, pin, or layer elements.

---

## 15. Tips, Tricks & Gotchas

### ✅ Use `inset` as a Shorthand

`inset` is the shorthand for `top`, `right`, `bottom`, `left` — same syntax as `margin`/`padding`:

```css
/* These are identical */
top: 0; right: 0; bottom: 0; left: 0;
inset: 0;

/* With individual sides */
inset: 10px 20px;      /* top+bottom: 10px, left+right: 20px */
inset: 10px 20px 30px 40px; /* top right bottom left */
```

### ✅ `position: absolute` Stretching Trick

Using all four offsets together sizes the element to fill its containing block:

```css
.fill-parent {
  position: absolute;
  inset: 0; /* Fills the entire containing block */
}
```

### ✅ Centering With `position: absolute`

```css
/* Classic centering trick (works everywhere) */
.centered {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

`top: 50%` moves the element's *top-left corner* to the center. `transform: translate(-50%, -50%)` then shifts it back by half its own width and height, truly centering it.

### ⚠️ `transform` Breaks `position: fixed`

If any ancestor of a `fixed` element has `transform`, `filter`, `perspective`, or `backdrop-filter`, the `fixed` element behaves like `absolute` instead.

```css
/* ❌ This breaks the fixed header inside it */
.parent {
  transform: translateX(0); /* Seemingly harmless... */
}

.header {
  position: fixed; /* Now acts like absolute! */
}
```

**Fix:** Move fixed elements to be direct children of `<body>`, where no ancestor transforms exist.

### ⚠️ `overflow: hidden` on a Parent Clips `absolute` Children

An absolutely positioned child can still be visually clipped by a parent with `overflow: hidden`, even though it's technically "out of flow."

```css
.card {
  position: relative;
  overflow: hidden; /* This clips the badge! */
}

.badge {
  position: absolute;
  top: -5px;
  right: -5px; /* Partially outside .card — will be clipped */
}
```

**Fix:** Either remove `overflow: hidden` from the parent, increase the parent's size, or move the badge outside the clipping container.

### ⚠️ `sticky` Needs a Scrollable Parent

For sticky to work, the element's scroll container (the ancestor that scrolls) must be taller than the sticky element's parent. If the entire page is the scroll container, everything usually works. Problems arise with custom scrollable `div`s.

### ✅ Use `pointer-events: none` for Visual-Only Overlays

If you have an absolutely positioned decorative element that should not block clicks:

```css
.decorative-overlay {
  position: absolute;
  inset: 0;
  pointer-events: none; /* Clicks pass through to elements below */
}
```

### ✅ Debugging Positions in DevTools

1. Inspect the element and look at its **Computed** tab — it shows the resolved `position` value
2. Look for a purple/orange outline — DevTools highlights positioned elements
3. Check what the **containing block** is by looking for the nearest `position: relative` ancestor
4. If z-index isn't working, look for stacking context triggers on ancestor elements

### ✅ `position: relative` Has No Visual Effect Without Offsets

```css
.box {
  position: relative;
  /* No top/left/etc. → element is exactly where normal flow put it */
  /* But it IS now a positioned element — it can be a containing block */
  /* AND it can now use z-index */
}
```

This is useful for two things: creating containing blocks, and enabling `z-index`.

### ⚠️ Negative `top` Moves Elements UP

Offsets can be counter-intuitive at first:

```css
top: 20px;  /* Moves DOWN (away from top edge) */
top: -20px; /* Moves UP (towards/past the top edge) */

left: 20px;  /* Moves RIGHT (away from left edge) */
left: -20px; /* Moves LEFT (towards/past the left edge) */
```

Think of each offset as: "push away from this edge by this amount."

---

## 16. Quick Reference Cheat Sheet

### Position Values

| Value | In Flow? | Reference Point | Common Use |
|---|---|---|---|
| `static` | Yes | N/A (offsets ignored) | Default, resetting |
| `relative` | Yes (space preserved) | Its own natural position | Containing block, minor nudges |
| `absolute` | No | Nearest non-static ancestor | Tooltips, badges, overlays |
| `fixed` | No | Viewport | Navbars, FABs, modals |
| `sticky` | Yes (until threshold) | Viewport (at threshold) | Sticky headers, sidebars |

### Offset Properties

```css
top: 0;     /* Distance from top edge of containing block */
right: 0;   /* Distance from right edge of containing block */
bottom: 0;  /* Distance from bottom edge of containing block */
left: 0;    /* Distance from left edge of containing block */
inset: 0;   /* Shorthand: all four at once */
```

### z-index

```css
z-index: auto;   /* Default — participates in parent's stacking context */
z-index: 1;      /* Any positive integer — higher = on top */
z-index: -1;     /* Goes behind normal flow content */
/* Only works on positioned elements (non-static) */
```

### Stacking Context Triggers (Most Common)

```css
position: relative/absolute/fixed/sticky + z-index: <integer>
opacity: < 1
transform: any value
filter: any value
isolation: isolate   /* Explicit — use this to contain z-index values */
will-change: transform
```

### The Patterns You'll Use 80% of the Time

```css
/* Containing block setup */
.parent { position: relative; }
.child  { position: absolute; top: 0; right: 0; }

/* Fill entire containing block */
.overlay { position: absolute; inset: 0; }

/* Fixed navbar */
.nav { position: fixed; top: 0; left: 0; right: 0; z-index: 100; }

/* Sticky header */
.header { position: sticky; top: 0; z-index: 10; }

/* True center with absolute */
.box {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
}

/* Tooltip above element */
.tip {
  position: absolute;
  bottom: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%);
}
```

---

## What to Practice Next

1. **Badge on a button** — put a red dot in the top-right corner of a `<button>` using `relative` + `absolute`
2. **Fixed navbar** — build a header that stays at the top, then offset the page content so it isn't hidden
3. **Tooltip** — create a hover tooltip that appears above text using `absolute` + `calc(100% + Xpx)`
4. **Modal** — build a centered overlay using `position: fixed` + `inset: 0` + Grid centering
5. **Sticky section headers** — build a long scrollable page where section titles stick to the top
6. **Break the z-index** — intentionally trigger a stacking context with `opacity: 0.99` and observe z-index stop working, then fix it

Master these six exercises and you'll handle 99% of positioning challenges you'll ever encounter. 🎯
