# 📗 CSS in Depth — Exercise Book
## Hands-On Practice for Every Topic

---

> **Companion to:** Mini-Book 2 — CSS in Depth  
> **Level:** Beginner → Intermediate  
> **How to use this book:** Each exercise set matches a chapter. Try the exercise yourself first — read the hints if you get stuck — then check the solution and read the explanation carefully, even if you got it right.

---

## 📋 How Each Exercise Is Structured

Every exercise follows this format:

1. **🎯 Goal** — What you will build and what concept it trains.
2. **📋 Requirements** — The specific things your solution must do.
3. **💡 Hints** — Gentle nudges without giving away the answer.
4. **🪜 Step-by-Step Guidance** — A breakdown of how to approach the problem.
5. **✅ Full Solution** — Complete HTML + CSS with working code.
6. **🔍 Why It Works** — Detailed explanation of every decision.

---

---

# Exercise Set 1 — CSS Basics: Writing Your First Styles

---

## Exercise 1.1 — Your First Styled Page

### 🎯 Goal
Get comfortable writing CSS rules and linking an external stylesheet. You'll style a simple page with headings and paragraphs.

### 📋 Requirements
- Create two files: `index.html` and `style.css`.
- Link the stylesheet correctly.
- Make the `<h1>` dark navy (`#1a1a3e`), large (2.5rem), and centered.
- Make `<h2>` a medium blue (`#2563eb`).
- Make `<p>` dark gray (`#444`) with a font size of 1rem and line-height 1.7.
- Give the `<body>` a soft off-white background (`#f5f7fa`).

### 💡 Hints
- The `<link>` tag goes inside the `<head>`.
- `rel="stylesheet"` and `href="style.css"` are both required on the link tag.
- `text-align: center` centers text horizontally.
- `line-height` accepts a unitless number — `1.7` means 1.7 times the font size.

### 🪜 Step-by-Step Guidance
1. Create `index.html` with the standard HTML boilerplate.
2. Add a `<link>` tag in the `<head>` pointing to `style.css`.
3. Add a `<body>` with one `<h1>`, two `<h2>` elements, and three `<p>` elements.
4. Open `style.css` and write one rule per element.
5. For each rule, only add the properties listed in the requirements.
6. Open `index.html` in a browser. If styles don't apply, check the `<link>` path.

### ✅ Full Solution

**index.html**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Styled Page</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Welcome to CSS</h1>
  <h2>What Is CSS?</h2>
  <p>CSS stands for Cascading Style Sheets. It controls how HTML elements look on screen.</p>
  <h2>Why Use CSS?</h2>
  <p>Without CSS, every webpage would look like a plain text document — black text on a white background.</p>
  <p>CSS lets you add colors, choose fonts, create layouts, and make the web beautiful.</p>
</body>
</html>
```

**style.css**
```css
body {
  background-color: #f5f7fa;
}

h1 {
  color: #1a1a3e;
  font-size: 2.5rem;
  text-align: center;
}

h2 {
  color: #2563eb;
}

p {
  color: #444444;
  font-size: 1rem;
  line-height: 1.7;
}
```

### 🔍 Why It Works

**The `<link>` tag:** The browser needs to know where your CSS file is. The `rel="stylesheet"` attribute tells it this is a stylesheet (not some other kind of link), and `href="style.css"` is the path to the file. Since both files are in the same folder, just the filename is enough.

**Why `font-size: 2.5rem` and not `40px`?** `rem` is relative to the root font size (usually 16px), so `2.5rem = 40px`. Using `rem` instead of `px` for font sizes is better practice because it respects the user's browser font size preferences — if someone has set their browser to use larger text for readability, `rem` scales with that, but `px` does not.

**Why `line-height: 1.7` without a unit?** A unitless line-height is a multiplier of the font size. `1.7` means the line height is 1.7 times the font size. This is better than `line-height: 27.2px` because if the font size ever changes, the line height scales proportionally. Values between 1.5 and 1.8 are ideal for body text readability.

---

## Exercise 1.2 — Classes and Multiple Elements

### 🎯 Goal
Practice using class selectors to apply the same style to different element types, and multiple classes on one element.

### 📋 Requirements
- Create a page with a mix of `<p>` and `<div>` elements.
- Create a class called `.highlight` that gives a yellow background (`#fff9c4`) and slightly bold text.
- Create a class called `.muted` that makes text light gray (`#999`).
- Create a class called `.large-text` that sets font size to 1.3rem.
- Apply `.highlight` to one paragraph and one div.
- Apply both `.muted` and `.large-text` to one element at the same time.

### 💡 Hints
- Class names in CSS start with a dot: `.highlight { }`.
- In HTML, apply a class with the `class=""` attribute.
- To apply multiple classes: `class="muted large-text"` (separate with a space).
- A class can be applied to any HTML element — not just one type.

### 🪜 Step-by-Step Guidance
1. Write the three CSS classes first, then build the HTML.
2. For each requirement, think: "which class(es) does this element need?"
3. For the dual-class element, just list both names in the `class` attribute.

### ✅ Full Solution

**style.css**
```css
.highlight {
  background-color: #fff9c4;
  font-weight: 600;
}

.muted {
  color: #999999;
}

.large-text {
  font-size: 1.3rem;
}
```

**index.html**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Classes Exercise</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <p>This is a normal paragraph with no special styling.</p>

  <p class="highlight">
    This paragraph is highlighted — it has a yellow background and is slightly bold.
  </p>

  <div class="highlight">
    This div is also highlighted. Same class, different element type — CSS doesn't care.
  </div>

  <p class="muted">This text is muted — it's light gray, for secondary information.</p>

  <p class="muted large-text">
    This paragraph has TWO classes applied. It is both muted (gray) AND large (1.3rem).
  </p>
</body>
</html>
```

### 🔍 Why It Works

**Classes are reusable by design.** The whole point of a class is that you write the style once and apply it anywhere. Notice how `.highlight` works the same whether it's on a `<p>` or a `<div>` — the element type doesn't matter. This is the power of classes over element selectors.

**Multiple classes stack.** When you write `class="muted large-text"`, the browser applies *both* `.muted` and `.large-text` to that element. Both sets of properties are combined. This is like snapping Lego blocks together — each class adds its piece.

**Why `.highlight` uses `font-weight: 600` instead of `bold`?** Both work, but `600` is a numeric value — more precise and more consistent across different fonts. `bold` is equivalent to `700`. `600` is "semi-bold" — slightly bold without being heavy, which looks more refined in a highlight context.

---

---

# Exercise Set 2 — Selectors in Practice

---

## Exercise 2.1 — The Selector Challenge

### 🎯 Goal
Practice targeting elements with different selector types without touching the HTML structure.

### 📋 Requirements
Given this fixed HTML (do not change it):

```html
<body>
  <nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
  </nav>

  <article>
    <h2>My Article</h2>
    <p>This is the first paragraph of my article.</p>
    <p>This is the second paragraph. It should look different from the first.</p>
    <ul>
      <li>Item one</li>
      <li>Item two</li>
      <li>Item three</li>
    </ul>
  </article>
</body>
```

Write CSS that:
1. Makes all `<a>` tags inside `<nav>` dark gray, no underline, displayed inline-block with 10px 18px padding.
2. On hover, those nav links turn blue (`#3a86ff`) with a light blue background (`#eff6ff`).
3. Makes the `<h2>` inside `<article>` dark blue.
4. Makes only the **first** `<p>` inside article bold (use a pseudo-class).
5. Makes every **other** list item (`<li>`) have a light gray background (`#f5f5f5`).

### 💡 Hints
- The descendant selector `nav a` targets `<a>` elements inside `<nav>`.
- `:hover` is a pseudo-class applied after a selector: `nav a:hover`.
- `:first-child` targets the first child element.
- `:nth-child(even)` or `:nth-child(odd)` targets alternating elements.

### ✅ Full Solution

```css
/* 1. Nav links */
nav a {
  color: #333333;
  text-decoration: none;
  display: inline-block;
  padding: 10px 18px;
}

/* 2. Nav links on hover */
nav a:hover {
  color: #3a86ff;
  background-color: #eff6ff;
  border-radius: 4px;
}

/* 3. Article heading */
article h2 {
  color: #1e3a8a;
}

/* 4. First paragraph only */
article p:first-child {
  font-weight: bold;
}

/* 5. Alternating list items */
li:nth-child(even) {
  background-color: #f5f5f5;
}
```

### 🔍 Why It Works

**`nav a` vs just `a`:** Writing just `a` would style *all* links on the page — including any links inside article content. Using the descendant selector `nav a` limits the styling to links that are inside the `<nav>`. This is more precise and safer.

**`nav a:hover` — chaining pseudo-classes:** The selector `nav a:hover` reads as: "a link (`a`) that is inside a nav (`nav`) AND that is currently being hovered (`:hover`)." Pseudo-classes just add a condition to your selector.

**`article p:first-child`:** This targets a `<p>` that is the first child inside `<article>`. The key insight: `:first-child` checks the element's *position among its siblings*, not just "the first p in the article." Since `<h2>` comes first, `p:first-child` would normally not match. But here the `<p>` *is* the first `<p>` sibling of its kind — wait, actually `:first-child` checks if it's the first child regardless of type. Since `<h2>` is the first child, `p:first-child` would not match here! The correct selector would be `article p:first-of-type`. 

> **This is a great learning moment:** `:first-child` means "first child of its parent, regardless of type." `:first-of-type` means "first element of this specific tag type." For the exercise as written, `article p:first-of-type` is actually the correct and precise selector. Many beginners confuse these two — now you know the difference.

**`li:nth-child(even)`:** `nth-child` accepts several values: a number (`nth-child(3)` = the 3rd), `even` (2nd, 4th, 6th…), `odd` (1st, 3rd, 5th…), or a formula like `2n+1`. For alternating row colors (the "zebra stripe" pattern), `even` and `odd` are the clearest to read.

---

---

# Exercise Set 3 — Colors and Backgrounds

---

## Exercise 3.1 — Color Formats

### 🎯 Goal
Practice using different color formats and understand when each is useful.

### 📋 Requirements
Create a page with four colored boxes, each 200×120px, demonstrating a different color format:
- Box 1: A red color using a **named color**.
- Box 2: A blue color using a **hex code**.
- Box 3: A green color using **RGB**.
- Box 4: A purple color using **RGBA** at 60% opacity, on a dark background so the transparency is visible.

Each box should have centered white text with the color format written inside.

### 💡 Hints
- You'll need `display: flex` or `inline-block` to put boxes side by side.
- Use `width`, `height`, and the box model to size the boxes.
- `display: flex; align-items: center; justify-content: center;` centers content inside a box.
- For the RGBA box, give the parent/body a dark background to make the transparency visible.

