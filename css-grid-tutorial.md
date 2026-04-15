# CSS Grid: A Complete Beginner's Tutorial

> **Who is this for?** Someone who knows basic HTML/CSS (you've used `color`, `margin`, `padding`) but has never touched Grid. By the end, you'll be able to build any common layout confidently.

---

## Table of Contents

1. [Why Grid Exists — The Problem It Solves](#1-why-grid-exists)
2. [Your First Grid — The Mental Model](#2-your-first-grid)
3. [Defining Columns and Rows](#3-defining-columns-and-rows)
4. [The `fr` Unit — Grid's Secret Weapon](#4-the-fr-unit)
5. [Gaps Between Cells](#5-gaps)
6. [Placing Items Explicitly](#6-placing-items-explicitly)
7. [Spanning Across Multiple Cells](#7-spanning)
8. [Named Grid Lines](#8-named-grid-lines)
9. [Template Areas — Drawing Your Layout](#9-template-areas)
10. [Implicit vs Explicit Grid](#10-implicit-vs-explicit-grid)
11. [Auto-Fill and Auto-Fit — Responsive Without Media Queries](#11-auto-fill-and-auto-fit)
12. [Alignment — Centering Everything](#12-alignment)
13. [Nesting Grids](#13-nesting-grids)
14. [Common Real-World Patterns](#14-common-real-world-patterns)
15. [Tips, Tricks & Gotchas](#15-tips-tricks--gotchas)
16. [Quick Reference Cheat Sheet](#16-quick-reference-cheat-sheet)

---

## 1. Why Grid Exists

Before Grid, building a two-dimensional layout (rows **and** columns at the same time) required hacks — floats, inline-blocks, or painful Flexbox nesting.

**Flexbox** is one-dimensional: it lays things out in a row *or* a column.  
**Grid** is two-dimensional: it controls rows *and* columns simultaneously.

```
Flexbox thinks in a single line:  →  →  →  →
Grid thinks in a table:           ┌──┬──┬──┐
                                  ├──┼──┼──┤
                                  └──┴──┴──┘
```

> **Rule of thumb:** Use Flexbox for small components (navigation links, button groups). Use Grid for page-level layouts and anything with rows + columns.

---

## 2. Your First Grid

To activate Grid, apply `display: grid` to a **container** element. Its direct children automatically become **grid items**.

```html
<div class="container">
  <div>A</div>
  <div>B</div>
  <div>C</div>
  <div>D</div>
</div>
```

```css
.container {
  display: grid;
}
```

Right now nothing looks different — the items still stack vertically. Grid is active, but you haven't told it how many columns to make yet. Let's do that next.

---

## 3. Defining Columns and Rows

### `grid-template-columns`

This is the most important property. It defines how many columns exist and how wide each one is.

```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px; /* 3 columns, each 200px wide */
}
```

You can use any CSS length unit: `px`, `%`, `em`, `rem`, `vw`.

```css
/* 3 columns: fixed, percentage, viewport-relative */
grid-template-columns: 300px 50% 20vw;
```

### `grid-template-rows`

Same idea, but for rows:

```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px;
  grid-template-rows: 100px 100px; /* 2 rows, each 100px tall */
}
```

### The `repeat()` Function

Typing the same value many times gets tedious. Use `repeat()`:

```css
/* These two lines are identical */
grid-template-columns: 200px 200px 200px 200px;
grid-template-columns: repeat(4, 200px);

/* Mix repeat with other values */
grid-template-columns: 100px repeat(3, 200px) 100px;
/* Result: 100px | 200px | 200px | 200px | 100px */
```

---

## 4. The `fr` Unit

`fr` stands for **fraction** of the available space. It's the most useful unit in Grid.

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr; /* 3 equal columns */
}
```

Each column gets 1/3 of the container width. Change the ratios to make some columns wider:

```css
grid-template-columns: 1fr 2fr 1fr;
/* Column 1: 25% | Column 2: 50% | Column 3: 25% */
```

### Mixing `fr` with Fixed Widths

`fr` only divides the **remaining** space after fixed widths are allocated:

```css
grid-template-columns: 250px 1fr 1fr;
/* Sidebar is always 250px; the two content columns split the rest equally */
```

This is incredibly useful for sidebar layouts!

> **💡 Tip:** `repeat(3, 1fr)` is the most common Grid shorthand you'll write. Memorize it.

---

## 5. Gaps

Add space between cells using `gap` (formerly `grid-gap`):

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;            /* 20px gap in ALL directions */
}

/* OR control rows and columns separately */
.container {
  row-gap: 16px;
  column-gap: 32px;

  /* Shorthand: row-gap then column-gap */
  gap: 16px 32px;
}
```

> **💡 Tip:** Gap only applies *between* cells, never on the outer edges. You don't need to worry about removing gap from the first or last item like you would with `margin`.

---

## 6. Placing Items Explicitly

By default, items flow into the grid automatically left-to-right, top-to-bottom. But you can place any item anywhere.

### Understanding Grid Lines

When you create a 3-column grid, Grid draws **4 vertical lines** (numbered 1–4) and **N+1 horizontal lines** for rows.

```
Column lines:  1    2    3    4
               |    |    |    |
Row line 1: ---+----+----+----+---
               | A  | B  | C  |
Row line 2: ---+----+----+----+---
               | D  | E  | F  |
Row line 3: ---+----+----+----+---
```

### Placing an Item

```css
.item-a {
  grid-column-start: 1;
  grid-column-end: 2;   /* occupies column 1 */
  grid-row-start: 1;
  grid-row-end: 2;      /* occupies row 1 */
}

/* Shorthand: start / end */
.item-a {
  grid-column: 1 / 2;
  grid-row: 1 / 2;
}
```

---

## 7. Spanning

The real power of explicit placement is **spanning** — making one item occupy multiple cells.

### Using Line Numbers

```css
.hero {
  grid-column: 1 / 4;  /* Start at line 1, end at line 4 → spans all 3 columns */
  grid-row: 1 / 3;     /* Start at row line 1, end at row line 3 → spans 2 rows */
}
```

### Using `span` Keyword

Instead of specifying the end line, say how many cells to span:

```css
.hero {
  grid-column: 1 / span 3;  /* Start at column 1, span 3 columns */
  grid-row: 1 / span 2;     /* Start at row 1, span 2 rows */
}
```

### Using `-1` to Reach the End

`-1` always refers to the **last** grid line, no matter how many columns you have:

```css
.full-width {
  grid-column: 1 / -1;  /* Spans from first to last column — always full width */
}
```

> **💡 Tip:** `grid-column: 1 / -1` is one of the most useful one-liners in Grid. It makes any item full-width regardless of how many columns the grid has.

---

## 8. Named Grid Lines

Remembering line numbers is error-prone. You can name your lines for clarity:

```css
.container {
  display: grid;
  grid-template-columns:
    [sidebar-start] 250px
    [sidebar-end content-start] 1fr
    [content-end];
}

/* Now use names instead of numbers */
.sidebar {
  grid-column: sidebar-start / sidebar-end;
}

.main-content {
  grid-column: content-start / content-end;
}
```

Lines can have **multiple names** (notice `sidebar-end content-start` above — it's both at once).

---

## 9. Template Areas — Drawing Your Layout

This is the most beginner-friendly and visually intuitive feature of Grid. You literally draw your layout with text!

```css
.container {
  display: grid;
  grid-template-columns: 250px 1fr 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header  header"
    "sidebar main    main  "
    "footer  footer  footer";
  gap: 20px;
  min-height: 100vh;
}

.header  { grid-area: header;  }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main;    }
.footer  { grid-area: footer;  }
```

**Rules for template areas:**
- Every row must have the same number of cells
- An area must be rectangular (no L-shapes)
- Use a `.` for an empty cell: `"header . aside"`
- Names must match exactly (case-sensitive)

> **💡 Tip:** Template areas are self-documenting. Any developer can read your CSS and instantly understand the layout — no mental math required.

---

## 10. Implicit vs Explicit Grid

The **explicit grid** is what you define with `grid-template-columns` and `grid-template-rows`.

The **implicit grid** is what Grid creates automatically when items overflow your defined rows/columns.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  /* No rows defined! */
}

/* If you add 9 items, Grid automatically creates 3 rows */
```

### Controlling Implicit Rows

By default, implicit rows are as tall as their content. Change this with `grid-auto-rows`:

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 200px;       /* Every auto-created row is 200px */
}
```

### `minmax()` — The Essential Function

Hard-coding row heights is fragile. Use `minmax()` to set a minimum and let rows grow:

```css
.container {
  grid-auto-rows: minmax(150px, auto);
  /* Rows are at least 150px tall, but grow to fit content */
}
```

> **💡 Tip:** `grid-auto-rows: minmax(150px, auto)` is the standard pattern for card grids. Cards are never too small but never clip content.

---

## 11. Auto-Fill and Auto-Fit — Responsive Without Media Queries

This is arguably the most powerful Grid feature. You can build fully responsive layouts with a single line of CSS.

### `auto-fill`

Creates as many columns as fit in the container:

```css
.container {
  display: grid;
  grid-template-columns: repeat(auto-fill, 200px);
  /* On a 700px wide container: 3 columns of 200px + 100px empty space */
}
```

### `auto-fit`

Same as `auto-fill`, but collapses empty tracks — items stretch to fill the row:

```css
.container {
  display: grid;
  grid-template-columns: repeat(auto-fit, 200px);
  /* On a 700px wide container: 3 columns stretch slightly to fill width */
}
```

### The Magic Combination: `auto-fill` + `minmax()`

This is the single most useful CSS Grid pattern ever written:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}
```

**What this does:**
- Creates as many columns as fit
- Each column is at least `280px` wide
- Columns grow equally to fill available space
- On a small screen → 1 column; medium → 2 columns; large → 3+ columns
- **Zero media queries needed**

> **💡 Tip:** Replace `280px` with your desired minimum card width and this pattern works for virtually any card/gallery/product grid.

---

## 12. Alignment

Grid has a rich alignment system. There are two axes to think about:

- **Justify** = horizontal (inline) axis
- **Align** = vertical (block) axis

### Aligning the Entire Grid Content

```css
.container {
  /* Move all content within the container */
  justify-content: start | end | center | stretch | space-between | space-around | space-evenly;
  align-content:   start | end | center | stretch | space-between | space-around | space-evenly;

  /* Shorthand */
  place-content: center;           /* centers both axes */
  place-content: center space-between; /* align then justify */
}
```

### Aligning Items Within Their Cells

```css
.container {
  justify-items: start | end | center | stretch; /* default: stretch */
  align-items:   start | end | center | stretch; /* default: stretch */

  /* Shorthand: align then justify */
  place-items: center;       /* perfectly center ALL items in their cells */
}
```

### Aligning a Single Item

Override the container defaults on individual items:

```css
.special-item {
  justify-self: center;
  align-self: end;

  /* Shorthand */
  place-self: end center;
}
```

### The Holy Grail: True Centering

Centering something both horizontally and vertically used to require hacks. With Grid, it's two words:

```css
.container {
  display: grid;
  place-items: center;
}
/* That's it. The child is perfectly centered. */
```

---

## 13. Nesting Grids

Any grid item can itself become a grid container. There's no limit to nesting depth.

```css
.page {
  display: grid;
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
}

/* The main content area is ALSO a grid */
.main {
  grid-area: main;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 24px;
}
```

> **💡 Tip:** `subgrid` (now well-supported) lets a nested grid share its parent's track sizing. Useful for making card content align across a row.
> ```css
> .card-grid { display: grid; grid-template-columns: repeat(3, 1fr); }
> .card { display: grid; grid-template-rows: subgrid; grid-row: span 3; }
> ```

---

## 14. Common Real-World Patterns

### Pattern 1: Classic Page Layout

```css
body {
  display: grid;
  grid-template-columns: 260px 1fr;
  grid-template-rows: 60px 1fr 60px;
  grid-template-areas:
    "header  header"
    "sidebar content"
    "footer  footer";
  min-height: 100vh;
  gap: 0;
}

header  { grid-area: header; }
aside   { grid-area: sidebar; }
main    { grid-area: content; }
footer  { grid-area: footer; }
```

---

### Pattern 2: Responsive Card Grid

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}
```

---

### Pattern 3: Feature Section (Image + Text Side-by-Side)

```css
.feature {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: center;
}

/* Alternate: flip image and text on even sections */
.feature:nth-child(even) .feature__image {
  order: 2;
}
```

---

### Pattern 4: Magazine / Editorial Layout

```css
.magazine {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 16px;
}

.hero-article { grid-column: 1 / 5; grid-row: 1 / 3; }
.side-article { grid-column: 5 / 7; }
.bottom-article { grid-column: span 2; }
```

---

### Pattern 5: Centered Content with Max Width

```css
.page-wrapper {
  display: grid;
  grid-template-columns: 1fr min(1200px, 100%) 1fr;
}

.page-wrapper > * {
  grid-column: 2; /* Everything stays in the center column */
}

.full-bleed {
  grid-column: 1 / -1; /* This item breaks out to full width */
}
```

> This pattern (sometimes called the "full-bleed layout") is excellent for blog posts or landing pages where most content is constrained, but hero images span edge-to-edge.

---

### Pattern 6: Equal-Height Card Rows

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 1fr; /* All rows same height */
  gap: 20px;
}
```

---

### Pattern 7: Sticky Sidebar Layout

```css
.layout {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 32px;
  align-items: start; /* Prevents sidebar from stretching to content height */
}

.sidebar {
  position: sticky;
  top: 20px;
}
```

---

## 15. Tips, Tricks & Gotchas

### ✅ Use Browser DevTools

Every modern browser has a Grid inspector. In Chrome/Firefox DevTools:
- Click the grid badge next to a `display: grid` element
- Overlay shows line numbers, names, and gaps visually
- This is invaluable for debugging

### ✅ `auto` vs `1fr`

- `auto` = shrinks/grows to fit content
- `1fr` = takes a fraction of available space

```css
/* Sidebar sizes to content, main takes the rest */
grid-template-columns: auto 1fr;

/* Both columns share space equally */
grid-template-columns: 1fr 1fr;
```

### ✅ Use `minmax(0, 1fr)` Instead of `1fr` for Overflow

`1fr` has a hidden minimum size of `auto`, which can cause overflow with long text or wide content. Use `minmax(0, 1fr)` to allow the column to shrink below its content size:

```css
/* Safer for columns that might contain wide content */
grid-template-columns: 300px minmax(0, 1fr);
```

### ✅ Grid Shorthand

The `grid` shorthand can express rows/columns/areas in one property, but it's verbose. Stick to the individual properties while learning.

### ⚠️ Grid Only Affects Direct Children

`display: grid` only controls **immediate children**. Grandchildren are not grid items.

```html
<div class="grid">        <!-- grid container -->
  <div class="item">      <!-- grid item ✓ -->
    <p>Text</p>           <!-- NOT a grid item ✗ -->
  </div>
</div>
```

### ⚠️ `gap` Doesn't Work Outside Grid/Flex

`gap` only works inside `display: grid` or `display: flex`. It has no effect on regular block elements.

### ⚠️ Percentage Rows Can Be Tricky

Percentage heights only work if the container has an explicit height. If `grid-template-rows: 50%` isn't working, give the container `height: 100vh` or a fixed height.

### ✅ Grid Items Ignore `float` and `vertical-align`

`float` and `vertical-align` have no effect on grid items. Use Grid's alignment properties instead.

### ✅ Debugging Empty Space

If you see unexpected gaps, check for:
1. Items that were explicitly placed, leaving holes behind
2. `grid-auto-flow: dense` can fill those holes (items may reorder visually)

```css
.container {
  grid-auto-flow: dense; /* Pack items in to fill holes */
}
```

---

## 16. Quick Reference Cheat Sheet

### Container Properties

| Property | What it does |
|---|---|
| `display: grid` | Activates Grid layout |
| `grid-template-columns` | Defines column sizes |
| `grid-template-rows` | Defines row sizes |
| `grid-template-areas` | Names areas with text |
| `gap` | Space between cells |
| `grid-auto-rows` | Size for implicit rows |
| `grid-auto-columns` | Size for implicit columns |
| `grid-auto-flow` | Direction items auto-place (`row`, `column`, `dense`) |
| `justify-items` | Align items horizontally in cells |
| `align-items` | Align items vertically in cells |
| `place-items` | Shorthand for align + justify items |
| `justify-content` | Align whole grid horizontally in container |
| `align-content` | Align whole grid vertically in container |
| `place-content` | Shorthand for align + justify content |

### Item Properties

| Property | What it does |
|---|---|
| `grid-column` | Start/end column lines (`1 / 3`) |
| `grid-row` | Start/end row lines (`1 / 3`) |
| `grid-area` | Named area or shorthand for row/column |
| `justify-self` | Override horizontal alignment for this item |
| `align-self` | Override vertical alignment for this item |
| `place-self` | Shorthand for align + justify self |

### Key Functions & Units

| Syntax | Meaning |
|---|---|
| `fr` | Fraction of available space |
| `repeat(n, size)` | Repeat a track size n times |
| `minmax(min, max)` | Track is at least min, at most max |
| `auto-fill` | Fill row with as many columns as fit |
| `auto-fit` | Same, but collapse empty tracks |
| `min-content` | As small as the smallest piece of content |
| `max-content` | As large as needed to avoid wrapping |
| `fit-content(value)` | Clamp between min-content and value |

### The Patterns You'll Use 80% of the Time

```css
/* Equal columns */
grid-template-columns: repeat(3, 1fr);

/* Sidebar layout */
grid-template-columns: 260px 1fr;

/* Responsive cards (no media queries!) */
grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));

/* Flexible rows that never clip content */
grid-auto-rows: minmax(150px, auto);

/* Full-width item */
grid-column: 1 / -1;

/* Perfect centering */
display: grid; place-items: center;
```

---

## What to Practice Next

1. **Build a page layout** using `grid-template-areas` with a header, sidebar, main, and footer
2. **Build a card grid** using `auto-fill` + `minmax()` and resize your browser window
3. **Build a magazine layout** with some cards spanning 2 columns
4. **Open DevTools** on any website and inspect their Grid — seeing real-world usage accelerates learning enormously

Happy gridding! 🎉
