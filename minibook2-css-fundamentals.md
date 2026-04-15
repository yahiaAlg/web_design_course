# 📘 Mini-Book 2 — CSS in Depth

### A Complete Beginner-to-Intermediate Guide to Styling the Web

> **Series:** The Frontend Crash Course — Book 2 of 4
> **Prerequisites:** Mini-Book 1 (HTML Fundamentals) or basic HTML knowledge
> **Goal:** Master the art of styling web pages — from basic selectors to Flexbox, Grid, and animations.

---

## Table of Contents

1. [What Is CSS and How Does It Work?](#chapter-1)
2. [Selectors, Properties, and Values](#chapter-2)
3. [The Box Model](#chapter-3)
4. [Colors, Backgrounds, and Typography](#chapter-4)
5. [Display Types and Flow Layout](#chapter-5)
6. [Flexbox — In Depth](#chapter-6)
7. [CSS Grid — In Depth](#chapter-7)
8. [Positioning](#chapter-8)
9. [Responsive Units](#chapter-9)
10. [Transitions and Basic Animations](#chapter-10)
11. [Reusable Styling Patterns and Best Practices](#chapter-11)
12. [Global Recap and Final Exercises](#chapter-12)

---

<a name="chapter-1"></a>

## Chapter 1 — What Is CSS and How Does It Work?

### 1.1 The Role of CSS

HTML builds the structure of a page — the bones. CSS (Cascading Style Sheets) is what gives it skin, color, shape, and personality.

Without CSS, every web page would be plain black text on a white background. CSS is the language that tells the browser:

- What color should this heading be?
- How much space should sit between these paragraphs?
- Should this sidebar float to the right?
- How should this button look when hovered?

### 1.2 How CSS Connects to HTML

There are three ways to apply CSS to an HTML document:

**1. Inline CSS** — written directly on an element using the `style` attribute:

```html
<p style="color: red; font-size: 18px;">This is a red paragraph.</p>
```

> ⚠️ Avoid this for real projects. It mixes structure and style, and becomes unmanageable quickly.

**2. Internal CSS** — written inside a `<style>` tag in the `<head>`:

```html
<head>
  <style>
    p {
      color: red;
      font-size: 18px;
    }
  </style>
</head>
```

> Useful for small pages or prototypes, but still not ideal for larger projects.

**3. External CSS (recommended)** — written in a separate `.css` file and linked via `<link>`:

```html
<!-- In your HTML <head> -->
<link rel="stylesheet" href="styles.css" />
```

```css
/* In styles.css */
p {
  color: red;
  font-size: 18px;
}
```

> ✅ This is the standard, professional approach. Your HTML stays clean, and your styles live in one reusable place.

### 1.3 How the Browser Reads CSS

When a browser loads a page, it:

1. Parses the HTML and builds a DOM (Document Object Model) tree.
2. Parses the CSS and determines which styles apply to which elements.
3. Paints the visual output.

CSS is called **Cascading** because styles can come from multiple sources — browser defaults, external files, inline rules — and the browser resolves conflicts through a priority system called **specificity and cascade order**.

### 1.4 The Cascade: A Simple Explanation

When two rules target the same element, which one wins?

```css
p {
  color: blue;
}
p {
  color: red;
} /* This wins — it comes later */
```

**Rule:** When specificity is equal, the **last rule declared** wins.

But specificity matters too. We'll cover it in detail in Chapter 2.

### 1.5 CSS Syntax

Every CSS rule follows this structure:

```
selector {
  property: value;
  property: value;
}
```

Example:

```css
h1 {
  color: navy;
  font-size: 2rem;
  text-align: center;
}
```

- **Selector**: what to target (`h1`)
- **Property**: what to change (`color`)
- **Value**: what to set it to (`navy`)
- Each declaration ends with a **semicolon** `;`
- The whole block is wrapped in **curly braces** `{}`

### 📝 Chapter 1 Summary

| Concept       | Key Point                                                  |
| ------------- | ---------------------------------------------------------- |
| CSS role      | Adds style and layout to HTML                              |
| Best practice | Use external stylesheets                                   |
| Syntax        | `selector { property: value; }`                            |
| Cascade       | Later rules override earlier ones (when equal specificity) |

### 🏋️ Exercise 1

1. Create an `index.html` file with an `<h1>`, two `<p>` tags, and a `<ul>` with three items.
2. Create a `styles.css` file and link it.
3. Set the `<h1>` to dark blue, the paragraphs to dark gray, and the list items to a color of your choice.

---

<a name="chapter-2"></a>

## Chapter 2 — Selectors, Properties, and Values

### 2.1 Basic Selectors

**Element Selector** — targets all elements of a given type:

```css
p {
  color: #333;
}
h2 {
  font-weight: bold;
}
```

**Class Selector** — targets elements with a specific `class` attribute (prefix with `.`):

```html
<p class="intro">Welcome!</p>
```

```css
.intro {
  font-size: 1.2rem;
  color: #555;
}
```

**ID Selector** — targets a unique element with a specific `id` (prefix with `#`):

```html
<section id="hero">...</section>
```

```css
#hero {
  background-color: #f0f0f0;
  padding: 40px;
}
```

> ⚠️ IDs should be unique per page. Prefer classes for styling — they're more reusable.

**Universal Selector** — targets every element:

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

> Often used in a CSS reset (more on this in Chapter 3).

### 2.2 Grouping and Combining Selectors

**Grouping** — apply the same rule to multiple selectors:

```css
h1,
h2,
h3 {
  font-family: Georgia, serif;
  color: #1a1a2e;
}
```

**Descendant Selector** — targets an element inside another:

```css
article p {
  line-height: 1.8;
}
/* Targets all <p> inside <article> */
```

**Child Selector (`>`)** — targets only direct children:

```css
nav > ul {
  list-style: none;
}
/* Only <ul> that is a direct child of <nav> */
```

**Adjacent Sibling (`+`)** — targets the element immediately after another:

```css
h2 + p {
  margin-top: 0;
}
/* The first <p> directly after an <h2> */
```

### 2.3 Attribute Selectors

Target elements based on their HTML attributes:

```css
a[target="_blank"] {
  color: orange;
}
/* Links that open in a new tab */

input[type="text"] {
  border: 1px solid #ccc;
}
/* Only text inputs */

img[alt] {
  border: 2px solid green;
}
/* Images that have an alt attribute */
```

### 2.4 Pseudo-Classes

Pseudo-classes style elements based on their **state** or **position**:

```css
a:hover {
  color: red;
} /* When mouse is over it */
a:visited {
  color: purple;
} /* Already-clicked links */
input:focus {
  outline: 2px solid blue;
} /* When field is active */

li:first-child {
  font-weight: bold;
} /* First item in a list */
li:last-child {
  color: gray;
} /* Last item */
li:nth-child(2) {
  background: #eee;
} /* Second item */
li:nth-child(odd) {
  background: #f9f9f9;
} /* Alternating rows */
```

### 2.5 Pseudo-Elements

Pseudo-elements let you style **parts** of an element:

```css
p::first-line {
  font-weight: bold;
}
/* The first line of every paragraph */

p::first-letter {
  font-size: 2em;
  float: left;
}
/* Drop-cap effect */

h2::before {
  content: "→ ";
  color: blue;
}
/* Inserts content before the element */

h2::after {
  content: " ←";
  color: blue;
}
/* Inserts content after the element */
```

### 2.6 Specificity — Who Wins?

When multiple rules target the same element, specificity determines which one applies.

**Specificity Score (roughly):**

| Selector Type                             | Score |
| ----------------------------------------- | ----- |
| Inline style                              | 1000  |
| ID (`#id`)                                | 100   |
| Class (`.class`), pseudo-class, attribute | 10    |
| Element (`p`, `h1`), pseudo-element       | 1     |

```css
p {
  color: blue;
} /* score: 1  */
.intro {
  color: green;
} /* score: 10 */
#hero p {
  color: red;
} /* score: 101 */
```

If a `<p class="intro">` is inside `#hero`, the rule `#hero p` wins — score 101 beats 10.

> 💡 **Tip:** Don't fight specificity wars. Keep selectors simple and use classes. Avoid `!important` — it's a last resort, not a strategy.

### 2.7 The `!important` Declaration

```css
p {
  color: blue !important;
}
```

This overrides everything, including inline styles. Use it only when you absolutely must (e.g., overriding third-party styles), and never as a regular styling tool.

### 2.8 CSS Custom Properties (Variables)

Introduced in CSS3, custom properties (also called CSS variables) let you store reusable values:

```css
:root {
  --primary-color: #3a86ff;
  --font-size-base: 16px;
  --spacing-md: 1.5rem;
}

h1 {
  color: var(--primary-color);
}
p {
  font-size: var(--font-size-base);
  margin-bottom: var(--spacing-md);
}
```

> ✅ Defining variables on `:root` makes them globally available. This is one of the most powerful maintainability tools in CSS.

### 📝 Chapter 2 Summary

| Concept         | Key Point                                          |
| --------------- | -------------------------------------------------- |
| Class vs ID     | Use classes for styling; IDs for unique elements   |
| Combinators     | Descendant, child, adjacent sibling                |
| Pseudo-classes  | State-based (`:hover`, `:focus`, `:nth-child`)     |
| Pseudo-elements | Part-based (`::before`, `::after`, `::first-line`) |
| Specificity     | Inline > ID > Class > Element                      |
| CSS Variables   | `--name: value;` → `var(--name)`                   |

### 🏋️ Exercise 2

1. Create a `<nav>` with a `<ul>` containing 4 links.
2. Style the links so they have no underline by default, turn blue on hover, and turn darker on `:active`.
3. Use `::before` on the first `<li>` to add a star symbol `★ ` before the text.
4. Define a `--nav-color` CSS variable and use it for the link color.

---

<a name="chapter-3"></a>

## Chapter 3 — The Box Model

### 3.1 Every Element Is a Box

In CSS, every HTML element is treated as a rectangular box. This is the **CSS Box Model**, and understanding it is fundamental to controlling layout and spacing.

Every box has four layers:

```
+------------------------------------------+
|              MARGIN                       |
|   +------------------------------------+  |
|   |           BORDER                  |  |
|   |   +----------------------------+  |  |
|   |   |        PADDING             |  |  |
|   |   |   +--------------------+   |  |  |
|   |   |   |     CONTENT        |   |  |  |
|   |   |   +--------------------+   |  |  |
|   |   +----------------------------+  |  |
|   +------------------------------------+  |
+------------------------------------------+
```

- **Content** — where text and child elements appear
- **Padding** — transparent space between content and border
- **Border** — a visible (or invisible) edge around the padding
- **Margin** — transparent space outside the border, separating it from other elements

### 3.2 Width and Height

By default, `width` and `height` apply to the **content area only**:

```css
.box {
  width: 200px;
  padding: 20px;
  border: 2px solid black;
}
/* Actual rendered width: 200 + 20 + 20 + 2 + 2 = 244px */
```

This is the **content-box** model — the default but often confusing.

### 3.3 `box-sizing: border-box` — Your Best Friend

The `border-box` model includes padding and border inside the declared width:

```css
.box {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 2px solid black;
}
/* Actual rendered width: 200px — always */
```

✅ This is the preferred model. Apply it globally:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

> Add this to every project you start. It eliminates a massive class of layout bugs.

### 3.4 Padding

Padding adds space **inside** the element, between the content and the border.

```css
/* All four sides */
p {
  padding: 20px;
}

/* Vertical | Horizontal */
p {
  padding: 10px 20px;
}

/* Top | Right | Bottom | Left */
p {
  padding: 10px 20px 15px 5px;
}

/* Individual sides */
p {
  padding-top: 10px;
  padding-right: 20px;
  padding-bottom: 10px;
  padding-left: 20px;
}
```

### 3.5 Margin

Margin adds space **outside** the element.

```css
/* Same shorthand as padding */
.card {
  margin: 20px;
}
.card {
  margin: 10px auto;
} /* Top/bottom 10px, left/right auto (centering) */
```

**Margin collapse:** When two block elements are stacked vertically, their margins _collapse_ — only the larger margin applies, not both combined.

```html
<p style="margin-bottom: 30px;">First paragraph</p>
<p style="margin-top: 20px;">Second paragraph</p>
<!-- Space between them: 30px, NOT 50px -->
```

> This behavior surprises many beginners. Remember: vertical margins collapse; horizontal margins do not.

**Centering a block element:**

```css
.container {
  width: 800px;
  margin: 0 auto; /* Centers horizontally */
}
```

### 3.6 Border

```css
div {
  border: 2px solid #333; /* width | style | color */
  border-radius: 8px; /* Rounded corners */
}

/* Individual sides */
div {
  border-top: 3px dashed red;
  border-bottom: 1px solid #ccc;
}

/* Border styles: solid, dashed, dotted, double, none */
```

### 3.7 Outline

Outline is similar to border but:

- Does NOT take up space in the layout
- Often used for focus indicators (accessibility)
- Can't have rounded corners (in older browsers)

```css
input:focus {
  outline: 2px solid blue;
  outline-offset: 3px;
}
```

> ⚠️ Never do `outline: none` without providing an alternative — it breaks keyboard accessibility.

### 3.8 Overflow

When content is larger than its container, use `overflow` to control behavior:

```css
.box {
  overflow: hidden;
} /* Clips overflow */
.box {
  overflow: scroll;
} /* Always shows scrollbars */
.box {
  overflow: auto;
} /* Shows scrollbars only when needed */
.box {
  overflow: visible;
} /* Default — content bleeds outside */
```

### 📝 Chapter 3 Summary

| Property                 | Purpose                             |
| ------------------------ | ----------------------------------- |
| `padding`                | Space inside the element            |
| `margin`                 | Space outside the element           |
| `border`                 | Edge/frame around the element       |
| `box-sizing: border-box` | Width includes padding + border     |
| `margin: 0 auto`         | Centers block elements              |
| `overflow`               | Controls clipped/scrollable content |

### 🏋️ Exercise 3

1. Create a `<div class="card">` with a heading and a paragraph inside.
2. Apply `box-sizing: border-box` globally.
3. Give the card: `width: 350px`, `padding: 24px`, `border: 1px solid #ddd`, `border-radius: 12px`, and center it on the page using `margin: 40px auto`.
4. Observe the difference in layout with and without `box-sizing: border-box`.

---

<a name="chapter-4"></a>

## Chapter 4 — Colors, Backgrounds, and Typography

### 4.1 Color Formats in CSS

CSS supports multiple color formats:

**Named colors:**

```css
color: red;
color: cornflowerblue;
color: tomato;
```

**Hexadecimal (`#RRGGBB` or `#RGB`):**

```css
color: #ff0000; /* red */
color: #3a86ff; /* bright blue */
color: #333; /* dark gray (shorthand for #333333) */
```

**RGB and RGBA:**

```css
color: rgb(255, 0, 0); /* red */
color: rgba(0, 0, 0, 0.5); /* 50% transparent black */
```

**HSL and HSLA (Hue, Saturation, Lightness):**

```css
color: hsl(210, 100%, 56%); /* bright blue */
color: hsla(210, 100%, 56%, 0.8); /* same, 80% opacity */
```

> HSL is very intuitive for adjusting shades — just change the lightness value.

### 4.2 Text Color and Background Color

```css
p {
  color: #1a1a1a;
  background-color: #f9f9f9;
}
```

### 4.3 Background Properties

```css
.hero {
  background-color: #1a1a2e;
  background-image: url("banner.jpg");
  background-repeat: no-repeat; /* no-repeat | repeat | repeat-x | repeat-y */
  background-size: cover; /* cover | contain | auto | 100px 200px */
  background-position: center; /* center | top | bottom | 50% 50% */
  background-attachment: fixed; /* fixed | scroll */
}

/* Shorthand */
.hero {
  background: #1a1a2e url("banner.jpg") no-repeat center / cover;
}
```

**Gradient backgrounds:**

```css
/* Linear gradient */
.banner {
  background: linear-gradient(135deg, #667eea, #764ba2);
}

/* Radial gradient */
.circle {
  background: radial-gradient(circle, #ff9a9e, #fad0c4);
}

/* Multiple stops */
.striped {
  background: linear-gradient(to right, #3a86ff 0%, #8338ec 50%, #ff006e 100%);
}
```

### 4.4 Opacity

```css
.overlay {
  opacity: 0.5; /* 0 = fully transparent, 1 = fully opaque */
}
```

> Note: `opacity` affects the entire element and its children. Use `rgba()` or `hsla()` if you only want the background to be transparent.

### 4.5 Typography Fundamentals

Typography is one of the most impactful design tools. Good type choices make a page feel professional and readable.

**Font Family:**

```css
body {
  font-family: "Georgia", "Times New Roman", serif;
  /* Always end with a generic: serif | sans-serif | monospace | cursive */
}
```

**Google Fonts (External Fonts):**

```html
<!-- In <head> -->
<link
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap"
  rel="stylesheet"
/>
```

```css
body {
  font-family: "Inter", sans-serif;
}
```

**Font Size:**

```css
h1 {
  font-size: 2.5rem;
}
p {
  font-size: 1rem;
} /* 1rem = 16px by default */
```

**Font Weight:**

```css
h1 {
  font-weight: 700;
} /* 100 to 900, or: thin, light, normal, bold, etc. */
p {
  font-weight: 400;
} /* normal */
```

**Font Style:**

```css
em {
  font-style: italic;
}
.normal {
  font-style: normal;
}
```

**Text Decoration:**

```css
a {
  text-decoration: none;
} /* Remove underline */
.del {
  text-decoration: line-through;
}
.ul {
  text-decoration: underline;
}
```

**Text Transform:**

```css
.nav-item {
  text-transform: uppercase;
}
.title {
  text-transform: capitalize;
}
```

**Letter Spacing and Word Spacing:**

```css
h1 {
  letter-spacing: 0.05em;
}
p {
  word-spacing: 0.1em;
}
```

**Line Height:**

```css
p {
  line-height: 1.7; /* Unitless — relative to font size. Most readable: 1.5–1.8 */
}
```

**Text Alignment:**

```css
h1 {
  text-align: center;
}
p {
  text-align: left;
} /* left | right | center | justify */
```

**Text Overflow and Truncation:**

```css
.card-title {
  white-space: nowrap; /* Prevent wrapping */
  overflow: hidden;
  text-overflow: ellipsis; /* Shows "..." when text is clipped */
}
```

### 4.6 Font Shorthand

```css
/* font: style weight size/line-height family */
p {
  font:
    italic 400 1rem/1.7 "Georgia",
    serif;
}
```

### 4.7 Web Safe Fonts vs Custom Fonts

| Type         | Example                               | Notes                            |
| ------------ | ------------------------------------- | -------------------------------- |
| Web Safe     | `Arial`, `Georgia`, `Verdana`         | Always available, no load needed |
| Google Fonts | `Inter`, `Lato`, `Playfair Display`   | Free, via `<link>` tag           |
| System Fonts | `-apple-system`, `BlinkMacSystemFont` | OS default fonts, fast           |

```css
/* Modern system font stack */
body {
  font-family:
    -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial,
    sans-serif;
}
```

### 📝 Chapter 4 Summary

| Property           | Purpose                      |
| ------------------ | ---------------------------- |
| `color`            | Text color                   |
| `background-color` | Element background           |
| `background-image` | Image/gradient background    |
| `font-family`      | Typeface selection           |
| `font-size`        | Text size                    |
| `line-height`      | Vertical space between lines |
| `font-weight`      | Thickness of text            |
| `text-align`       | Horizontal text alignment    |

### 🏋️ Exercise 4

1. Link a Google Font of your choice (e.g., "Poppins") and apply it to the body.
2. Create an `.hero` section with a dark background, a light-colored heading, and a gradient overlay using `linear-gradient`.
3. Style a paragraph with: `font-size: 1.1rem`, `line-height: 1.8`, `color: #444`, and `max-width: 65ch` (a readable line length).
4. Add a `.badge` element with uppercase text, bold weight, and a small letter-spacing.

---

<a name="chapter-5"></a>

## Chapter 5 — Display Types and Flow Layout

### 5.1 Normal Flow

By default, HTML elements follow **normal flow**:

- **Block elements** (`div`, `p`, `h1`, `section`) stack vertically, each on a new line, and take up the full available width.
- **Inline elements** (`span`, `a`, `strong`, `em`) sit side by side, within the text flow, and only take up as much width as their content.

### 5.2 The `display` Property

The `display` property changes how an element behaves in the layout:

```css
span {
  display: block;
} /* Makes it behave like a block */
div {
  display: inline;
} /* Makes it behave like inline text */
li {
  display: inline-block;
} /* Inline flow, but accepts width/height */
.gone {
  display: none;
} /* Removes element from layout entirely */
```

### 5.3 `inline-block` — The Useful Middle Ground

`inline-block` is often underused but very handy:

- Flows inline (side by side) like `inline`
- Accepts `width`, `height`, `padding`, `margin` like `block`

```css
.tag {
  display: inline-block;
  padding: 4px 12px;
  background: #3a86ff;
  color: white;
  border-radius: 20px;
  font-size: 0.85rem;
}
```

### 5.4 `display: none` vs `visibility: hidden`

```css
.hidden-completely {
  display: none;
} /* Removed from layout — takes no space */
.hidden-invisible {
  visibility: hidden;
} /* Invisible, but still takes up space */
```

### 5.5 Block vs Inline Comparison Table

| Property               | Block  | Inline  | Inline-block |
| ---------------------- | ------ | ------- | ------------ |
| Starts on new line     | ✅ Yes | ❌ No   | ❌ No        |
| Takes full width       | ✅ Yes | ❌ No   | ❌ No        |
| Accepts width/height   | ✅ Yes | ❌ No   | ✅ Yes       |
| Accepts padding/margin | ✅ Yes | Partial | ✅ Yes       |

### 5.6 Introduction to Modern Layout Systems

Normal flow is limited. For real-world layouts, CSS provides:

- **Flexbox** — one-dimensional layout (rows or columns) → Chapter 6
- **CSS Grid** — two-dimensional layout (rows AND columns) → Chapter 7

Both are activated via the `display` property:

```css
.flex-container {
  display: flex;
}
.grid-container {
  display: grid;
}
```

### 📝 Chapter 5 Summary

| Value          | Behavior                          |
| -------------- | --------------------------------- |
| `block`        | Stacks vertically, full width     |
| `inline`       | Flows in text, no width/height    |
| `inline-block` | Flows in text, accepts dimensions |
| `none`         | Removed from layout               |
| `flex`         | Activates Flexbox                 |
| `grid`         | Activates CSS Grid                |

### 🏋️ Exercise 5

1. Create a list of navigation links using `<ul>` and `<li>`.
2. Use `display: inline-block` on the `<li>` elements to lay them out horizontally.
3. Add padding to each link and a background color on hover.
4. Add a `<div class="hidden">` with some text, and toggle between `display: none` and `visibility: hidden` — observe the layout difference.

---

<a name="chapter-6"></a>

## Chapter 6 — Flexbox In Depth

### 6.1 What Is Flexbox?

Flexbox (Flexible Box Layout) is a layout model that distributes items along a single axis — either a **row** or a **column** — and gives you powerful tools to control alignment, spacing, and order.

It solves problems that were painful with older CSS: vertical centering, equal-height columns, distributing space between items.

### 6.2 Flex Container and Flex Items

Flexbox works with two roles:

- **Flex Container** — the parent (`display: flex`)
- **Flex Items** — the direct children of the container

```html
<div class="container">
  <!-- Flex Container -->
  <div class="item">A</div>
  <div class="item">B</div>
  <div class="item">C</div>
</div>
```

```css
.container {
  display: flex;
}
```

> Immediate effect: the items now lay out **horizontally** (left to right) instead of stacking.

### 6.3 Main Axis and Cross Axis

Flexbox operates on two axes:

- **Main Axis** — the primary direction items are placed (default: horizontal / row)
- **Cross Axis** — perpendicular to the main axis (default: vertical)

```
Main axis →  [ A ]  [ B ]  [ C ]
                  ↕ Cross axis
```

### 6.4 `flex-direction` — Choosing the Axis

```css
.container {
  flex-direction: row;
} /* Default: left to right */
.container {
  flex-direction: row-reverse;
} /* Right to left */
.container {
  flex-direction: column;
} /* Top to bottom */
.container {
  flex-direction: column-reverse;
} /* Bottom to top */
```

When using `column`, the main axis is now **vertical**, so "horizontal" and "vertical" alignment properties swap.

### 6.5 `justify-content` — Align Along Main Axis

Controls how items are distributed **along the main axis**:

```css
.container {
  justify-content: flex-start;
} /* Default: items at the start */
.container {
  justify-content: flex-end;
} /* Items at the end */
.container {
  justify-content: center;
} /* Items in the center */
.container {
  justify-content: space-between;
} /* Space between items */
.container {
  justify-content: space-around;
} /* Space around items */
.container {
  justify-content: space-evenly;
} /* Equal space everywhere */
```

**Visual Reference:**

```
flex-start:    [A][B][C]            ·············
flex-end:      ·············        [A][B][C]
center:        ·····[A][B][C]·····
space-between: [A]·····[B]·····[C]
space-around:  ··[A]····[B]····[C]··
space-evenly:  ···[A]···[B]···[C]···
```

### 6.6 `align-items` — Align Along Cross Axis

Controls how items are aligned **along the cross axis** (perpendicular to main):

```css
.container {
  align-items: stretch;
} /* Default: items stretch to container height */
.container {
  align-items: flex-start;
} /* Items align to top */
.container {
  align-items: flex-end;
} /* Items align to bottom */
.container {
  align-items: center;
} /* Items centered vertically */
.container {
  align-items: baseline;
} /* Items aligned by text baseline */
```

**Perfect centering — both directions:**

```css
.centered {
  display: flex;
  justify-content: center; /* Horizontal */
  align-items: center; /* Vertical */
  height: 100vh; /* Need a height for vertical to matter */
}
```

### 6.7 `flex-wrap` — Wrapping Items

By default, all items try to fit on one line. To allow wrapping:

```css
.container {
  flex-wrap: nowrap;
} /* Default: no wrapping */
.container {
  flex-wrap: wrap;
} /* Items wrap to next line */
.container {
  flex-wrap: wrap-reverse;
} /* Wraps in reverse */
```

### 6.8 `gap` — Space Between Items

```css
.container {
  display: flex;
  gap: 20px; /* Gap between all items */
  row-gap: 10px; /* Only row gaps (when wrapping) */
  column-gap: 20px; /* Only column gaps */
}
```

> ✅ `gap` is cleaner than using margins on items.

### 6.9 `flex` Shorthand — Controlling Item Size

Applied to **flex items**, not the container:

```css
/* flex: grow shrink basis */
.item {
  flex: 1 1 auto;
} /* Shorthand */

/* Or individually: */
.item {
  flex-grow: 1;
} /* How much the item can grow */
.item {
  flex-shrink: 1;
} /* How much it can shrink */
.item {
  flex-basis: 200px;
} /* Starting size before grow/shrink */
```

**Common Patterns:**

```css
/* All items share space equally */
.item {
  flex: 1;
}

/* One item takes twice the space */
.main {
  flex: 2;
}
.sidebar {
  flex: 1;
}

/* Fixed sidebar, flexible main content */
.sidebar {
  flex: 0 0 250px;
} /* Don't grow, don't shrink, always 250px */
.main {
  flex: 1;
}
```

### 6.10 `align-self` — Override Alignment for One Item

```css
.item-special {
  align-self: flex-end; /* Override container's align-items for just this item */
}
```

### 6.11 `order` — Reordering Items

```css
.item-a {
  order: 2;
}
.item-b {
  order: 1;
} /* Appears first visually, even though second in HTML */
.item-c {
  order: 3;
}
```

> ⚠️ Changes visual order, not DOM order — screen readers still read HTML order.

### 6.12 Complete Flexbox Reference

| Property          | Applies To | Effect                           |
| ----------------- | ---------- | -------------------------------- |
| `display: flex`   | Container  | Activates Flexbox                |
| `flex-direction`  | Container  | Row or column axis               |
| `justify-content` | Container  | Main axis alignment              |
| `align-items`     | Container  | Cross axis alignment             |
| `align-content`   | Container  | Alignment of wrapped lines       |
| `flex-wrap`       | Container  | Allow wrapping                   |
| `gap`             | Container  | Space between items              |
| `flex`            | Item       | Grow / shrink / basis            |
| `align-self`      | Item       | Override cross axis for one item |
| `order`           | Item       | Visual reordering                |

### 6.13 Real-World Flexbox Example — Navigation Bar

```html
<nav class="navbar">
  <div class="logo">MyBrand</div>
  <ul class="nav-links">
    <li><a href="#">Home</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Services</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
  <button class="cta">Get Started</button>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 40px;
  background-color: #1a1a2e;
}

.logo {
  color: white;
  font-size: 1.4rem;
  font-weight: 700;
}

.nav-links {
  display: flex;
  gap: 32px;
  list-style: none;
}

.nav-links a {
  color: #ccc;
  text-decoration: none;
}

.nav-links a:hover {
  color: white;
}

.cta {
  background: #3a86ff;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
}
```

### 📝 Chapter 6 Summary

| Task                     | Solution                                          |
| ------------------------ | ------------------------------------------------- |
| Horizontal layout        | `display: flex`                                   |
| Center both axes         | `justify-content: center` + `align-items: center` |
| Space items evenly       | `justify-content: space-between`                  |
| Equal-width items        | `flex: 1` on each item                            |
| Fixed + flexible columns | `flex: 0 0 Xpx` + `flex: 1`                       |
| Gap between items        | `gap: Xpx`                                        |

### 🏋️ Exercise 6

1. Build a card row: 3 cards side by side using Flexbox, with equal width (`flex: 1`) and a `gap: 24px`.
2. Inside each card, use a `column` flex container to push the card's button to the bottom (using `margin-top: auto` on the button).
3. Build a centered hero section: full-height (`100vh`), centered heading and subheading using `display: flex; flex-direction: column; justify-content: center; align-items: center`.

---

<a name="chapter-7"></a>

## Chapter 7 — CSS Grid In Depth

### 7.1 What Is CSS Grid?

CSS Grid is a **two-dimensional** layout system. Unlike Flexbox (one axis at a time), Grid lets you control both rows and columns simultaneously.

Grid is perfect for:

- Page layouts (header, sidebar, main, footer)
- Image galleries
- Dashboard panels
- Any layout where both row and column placement matters

### 7.2 Creating a Grid Container

```css
.container {
  display: grid;
}
```

All direct children automatically become **grid items**.

### 7.3 Defining Columns and Rows

**`grid-template-columns`** defines column widths:

```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px; /* 3 columns of 200px */
  grid-template-columns: 1fr 1fr 1fr; /* 3 equal columns */
  grid-template-columns: 200px 1fr; /* Fixed sidebar + flexible main */
  grid-template-columns: repeat(3, 1fr); /* Same as 1fr 1fr 1fr */
}
```

**`fr` unit** — fractional unit — divides the available space:

```css
/* 3 columns: first gets 1 part, second gets 2 parts, third gets 1 part */
grid-template-columns: 1fr 2fr 1fr;
```

**`grid-template-rows`** defines row heights:

```css
.container {
  grid-template-rows: auto auto auto; /* Rows size to content */
  grid-template-rows: 100px 1fr auto; /* Fixed, flexible, auto */
}
```

### 7.4 `gap` — Space Between Grid Cells

```css
.container {
  gap: 20px; /* Both row and column gap */
  row-gap: 10px;
  column-gap: 20px;
}
```

### 7.5 Placing Items — `grid-column` and `grid-row`

Grid lines are numbered starting from 1. You can place items exactly:

```
     1   2   3   4
     |   |   |   |
1 —  [   ] [ ] [ ]
2 —  [   ] [   . ]
3 —  [         . ]
```

```css
.item-a {
  grid-column: 1 / 3; /* Start at line 1, end at line 3 (span 2 columns) */
  grid-row: 1 / 2; /* First row */
}

.item-b {
  grid-column: 2 / 4; /* Columns 2 to 4 */
  grid-row: 1 / 3; /* Rows 1 to 3 */
}
```

**Using `span`:**

```css
.item {
  grid-column: span 2;
} /* Span 2 columns from current position */
.item {
  grid-row: span 3;
} /* Span 3 rows */
```

### 7.6 Named Template Areas

One of Grid's most powerful features — define layout visually in CSS:

```css
.container {
  display: grid;
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
  min-height: 100vh;
}

.header {
  grid-area: header;
}
.sidebar {
  grid-area: sidebar;
}
.main {
  grid-area: main;
}
.footer {
  grid-area: footer;
}
```

```html
<div class="container">
  <header class="header">Header</header>
  <aside class="sidebar">Sidebar</aside>
  <main class="main">Main Content</main>
  <footer class="footer">Footer</footer>
</div>
```

> This pattern is incredibly readable. You can see the layout right in your CSS.

### 7.7 `auto-fill` and `auto-fit` — Responsive Grids

Create responsive grids without media queries:

```css
/* Fill in as many 250px columns as will fit */
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
}
```

- `auto-fill` — fills available space with tracks, even if empty
- `auto-fit` — collapses empty tracks (items expand to fill)
- `minmax(250px, 1fr)` — each column is at least 250px, at most 1fr

### 7.8 Alignment in Grid

Like Flexbox, Grid has alignment controls:

```css
/* Align items within their grid cell */
.container {
  align-items: center; /* Vertical (block axis) */
  justify-items: center; /* Horizontal (inline axis) */
  place-items: center; /* Shorthand for both */
}

/* Align the entire grid within the container */
.container {
  align-content: center;
  justify-content: space-between;
}

/* Override alignment for a single item */
.item {
  align-self: end;
  justify-self: start;
}
```

### 7.9 Implicit vs Explicit Grid

When items overflow your defined rows, the grid creates **implicit** rows:

```css
.container {
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 200px; /* Height for auto-created rows */
  grid-auto-flow: row; /* Default: fill by rows */
  /* grid-auto-flow: column;  Fill by columns */
  /* grid-auto-flow: dense;   Fill gaps automatically */
}
```

### 7.10 Grid vs Flexbox — When to Use What

| Scenario                           | Use             |
| ---------------------------------- | --------------- |
| Navigation links in a row          | Flexbox         |
| Vertically centering an element    | Flexbox         |
| Page layout (header/sidebar/main)  | Grid            |
| Image gallery                      | Grid            |
| Card row with equal height         | Flexbox or Grid |
| Complex, two-dimensional placement | Grid            |

> 💡 **They work great together.** Use Grid for the page structure, Flexbox for components within that structure.

### 7.11 Real-World Example — Magazine Layout

```html
<div class="magazine">
  <article class="featured">Big Story</article>
  <article class="story-2">Story 2</article>
  <article class="story-3">Story 3</article>
  <article class="story-4">Story 4</article>
</div>
```

```css
.magazine {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: 300px 200px;
  gap: 16px;
  grid-template-areas:
    "featured featured story-2"
    "story-3  story-4  story-4";
}

.featured {
  grid-area: featured;
  background: #3a86ff;
}
.story-2 {
  grid-area: story-2;
  background: #8338ec;
}
.story-3 {
  grid-area: story-3;
  background: #ff006e;
}
.story-4 {
  grid-area: story-4;
  background: #fb5607;
}
```

### 📝 Chapter 7 Summary

| Property                   | Purpose                           |
| -------------------------- | --------------------------------- |
| `grid-template-columns`    | Define column widths              |
| `grid-template-rows`       | Define row heights                |
| `grid-template-areas`      | Visual name-based layout          |
| `grid-column` / `grid-row` | Place an item exactly             |
| `span`                     | Make an item span multiple tracks |
| `auto-fill` / `auto-fit`   | Responsive columns                |
| `gap`                      | Space between tracks              |
| `place-items`              | Align items in their cells        |

### 🏋️ Exercise 7

1. Create a full-page layout using `grid-template-areas` with: `header`, `sidebar`, `main`, and `footer`.
2. Make the sidebar `250px` wide and the main area fill remaining space.
3. Add a photo gallery inside `main` using `repeat(auto-fill, minmax(200px, 1fr))` with 16px gap.
4. Bonus: Center the gallery items vertically within their cells using `place-items: center`.

---

<a name="chapter-8"></a>

## Chapter 8 — Positioning

### 8.1 The `position` Property

By default, elements follow normal document flow. The `position` property lets you step outside of that flow to place elements with precision.

```css
position: static; /* Default */
position: relative;
position: absolute;
position: fixed;
position: sticky;
```

### 8.2 `static` — The Default

```css
.element {
  position: static;
}
```

Elements are in normal flow. The `top`, `right`, `bottom`, `left` properties have **no effect** on static elements.

### 8.3 `relative` — Offset From Normal Position

The element stays in normal flow, but you can nudge it using offset properties:

```css
.nudged {
  position: relative;
  top: 10px; /* Move 10px down from its normal position */
  left: 20px; /* Move 20px right from its normal position */
}
```

> The space the element would normally occupy is **preserved** — other elements don't shift.

`position: relative` is also used as a **positioning context** for absolutely-positioned children.

### 8.4 `absolute` — Removed From Flow, Placed Precisely

An absolutely positioned element is **removed from normal flow** and placed relative to its nearest **positioned ancestor** (any ancestor with `position` other than `static`).

```css
.parent {
  position: relative; /* Becomes the positioning context */
  width: 300px;
  height: 200px;
}

.badge {
  position: absolute;
  top: 10px;
  right: 10px;
  background: red;
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
}
```

If there's no positioned ancestor, the element is positioned relative to the `<html>` element (the viewport).

### 8.5 `fixed` — Stays in Place While Scrolling

Fixed elements are positioned relative to the **viewport** and stay there even when the page scrolls:

```css
.sticky-nav {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: white;
  z-index: 100;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
```

> Common uses: fixed navigation bars, chat buttons, cookie banners.

### 8.6 `sticky` — Hybrid of Relative and Fixed

Sticky positioning acts `relative` until a scroll threshold is met, then becomes `fixed`:

```css
.section-header {
  position: sticky;
  top: 0; /* Sticks when it reaches the top of the viewport */
  background: white;
  z-index: 10;
}
```

> Common use: sticky table headers, sticky sidebars.

### 8.7 `z-index` — Controlling Stack Order

When elements overlap, `z-index` controls which appears on top:

```css
.modal-overlay {
  position: fixed;
  z-index: 1000;
}
.modal-box {
  position: fixed;
  z-index: 1001;
}
.dropdown {
  position: absolute;
  z-index: 500;
}
```

- Higher `z-index` = on top
- Only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`)
- Elements in the same stacking context are compared

### 8.8 Centering Tricks with Absolute Positioning

**Classic horizontal + vertical center:**

```css
.overlay {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  /* Moves back by half its own width and height */
}
```

**Full-cover overlay:**

```css
.cover {
  position: absolute;
  inset: 0; /* Shorthand for top: 0; right: 0; bottom: 0; left: 0 */
}
```

### 📝 Chapter 8 Summary

| Value      | In Flow?   | Positioned Relative To      |
| ---------- | ---------- | --------------------------- |
| `static`   | ✅ Yes     | N/A (no offset)             |
| `relative` | ✅ Yes     | Its own normal position     |
| `absolute` | ❌ No      | Nearest positioned ancestor |
| `fixed`    | ❌ No      | Viewport                    |
| `sticky`   | ✅/❌ Both | Viewport (after threshold)  |

### 🏋️ Exercise 8

1. Create a product card with an `<img>`, a title, and a price.
2. Add a `.badge` element ("Sale!") positioned `absolute` in the top-right corner of the card. Make sure the card has `position: relative`.
3. Create a fixed navigation bar at the top of the page.
4. Add a sticky section header that sticks when you scroll.

---

<a name="chapter-9"></a>

## Chapter 9 — Responsive Units

### 9.1 Why Units Matter

CSS offers many unit types. Choosing the right one is not arbitrary — it directly affects how your layout responds to different screen sizes, user settings, and contexts.

### 9.2 Absolute Units

These are fixed — they do not change with context.

| Unit             | Description                      |
| ---------------- | -------------------------------- |
| `px`             | Pixels — most common, precise    |
| `pt`             | Points — mostly for print        |
| `cm`, `mm`, `in` | Physical size — mostly for print |

```css
.box {
  width: 300px;
  font-size: 16px;
}
```

> `px` is reliable but inflexible. Avoid using it for font sizes and layout spacing.

### 9.3 `em` — Relative to Parent Font Size

`1em` equals the **current element's font size** (for `font-size`) or the **inherited font size** (for other properties):

```css
.parent {
  font-size: 20px;
}
.child {
  font-size: 1.5em;
} /* = 20 × 1.5 = 30px */
.child {
  padding: 1em;
} /* = 30px (based on own font-size) */
```

> ⚠️ `em` compounds in nested elements — a child inside a child inherits accumulated values. This can be tricky.

### 9.4 `rem` — Relative to Root Font Size

`1rem` always equals the **root** (`<html>`) font size — typically `16px`:

```css
html {
  font-size: 16px;
} /* Default browser setting */

h1 {
  font-size: 2.5rem;
} /* = 40px */
p {
  font-size: 1rem;
} /* = 16px */
.small {
  font-size: 0.875rem;
} /* = 14px */
```

> ✅ `rem` is predictable and doesn't compound. It's the preferred unit for font sizes and spacing.

**Pro tip:** Set the root to `10px` for easier math:

```css
html {
  font-size: 62.5%;
} /* 62.5% of 16px = 10px */
h1 {
  font-size: 4rem;
} /* = 40px */
p {
  font-size: 1.6rem;
} /* = 16px */
```

### 9.5 Percentage (`%`)

Percentage is relative to the **parent element's** corresponding property:

```css
.container {
  width: 800px;
}
.child {
  width: 50%;
} /* = 400px */

.parent {
  font-size: 20px;
}
.child {
  font-size: 80%;
} /* = 16px */
```

Common use: fluid widths that adapt to their container.

### 9.6 Viewport Units

| Unit   | Equals                      |
| ------ | --------------------------- |
| `vw`   | 1% of the viewport width    |
| `vh`   | 1% of the viewport height   |
| `vmin` | 1% of the smaller dimension |
| `vmax` | 1% of the larger dimension  |

```css
.hero {
  height: 100vh;
} /* Full-screen section */
.banner {
  width: 80vw;
} /* 80% of screen width */
h1 {
  font-size: 5vw;
} /* Font scales with screen width */
```

> ⚠️ Be careful with `100vh` on mobile — some browsers include/exclude the address bar. Use `min-height: 100svh` (small viewport height) for modern mobile support.

### 9.7 `min()`, `max()`, and `clamp()` — Smart Sizing

These CSS functions allow powerful responsive sizing:

**`min(a, b)`** — uses the smaller value:

```css
.container {
  width: min(90%, 1200px);
}
/* 90% on small screens, capped at 1200px on large screens */
```

**`max(a, b)`** — uses the larger value:

```css
p {
  font-size: max(1rem, 2vw);
}
/* At least 1rem, grows with viewport */
```

**`clamp(min, ideal, max)`** — fluid value with bounds:

```css
h1 {
  font-size: clamp(1.5rem, 4vw, 3rem);
}
/* At least 1.5rem, ideally 4vw, at most 3rem */

.container {
  width: clamp(320px, 90%, 1200px);
}
```

> `clamp()` is one of the most powerful modern CSS tools for fluid typography and layout.

### 9.8 `ch` and `ex`

```css
p {
  max-width: 65ch;
}
/* 65 characters wide — ideal readable line length */
/* ch = width of the "0" character in current font */
```

### 9.9 Unit Cheat Sheet

| Unit        | Relative To      | Best Used For                           |
| ----------- | ---------------- | --------------------------------------- |
| `px`        | Fixed            | Borders, shadows, precise sizing        |
| `rem`       | Root font size   | Font sizes, spacing                     |
| `em`        | Parent font size | Padding/margin relative to text         |
| `%`         | Parent dimension | Fluid widths/heights                    |
| `vw` / `vh` | Viewport         | Hero sections, full-screen elements     |
| `ch`        | Character width  | Readable line length                    |
| `clamp()`   | Range of values  | Fluid typography, responsive containers |

### 📝 Chapter 9 Summary

- Use `rem` for font sizes and consistent spacing
- Use `%` for fluid widths inside containers
- Use `vh` / `vw` for viewport-relative sizing
- Use `clamp()` for elements that should scale smoothly between bounds
- Avoid `px` for fonts — it ignores user accessibility preferences

### 🏋️ Exercise 9

1. Set your page's `html` font size to `62.5%` and rewrite your font sizes using `rem`.
2. Create a hero section with `height: 100vh`, `width: 100%`.
3. Create a container with `width: clamp(320px, 90%, 1100px); margin: 0 auto;`.
4. Set a paragraph's `max-width: 65ch` and observe how it creates a comfortable reading width.

---

<a name="chapter-10"></a>

## Chapter 10 — Transitions and Basic Animations

### 10.1 CSS Transitions

Transitions allow CSS properties to change smoothly over time, instead of instantly.

**Syntax:**

```css
element {
  transition: property duration timing-function delay;
}
```

**Example:**

```css
.button {
  background-color: #3a86ff;
  transition: background-color 0.3s ease;
}

.button:hover {
  background-color: #2563eb;
}
```

When hovered, the background smoothly transitions over 0.3 seconds instead of snapping instantly.

### 10.2 Transition Properties

```css
.card {
  transition-property: transform, box-shadow;
  transition-duration: 0.3s;
  transition-timing-function: ease-in-out;
  transition-delay: 0s;
}

/* Shorthand (multiple transitions separated by comma) */
.card {
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
}

/* Transition all animatable properties */
.button {
  transition: all 0.2s ease;
}
```

### 10.3 Timing Functions

| Value               | Behavior                                    |
| ------------------- | ------------------------------------------- |
| `ease`              | Slow start, fast middle, slow end (default) |
| `linear`            | Constant speed                              |
| `ease-in`           | Slow start, fast end                        |
| `ease-out`          | Fast start, slow end                        |
| `ease-in-out`       | Slow start and end                          |
| `cubic-bezier(...)` | Custom curve                                |

```css
.smooth {
  transition-timing-function: cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
```

### 10.4 Commonly Transitioned Properties

Not all properties can be transitioned, but most visual ones can:

```css
/* Transform effects */
.card:hover {
  transform: translateY(-4px);
}
.icon:hover {
  transform: scale(1.1) rotate(5deg);
}

/* Shadow on hover */
.card {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  transition:
    box-shadow 0.3s ease,
    transform 0.3s ease;
}
.card:hover {
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
  transform: translateY(-2px);
}

/* Opacity */
.overlay {
  opacity: 0;
  transition: opacity 0.4s ease;
}
.parent:hover .overlay {
  opacity: 1;
}
```

### 10.5 `transform` Property

`transform` lets you visually move, scale, rotate, and skew elements **without affecting layout**:

```css
/* Translate (move) */
.item {
  transform: translateX(20px);
}
.item {
  transform: translateY(-10px);
}
.item {
  transform: translate(20px, -10px);
}

/* Scale (resize) */
.item {
  transform: scale(1.1);
} /* 10% bigger */
.item {
  transform: scaleX(0.5);
} /* Half width */

/* Rotate */
.item {
  transform: rotate(45deg);
}
.item {
  transform: rotate(-90deg);
}

/* Skew */
.item {
  transform: skewX(10deg);
}

/* Multiple transforms — combine with spaces */
.item:hover {
  transform: translateY(-4px) scale(1.02) rotate(1deg);
}
```

> ⚠️ `transform` and `opacity` are the **GPU-accelerated properties** — animating these is smooth and performant. Avoid animating `width`, `height`, or `top/left` in transitions.

### 10.6 CSS Animations with `@keyframes`

For more complex animations, use `@keyframes`:

```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-title {
  animation: fadeInUp 0.6s ease forwards;
}
```

**Multi-step animation:**

```css
@keyframes pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
}

.icon {
  animation: pulse 2s ease-in-out infinite;
}
```

### 10.7 Animation Properties

```css
.element {
  animation-name: fadeInUp;
  animation-duration: 0.6s;
  animation-timing-function: ease;
  animation-delay: 0.2s;
  animation-iteration-count: 1; /* or: infinite */
  animation-direction: normal; /* or: reverse, alternate */
  animation-fill-mode: forwards; /* Keeps final state after animation */

  /* Shorthand */
  animation: fadeInUp 0.6s ease 0.2s 1 normal forwards;
}
```

### 10.8 Staggered Animations with `animation-delay`

```css
.card {
  animation: fadeInUp 0.5s ease both;
}
.card:nth-child(1) {
  animation-delay: 0s;
}
.card:nth-child(2) {
  animation-delay: 0.1s;
}
.card:nth-child(3) {
  animation-delay: 0.2s;
}
```

### 10.9 Performance Best Practices

✅ Animate `transform` and `opacity` — GPU-accelerated, smooth.
❌ Avoid animating `width`, `height`, `margin`, `padding`, `top`, `left` — cause layout recalculation (expensive).

```css
/* Good */
.expand:hover {
  transform: scale(1.1);
}

/* Avoid */
.expand:hover {
  width: 120%;
}
```

Use `will-change` to hint the browser for complex animations:

```css
.animated {
  will-change: transform;
}
```

### 📝 Chapter 10 Summary

| Concept      | Key Point                                    |
| ------------ | -------------------------------------------- |
| `transition` | Smooth property change on state              |
| `transform`  | Move, scale, rotate without affecting layout |
| `@keyframes` | Define multi-step animations                 |
| `animation`  | Apply keyframe animations to elements        |
| Performance  | Animate `transform` and `opacity` only       |

### 🏋️ Exercise 10

1. Create three cards. On hover, each card should: lift up with `translateY(-6px)` and gain a deeper `box-shadow`.
2. Write a `@keyframes fadeInUp` animation and apply it to a page heading.
3. Create a loading spinner using `@keyframes spin` with `transform: rotate(360deg)` and `animation: spin 1s linear infinite`.
4. Add staggered entrance animations to 4 cards using `animation-delay`.

---

<a name="chapter-11"></a>

## Chapter 11 — Reusable Styling Patterns and Best Practices

### 11.1 The CSS Reset

Browsers apply their own default styles. A CSS reset normalizes these:

```css
/* Minimal Modern Reset */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  font-size: 62.5%;
  scroll-behavior: smooth;
}

body {
  font-family: system-ui, sans-serif;
  font-size: 1.6rem;
  line-height: 1.6;
  color: #1a1a1a;
}

img,
video {
  max-width: 100%;
  display: block;
}

input,
button,
textarea,
select {
  font: inherit;
}

ul,
ol {
  list-style: none;
}
```

### 11.2 Utility Classes (the Building Blocks Pattern)

Utility classes apply a single style:

```css
/* Spacing */
.mt-1 {
  margin-top: 0.4rem;
}
.mt-2 {
  margin-top: 0.8rem;
}
.mt-4 {
  margin-top: 1.6rem;
}
.p-4 {
  padding: 1.6rem;
}

/* Text */
.text-center {
  text-align: center;
}
.text-bold {
  font-weight: 700;
}
.text-muted {
  color: #777;
}

/* Display */
.d-flex {
  display: flex;
}
.d-none {
  display: none;
}
.d-block {
  display: block;
}
```

> 💡 This is the approach used by frameworks like Tailwind CSS — though for learning, knowing the underlying CSS is essential before using utilities.

### 11.3 Component-Based CSS

Group related styles together for a component:

```css
/* ===== CARD COMPONENT ===== */
.card {
  background: white;
  border-radius: 12px;
  border: 1px solid #e5e7eb;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.06);
  overflow: hidden;
  transition:
    box-shadow 0.2s ease,
    transform 0.2s ease;
}

.card:hover {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
  transform: translateY(-2px);
}

.card__image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}
.card__body {
  padding: 20px;
}
.card__title {
  font-size: 1.1rem;
  font-weight: 600;
  margin-bottom: 8px;
}
.card__text {
  color: #555;
  font-size: 0.95rem;
  line-height: 1.6;
}
.card__footer {
  padding: 12px 20px;
  border-top: 1px solid #f0f0f0;
}
```

> This naming pattern (`component__element`) is called **BEM** (Block Element Modifier). It prevents naming conflicts in large projects.

### 11.4 CSS Variables as a Design System

Define your visual tokens once:

```css
:root {
  /* Colors */
  --color-primary: #3a86ff;
  --color-secondary: #8338ec;
  --color-accent: #ff006e;
  --color-text: #1a1a1a;
  --color-muted: #6b7280;
  --color-bg: #ffffff;
  --color-border: #e5e7eb;

  /* Typography */
  --font-sans: "Inter", system-ui, sans-serif;
  --font-serif: "Georgia", serif;
  --text-sm: 1.4rem;
  --text-base: 1.6rem;
  --text-lg: 2rem;
  --text-xl: 2.5rem;
  --text-2xl: 3.5rem;

  /* Spacing */
  --space-xs: 0.4rem;
  --space-sm: 0.8rem;
  --space-md: 1.6rem;
  --space-lg: 3.2rem;
  --space-xl: 6.4rem;

  /* Borders */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
  --radius-pill: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 4px rgba(0, 0, 0, 0.06);
  --shadow-md: 0 4px 16px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 8px 32px rgba(0, 0, 0, 0.15);
}
```

### 11.5 BEM Naming Convention

BEM stands for **Block — Element — Modifier**:

```
.block {}                  → Component
.block__element {}         → Part of the component
.block--modifier {}        → Variant of the component
.block__element--modifier {}
```

Examples:

```css
.button {
} /* Block */
.button__icon {
} /* Element: icon inside the button */
.button--primary {
} /* Modifier: primary variant */
.button--large {
} /* Modifier: large size */
.button--primary.button--large {
} /* Combined modifiers */
```

```html
<button class="button button--primary button--large">
  <span class="button__icon">→</span>
  Get Started
</button>
```

### 11.6 Common CSS Patterns

**Centered container:**

```css
.container {
  width: clamp(320px, 90%, 1200px);
  margin-inline: auto;
  padding-inline: var(--space-md);
}
```

**Visually hidden (accessible):**

```css
.sr-only {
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

**Truncate text:**

```css
.truncate {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

**Aspect ratio:**

```css
.video-container {
  aspect-ratio: 16 / 9;
  width: 100%;
}
```

**Image cover:**

```css
.thumbnail {
  width: 100%;
  height: 200px;
  object-fit: cover;
  object-position: center;
}
```

### 11.7 Maintainability Best Practices

✅ **Do:**

- Use CSS variables for repeated values
- Organize CSS in sections (reset → base → layout → components → utilities)
- Use meaningful, descriptive class names
- Keep selectors short and specific enough
- Comment sections of your CSS

❌ **Avoid:**

- Over-qualified selectors (`div.container p.text`)
- Deeply nested selectors (`.page .main .sidebar .widget .title`)
- Magic numbers (`margin-top: 37px` — why 37?)
- `!important` in your own code
- Inline styles for layout
- Repeating values — use variables instead

### 11.8 CSS File Organization

```css
/* =====================
   1. RESET & BASE
   ===================== */

/* =====================
   2. CSS VARIABLES
   ===================== */

/* =====================
   3. TYPOGRAPHY
   ===================== */

/* =====================
   4. LAYOUT
   ===================== */

/* =====================
   5. COMPONENTS
   — buttons
   — cards
   — forms
   — navigation
   ===================== */

/* =====================
   6. UTILITIES
   ===================== */
```

### 📝 Chapter 11 Summary

| Pattern             | Why It Matters                         |
| ------------------- | -------------------------------------- |
| CSS Reset           | Consistent baseline across browsers    |
| CSS Variables       | Centralized, reusable design tokens    |
| BEM Naming          | Predictable, conflict-free class names |
| Component-based CSS | Encapsulated, reusable styles          |
| File organization   | Maintainable at scale                  |

### 🏋️ Exercise 11

1. Create a complete CSS boilerplate: reset, CSS variables (colors, spacing, typography), and base body styles.
2. Build a `.button` component with two modifiers: `--primary` and `--ghost`, and a `--large` size modifier.
3. Organize your CSS file using comment section headers.
4. Refactor any magic numbers you have in your CSS to named CSS variables.

---

<a name="chapter-12"></a>

## Chapter 12 — Global Recap and Final Project

### 12.1 What You've Learned

Over this mini-book, you've built a comprehensive foundation in CSS. Here's a complete picture:

| Chapter | Core Skill Gained                                     |
| ------- | ----------------------------------------------------- |
| 1       | How CSS works, syntax, the cascade                    |
| 2       | Selectors, specificity, pseudo-classes, CSS variables |
| 3       | Box model, spacing, borders, overflow                 |
| 4       | Colors, backgrounds, gradients, typography            |
| 5       | Display types and flow layout                         |
| 6       | Flexbox — alignment, spacing, item control            |
| 7       | CSS Grid — 2D layouts, named areas, auto-fill         |
| 8       | Positioning — relative, absolute, fixed, sticky       |
| 9       | Responsive units — rem, em, vh, vw, clamp()           |
| 10      | Transitions, transforms, and keyframe animations      |
| 11      | Reusable patterns, BEM, CSS variables, organization   |

### 12.2 Quick Reference Card

**The Essential Toolbox:**

```css
/* Layout */
display: flex | grid | block | inline-block | none
flex: 1 | 0 0 250px
grid-template-columns: repeat(3, 1fr) | 250px 1fr
gap: 20px

/* Alignment (Flex/Grid) */
justify-content: center | space-between | flex-start
align-items: center | flex-start | flex-end
place-items: center

/* Box Model */
box-sizing: border-box
padding: 16px 24px
margin: 0 auto
border: 1px solid #ccc
border-radius: 8px

/* Positioning */
position: relative | absolute | fixed | sticky
top | right | bottom | left | inset
z-index: 100

/* Typography */
font-family: 'Inter', sans-serif
font-size: clamp(1rem, 2vw, 1.5rem)
line-height: 1.6
font-weight: 400 | 700

/* Color */
color: #1a1a1a
background: linear-gradient(135deg, #667eea, #764ba2)

/* Effects */
transition: transform 0.3s ease
transform: translateY(-4px) scale(1.02)
box-shadow: 0 4px 16px rgba(0,0,0,0.1)
opacity: 0.8
```

### 12.3 Final Project — Build a Personal Portfolio Page

Apply everything you've learned in one cohesive project.

**The page should include:**

1. **Fixed navigation bar** — logo left, links right (Flexbox), with hover transitions
2. **Hero section** — full-viewport (`100vh`), centered content (Flexbox), gradient background, animated headline (CSS animation)
3. **About section** — two-column layout (Grid or Flexbox), text + image
4. **Skills section** — a grid of skill cards (Grid `auto-fill`)
5. **Projects section** — 3-column card grid (Grid), each card with hover lift effect
6. **Contact section** — centered text, email link button
7. **Footer** — simple flex layout

**Technical Requirements:**

- ✅ External stylesheet (`styles.css`)
- ✅ CSS Variables for all colors and spacing
- ✅ BEM naming (or organized class names)
- ✅ `box-sizing: border-box` globally
- ✅ Use `rem` for font sizes
- ✅ At least one `@keyframes` animation
- ✅ Hover transitions on interactive elements
- ✅ A centered `.container` class with `clamp()`

---

### 12.4 What Comes Next

You now have solid CSS fundamentals. In the series:

- **Mini-Book 3 — Web Design Principles & Responsive Design** will take your CSS knowledge and teach you _how to design_ — visual hierarchy, color theory, spacing, and then make everything work beautifully across all screen sizes with media queries and the mobile-first approach.

- **Mini-Book 4 — JavaScript** will bring your pages to life with interactivity — DOM manipulation, events, form validation, and dynamic behavior.

---

> 🎉 **Congratulations!** You've completed Mini-Book 2 — CSS in Depth.
> You can now confidently select elements with precision, control spacing and layout using the box model, build complex page layouts with Flexbox and Grid, position elements with accuracy, write fluid responsive units, add smooth animations and transitions, and maintain clean, scalable stylesheets.

---

_CSS in Depth — Mini-Book 2 of 4 | The Frontend Crash Course_