### ✅ Full Solution

**index.html**
```html
<body>
  <div class="row">
    <div class="box named">Named Color<br><code>tomato</code></div>
    <div class="box hex">Hex Color<br><code>#1d4ed8</code></div>
    <div class="box rgb">RGB Color<br><code>rgb(22, 163, 74)</code></div>
    <div class="box rgba">RGBA Color<br><code>rgba(147, 51, 234, 0.6)</code></div>
  </div>
</body>
```

**style.css**
```css
body {
  background-color: #1a1a2e;
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
}

.row {
  display: flex;
  gap: 16px;
}

.box {
  width: 200px;
  height: 120px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 0.9rem;
  text-align: center;
  border-radius: 8px;
  line-height: 1.6;
}

.named { background-color: tomato; }
.hex   { background-color: #1d4ed8; }
.rgb   { background-color: rgb(22, 163, 74); }
.rgba  { background-color: rgba(147, 51, 234, 0.6); }

code {
  font-size: 0.75rem;
  opacity: 0.85;
}
```

### 🔍 Why It Works

**Named colors are for clarity, not precision.** Colors like `tomato`, `steelblue`, `coral`, or `goldenrod` are memorable and self-documenting in your code. Great for prototyping or when the exact shade doesn't matter.

**Hex codes are the professional standard.** Design tools like Figma export colors as hex. They're compact and precise. `#1d4ed8` — two digits each for red, green, blue in hexadecimal (base-16, where a=10, f=15). It looks cryptic at first, but you get a feel for ranges: `#ff0000` is pure red, `#000000` is black, `#ffffff` is white.

**RGBA shines for overlays.** The `a` (alpha) channel makes RGBA uniquely useful. When you put `rgba(147, 51, 234, 0.6)` on a dark background, you can literally *see through* the box to the background beneath — this is impossible with hex or named colors. This is the go-to technique for modal backdrops, frosted glass effects, and image overlays.

**Why is the body also a flex container here?** Setting `display: flex; justify-content: center; align-items: center; min-height: 100vh` on `<body>` is a common trick to center content both horizontally and vertically on the full page — great for demos and landing pages.

---

## Exercise 3.2 — Background Images and Gradients

### 🎯 Goal
Build a hero section with a real background image that covers the area, and a gradient overlay to make text readable.

### 📋 Requirements
- A `<section>` that is at least 70vh tall.
- A background image (use a free one from `https://picsum.photos/1400/800`).
- The image must cover the section fully (`cover`), be centered, and not repeat.
- A semi-transparent dark overlay on top of the image (use a gradient or pseudo-element).
- White centered text: a heading and a short subtitle readable over the image.

### 💡 Hints
- You can layer a gradient *over* a background image using multiple background values separated by commas.
- The syntax is: `background: linear-gradient(...), url(...)`.
- The first value in the list sits on top, the later values sit below.
- Use `position: relative` and `z-index` if you use a pseudo-element approach.

### ✅ Full Solution

**index.html**
```html
<section class="hero">
  <div class="hero-content">
    <h1>The Mountains Are Calling</h1>
    <p>Explore the world's most breathtaking landscapes.</p>
    <button class="btn">Plan Your Trip</button>
  </div>
</section>
```

**style.css**
```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.hero {
  min-height: 70vh;
  background:
    linear-gradient(
      to bottom,
      rgba(0, 0, 0, 0.1) 0%,
      rgba(0, 0, 0, 0.6) 100%
    ),
    url('https://picsum.photos/1400/800') center / cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.hero-content {
  color: white;
  padding: 24px;
}

.hero-content h1 {
  font-size: 3rem;
  font-weight: 800;
  margin-bottom: 12px;
  letter-spacing: -0.02em;
}

.hero-content p {
  font-size: 1.25rem;
  opacity: 0.9;
  margin-bottom: 24px;
}

.btn {
  display: inline-block;
  padding: 14px 32px;
  background-color: white;
  color: #1a1a2e;
  font-weight: 700;
  border-radius: 4px;
  cursor: pointer;
  border: none;
  font-size: 1rem;
}

.btn:hover {
  background-color: #f0f0f0;
}
```

### 🔍 Why It Works

**The layered background trick:** CSS lets you stack multiple backgrounds. The order matters: the first value is painted on top, and the rest go below it. So writing:

```css
background: linear-gradient(...), url('image.jpg');
```

...puts the gradient on top of the image. By making the gradient semi-transparent (using `rgba`), you can see the image through it — while the gradient darkens the bottom, making white text readable over any image.

**`center / cover no-repeat` shorthand:** This is a compact version of three separate properties:
- `background-position: center`
- `background-size: cover`
- `background-repeat: no-repeat`

You can combine them after the `url()` using the shorthand `url(...) position / size repeat`.

**The gradient direction:** `to bottom` means the gradient flows from top to bottom. Starting at `rgba(0,0,0,0.1)` (barely dark) and ending at `rgba(0,0,0,0.6)` (noticeably dark) creates a natural vignette — the top of the image stays bright, the bottom darkens to ensure the text at the bottom is always readable. This is the same technique used on almost every professional hero image on the web.

---

---

# Exercise Set 4 — Typography

---

## Exercise 4.1 — A Styled Blog Post

### 🎯 Goal
Apply a full set of typography styles to make a blog article look polished and readable.

### 📋 Requirements
Style a blog post with:
- Body: `'Georgia', serif`, 16px base, `#333` color, line-height 1.7.
- `<h1>`: large (2.25rem), dark (`#111`), tight line-height (1.2), small negative letter-spacing (-0.02em).
- `<h2>`: 1.4rem, slightly bold (600), color `#222`.
- `<p>`: 1rem, `#444`, with 1.2em of bottom margin to separate paragraphs.
- A `.meta` class for the post date/author: 0.85rem, gray (`#888`), uppercase letters with 0.08em letter-spacing.
- Links: `#2563eb`, no underline, but underline on hover.

### 💡 Hints
- Set global styles on `body` first — most will be inherited by children.
- `letter-spacing: -0.02em` means the letters are slightly closer than normal — common on large headings to look more professional.
- `text-transform: uppercase` works together with `letter-spacing` for a refined label look.
- Use `margin-bottom` (not `margin-top`) on paragraphs as a convention — "push from below."

### ✅ Full Solution

```css
/* ---- Base ---- */
body {
  font-family: 'Georgia', serif;
  font-size: 16px;
  line-height: 1.7;
  color: #333333;
  background-color: #fafafa;
  padding: 40px 20px;
}

/* ---- Container ---- */
.article {
  max-width: 680px;
  margin: 0 auto;
  background: white;
  padding: 48px;
  border-radius: 4px;
}

/* ---- Headings ---- */
h1 {
  font-size: 2.25rem;
  color: #111111;
  line-height: 1.2;
  letter-spacing: -0.02em;
  margin-bottom: 8px;
}

h2 {
  font-size: 1.4rem;
  font-weight: 600;
  color: #222222;
  margin-top: 40px;
  margin-bottom: 12px;
}

/* ---- Meta info ---- */
.meta {
  font-size: 0.85rem;
  color: #888888;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 32px;
  font-family: Arial, sans-serif;
}

/* ---- Paragraphs ---- */
p {
  font-size: 1rem;
  color: #444444;
  margin-bottom: 1.2em;
}

/* ---- Links ---- */
a {
  color: #2563eb;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}
```

```html
<div class="article">
  <h1>The Art of Writing Clean CSS</h1>
  <p class="meta">June 12, 2024 &nbsp;·&nbsp; By Alex Morgan &nbsp;·&nbsp; 5 min read</p>
  <p>Good CSS is not just CSS that works — it is CSS that is clear, organized, and easy to change. When you sit down six months later and need to update your layout, well-written CSS feels like a well-organized kitchen: everything is where you expect it to be.</p>
  <h2>Start With a Reset</h2>
  <p>Every browser applies its own default styles. To avoid fighting these inconsistencies, start every project with a small reset: remove margins, set box-sizing, and define your base font size. This gives you a clean, predictable canvas.</p>
  <p>A good reset is not about removing all browser styles — it is about taking control. You want to be the one making styling decisions, not the browser.</p>
  <h2>Use Variables for Everything</h2>
  <p>CSS custom properties (variables) are one of the most powerful tools available. Define your <a href="#">color palette</a>, spacing scale, and font sizes once, at the top of your stylesheet, and reference them everywhere.</p>
</div>
```

### 🔍 Why It Works

**`max-width: 680px; margin: 0 auto` on the article:** This is the reading width pattern. Research shows that lines with 60–80 characters are the most comfortable to read. 680px in a 16px font gives approximately that character count. `margin: 0 auto` centers the article horizontally. Together, these two lines create the "newspaper column" effect used on every good blog.

**`letter-spacing: -0.02em` on the heading:** Large headings at 2+ rem often look slightly too spread out. A tiny negative letter-spacing (`-0.02em`) tightens the letterforms, making the heading feel more designed and less like browser default output. Major websites (Medium, Stripe, Apple) all do this on their display headings.

**`text-transform: uppercase` + `letter-spacing: 0.08em` on `.meta`:** This is the classic "small caps" effect in CSS. Uppercase letters at small sizes look cramped by default — adding wide letter-spacing (0.06–0.12em) fixes that. Combined, it creates a refined label appearance used for bylines, categories, and timestamps on professional editorial sites.

**`font-family: Arial` on `.meta` overriding the `body` serif:** The meta information (date, author, category) is UI, not editorial content. Using a sans-serif font for this small text creates a clear visual distinction between content (serif) and metadata (sans-serif). This is a subtle but professional design touch.

---

---

# Exercise Set 5 — The Box Model

---

## Exercise 5.1 — Building Cards With the Box Model

### 🎯 Goal
Really feel how margin, padding, border, and `box-sizing` interact by building and tweaking cards.

### 📋 Requirements
Build a row of three product cards. Each card must:
- Be exactly 280px wide.
- Have 24px padding inside.
- Have a 1px solid light gray border (`#e5e7eb`).
- Have 8px border-radius.
- Have 16px gap/margin between cards.
- Contain: a product name (heading), a short description, and a price.
- NOT exceed 280px width regardless of the padding — use `box-sizing: border-box`.

Additionally, add a "Featured" card that is slightly different:
- 2px solid primary blue border.
- A blue badge in the top corner (use relative + absolute positioning or a simple approach).

### 💡 Hints
- Always include `* { box-sizing: border-box; }` first.
- Without it, `width: 280px` + `padding: 24px` would make the card 328px wide.
- Use `display: flex` on the container to lay cards in a row.
- For the badge, absolute positioning inside a relatively positioned card works well.

### ✅ Full Solution

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, sans-serif;
  background-color: #f3f4f6;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 48px 24px;
  min-height: 100vh;
}

.card-row {
  display: flex;
  gap: 16px;
  align-items: flex-start;
}

/* BASE CARD */
.card {
  width: 280px;
  padding: 24px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  background-color: white;
  position: relative; /* Needed for the badge to position itself inside */
}

.card h3 {
  font-size: 1.1rem;
  color: #111827;
  margin-bottom: 8px;
}

.card p {
  font-size: 0.9rem;
  color: #6b7280;
  line-height: 1.5;
  margin-bottom: 16px;
}

.card .price {
  font-size: 1.4rem;
  font-weight: 700;
  color: #111827;
}

/* FEATURED CARD VARIANT */
.card.featured {
  border: 2px solid #3b82f6;
}

/* BADGE */
.badge {
  position: absolute;
  top: -1px;    /* Slightly outside the card border at the top */
  right: 16px;
  background-color: #3b82f6;
  color: white;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 4px 10px;
  border-radius: 0 0 6px 6px; /* Only bottom corners rounded — looks like a tag hanging down */
}
```

```html
<div class="card-row">
  <div class="card">
    <h3>Basic Plan</h3>
    <p>Perfect for individuals getting started with our platform.</p>
    <div class="price">$9/mo</div>
  </div>

  <div class="card featured">
    <div class="badge">Featured</div>
    <h3>Pro Plan</h3>
    <p>Everything in Basic, plus advanced features and priority support.</p>
    <div class="price">$29/mo</div>
  </div>

  <div class="card">
    <h3>Enterprise Plan</h3>
    <p>Unlimited access for large teams with custom integrations.</p>
    <div class="price">$99/mo</div>
  </div>
</div>
```

### 🔍 Why It Works

**`box-sizing: border-box` is the hero here.** Without it:
- Card: `width: 280px` + `padding: 24px` × 2 sides + `border: 1px` × 2 sides = 330px actual width.
- With `border-box`: The card is exactly 280px. The padding and border are carved from *inside* that 280px, not added outside.

This is why you should always add `* { box-sizing: border-box; }` to every project. It makes CSS sizing match your intuitive expectations.

**Why `position: relative` on `.card`?** The badge uses `position: absolute`. Absolute elements position themselves relative to their nearest *positioned* ancestor (one with a `position` value other than `static`). By adding `position: relative` to the card, we create a "positioning context." Without it, the badge would fly up to position itself relative to the entire page instead of the card.

**The badge's `border-radius: 0 0 6px 6px`:** The four values of `border-radius` go clockwise: top-left, top-right, bottom-right, bottom-left. Setting the top corners to `0` and the bottom corners to `6px` makes the badge look like a little tag hanging from the top of the card — a common and elegant UI pattern. The `top: -1px` slightly overlaps it with the card border, making it look attached.

**`.card.featured` (no space):** Two selectors joined with no space means "an element that has BOTH classes." `.card.featured` matches `<div class="card featured">`. This is more specific than just `.featured`, which is correct — you only want to override the border when the element is specifically a card that is also featured.

---

## Exercise 5.2 — The Margin Collapse Trap

### 🎯 Goal
Discover and understand margin collapsing by observing it and knowing how to work around it.

### 📋 Requirements
1. Create two stacked `<div>` boxes. The first has `margin-bottom: 40px`. The second has `margin-top: 30px`. Measure (visually or with DevTools) the gap between them. It should be 40px, not 70px.
2. Explain why in a comment in your CSS file.
3. Find two techniques to prevent the collapse and demonstrate one.

### 💡 Hints
- Margin collapse only happens **vertically** (top/bottom margins), never horizontally.
- It also only happens when margins are adjacent — no border or padding separating them.
- Techniques to stop it: add `padding` or `border` to the parent, use `overflow: hidden` on the parent, or use a flex/grid container (they don't collapse).

### ✅ Full Solution

```css
/* PART 1 — Demonstrating collapse */
.box {
  width: 300px;
  height: 80px;
  background-color: steelblue;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: Arial, sans-serif;
}

.box-1 {
  background-color: #3b82f6;
  margin-bottom: 40px;
}

.box-2 {
  background-color: #10b981;
  margin-top: 30px;
}

/*
  EXPLANATION (this is a CSS comment):
  The gap between box-1 and box-2 is 40px — not 70px.
  This is called margin collapsing. When two vertical margins meet,
  only the LARGER of the two is used. The smaller one is absorbed.
  Think of it like magnets that overlap instead of adding up.
  
  This ONLY happens with vertical (top/bottom) margins.
  Horizontal margins NEVER collapse.
*/

/* PART 2 — Preventing collapse */

/* Technique: wrap in a flex container
   Flex containers do NOT collapse the margins of their children. */
.no-collapse-wrapper {
  display: flex;
  flex-direction: column; /* Stack children vertically */
}

/* Now the full 70px (40+30) gap will appear */
```

```html
<h3>With Margin Collapse (gap = 40px, not 70px):</h3>
<div class="box box-1">Box 1 — margin-bottom: 40px</div>
<div class="box box-2">Box 2 — margin-top: 30px</div>

<hr style="margin: 40px 0;">

<h3>Without Margin Collapse (gap = 70px, full amount):</h3>
<div class="no-collapse-wrapper">
  <div class="box box-1">Box 1 — margin-bottom: 40px</div>
  <div class="box box-2">Box 2 — margin-top: 30px</div>
</div>
```

### 🔍 Why It Works

**Why does margin collapsing exist at all?** It was designed for text flow. If you have 10 paragraphs each with `margin-bottom: 16px` and `margin-top: 16px`, without collapsing you'd get 32px gaps between every paragraph. Collapsing means you always get a consistent 16px gap regardless of how you've set the margins. It's a feature — but it surprises beginners when they first hit it.

**The flex container fix:** Flex containers establish a "formatting context" — a new, isolated layout environment for their children. Inside a flex container, margin collapsing doesn't happen because the rules of the formatting context prevent it. This is also true for `display: grid`. When you're confused about why margins aren't behaving, checking if you're in a flex/grid context often solves it.

---

---

# Exercise Set 6 — The Display Property

---

## Exercise 6.1 — Navigation Bar With Inline-Block

### 🎯 Goal
Build a horizontal navigation bar by changing the display of list items, practicing the key differences between block, inline, and inline-block.

### 📋 Requirements
- Use an `<ul>` with `<li>` items (they are `block` by default, stacking vertically).
- Transform the list into a horizontal navigation bar.
- Each nav link should be clickable with generous padding (12px 20px).
- Show a bottom border under the active item.
- On hover, show a background color change.
- The whole nav should be centered on the page.

### 💡 Hints
- `list-style: none` removes the bullet points.
- `<li>` elements are `block` — you need to change their display to put them in a row.
- `display: inline-block` lets them sit horizontally but still accept padding.
- `text-align: center` on a parent centers inline/inline-block children.
- Links (`<a>`) inside the `<li>` need `display: block` to make the full area clickable.

### ✅ Full Solution

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, sans-serif;
  background-color: #f8fafc;
}

nav {
  background-color: white;
  border-bottom: 1px solid #e5e7eb;
  text-align: center; /* Centers the inline-block list items */
}

nav ul {
  list-style: none; /* Remove bullet points */
  padding: 0;
  margin: 0;
}

nav ul li {
  display: inline-block; /* Side by side instead of stacked */
}

nav ul li a {
  display: block; /* Makes the entire cell clickable, not just the text */
  padding: 16px 20px;
  color: #374151;
  text-decoration: none;
  font-size: 0.95rem;
  font-weight: 500;
  border-bottom: 3px solid transparent; /* Invisible border — reserves space */
}

nav ul li a:hover {
  background-color: #f3f4f6;
  color: #1d4ed8;
}

nav ul li a.active {
  color: #1d4ed8;
  border-bottom-color: #1d4ed8; /* Only the bottom border becomes visible */
}
```

```html
<nav>
  <ul>
    <li><a href="#" class="active">Home</a></li>
    <li><a href="#">Products</a></li>
    <li><a href="#">Pricing</a></li>
    <li><a href="#">Blog</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
</nav>
```

### 🔍 Why It Works

**Why change `<li>` to `inline-block` instead of `inline`?** The `<li>` elements need padding to create clickable areas. `inline` elements do not respond to vertical (top/bottom) padding correctly — they can't contribute to the height of the navigation bar. `inline-block` sits in a line like `inline`, but also accepts all box model properties including height and all padding. This is exactly the use case `inline-block` was designed for.

**Why set `display: block` on the `<a>` inside the `<li>`?** Without this, only the text of the link is clickable. By making the `<a>` a `block` element that fills its `<li>` container, the entire padded cell becomes the clickable area — much better for usability. Larger click targets = better user experience.

**`border-bottom: 3px solid transparent` — the invisible reserve trick:** When you add a border on hover or when active, it adds space to the element, which can cause a layout jump (everything shifts slightly as the border appears). By adding a transparent border of the same width at all times, you reserve that space permanently. The border is always there — it's just invisible until it becomes the active color. This prevents layout shifts.

---

---

# Exercise Set 7 — Floats

---

## Exercise 7.1 — Text Wrapping Around an Image

### 🎯 Goal
Use floats for their intended purpose: wrapping text around an image, magazine-style.

### 📋 Requirements
- Create an article with a floated image on the left side.
- The image should be 250px wide with 16px of space to its right and 8px below.
- Three paragraphs of text should flow around the image.
- After the article, add a footer. Make sure the footer appears *below* the article, not beside the image.
- Add a `clearfix` to the article container.

### 💡 Hints
- `float: left` on the image.
- `margin-right` and `margin-bottom` on the image to create breathing room.
- The clearfix goes on the parent container (the `<article>`).
- Use `::after` pseudo-element with `content: ""`, `display: table`, `clear: both`.

### ✅ Full Solution

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Georgia, serif;
  font-size: 16px;
  line-height: 1.7;
  color: #333;
  background: #f9fafb;
  padding: 40px;
}

.article {
  max-width: 700px;
  margin: 0 auto;
  background: white;
  padding: 32px;
  border-radius: 4px;
}

/* THE CLEARFIX — forces the article to grow tall enough to contain the float */
.clearfix::after {
  content: "";
  display: table;
  clear: both;
}

.article img {
  float: left;
  width: 250px;
  margin-right: 16px;
  margin-bottom: 8px;
  border-radius: 4px;
}

.article p {
  margin-bottom: 16px;
}

footer {
  max-width: 700px;
  margin: 24px auto 0;
  padding: 16px;
  background: #e5e7eb;
  border-radius: 4px;
  font-size: 0.9rem;
  text-align: center;
}
```

```html
<article class="article clearfix">
  <img src="https://picsum.photos/250/200" alt="Nature scene">
  <p>Consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
  <p>Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
  <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua, giving the article plenty of text to wrap around the image.</p>
</article>

<footer>
  © 2024 My Blog — The footer is correctly below the article.
</footer>
```

### 🔍 Why It Works

**The clearfix prevents the container collapse.** When the image is floated, it's technically "removed" from the normal document flow. The `<article>` doesn't know the image is there, so it calculates its height based only on the non-floated content. If the text is shorter than the image, the article shrinks too small.

The `::after` pseudo-element is injected as an invisible element at the very end of the article. `clear: both` forces it to sit below all floats. Since it's the last child of the article, it forces the article to extend down past the floated image. The `display: table` is used instead of `display: block` for a historical reason: it also prevents margin collapsing issues in some browsers.

**Why `margin-right` on the image, not `margin-left` on the paragraphs?** The float pulls the image to the left edge. Text automatically wraps to the right of the float. The gap between the image and the text is created by `margin-right` on the floated element itself — the text flows to fill whatever space remains.

---

---

# Exercise Set 8 — Flexbox

---

## Exercise 8.1 — The Holy Grail: Perfect Centering

### 🎯 Goal
Use Flexbox to solve the age-old CSS challenge — centering an element both horizontally AND vertically.

### 📋 Requirements
- A full-viewport-height container (`100vh`).
- A centered "login card" (400px wide, auto height, white background, shadow, padding).
- The card must be centered perfectly in all directions at any screen size.
- Inside the card: a heading, two input fields, and a button — stacked vertically.

### 💡 Hints
- Two CSS properties on the container do both: `justify-content: center` and `align-items: center`.
- Add `display: flex` and `flex-direction: column` on the card to stack its content.
- `gap` on the card's flex column controls spacing between the form elements.

### ✅ Full Solution

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', Arial, sans-serif;
  background: linear-gradient(135deg, #1e3a8a, #3b82f6);
  min-height: 100vh;

  /* THE THREE LINES THAT CENTER EVERYTHING */
  display: flex;
  justify-content: center;
  align-items: center;
}

.card {
  width: 400px;
  background: white;
  border-radius: 12px;
  padding: 40px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);

  /* Stack card contents vertically */
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.card h2 {
  font-size: 1.6rem;
  color: #111827;
  margin-bottom: 4px;
}

.card p {
  font-size: 0.9rem;
  color: #6b7280;
  margin-top: -8px; /* Pull it slightly closer to the heading */
}

label {
  font-size: 0.85rem;
  font-weight: 600;
  color: #374151;
  display: block;
  margin-bottom: 4px;
}

input {
  width: 100%;
  padding: 10px 14px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 1rem;
  color: #111827;
  outline: none;
}

input:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.2);
}

.btn {
  padding: 12px;
  background-color: #3b82f6;
  color: white;
  font-size: 1rem;
  font-weight: 600;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin-top: 4px;
}

.btn:hover {
  background-color: #2563eb;
}
```

```html
<body>
  <div class="card">
    <div>
      <h2>Welcome back</h2>
      <p>Sign in to your account</p>
    </div>
    <div>
      <label for="email">Email address</label>
      <input type="email" id="email" placeholder="you@example.com">
    </div>
    <div>
      <label for="password">Password</label>
      <input type="password" id="password" placeholder="Enter your password">
    </div>
    <button class="btn">Sign in</button>
  </div>
</body>
```

### 🔍 Why It Works

**The three centering lines on `body`:**
1. `display: flex` — Makes the body a flex container. Its one child (`.card`) becomes a flex item.
2. `justify-content: center` — Centers the flex item along the main axis (horizontal, by default).
3. `align-items: center` — Centers the flex item along the cross axis (vertical).

These three lines together produce perfect two-axis centering. Before Flexbox, centering vertically required complicated hacks. Now it's three properties.

**Why `min-height: 100vh` instead of `height: 100vh`?** If the card somehow grows taller than the viewport (on a very small screen or with lots of content), `height: 100vh` would clip the card. `min-height: 100vh` means "at least as tall as the viewport" — but it can grow taller if needed, preventing overflow.

**The nested flex on `.card`:** The card itself is also a flex container with `flex-direction: column`. This stacks all the children (heading, inputs, button) vertically and uses `gap: 16px` to add even space between them. Using `gap` instead of margins on each child means you add spacing between items without adding extra space before the first or after the last — exactly what you want inside a card.

---

## Exercise 8.2 — A Navigation Bar From Scratch

### 🎯 Goal
Build a full navigation bar with logo on the left, links on the right — a pattern used on almost every website.

### 📋 Requirements
- A sticky nav bar that stays at the top while scrolling.
- Left side: a logo text.
- Right side: 4 navigation links.
- All content vertically centered in a 64px tall nav.
- Active link highlighted with bottom border.
- A "CTA" button on the far right (different styling from regular links).

### 💡 Hints
- `justify-content: space-between` pushes two groups to opposite ends.
- The right side links can themselves be a flex container for spacing control.
- `position: sticky; top: 0;` makes the nav stay fixed while scrolling.
- Always add a `z-index` to sticky/fixed navs so they appear above content.

### ✅ Full Solution

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', Arial, sans-serif;
  background: #f9fafb;
}

/* === NAVBAR === */
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: white;
  border-bottom: 1px solid #e5e7eb;
  height: 64px;

  /* The core layout */
  display: flex;
  align-items: center;       /* Vertical centering */
  justify-content: space-between; /* Logo left, links right */
  padding: 0 32px;
}

/* === LOGO === */
.logo {
  font-size: 1.4rem;
  font-weight: 800;
  color: #111827;
  letter-spacing: -0.03em;
}

.logo span {
  color: #3b82f6; /* Blue accent on part of logo */
}

/* === NAV LINKS GROUP === */
.nav-links {
  display: flex;       /* Links sit side by side */
  align-items: center;
  gap: 4px;            /* Tight gap — padding on links provides visual space */
  list-style: none;
}

.nav-links a {
  display: block;
  padding: 8px 14px;
  color: #374151;
  text-decoration: none;
  font-size: 0.92rem;
  font-weight: 500;
  border-radius: 6px;
  border-bottom: 2px solid transparent;
}

.nav-links a:hover {
  background-color: #f3f4f6;
  color: #111827;
}

.nav-links a.active {
  color: #3b82f6;
  background-color: #eff6ff;
}

/* === CTA BUTTON === */
.btn-nav {
  display: inline-block;
  padding: 8px 18px;
  background-color: #3b82f6;
  color: white !important; /* Override the link color */
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.9rem;
  text-decoration: none;
  margin-left: 8px; /* A bit more separation from regular links */
}

.btn-nav:hover {
  background-color: #2563eb !important;
  background-color: transparent; /* Override hover background */
}

/* === PAGE CONTENT (so we can test the sticky behavior) === */
.content {
  max-width: 800px;
  margin: 40px auto;
  padding: 0 24px;
}

.content h1 {
  font-size: 2rem;
  margin-bottom: 16px;
  color: #111827;
}

.content p {
  color: #6b7280;
  line-height: 1.7;
  margin-bottom: 20px;
}
```

```html
<nav class="navbar">
  <div class="logo">My<span>Brand</span></div>

  <ul class="nav-links">
    <li><a href="#" class="active">Home</a></li>
    <li><a href="#">Features</a></li>
    <li><a href="#">Pricing</a></li>
    <li><a href="#">Blog</a></li>
    <li><a href="#" class="btn-nav">Get Started</a></li>
  </ul>
</nav>

<div class="content">
  <h1>Scroll down to test the sticky nav</h1>
  <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit...</p>
  <!-- Add more paragraphs to test scrolling -->
</div>
```

### 🔍 Why It Works

**`justify-content: space-between` on `.navbar`:** This is the key layout property here. It pushes its flex children to opposite ends of the container: the logo goes as far left as possible, and the `.nav-links` group goes as far right as possible. Everything in between becomes empty space. This is the "logo left, links right" pattern used on virtually every website.

**Nested flex containers:** The `.navbar` is a flex container (for logo vs links), and `.nav-links` is *also* a flex container (for the individual links). This nesting is completely normal and encouraged in Flexbox. Each flex container is independent — the flex properties on `.navbar` don't affect how `.nav-links` arranges its own children.

**`gap: 4px` on nav-links, but padding on links themselves:** The spacing between nav items comes from two places: the `gap: 4px` on the flex container (which adds a tiny gap between items), and the `padding: 8px 14px` on each `<a>` link (which creates the clickable area). The padding is what visually separates the links — the gap just prevents them from being glued together edge-to-edge.

---

## Exercise 8.3 — A Card Row With `flex-grow`

### 🎯 Goal
Understand `flex-grow` by building a layout where some cards are wider than others proportionally.

### 📋 Requirements
- A row of 4 cards.
- Card 1 ("Summary"): takes up 1 share of space.
- Card 2 ("Details"): takes up 2 shares (twice as wide).
- Card 3 ("Actions"): fixed at 160px, does not grow.
- Card 4 ("Status"): takes up 1 share.
- Each card has a label, a number/value, and a light background.

### 💡 Hints
- `flex-grow: 1` on cards 1 and 4.
- `flex-grow: 2` on card 2.
- `flex: 0 0 160px` on card 3 (don't grow, don't shrink, always 160px).
- `flex-grow` distributes the **remaining space** after fixed elements are accounted for.

### ✅ Full Solution

```css
.dashboard {
  display: flex;
  gap: 12px;
  padding: 24px;
  background: #f1f5f9;
  min-height: 100vh;
  font-family: Arial, sans-serif;
  align-items: flex-start;
}

.widget {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.08);
}

.widget .label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #94a3b8;
  margin-bottom: 8px;
}

.widget .value {
  font-size: 1.8rem;
  font-weight: 700;
  color: #1e293b;
}

.widget .sub {
  font-size: 0.8rem;
  color: #64748b;
  margin-top: 4px;
}

/* GROWTH RULES */
.widget-summary  { flex: 1; }          /* 1 share */
.widget-details  { flex: 2; }          /* 2 shares = twice as wide as 1-share widgets */
.widget-actions  { flex: 0 0 160px; }  /* Fixed: never grows or shrinks */
.widget-status   { flex: 1; }          /* 1 share */
```

```html
<div class="dashboard">
  <div class="widget widget-summary">
    <div class="label">Total Revenue</div>
    <div class="value">$48,200</div>
    <div class="sub">↑ 12% from last month</div>
  </div>

  <div class="widget widget-details">
    <div class="label">Sales Breakdown</div>
    <div class="value">1,240 orders</div>
    <div class="sub">Across 3 product categories</div>
  </div>

  <div class="widget widget-actions">
    <div class="label">Actions</div>
    <div class="value" style="font-size: 1rem;">⬇ Export</div>
    <div class="sub">Download report</div>
  </div>

  <div class="widget widget-status">
    <div class="label">Server Status</div>
    <div class="value" style="color: #10b981;">Online</div>
    <div class="sub">99.9% uptime</div>
  </div>
</div>
```

### 🔍 Why It Works

**`flex: 1` is shorthand for `flex-grow: 1; flex-shrink: 1; flex-basis: 0%`.** The important piece is `flex-basis: 0%` — this means items start at zero width before the available space is distributed. All the width comes from `flex-grow`. So with `flex: 1`, `flex: 1`, `flex: 2`, the available space is divided into 4 shares (1+1+2), and each item gets its share.

**`flex: 0 0 160px` on the actions widget:**
- `flex-grow: 0` — Don't grow beyond 160px.
- `flex-shrink: 0` — Don't shrink below 160px.
- `flex-basis: 160px` — Start at exactly 160px.

This creates a rigid, fixed-size widget that never changes regardless of how much space is available. The remaining three widgets then divide up whatever's left.

**The order of operations:** Flex first allocates space for fixed-size items (`flex: 0 0 160px`), then distributes the remaining space among growable items according to their `flex-grow` ratios.

---

---

# Exercise Set 9 — CSS Grid

---

## Exercise 9.1 — A Classic Page Layout

### 🎯 Goal
Build the classic "holy grail" web layout using `grid-template-areas`: header, sidebar, main content, and footer.

### 📋 Requirements
- A full page layout: header (64px), left sidebar (240px), main content (flexible), footer (auto height).
- Header and footer span the full width.
- Sidebar is on the left, always 240px.
- Main content takes remaining space.
- Page should fill at least `100vh` with the content area expanding to fill remaining vertical space.
- Use `grid-template-areas` for the layout definition.

### 💡 Hints
- `grid-template-rows: 64px 1fr auto` gives a fixed header, flexible middle, auto footer.
- `grid-template-columns: 240px 1fr` defines the sidebar and content columns.
- Header and footer use `grid-column: 1 / -1` or their named area to span both columns.
- `min-height: 100vh` on the grid container fills the viewport.

### ✅ Full Solution

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', Arial, sans-serif;
  color: #1f2937;
}

.page {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: 64px 1fr auto;
  grid-template-areas:
    "header  header"
    "sidebar content"
    "footer  footer";
  min-height: 100vh;
}

/* --- HEADER --- */
.page-header {
  grid-area: header;
  background: #1e293b;
  color: white;
  display: flex;
  align-items: center;
  padding: 0 24px;
  font-size: 1.2rem;
  font-weight: 700;
}

/* --- SIDEBAR --- */
.page-sidebar {
  grid-area: sidebar;
  background: #f8fafc;
  border-right: 1px solid #e2e8f0;
  padding: 24px 16px;
}

.page-sidebar nav ul {
  list-style: none;
}

.page-sidebar nav ul li a {
  display: block;
  padding: 10px 12px;
  color: #475569;
  text-decoration: none;
  border-radius: 6px;
  font-size: 0.9rem;
  font-weight: 500;
  margin-bottom: 2px;
}

.page-sidebar nav ul li a:hover,
.page-sidebar nav ul li a.active {
  background: #e2e8f0;
  color: #1e293b;
}

/* --- MAIN CONTENT --- */
.page-content {
  grid-area: content;
  padding: 32px;
  background: white;
}

.page-content h1 {
  font-size: 1.75rem;
  margin-bottom: 16px;
  color: #0f172a;
}

.page-content p {
  color: #475569;
  line-height: 1.7;
  margin-bottom: 16px;
  max-width: 680px;
}

/* --- FOOTER --- */
.page-footer {
  grid-area: footer;
  background: #1e293b;
  color: #94a3b8;
  text-align: center;
  padding: 20px;
  font-size: 0.85rem;
}
```

```html
<div class="page">
  <header class="page-header">
    🗂 MyApp — Dashboard
  </header>

  <aside class="page-sidebar">
    <nav>
      <ul>
        <li><a href="#" class="active">📊 Overview</a></li>
        <li><a href="#">📁 Projects</a></li>
        <li><a href="#">📅 Schedule</a></li>
        <li><a href="#">👥 Team</a></li>
        <li><a href="#">⚙ Settings</a></li>
      </ul>
    </nav>
  </aside>

  <main class="page-content">
    <h1>Good morning, Alex 👋</h1>
    <p>Here's what's happening with your projects today. You have 3 tasks due and 2 meetings scheduled.</p>
    <p>The main content area automatically expands to fill all available vertical space, thanks to <code>grid-template-rows: 64px 1fr auto</code>.</p>
  </main>

  <footer class="page-footer">
    © 2024 MyApp — Built with CSS Grid
  </footer>
</div>
```

### 🔍 Why It Works

**`grid-template-areas` is the most readable layout tool in CSS.** Read the value as a visual picture:
```
"header  header"   → Row 1: header takes both columns
"sidebar content"  → Row 2: sidebar left, content right
"footer  footer"   → Row 3: footer takes both columns
```
You can literally see your layout in the code. This is a huge advantage over pure `grid-column` / `grid-row` line numbers.

**`grid-template-rows: 64px 1fr auto`:**
- `64px` — The header is always exactly 64px tall.
- `1fr` — The middle row (sidebar + content) takes all remaining vertical space. This is what makes the content area expand to fill the page.
- `auto` — The footer is exactly as tall as its content needs to be.

**`min-height: 100vh` instead of `height: 100vh`:** Using `height` would lock the page to exactly the viewport height — if content overflows, it gets clipped. `min-height` says "at least 100vh" — but if content is taller, the page grows. The `1fr` row then fills whatever space exists between the fixed header/footer.

---

## Exercise 9.2 — Auto-Filling Card Grid

### 🎯 Goal
Create a card gallery that automatically adjusts its column count based on available space — no media queries needed.

### 📋 Requirements
- A grid of 8 cards that automatically creates as many columns as fit.
- Each card should be at least 260px wide.
- Each card has a cover color (different per card), a title, and a short text.
- 20px gaps between cards.
- Cards should all have equal heights within a row.

### 💡 Hints
- `repeat(auto-fill, minmax(260px, 1fr))` is the magic formula.
- `auto-fill` creates as many columns as possible; `minmax(260px, 1fr)` sets the min/max size.
- You don't need media queries — the grid reorganizes automatically.

### ✅ Full Solution

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, sans-serif;
  background: #f1f5f9;
  padding: 32px;
}

h1 {
  font-size: 1.5rem;
  color: #1e293b;
  margin-bottom: 24px;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
}

.card {
  background: white;
  border-radius: 10px;
  overflow: hidden; /* Clips the color strip to the card's border-radius */
  box-shadow: 0 2px 8px rgba(0,0,0,0.07);
  display: flex;
  flex-direction: column;
}

.card-color-strip {
  height: 8px; /* Thin color accent at the top */
}

.card-body {
  padding: 20px;
  flex: 1; /* Makes all card bodies the same height in a row */
}

.card h3 {
  font-size: 1rem;
  color: #0f172a;
  margin-bottom: 8px;
}

.card p {
  font-size: 0.875rem;
  color: #64748b;
  line-height: 1.55;
}

/* Different color for each card's accent strip */
.card:nth-child(1) .card-color-strip { background: #3b82f6; }
.card:nth-child(2) .card-color-strip { background: #10b981; }
.card:nth-child(3) .card-color-strip { background: #f59e0b; }
.card:nth-child(4) .card-color-strip { background: #ef4444; }
.card:nth-child(5) .card-color-strip { background: #8b5cf6; }
.card:nth-child(6) .card-color-strip { background: #06b6d4; }
.card:nth-child(7) .card-color-strip { background: #ec4899; }
.card:nth-child(8) .card-color-strip { background: #84cc16; }
```

```html
<h1>Project Cards</h1>
<div class="card-grid">
  <!-- Repeat this card structure 8 times -->
  <div class="card">
    <div class="card-color-strip"></div>
    <div class="card-body">
      <h3>Design System</h3>
      <p>Building a unified component library for all product teams to use.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-color-strip"></div>
    <div class="card-body">
      <h3>API Redesign</h3>
      <p>Improving the developer experience across all public endpoints.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-color-strip"></div>
    <div class="card-body">
      <h3>Mobile App</h3>
      <p>Launching the native iOS and Android companion apps this quarter.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-color-strip"></div>
    <div class="card-body">
      <h3>Analytics Dashboard</h3>
      <p>Real-time data visualization for business intelligence teams.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-color-strip"></div>
    <div class="card-body">
      <h3>Auth Service</h3>
      <p>Rebuilding the authentication layer with modern security standards.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-color-strip"></div>
    <div class="card-body">
      <h3>Email System</h3>
      <p>Transactional and marketing email infrastructure overhaul.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-color-strip"></div>
    <div class="card-body">
      <h3>Search Engine</h3>
      <p>Adding full-text and faceted search across the entire platform.</p>
    </div>
  </div>
  <div class="card">
    <div class="card-color-strip"></div>
    <div class="card-body">
      <h3>Billing Module</h3>
      <p>Stripe integration for subscription management and invoicing.</p>
    </div>
  </div>
</div>
```

### 🔍 Why It Works

**`repeat(auto-fill, minmax(260px, 1fr))` — the most important Grid one-liner.** Let's break it apart:

- `repeat(...)` — Repeat a pattern of columns.
- `auto-fill` — Create as many columns as will fit in the container, without overflowing.
- `minmax(260px, 1fr)` — Each column must be at least 260px wide and at most `1fr` (stretching to fill any remaining space).

On a 1200px wide container: `1200 / 260 ≈ 4.6` → 4 columns fit. Each column is `1200 / 4 = 300px` (growing from 260px to fill the space).

On a 600px wide container: `600 / 260 ≈ 2.3` → 2 columns fit. Each column is 300px.

The grid reorganizes itself. No JavaScript, no media queries — just one line of CSS.

**`nth-child()` for different colors:** Instead of adding a separate class to each card in the HTML, we use `:nth-child()` to target each card by its position. This keeps the HTML clean. Cards 1–8 each get a unique accent color without any extra markup.

---

## Exercise 9.3 — Spanning Items in a Grid

### 🎯 Goal
Practice placing items explicitly in a grid to create a magazine-style asymmetric layout.

### 📋 Requirements
- A 3-column grid.
- Article 1 (featured): spans all 3 columns, taller (300px min-height).
- Articles 2 and 3: each span 1 column, normal height.
- Article 4: spans 2 columns.
- Article 5: spans 1 column.
- Each article has a different background color and centered text.

### 💡 Hints
- `grid-column: 1 / -1` spans all columns (`-1` = the last line).
- `grid-column: span 2` spans 2 columns from wherever the item falls naturally.
- You don't need to specify row numbers if you let the grid auto-place items.

### ✅ Full Solution

```css
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  padding: 24px;
  background: #f8fafc;
  font-family: Arial, sans-serif;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.article {
  border-radius: 10px;
  padding: 24px;
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: flex-end; /* Push text to bottom — magazine style */
  min-height: 180px;
}

.article .tag {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  opacity: 0.8;
  margin-bottom: 8px;
}

.article h2 {
  font-size: 1.1rem;
  line-height: 1.3;
}

/* FEATURED: spans all 3 columns */
.article-1 {
  grid-column: 1 / -1;
  min-height: 300px;
  background: linear-gradient(135deg, #1e3a8a, #3b82f6);
}
.article-1 h2 { font-size: 1.8rem; }

/* Normal: 1 column each */
.article-2 { background: #10b981; }
.article-3 { background: #f59e0b; }

/* Wide: spans 2 columns */
.article-4 {
  grid-column: span 2;
  background: #7c3aed;
}

/* Normal: 1 column */
.article-5 { background: #ef4444; }
```

```html
<div class="grid">
  <div class="article article-1">
    <span class="tag">Featured</span>
    <h2>The Future of Web Design: CSS Grid Changes Everything</h2>
  </div>

  <div class="article article-2">
    <span class="tag">Technology</span>
    <h2>Why Every Developer Should Learn CSS Grid</h2>
  </div>

  <div class="article article-3">
    <span class="tag">Design</span>
    <h2>Color Theory Fundamentals for UI Designers</h2>
  </div>

  <div class="article article-4">
    <span class="tag">Tutorial</span>
    <h2>Building Responsive Layouts Without Media Queries</h2>
  </div>

  <div class="article article-5">
    <span class="tag">Tips</span>
    <h2>10 CSS Tricks That Save Hours</h2>
  </div>
</div>
```

### 🔍 Why It Works

**`grid-column: 1 / -1` for full-width items:** The `-1` in CSS Grid always refers to the last grid line. In a 3-column grid, there are 4 column lines (lines 1, 2, 3, 4). `-1` means line 4. So `1 / -1` spans from the first line to the last — full width. This works regardless of how many columns you have, which makes it more flexible than `grid-column: 1 / 4`.

**`grid-column: span 2` vs `1 / 3`:** Both span 2 columns, but `span 2` means "span 2 columns from wherever the auto-placement puts me." Article 4 falls naturally in column 1 (since articles 2 and 3 filled columns 1 and 2, and 2 and 3 are in the second row), so `span 2` extends from column 1 to column 3. Using `span` instead of explicit line numbers is more flexible — if you rearrange items, `span 2` still means "2 columns wide."

**`justify-content: flex-end` on each article:** Each article is itself a flex column container. `flex-end` pushes the tag and heading to the bottom of the card. This is the classic "news card" layout where text overlays the bottom of an image or colored background — common on every news site, blog, and magazine-style layout.

---

---

# Exercise Set 10 — Positioning

---

## Exercise 10.1 — Notification Badge and Tooltip

### 🎯 Goal
Master `position: absolute` inside `position: relative` by building two common UI patterns from scratch.

### 📋 Requirements

**Part A — Notification Badge:**
- An icon button (bell emoji, 48×48px).
- A small red badge in the top-right corner showing "3".
- The badge should be a circle (24×24px), red background, white number, centered text.
- The badge should overlap the top-right corner of the button.

**Part B — Tooltip:**
- A "?" button.
- On hover, a tooltip appears above the button with helpful text.
- The tooltip should be centered above the button.
- Hidden by default, visible on hover.

### 💡 Hints
- Both need `position: relative` on the parent and `position: absolute` on the child.
- Badge: `top: -8px; right: -8px` places it outside the top-right corner.
- Tooltip: `bottom: 100%` puts it directly above the parent. `left: 50%; transform: translateX(-50%)` centers it.
- `white-space: nowrap` prevents tooltip text from wrapping.

### ✅ Full Solution

```css
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: Arial, sans-serif;
  background: #f3f4f6;
  display: flex;
  gap: 60px;
  padding: 80px;
  align-items: flex-start;
}

/* ====== PART A — BADGE ====== */

.icon-btn {
  position: relative;  /* Creates the positioning context */
  width: 48px;
  height: 48px;
  background: white;
  border-radius: 50%;
  border: none;
  font-size: 1.4rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.badge {
  position: absolute;  /* Positioned inside the relative parent */
  top: -6px;
  right: -6px;
  width: 22px;
  height: 22px;
  background-color: #ef4444;
  color: white;
  font-size: 0.7rem;
  font-weight: 700;
  border-radius: 50%;  /* Circle */
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid #f3f4f6; /* Small white ring between badge and button */
}

/* ====== PART B — TOOLTIP ====== */

.tooltip-wrapper {
  position: relative;
  display: inline-block;
}

.help-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 2px solid #9ca3af;
  background: white;
  color: #6b7280;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.tooltip {
  position: absolute;
  bottom: calc(100% + 10px);  /* 100% up + 10px gap */
  left: 50%;
  transform: translateX(-50%);  /* Center horizontally */

  background: #1e293b;
  color: white;
  padding: 8px 12px;
  border-radius: 6px;
  font-size: 0.8rem;
  white-space: nowrap;  /* Prevent text from wrapping */
  pointer-events: none;  /* Don't interfere with mouse events */

  /* Hidden by default */
  opacity: 0;
  transition: opacity 0.15s ease;
}

/* The little arrow pointing down */
.tooltip::after {
  content: "";
  position: absolute;
  top: 100%;    /* Below the tooltip */
  left: 50%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: #1e293b;  /* Only the top border is colored — creates a downward arrow */
}

/* Show on hover */
.tooltip-wrapper:hover .tooltip {
  opacity: 1;
}
```

```html
<!-- PART A: Notification Badge -->
<button class="icon-btn">
  🔔
  <span class="badge">3</span>
</button>

<!-- PART B: Tooltip -->
<div class="tooltip-wrapper">
  <button class="help-btn">?</button>
  <div class="tooltip">
    Click here for help documentation
  </div>
</div>
```

### 🔍 Why It Works

**Badge positioning — `top: -6px; right: -6px`:** Negative values push an absolutely positioned element *outside* its parent's bounds. `top: -6px` moves the badge 6px above the parent's top edge; `right: -6px` moves it 6px to the right of the parent's right edge. This creates the "badge overlapping the corner" effect. The `border: 2px solid #f3f4f6` adds a thin ring matching the background color — this makes the badge look like it has a white outline, visually separating it from the button beneath.

**`bottom: calc(100% + 10px)` for the tooltip:** `bottom: 100%` positions the tooltip so its bottom edge aligns with the parent's top edge. The `+ 10px` adds a gap between them. `calc()` is a CSS function that lets you do math combining different units.

**`transform: translateX(-50%)` centering:** When you use `position: absolute` with `left: 50%`, the left *edge* of the tooltip is at the center of the parent. This makes it half-visible to the right. `translateX(-50%)` shifts the tooltip to the left by 50% of its *own width*, perfectly centering it over the parent. This works regardless of the tooltip's width.

**The CSS triangle (the arrow):** The arrow is created entirely with CSS borders — no images, no SVG. By setting all four borders of an element to `transparent` and then coloring only one, you create a triangle. The trick works because of how CSS renders border corners (as diagonal diagonal cuts). `border: 6px solid transparent; border-top-color: #1e293b` creates a downward-pointing triangle below the tooltip.

---

---

# Exercise Set 11 — CSS Units

---

## Exercise 11.1 — The Scale System

### 🎯 Goal
Build a typography scale using `rem` to see how a single root change affects the whole system.

### 📋 Requirements
- Set `html { font-size: 16px }`.
- Display 6 text elements at sizes: 0.75rem, 0.875rem, 1rem, 1.25rem, 1.5rem, 2rem.
- Label each with its rem value and the equivalent px value.
- Then change `html { font-size }` to `18px` and observe everything scaling up proportionally.
- Show the contrast between using `rem` and using hardcoded `px` by having one "px box" that doesn't change.

### 💡 Hints
- `1rem = html font-size`. If `html` is 16px, then `1rem = 16px`, `2rem = 32px`.
- Everything styled in `rem` scales when you change the root font size.
- `px` values never change, regardless of the root size.

### ✅ Full Solution

```css
/* TRY CHANGING THIS VALUE: */
html { font-size: 16px; }

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: Arial, sans-serif;
  background: #f8fafc;
  padding: 40px;
}

h1 {
  font-size: 1.5rem;
  margin-bottom: 32px;
  color: #1e293b;
}

.scale-row {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 16px;
  padding: 16px;
  background: white;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
}

.label {
  width: 160px;
  font-size: 0.8rem;
  color: #64748b;
  font-family: monospace;
}

/* REM SIZES — these all scale when html font-size changes */
.size-xs    { font-size: 0.75rem;  color: #334155; }
.size-sm    { font-size: 0.875rem; color: #334155; }
.size-base  { font-size: 1rem;     color: #334155; }
.size-lg    { font-size: 1.25rem;  color: #334155; }
.size-xl    { font-size: 1.5rem;   color: #334155; }
.size-2xl   { font-size: 2rem;     color: #334155; }

/* PX SIZE — this NEVER scales */
.size-px-fixed {
  font-size: 16px; /* Hardcoded — will not change when html font-size changes */
  color: #ef4444;
}

.note {
  font-size: 0.8rem;
  color: #94a3b8;
  margin-top: 24px;
  padding: 12px;
  background: #fffbeb;
  border-left: 3px solid #f59e0b;
  border-radius: 0 4px 4px 0;
}
```

```html
<h1>CSS Units — rem vs px</h1>

<div class="scale-row">
  <div class="label">0.75rem (12px)</div>
  <span class="size-xs">The quick brown fox — Extra Small</span>
</div>
<div class="scale-row">
  <div class="label">0.875rem (14px)</div>
  <span class="size-sm">The quick brown fox — Small</span>
</div>
<div class="scale-row">
  <div class="label">1rem (16px)</div>
  <span class="size-base">The quick brown fox — Base</span>
</div>
<div class="scale-row">
  <div class="label">1.25rem (20px)</div>
  <span class="size-lg">The quick brown fox — Large</span>
</div>
<div class="scale-row">
  <div class="label">1.5rem (24px)</div>
  <span class="size-xl">The quick brown fox — XL</span>
</div>
<div class="scale-row">
  <div class="label">2rem (32px)</div>
  <span class="size-2xl">The quick brown fox — 2XL</span>
</div>

<hr style="margin: 24px 0; border: none; border-top: 1px solid #e2e8f0;">

<div class="scale-row">
  <div class="label">16px (hardcoded)</div>
  <span class="size-px-fixed">This text uses px — it will NOT scale when you change html font-size</span>
</div>

<p class="note">
  💡 Try changing <code>html { font-size: 16px }</code> to <code>18px</code> or <code>20px</code> in the CSS. 
  All the rem-based text will scale up — the px text will stay at 16px.
</p>
```

### 🔍 Why It Works

**The fundamental relationship:** `1rem = html font-size`. This is always true. The browser default is 16px, but you can set it to anything. When you set it to 18px, `1rem = 18px`, `0.75rem = 13.5px`, `2rem = 36px` — everything proportionally scales.

**Why this matters for real projects:** If your designer says "make the text 10% larger for the large-screen version," with `rem` you change one number (`html font-size`), and your entire typography system scales. With hardcoded `px` values, you'd need to update dozens of individual rules.

**Accessibility:** If a user has set their browser's default font size to 20px (common for people with visual impairments), `rem` values respect that — `1rem = 20px`. Hardcoded `px` values ignore the user's preference entirely. Using `rem` for font sizes is an accessibility best practice.

---

---

# Exercise Set 12 — Best Practices and Full Project

---

## Exercise 12.1 — CSS Variables Refactor

### 🎯 Goal
Take hardcoded CSS and refactor it to use CSS variables — experiencing firsthand how much more maintainable it becomes.

### 📋 Requirements
**Before (hardcoded):**

```css
.button { background: #3b82f6; color: white; padding: 10px 20px; border-radius: 8px; }
.button:hover { background: #2563eb; }
.card { border: 1px solid #e5e7eb; border-radius: 8px; padding: 24px; }
.link { color: #3b82f6; }
.alert { background: #eff6ff; border: 1px solid #3b82f6; color: #1e40af; border-radius: 8px; padding: 12px 16px; }
```

Refactor this to use CSS variables defined in `:root`. Then demonstrate changing the primary color from blue to green by changing **one variable**.

### 💡 Hints
- Define variables in `:root { --variable-name: value; }`.
- Use them with `var(--variable-name)`.
- Group related variables: all colors together, all spacing together.

### ✅ Full Solution

```css
/* ====================================
   STEP 1: Define all variables in :root
   ==================================== */
:root {
  /* === COLOR PALETTE === */
  /* Change ONLY this value to switch the whole theme from blue to green: */
  --color-primary:      #3b82f6;  /* Try: #10b981 for green, #8b5cf6 for purple */
  --color-primary-dark: #2563eb;  /* Try: #059669 for green, #7c3aed for purple */
  --color-primary-light:#eff6ff;  /* Try: #ecfdf5 for green, #f5f3ff for purple */
  --color-primary-text: #1e40af;  /* Try: #065f46 for green, #5b21b6 for purple */

  /* === NEUTRALS === */
  --color-border: #e5e7eb;
  --color-white:  #ffffff;

  /* === SPACING === */
  --space-sm:  10px;
  --space-md:  16px;
  --space-lg:  24px;

  /* === SHAPE === */
  --radius: 8px;
}

/* ====================================
   STEP 2: Use variables everywhere
   ==================================== */

.button {
  background: var(--color-primary);
  color: var(--color-white);
  padding: var(--space-sm) var(--space-lg);
  border-radius: var(--radius);
  border: none;
  font-size: 1rem;
  cursor: pointer;
}

.button:hover {
  background: var(--color-primary-dark);
}

.card {
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  padding: var(--space-lg);
}

.link {
  color: var(--color-primary);
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

.alert {
  background: var(--color-primary-light);
  border: 1px solid var(--color-primary);
  color: var(--color-primary-text);
  border-radius: var(--radius);
  padding: var(--space-sm) var(--space-md);
}
```

```html
<div class="card">
  <p>This card uses <code>--color-border</code> and <code>--radius</code>.</p>
  <p>The <a href="#" class="link">link here</a> uses <code>--color-primary</code>.</p>
  <div class="alert" style="margin-top: 16px;">
    ℹ️ This alert also uses <code>--color-primary</code> for its border and text.
  </div>
  <div style="margin-top: 16px;">
    <button class="button">Click Me</button>
  </div>
</div>

<p style="margin-top: 24px; font-size: 0.85rem; color: #6b7280;">
  💡 Change <code>--color-primary</code> to <code>#10b981</code> (green) and 
  watch ALL components update at once — the button, the link, the alert border, everything.
</p>
```

### 🔍 Why It Works

**One change, site-wide update:** Before variables, changing a brand color meant finding every occurrence of `#3b82f6` in your CSS and replacing them all — easy to miss some, easy to introduce inconsistencies. With variables, you change `--color-primary` once and every single reference to it updates instantly.

**Variable naming conventions:** Good variable names describe *purpose*, not value. `--color-primary` is better than `--color-blue` — because when you change it to green, `--color-blue` becomes a lie. Describe what the color *does*, not what it literally is.

**`:root` as the variable storage.** `:root` selects the root element (`<html>`). Variables defined here are available to every element on the page — they're truly global. You could define variables on any element (they'd only be available to that element and its children), but `:root` is the standard location for design tokens.

---

## Exercise 12.2 — Final Project: A Full CSS Webpage

### 🎯 Goal
Apply every concept from the book in one complete, professional-looking webpage.

### 📋 Requirements
Build a landing page for a fictional product ("Lumina — AI Writing Assistant") with:
- **A CSS reset** and `:root` variables.
- **A sticky navigation bar** (Flexbox, logo + links + CTA button).
- **A hero section** (gradient background, centered content using Flexbox, heading + subtitle + button row).
- **A features section** (3-column Grid layout with icon cards).
- **A pricing section** (Flexbox row of 3 pricing cards, middle one highlighted).
- **A footer** (Grid, 3 columns: brand info, links, social).
- Uses `rem` for all font sizes, CSS variables for colors, `box-sizing: border-box` everywhere.

### ✅ Full Solution

```css
/* ==================================
   RESET + VARIABLES
   ================================== */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:root {
  --primary:        #7c3aed;
  --primary-dark:   #6d28d9;
  --primary-light:  #ede9fe;
  --accent:         #f59e0b;
  --text-dark:      #111827;
  --text-mid:       #374151;
  --text-muted:     #6b7280;
  --bg:             #fafafa;
  --white:          #ffffff;
  --border:         #e5e7eb;
  --radius-sm:      6px;
  --radius:         10px;
  --radius-lg:      16px;
  --shadow:         0 2px 16px rgba(0,0,0,0.08);
  --shadow-lg:      0 8px 40px rgba(0,0,0,0.12);
  --container:      1100px;
  --font:           'Segoe UI', Arial, sans-serif;
}

html { font-size: 16px; scroll-behavior: smooth; }

body {
  font-family: var(--font);
  color: var(--text-dark);
  background: var(--bg);
  line-height: 1.6;
}

img { max-width: 100%; display: block; }
ul { list-style: none; }
a { text-decoration: none; color: inherit; }
button { cursor: pointer; font: inherit; }

/* ==================================
   LAYOUT HELPER
   ================================== */
.container {
  width: 90%;
  max-width: var(--container);
  margin: 0 auto;
}

/* ==================================
   NAVIGATION
   ================================== */
.navbar {
  position: sticky;
  top: 0;
  z-index: 200;
  background: var(--white);
  border-bottom: 1px solid var(--border);
  height: 64px;
  display: flex;
  align-items: center;
}

.navbar .container {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.navbar-logo {
  font-size: 1.3rem;
  font-weight: 800;
  color: var(--primary);
  letter-spacing: -0.03em;
}

.navbar-links {
  display: flex;
  align-items: center;
  gap: 4px;
}

.navbar-links a {
  padding: 7px 14px;
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-mid);
  border-radius: var(--radius-sm);
}

.navbar-links a:hover { background: #f3f4f6; color: var(--text-dark); }

.btn-nav {
  padding: 8px 18px;
  background: var(--primary);
  color: var(--white) !important;
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 0.9rem;
  margin-left: 8px;
}

.btn-nav:hover { background: var(--primary-dark) !important; }

/* ==================================
   HERO
   ================================== */
.hero {
  background: linear-gradient(135deg, #f5f3ff 0%, #ede9fe 50%, #ddd6fe 100%);
  padding: 96px 0 80px;
  text-align: center;
}

.hero-eyebrow {
  display: inline-block;
  background: var(--primary-light);
  color: var(--primary);
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  padding: 6px 14px;
  border-radius: 999px;
  margin-bottom: 20px;
}

.hero h1 {
  font-size: 3.25rem;
  font-weight: 900;
  line-height: 1.1;
  letter-spacing: -0.03em;
  color: var(--text-dark);
  max-width: 700px;
  margin: 0 auto 20px;
}

.hero h1 span { color: var(--primary); }

.hero p {
  font-size: 1.15rem;
  color: var(--text-muted);
  max-width: 520px;
  margin: 0 auto 36px;
}

.hero-buttons {
  display: flex;
  gap: 12px;
  justify-content: center;
}

.btn-primary {
  padding: 14px 28px;
  background: var(--primary);
  color: var(--white);
  border-radius: var(--radius-sm);
  font-weight: 700;
  font-size: 1rem;
  border: none;
}

.btn-primary:hover { background: var(--primary-dark); }

.btn-secondary {
  padding: 14px 28px;
  background: var(--white);
  color: var(--text-dark);
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 1rem;
  border: 1px solid var(--border);
}

.btn-secondary:hover { background: #f9fafb; }

/* ==================================
   FEATURES
   ================================== */
.features {
  padding: 80px 0;
}

.section-header {
  text-align: center;
  margin-bottom: 48px;
}

.section-header h2 {
  font-size: 2rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: var(--text-dark);
  margin-bottom: 12px;
}

.section-header p {
  font-size: 1.05rem;
  color: var(--text-muted);
  max-width: 500px;
  margin: 0 auto;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.feature-card {
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 28px;
  box-shadow: var(--shadow);
}

.feature-icon {
  font-size: 2rem;
  margin-bottom: 16px;
}

.feature-card h3 {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 8px;
}

.feature-card p {
  font-size: 0.9rem;
  color: var(--text-muted);
  line-height: 1.6;
}

/* ==================================
   PRICING
   ================================== */
.pricing {
  background: linear-gradient(to bottom, #f9fafb, var(--white));
  padding: 80px 0;
}

.pricing-cards {
  display: flex;
  gap: 20px;
  align-items: stretch;
}

.pricing-card {
  flex: 1;
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 32px 28px;
  display: flex;
  flex-direction: column;
}

.pricing-card.featured {
  border: 2px solid var(--primary);
  box-shadow: var(--shadow-lg);
  position: relative;
}

.featured-tag {
  position: absolute;
  top: -13px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--primary);
  color: white;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  padding: 4px 14px;
  border-radius: 999px;
  white-space: nowrap;
}

.plan-name {
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-muted);
  margin-bottom: 12px;
}

.plan-price {
  font-size: 2.5rem;
  font-weight: 900;
  color: var(--text-dark);
  letter-spacing: -0.03em;
  margin-bottom: 4px;
}

.plan-price span {
  font-size: 1rem;
  font-weight: 400;
  color: var(--text-muted);
}

.plan-desc {
  font-size: 0.88rem;
  color: var(--text-muted);
  margin-bottom: 24px;
  padding-bottom: 24px;
  border-bottom: 1px solid var(--border);
}

.plan-features {
  flex: 1;
  margin-bottom: 24px;
}

.plan-features li {
  font-size: 0.9rem;
  color: var(--text-mid);
  padding: 7px 0;
  display: flex;
  align-items: center;
  gap: 8px;
}

.plan-features li::before {
  content: "✓";
  color: var(--primary);
  font-weight: 700;
  flex-shrink: 0;
}

.btn-plan {
  width: 100%;
  padding: 13px;
  border-radius: var(--radius-sm);
  font-weight: 700;
  font-size: 0.95rem;
  border: 1px solid var(--border);
  background: var(--white);
  color: var(--text-dark);
}

.btn-plan:hover { background: #f9fafb; }

.pricing-card.featured .btn-plan {
  background: var(--primary);
  color: white;
  border-color: var(--primary);
}

.pricing-card.featured .btn-plan:hover {
  background: var(--primary-dark);
}

/* ==================================
   FOOTER
   ================================== */
.footer {
  background: var(--text-dark);
  color: #9ca3af;
  padding: 48px 0 32px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 40px;
  margin-bottom: 40px;
}

.footer-brand .logo {
  font-size: 1.2rem;
  font-weight: 800;
  color: var(--white);
  margin-bottom: 10px;
}

.footer-brand p {
  font-size: 0.875rem;
  line-height: 1.6;
  max-width: 260px;
}

.footer-col h4 {
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--white);
  margin-bottom: 14px;
}

.footer-col ul li a {
  font-size: 0.875rem;
  color: #9ca3af;
  display: block;
  padding: 4px 0;
}

.footer-col ul li a:hover { color: var(--white); }

.footer-bottom {
  border-top: 1px solid #1f2937;
  padding-top: 24px;
  text-align: center;
  font-size: 0.8rem;
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lumina — AI Writing Assistant</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- NAVBAR -->
  <nav class="navbar">
    <div class="container">
      <div class="navbar-logo">✦ Lumina</div>
      <ul class="navbar-links">
        <li><a href="#">Features</a></li>
        <li><a href="#">Pricing</a></li>
        <li><a href="#">Blog</a></li>
        <li><a href="#">Docs</a></li>
        <li><a href="#" class="btn-nav">Start Free →</a></li>
      </ul>
    </div>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <div class="container">
      <span class="hero-eyebrow">✦ Now in public beta</span>
      <h1>Write better content, <span>ten times faster</span></h1>
      <p>Lumina is the AI writing assistant that understands your voice, your audience, and your goals — so you never start from a blank page again.</p>
      <div class="hero-buttons">
        <button class="btn-primary">Get started for free</button>
        <button class="btn-secondary">See how it works</button>
      </div>
    </div>
  </section>

  <!-- FEATURES -->
  <section class="features">
    <div class="container">
      <div class="section-header">
        <h2>Everything you need to write well</h2>
        <p>From first draft to final polish, Lumina is with you at every step.</p>
      </div>
      <div class="features-grid">
        <div class="feature-card">
          <div class="feature-icon">✍️</div>
          <h3>Smart Drafting</h3>
          <p>Generate first drafts in seconds from a simple prompt. Lumina learns your writing style over time.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🎯</div>
          <h3>Tone Control</h3>
          <p>Switch between formal, conversational, persuasive, or technical with a single click.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔍</div>
          <h3>Smart Editing</h3>
          <p>AI-powered grammar, clarity, and engagement suggestions that go beyond spell-check.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">⚡</div>
          <h3>Lightning Fast</h3>
          <p>Results in under 2 seconds. No waiting, no spinning circles — just your content, instantly.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔗</div>
          <h3>Integrations</h3>
          <p>Works seamlessly with Notion, Google Docs, WordPress, and your favorite writing tools.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">🔒</div>
          <h3>Private by Default</h3>
          <p>Your content is never used to train our models. What you write stays yours, period.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- PRICING -->
  <section class="pricing">
    <div class="container">
      <div class="section-header">
        <h2>Simple, honest pricing</h2>
        <p>No hidden fees. No surprise charges. Cancel any time.</p>
      </div>
      <div class="pricing-cards">
        <div class="pricing-card">
          <div class="plan-name">Starter</div>
          <div class="plan-price">$0 <span>/ month</span></div>
          <div class="plan-desc">Perfect for trying Lumina out.</div>
          <ul class="plan-features">
            <li>10 AI generations per day</li>
            <li>Basic tone controls</li>
            <li>Grammar checking</li>
            <li>1 writing workspace</li>
          </ul>
          <button class="btn-plan">Get started free</button>
        </div>

        <div class="pricing-card featured">
          <div class="featured-tag">Most Popular</div>
          <div class="plan-name">Pro</div>
          <div class="plan-price">$19 <span>/ month</span></div>
          <div class="plan-desc">For writers and content teams.</div>
          <ul class="plan-features">
            <li>Unlimited generations</li>
            <li>All tone styles</li>
            <li>Advanced editing AI</li>
            <li>10 workspaces</li>
            <li>Notion & Docs integrations</li>
            <li>Priority support</li>
          </ul>
          <button class="btn-plan">Start Pro trial</button>
        </div>

        <div class="pricing-card">
          <div class="plan-name">Business</div>
          <div class="plan-price">$79 <span>/ month</span></div>
          <div class="plan-desc">For agencies and large teams.</div>
          <ul class="plan-features">
            <li>Everything in Pro</li>
            <li>Unlimited workspaces</li>
            <li>Custom brand voice</li>
            <li>Team collaboration</li>
            <li>API access</li>
            <li>Dedicated account manager</li>
          </ul>
          <button class="btn-plan">Contact sales</button>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <div class="logo">✦ Lumina</div>
          <p>The AI writing assistant designed for humans. Write more, stress less, and never face a blank page again.</p>
        </div>
        <div class="footer-col">
          <h4>Product</h4>
          <ul>
            <li><a href="#">Features</a></li>
            <li><a href="#">Pricing</a></li>
            <li><a href="#">Changelog</a></li>
            <li><a href="#">Roadmap</a></li>
          </ul>
        </div>
        <div class="footer-col">
          <h4>Company</h4>
          <ul>
            <li><a href="#">About</a></li>
            <li><a href="#">Blog</a></li>
            <li><a href="#">Careers</a></li>
            <li><a href="#">Privacy</a></li>
          </ul>
        </div>
      </div>
      <div class="footer-bottom">
        <p>© 2024 Lumina Inc. All rights reserved.</p>
      </div>
    </div>
  </footer>

</body>
</html>
```

### 🔍 Why It Works — Key Decisions Explained

**The structure follows the "reset → variables → layout → components → page-specific" pattern.** Every section is commented. You can scan the CSS and instantly know which section each rule belongs to.

**Everything stems from `:root` variables.** Notice that `--primary`, `--radius`, `--shadow`, and spacing values appear throughout the CSS. If someone asks you to change the brand color from purple to blue, you change three hex values in `:root` — not 20+ scattered rules.

**Flexbox vs Grid choices:**
- Navbar: Flexbox (`space-between` for logo + links, `gap` for the links themselves).
- Hero buttons: Flexbox (`justify-content: center` for horizontal centering).
- Features: Grid (3 equal columns — a symmetric, two-dimensional arrangement).
- Pricing: Flexbox (`align-items: stretch` makes all cards equal height, `flex: 1` makes them equal width).
- Footer: Grid (asymmetric: `2fr 1fr 1fr` — the brand column gets more space).

**The featured pricing card:** Uses `position: relative` + `position: absolute` for the "Most Popular" tag. The tag has `transform: translateX(-50%)` from `left: 50%` to center it, and `top: -13px` to hang it above the card border. The `2px solid var(--primary)` border and `box-shadow` make it visually "pop" above the other cards.

---

---

# 🏁 Congratulations — Exercise Book Complete!

## What You've Practiced

You've worked through exercises covering every major CSS concept:

| Topic | Skills Practiced |
|---|---|
| Writing CSS | Files, selectors, properties, values |
| Selectors | Element, class, ID, pseudo-classes, descendant, nth-child |
| Colors & Backgrounds | Named, hex, RGB, RGBA, gradients, layered backgrounds |
| Typography | Font stacks, line-height, letter-spacing, editorial layout |
| Box Model | Padding, margin, border, `border-box`, margin collapse |
| Display | Block, inline, inline-block, clickable areas |
| Floats | Text wrapping, clearfix, collapsed containers |
| Flexbox | Centering, nav bars, card rows, flex-grow |
| CSS Grid | Page layouts, auto-fill grids, spanning items |
| Positioning | Badges, tooltips, sticky nav, overlay effects |
| Units | rem scales, the px vs rem distinction |
| Best Practices | Variables, refactoring, full project |

## Your Next Steps

1. **Rebuild the final project from memory** — without looking at the solution. This is the most effective learning technique.
2. **Customize it** — change the color scheme, add sections, swap the layout.
3. **Break things intentionally** — remove `box-sizing: border-box` and see what breaks. Remove `position: relative` from a card and watch the badge fly away. This builds intuition.
4. **Move on to Mini-Book 3** — Responsive Design and Web Design Principles, where you'll add media queries and make everything look great on any screen size.

---

*End of CSS Exercise Book — Companion to Mini-Book 2*
