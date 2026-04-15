# 📘 Mini-Book 2 — CSS in Depth
## A Complete Beginner's Guide to Styling the Web

---

> **Series:** Web Design & Frontend Development Crash Course  
> **Book:** 2 of 4  
> **Level:** Beginner → Intermediate  
> **Prerequisites:** Basic HTML knowledge (Mini-Book 1)

---

## Welcome to This Book

You already know how to build the *structure* of a webpage with HTML. But if you opened your HTML file in a browser right now, it would look like a plain document — black text on a white background, no colors, no layout, no personality.

That's where **CSS** comes in.

CSS is what transforms a bare HTML skeleton into a beautiful, readable, well-organized webpage. It controls everything visual: colors, fonts, spacing, size, layout, and much more.

In this book, you will learn CSS from the very beginning. We will not assume you know anything about it. Every property will be explained — not just *what* it does, but *why* it exists and *how* to think about it. By the end, you will be able to style full web pages with confidence.

---

## 📋 Table of Contents

1. What Is CSS and How Does It Work?
2. Writing CSS — The Three Ways
3. Selectors — Targeting HTML Elements
4. The Cascade, Specificity, and Inheritance
5. Colors and Backgrounds
6. Typography — Styling Text
7. The Box Model — The Most Important CSS Concept
8. The `display` Property — Block, Inline, and Inline-Block
9. Floats — The Old Way to Create Layouts
10. Flexbox — Modern One-Dimensional Layouts
11. CSS Grid — Modern Two-Dimensional Layouts
12. Positioning — Taking Elements Out of the Flow
13. Units in CSS — px, %, em, rem, vw, vh
14. Reusable Patterns and CSS Best Practices
15. Global Learning Recap

---

---

# Chapter 1 — What Is CSS and How Does It Work?

## 1.1 CSS Stands For Cascading Style Sheets

Let's break that down:

- **Cascading** — Rules can come from multiple places, and they "cascade" (flow down) together with a priority system deciding which one wins. We'll cover this in Chapter 4.
- **Style** — It controls appearance: colors, sizes, fonts, spacing, layout.
- **Sheets** — These rules are written in files (or blocks of code) called "stylesheets."

CSS is a language specifically designed to describe how HTML elements should look. It is not a programming language — it does not do logic or calculations on its own. It is a **declarative language**, meaning you *declare* how things should look, and the browser takes care of the rest.

---

## 1.2 How Does the Browser Use CSS?

When you open a webpage, the browser does several things in order:

1. **Reads your HTML file** — Builds a tree of all your elements (called the DOM).
2. **Reads your CSS** — Collects all the style rules.
3. **Matches CSS rules to HTML elements** — Figures out which styles apply to which elements.
4. **Paints the page** — Draws everything on screen with the correct appearance.

This means HTML and CSS are always working together. HTML says *what* is on the page; CSS says *how it looks*.

---

## 1.3 A Quick First Example

Imagine this HTML:

```html
<p>Hello, world!</p>
```

Without CSS, it renders as plain black text on a white background. Now add this CSS:

```css
p {
  color: steelblue;
  font-size: 24px;
  font-weight: bold;
}
```

Now the paragraph renders as large, bold, steel-blue text. You told the browser: *"Find every `<p>` element and style it this way."*

That single block — targeting an element and declaring properties — is the fundamental unit of CSS.

---

## 1.4 The Anatomy of a CSS Rule

```css
selector {
  property: value;
  property: value;
}
```

- **Selector** — Identifies which HTML element(s) to style.
- **Property** — The aspect of the element you want to change (e.g., `color`, `font-size`, `background`).
- **Value** — What you want to set that property to (e.g., `red`, `16px`, `#fff`).
- **Declaration** — One `property: value` pair.
- **Declaration block** — All the declarations inside `{ }`.
- **Rule** — The selector plus its declaration block.

```css
/* This is a CSS comment — the browser ignores it */

h1 {                    /* ← selector */
  color: navy;          /* ← declaration (property: value) */
  font-size: 36px;      /* ← another declaration */
}                       /* ← end of rule */
```

---

## 📝 Chapter 1 Summary

- CSS controls the visual appearance of HTML elements.
- CSS is written as rules: `selector { property: value; }`.
- The browser reads HTML and CSS together to draw the page.
- CSS is a declarative language — you describe the result, not the steps.

---

---

# Chapter 2 — Writing CSS: The Three Ways

Before diving deeper, you need to know *where* to write CSS. There are three methods, each with a specific use case.

---

## 2.1 Method 1 — External Stylesheet (Recommended)

You write your CSS in a separate `.css` file and link it to your HTML using a `<link>` tag in the `<head>`.

**style.css:**
```css
body {
  background-color: #f5f5f5;
  font-family: Arial, sans-serif;
}

h1 {
  color: darkblue;
}
```

**index.html:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Page</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Hello from CSS!</h1>
</body>
</html>
```

**Why this is recommended:**
- One CSS file can style many HTML pages.
- Keeps HTML clean and readable.
- Easy to update styles in one place.
- The browser can cache (save) the CSS file so pages load faster.

---

## 2.2 Method 2 — Internal (Embedded) Styles

You write CSS directly inside a `<style>` tag in your HTML `<head>`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Page</title>
  <style>
    body {
      background-color: lightyellow;
    }
    h1 {
      color: darkgreen;
    }
  </style>
</head>
<body>
  <h1>Hello!</h1>
</body>
</html>
```

**When to use it:** Useful for quick tests or when you have a single-page project. Not ideal for multi-page websites because you'd have to copy styles into every page.

---

## 2.3 Method 3 — Inline Styles

You write CSS directly on an HTML element using the `style` attribute.

```html
<p style="color: red; font-size: 20px;">This text is red and large.</p>
```

**When to use it:** Almost never for regular styling. Inline styles are the hardest to maintain. However, they are sometimes used in specific situations (like when JavaScript needs to apply styles dynamically).

**Why to avoid it for regular use:**
- It mixes content and presentation in one place.
- You cannot reuse the styles.
- It is the hardest to override.

---

## 2.4 The Golden Rule

> Always use **external stylesheets** for real projects.  
> Use **internal styles** for quick experiments.  
> Use **inline styles** only when absolutely necessary.

---

## 📝 Chapter 2 Summary

| Method | Where Written | Best For |
|---|---|---|
| External | Separate `.css` file | Real projects (always preferred) |
| Internal | `<style>` in `<head>` | Single pages, quick tests |
| Inline | `style=""` on element | Rarely — JS-driven styles only |

---

---

# Chapter 3 — Selectors: Targeting HTML Elements

A **selector** is the part of a CSS rule that says "which element(s) should I style?" Selectors are one of the most powerful features of CSS. Knowing them well means you can style any element precisely without touching your HTML.

---

## 3.1 The Element (Type) Selector

Targets every instance of an HTML tag.

```css
p {
  color: gray;
}
```

This makes **every** `<p>` on the page gray. Simple, broad, and useful for setting defaults.

---

## 3.2 The Class Selector

A class is a name you give to one or more HTML elements, and then target in CSS using a dot (`.`).

**HTML:**
```html
<p class="highlight">This paragraph is highlighted.</p>
<p>This one is not.</p>
<h2 class="highlight">This heading is also highlighted.</h2>
```

**CSS:**
```css
.highlight {
  background-color: yellow;
  font-weight: bold;
}
```

**Why classes are the most useful selector:**
- You can apply the same class to many different elements.
- One element can have multiple classes: `class="highlight large-text"`.
- Classes are reusable — the foundation of maintainable CSS.

---

## 3.3 The ID Selector

An ID targets a single unique element. You define an ID on an element with `id="name"` and target it in CSS with `#`.

```html
<header id="main-header">...</header>
```

```css
#main-header {
  background-color: navy;
  color: white;
}
```

**Important rule:** An ID must be unique on a page — only one element per page should have a given ID. IDs have very high specificity (more on this in Chapter 4), which can cause headaches. Use classes when in doubt.

---

## 3.4 The Universal Selector

The `*` selector targets **every single element** on the page.

```css
* {
  box-sizing: border-box; /* We'll learn why this is useful in Chapter 7 */
  margin: 0;
  padding: 0;
}
```

This is commonly used for CSS resets — removing default browser styles so you start from a clean slate.

---

## 3.5 Grouping Selectors

You can apply the same styles to multiple selectors by separating them with commas.

```css
h1, h2, h3 {
  font-family: Georgia, serif;
  color: #222;
}
```

Instead of writing three separate rules, you write one. Much cleaner.

---

## 3.6 Descendant Selector

Targets an element only when it is **inside** another element.

```css
article p {
  line-height: 1.8;
}
```

This only styles `<p>` elements that are **inside** an `<article>`. Paragraphs elsewhere on the page are unaffected. The space between `article` and `p` means "descendant of."

---

## 3.7 Child Selector (`>`)

Similar to descendant, but only targets **direct children** (not grandchildren).

```css
ul > li {
  list-style-type: square;
}
```

This targets `<li>` elements that are directly inside a `<ul>`, but not `<li>` elements nested deeper inside another list.

---

## 3.8 Pseudo-Classes — Targeting States

Pseudo-classes let you style elements based on their **state** or **position**, not just what they are.

```css
/* Style a link when the mouse hovers over it */
a:hover {
  color: orange;
  text-decoration: underline;
}

/* Style a button when it is being clicked */
button:active {
  background-color: darkblue;
}

/* Style the first paragraph inside an article */
article p:first-child {
  font-size: 1.2em;
  font-weight: bold;
}

/* Style every other table row */
tr:nth-child(even) {
  background-color: #f0f0f0;
}
```

The colon (`:`) before the keyword is what makes it a pseudo-class. These are incredibly useful for interactive styling without JavaScript.

---

## 3.9 Pseudo-Elements — Targeting Parts of Elements

Pseudo-elements let you style a specific **part** of an element.

```css
/* Style only the first line of a paragraph */
p::first-line {
  font-weight: bold;
}

/* Add content before an element */
h2::before {
  content: "▶ ";
  color: steelblue;
}
```

Notice the double colon `::` — this is the modern syntax for pseudo-elements (vs. pseudo-classes which use single `:`).

---

## 3.10 Attribute Selector

Targets elements based on their HTML attributes.

```css
/* Target all inputs of type "email" */
input[type="email"] {
  border: 2px solid steelblue;
}

/* Target all links that open in a new tab */
a[target="_blank"] {
  color: green;
}
```

---

## 📝 Chapter 3 Summary

| Selector | Syntax | Targets |
|---|---|---|
| Element | `p` | All `<p>` tags |
| Class | `.highlight` | All elements with `class="highlight"` |
| ID | `#header` | One element with `id="header"` |
| Universal | `*` | Every element |
| Grouping | `h1, h2, h3` | All listed elements |
| Descendant | `article p` | `<p>` inside `<article>` (any depth) |
| Child | `ul > li` | `<li>` directly inside `<ul>` |
| Pseudo-class | `a:hover` | Links being hovered |
| Pseudo-element | `p::first-line` | First line of `<p>` |
| Attribute | `input[type="text"]` | Inputs of type text |

### ✏️ Exercise 3

Create an HTML page with at least one heading, two paragraphs, a list, and a link. Write CSS that:
1. Makes all headings dark blue using an element selector.
2. Highlights one specific paragraph with a yellow background using a class.
3. Changes the link color to green on hover using a pseudo-class.
4. Makes the first list item bold using `:first-child`.

---

---

# Chapter 4 — The Cascade, Specificity, and Inheritance

This chapter explains one of the most misunderstood aspects of CSS — *why* some rules win over others. Understanding this will save you enormous frustration.

---

## 4.1 What Is the Cascade?

The word "Cascading" in CSS means that styles can come from multiple sources and they all flow together. When two rules target the same element and set the same property, there needs to be a way to decide which one "wins." That decision process is called **the cascade**.

The cascade considers three things (in order of importance):

1. **Origin** — Where does the rule come from? (Browser default, external stylesheet, inline style?)
2. **Specificity** — How specific is the selector?
3. **Order** — When everything else is equal, the rule written *last* wins.

---

## 4.2 Specificity — The Points System

Every selector has a **specificity score** — a measure of how "targeted" it is. The more specific the selector, the higher the score, and the more likely it is to win.

Think of specificity like a score with three slots: `(A, B, C)`

| Selector type | Points |
|---|---|
| Inline style (`style=""`) | 1,0,0,0 — always wins |
| ID selector (`#id`) | 0,1,0,0 |
| Class, pseudo-class, attribute | 0,0,1,0 |
| Element, pseudo-element | 0,0,0,1 |

Examples:

```css
p { color: gray; }              /* Score: 0,0,0,1 */
.text { color: blue; }          /* Score: 0,0,1,0 */
#intro { color: red; }          /* Score: 0,1,0,0 */
```

If all three rules target the same `<p>`, the ID wins (`red`). If there's no ID rule, the class wins (`blue`).

```css
article p { color: gray; }         /* Score: 0,0,0,2 */
.content p { color: blue; }        /* Score: 0,0,1,1 */
.content .text { color: green; }   /* Score: 0,0,2,0 — wins */
```

**The practical lesson:** Don't try to memorize the exact numbers. Just remember this order:

> `inline styles` > `#id` > `.class` > `element`

---

## 4.3 The `!important` Keyword

There's a way to force a rule to win regardless of specificity:

```css
p {
  color: gray !important;
}
```

This overrides everything — even inline styles. **Use it sparingly.** Overusing `!important` makes CSS very hard to debug and maintain.

---

## 4.4 Order Matters When Specificity Ties

When two rules have identical specificity, the one written **later in the file** wins.

```css
p {
  color: blue;
}

p {
  color: red; /* This wins — it comes later */
}
```

This is why the order of your CSS rules matters, and why you should put more specific/override rules below the general ones.

---

## 4.5 Inheritance — Styles That Pass Down

Some CSS properties are **inherited** — when you set them on a parent element, they automatically apply to all its children.

```css
body {
  font-family: Arial, sans-serif;
  color: #333;
}
```

Now *every* element inside `<body>` will use Arial font and dark gray text, without you having to set it on each one. That's inheritance.

**Properties that are inherited (common ones):**
- `color`
- `font-family`
- `font-size`
- `font-weight`
- `line-height`
- `text-align`

**Properties that are NOT inherited (common ones):**
- `margin`
- `padding`
- `border`
- `background`
- `width`, `height`

**Why?** Because properties that control *text content* make sense to inherit (you want all text in a section to look the same), while properties that control *box/layout* behavior don't (you don't want every element to inherit your container's border).

---

## 4.6 The `inherit`, `initial`, and `unset` Keywords

You can explicitly control inheritance:

```css
/* Force a property to inherit from its parent */
.child {
  color: inherit;
}

/* Reset a property to the browser's default */
.child {
  color: initial;
}

/* Remove the property value completely (acts like inherit for inheritable props) */
.child {
  color: unset;
}
```

---

## 📝 Chapter 4 Summary

- The **cascade** determines which CSS rule wins when there's a conflict.
- **Specificity** is the main factor: IDs beat classes, classes beat elements.
- **Order** is the tiebreaker: later rules win.
- **Inheritance** means children automatically get some styles from parents.
- Use `!important` only as a last resort.

---

---

# Chapter 5 — Colors and Backgrounds

Colors and backgrounds are among the most immediately impactful things you can control with CSS. Let's understand all the ways to work with them.

---

## 5.1 The `color` Property

The `color` property sets the **text color** of an element. It is inherited, so setting it on a parent affects all text inside.

```css
h1 {
  color: navy;
}

p {
  color: #555555; /* Dark gray */
}
```

---

## 5.2 Ways to Specify Colors in CSS

CSS gives you several ways to write a color value. They are all equivalent — choose what's clearest for you.

### Named Colors
CSS has 140+ named colors.

```css
color: red;
color: tomato;
color: steelblue;
color: mediumseagreen;
color: goldenrod;
```

Named colors are easy to read but limited. They're good for quick tests.

### Hexadecimal (Hex) Colors
The most common format in professional CSS. A `#` followed by 6 hex digits (0–9 and a–f), representing Red, Green, Blue values.

```css
color: #ff0000;  /* Pure red */
color: #00ff00;  /* Pure green */
color: #0000ff;  /* Pure blue */
color: #ffffff;  /* White */
color: #000000;  /* Black */
color: #3a86ff;  /* A nice medium blue */
```

You can also use a shorthand when each pair of digits is the same:
```css
color: #fff;    /* Same as #ffffff */
color: #333;    /* Same as #333333 */
```

### RGB Colors
RGB stands for Red, Green, Blue. Each channel ranges from 0 to 255.

```css
color: rgb(255, 0, 0);     /* Red */
color: rgb(58, 134, 255);  /* Medium blue */
color: rgb(100, 100, 100); /* Medium gray */
```

### RGBA — RGB with Transparency
The `a` stands for **alpha** (opacity). `1` is fully opaque, `0` is fully transparent.

```css
color: rgba(0, 0, 0, 0.5);       /* 50% transparent black */
background-color: rgba(58, 134, 255, 0.2); /* Very light blue overlay */
```

### HSL Colors
HSL stands for Hue, Saturation, Lightness — a more intuitive model.

- **Hue**: 0–360, the color on the color wheel (0=red, 120=green, 240=blue)
- **Saturation**: 0%–100% (0% is gray, 100% is vivid)
- **Lightness**: 0%–100% (0% is black, 50% is normal, 100% is white)

```css
color: hsl(210, 100%, 50%); /* A bright blue */
color: hsl(0, 80%, 50%);    /* A warm red */
color: hsl(120, 60%, 40%);  /* A medium green */
```

HSL is great when you want to adjust a color — just tweak the lightness value.

---

## 5.3 The `background-color` Property

Sets the background color of an element's box.

```css
body {
  background-color: #f0f4f8; /* Light gray-blue — easy on the eyes */
}

.card {
  background-color: white;
}

.alert {
  background-color: #fff3cd; /* Soft yellow */
  color: #856404;
}
```

---

## 5.4 The `background-image` Property

You can set an image as a background.

```css
.hero {
  background-image: url('hero-photo.jpg');
}
```

**Important:** A background image sits *behind* content. It is decorative, not content — use `<img>` for images that are part of your content.

---

## 5.5 Controlling Background Images

When you use a background image, you usually need to control how it behaves:

### `background-size`

```css
.hero {
  background-image: url('hero.jpg');
  background-size: cover;   /* Scale to fill the entire element, crop if needed */
}

.pattern {
  background-image: url('pattern.png');
  background-size: 50px 50px; /* Specific size */
}

.logo-bg {
  background-image: url('logo.png');
  background-size: contain; /* Scale to fit, keep entire image visible */
}
```

`cover` is the most commonly used value for hero sections — it ensures the image always fills the container without distortion.

### `background-position`

Controls where the background image starts.

```css
.hero {
  background-image: url('hero.jpg');
  background-size: cover;
  background-position: center center; /* X: center, Y: center */
}

.banner {
  background-position: top right;
}
```

### `background-repeat`

By default, background images repeat (tile) to fill the element. Control this:

```css
.hero {
  background-repeat: no-repeat;  /* Don't tile */
}

.pattern {
  background-repeat: repeat;       /* Tile in both directions (default) */
}
```

### `background-attachment`

```css
.parallax {
  background-image: url('mountain.jpg');
  background-size: cover;
  background-attachment: fixed; /* Image stays fixed as page scrolls — creates a parallax effect */
}
```

---

## 5.6 CSS Gradients as Backgrounds

You can create beautiful backgrounds without images using gradients.

### Linear Gradient

```css
.header {
  background-image: linear-gradient(to right, #3a86ff, #8338ec);
}

/* With direction and multiple colors */
.banner {
  background-image: linear-gradient(135deg, #f72585, #7209b7, #3a0ca3);
}
```

### Radial Gradient

```css
.spotlight {
  background-image: radial-gradient(circle, #ffffff, #3a86ff);
}
```

---

## 5.7 The `opacity` Property

Controls the transparency of an **entire element** (including its content).

```css
.overlay {
  opacity: 0.7; /* 70% opaque — content is also partially transparent */
}
```

Note: `opacity` affects everything inside the element. If you only want a transparent background, use `rgba()` on `background-color` instead.

---

## 📝 Chapter 5 Summary

- Use `color` for text, `background-color` for backgrounds.
- Colors can be written as names, hex (`#ff0000`), rgb, rgba, or hsl.
- `background-image` places decorative images behind content.
- Control background images with `background-size`, `background-position`, and `background-repeat`.
- Gradients are pure CSS backgrounds — no image files needed.

### ✏️ Exercise 5

Create a webpage with:
1. A `<body>` with a very light gray background (use hex).
2. A `<header>` with a blue-to-purple gradient background and white text.
3. A `<section>` with a white background, styled like a card.
4. A `<div>` with a semi-transparent overlay using `rgba`.

---

---

# Chapter 6 — Typography: Styling Text

Text is the primary medium of the web. Great typography makes content readable, professional, and pleasant. CSS gives you complete control over how text looks.

---

## 6.1 `font-family` — Choosing a Font

This property sets the typeface. Always list multiple fonts as a fallback chain.

```css
body {
  font-family: 'Segoe UI', Arial, sans-serif;
}

h1 {
  font-family: Georgia, 'Times New Roman', serif;
}

code {
  font-family: 'Courier New', Courier, monospace;
}
```

**How the fallback chain works:** The browser tries the first font. If it's not available, it tries the second, then the third. The last value is always a **generic family** — `serif`, `sans-serif`, or `monospace` — which the browser always has.

### Using Google Fonts

You can import free, high-quality fonts from Google Fonts. Add this in your `<head>`:

```html
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
```

Then use it in CSS:

```css
body {
  font-family: 'Roboto', sans-serif;
}
```

---

## 6.2 `font-size` — Text Size

```css
body {
  font-size: 16px; /* Base size — 16px is the browser default */
}

h1 {
  font-size: 36px;
}

small {
  font-size: 12px;
}
```

We'll cover relative units (`em`, `rem`) in Chapter 13. For now, `px` is straightforward for learning.

---

## 6.3 `font-weight` — Text Boldness

```css
p {
  font-weight: normal;   /* Regular weight — same as 400 */
}

strong {
  font-weight: bold;     /* Bold — same as 700 */
}

h1 {
  font-weight: 900;      /* Extra bold (if font supports it) */
}

.light-text {
  font-weight: 300;      /* Light (if font supports it) */
}
```

Numbers go from 100 (thin) to 900 (black). Not all fonts support every weight.

---

## 6.4 `font-style` — Italic Text

```css
em {
  font-style: italic;
}

.quote {
  font-style: italic;
}

.reset-italic {
  font-style: normal; /* Removes italic from an element */
}
```

---

## 6.5 `text-align` — Horizontal Alignment

```css
h1 {
  text-align: center;
}

p {
  text-align: left;      /* Default for most languages */
}

.legal-text {
  text-align: justify;   /* Text fills the full width, like a newspaper */
}

.price-tag {
  text-align: right;
}
```

---

## 6.6 `line-height` — Space Between Lines

`line-height` controls vertical spacing between lines of text. It's one of the most important properties for readability.

```css
body {
  line-height: 1.6; /* A unitless multiplier — 1.6x the font size */
}

h1 {
  line-height: 1.2; /* Tighter for headings */
}
```

**Why use a unitless value?** If you write `line-height: 1.6`, it means "1.6 times the font size of that element." This scales proportionally when font size changes. If you wrote `line-height: 24px`, it won't scale. Unitless is safer and more maintainable.

A `line-height` of `1.5`–`1.7` is generally ideal for body text readability.

---

## 6.7 `letter-spacing` and `word-spacing`

```css
h1 {
  letter-spacing: 0.05em; /* Tiny space between letters — good for headings */
}

.uppercase-label {
  text-transform: uppercase;
  letter-spacing: 0.15em; /* Wide tracking looks great on uppercase labels */
}

p {
  word-spacing: 0.05em; /* Slightly more space between words */
}
```

---

## 6.8 `text-transform` — Changing Case

```css
.uppercase-label {
  text-transform: uppercase;   /* ALL CAPS */
}

.title {
  text-transform: capitalize;  /* First Letter Of Each Word */
}

.lowercase {
  text-transform: lowercase;   /* all lowercase */
}
```

---

## 6.9 `text-decoration` — Underline, Strike-Through

```css
a {
  text-decoration: none; /* Removes the underline from links */
}

del {
  text-decoration: line-through;
}

.underline {
  text-decoration: underline;
}
```

---

## 6.10 `color` with Text

Already covered in Chapter 5, but a reminder: `color` applies to text.

```css
p {
  color: #444; /* Dark gray — easier on eyes than pure black */
}

.muted {
  color: #999; /* Light gray for secondary text */
}
```

---

## 6.11 Putting It Together — A Typography Example

```css
body {
  font-family: 'Segoe UI', Arial, sans-serif;
  font-size: 16px;
  line-height: 1.6;
  color: #333;
}

h1 {
  font-size: 2.5rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.2;
  color: #111;
}

h2 {
  font-size: 1.8rem;
  font-weight: 600;
  color: #222;
}

p {
  font-size: 1rem;
  color: #555;
  margin-bottom: 1em;
}

.label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: #888;
}

a {
  color: #3a86ff;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}
```

---

## 📝 Chapter 6 Summary

- `font-family` sets the typeface — always use a fallback chain.
- `font-size` controls size, `font-weight` controls boldness.
- `line-height` controls spacing between lines — use a unitless multiplier.
- `text-align`, `text-transform`, `letter-spacing` control layout and style.
- `text-decoration: none` is commonly used to remove underlines from links.

### ✏️ Exercise 6

Style a simple blog post page with:
1. A body font of your choice, size 16px, line-height 1.6.
2. A large, bold heading with tight letter-spacing.
3. Paragraphs in dark gray (#444).
4. A label above the heading in small uppercase letters with wide tracking.
5. Links that are blue with no underline, but gain an underline on hover.

---

---

# Chapter 7 — The Box Model: The Most Important CSS Concept

If there is one thing that explains how CSS layouts work at their most fundamental level, it is the **box model**. Every HTML element — every single one — is a rectangular box. Understanding the box model means understanding CSS layout.

---

## 7.1 Every Element Is a Box

Look at any webpage and every element — headings, paragraphs, images, buttons, divs — is a box. The box model describes what that box is made of.

The box model has **four layers**, from inside to outside:

```
┌────────────────────────────────────────┐
│              MARGIN                    │
│   ┌────────────────────────────────┐   │
│   │           BORDER               │   │
│   │   ┌────────────────────────┐   │   │
│   │   │        PADDING         │   │   │
│   │   │   ┌────────────────┐   │   │   │
│   │   │   │                │   │   │   │
│   │   │   │    CONTENT     │   │   │   │
│   │   │   │                │   │   │   │
│   │   │   └────────────────┘   │   │   │
│   │   │                        │   │   │
│   │   └────────────────────────┘   │   │
│   │                                │   │
│   └────────────────────────────────┘   │
│                                        │
└────────────────────────────────────────┘
```

1. **Content** — The actual content: text, image, video, etc.
2. **Padding** — Space *inside* the border, between content and border.
3. **Border** — A line that goes around the padding and content.
4. **Margin** — Space *outside* the border, separating this box from others.

---

## 7.2 Padding — Space Inside

Padding creates breathing room between the content and the border. It takes the background color of the element.

```css
.card {
  background-color: white;
  padding: 24px; /* 24px of space on all four sides */
}
```

### Padding shorthand

```css
/* One value: all four sides */
padding: 20px;

/* Two values: top/bottom, left/right */
padding: 10px 20px;

/* Four values: top, right, bottom, left (clockwise from top) */
padding: 10px 20px 15px 20px;
```

### Padding individual sides

```css
padding-top: 10px;
padding-right: 20px;
padding-bottom: 10px;
padding-left: 20px;
```

**Why does padding matter?** Without padding, content touches its border directly — it looks cramped and unprofessional. Padding is what gives elements a sense of space and breathability.

---

## 7.3 Border — The Element's Edge

The border wraps around the padding and content. It has three properties: width, style, and color.

```css
.box {
  border: 2px solid #333; /* shorthand: width style color */
}
```

### Border styles

```css
border-style: solid;   /* A solid line */
border-style: dashed;  /* A dashed line */
border-style: dotted;  /* A dotted line */
border-style: double;  /* Two lines */
border-style: none;    /* No border (default) */
```

### Individual sides

```css
border-top: 3px solid navy;
border-right: 1px dashed gray;
border-bottom: 2px solid #eee;
border-left: none;
```

### Border Radius — Rounded Corners

```css
.button {
  border-radius: 6px; /* Slightly rounded */
}

.pill {
  border-radius: 999px; /* Fully pill-shaped */
}

.circle {
  width: 100px;
  height: 100px;
  border-radius: 50%; /* Perfect circle */
}
```

---

## 7.4 Margin — Space Outside

Margin creates space between elements. It is transparent — it shows the element behind it (usually the page background).

```css
p {
  margin-bottom: 16px; /* Space below each paragraph */
}

h2 {
  margin-top: 40px;    /* Space above each heading */
  margin-bottom: 16px;
}
```

### Margin shorthand

Same pattern as padding:

```css
/* All four sides */
margin: 20px;

/* Top/bottom, Left/right */
margin: 10px auto; /* Centers a block element horizontally */

/* Top, Right, Bottom, Left */
margin: 10px 20px 15px 20px;
```

### Centering With `margin: auto`

A very common pattern for centering a block element horizontally:

```css
.container {
  width: 800px;
  margin: 0 auto; /* 0 top/bottom, auto left/right */
}
```

`auto` on the left and right tells the browser to distribute the remaining space equally on both sides — perfectly centering the element. This only works on **block elements with a defined width**.

### Margin Collapsing

This is a quirk beginners often run into. When two vertical margins meet (like the bottom margin of one paragraph and the top margin of the next), they don't add up — only the **larger** one applies.

```css
p {
  margin-bottom: 20px;
  margin-top: 16px;
}

/* Between two paragraphs, the gap is 20px, not 36px */
```

This is called **margin collapsing** and only happens with vertical (top/bottom) margins, not horizontal.

---

## 7.5 Width and Height

```css
.box {
  width: 300px;
  height: 200px;
}
```

**The critical problem:** By default, `width` and `height` only set the size of the **content area**. Padding and border are added *on top* of that.

So a box with:
```css
width: 300px;
padding: 20px;
border: 2px solid black;
```

...actually takes up `300 + 20 + 20 + 2 + 2 = 344px` of space. This is counterintuitive and causes layout bugs.

---

## 7.6 `box-sizing: border-box` — The Fix

This property changes how width and height are calculated:

```css
* {
  box-sizing: border-box;
}
```

With `border-box`, when you set `width: 300px`, the padding and border are included in that 300px — the element will never be wider than 300px regardless of how much padding or border you add.

This is so useful that almost every modern CSS project starts with this rule applied to every element (`*`). **Always include it.** It makes sizing predictable.

---

## 7.7 The `box-model` in Action

Let's see a full card example:

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.card {
  width: 320px;
  padding: 24px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  margin: 16px;
  background-color: white;
}

.card h2 {
  font-size: 1.25rem;
  margin-bottom: 8px;
}

.card p {
  color: #666;
  line-height: 1.6;
}
```

```html
<div class="card">
  <h2>Card Title</h2>
  <p>This card has padding for inner breathing room, a border, and margin to separate it from neighboring elements.</p>
</div>
```

---

## 📝 Chapter 7 Summary

- Every element is a box made of: **content → padding → border → margin**.
- **Padding** is space inside (takes background color).
- **Border** wraps the content and padding.
- **Margin** is space outside (transparent).
- Always add `box-sizing: border-box` to make sizing predictable.
- `margin: 0 auto` centers a block element horizontally.

### ✏️ Exercise 7

Create three "cards" side by side. Each card should have:
- A white background
- 20px padding
- A 1px solid light gray border
- Rounded corners (8px)
- 16px margin between them
- A heading and a short paragraph inside

Use `box-sizing: border-box` and `margin: 0 auto` on the container.

---

---

# Chapter 8 — The `display` Property: Block, Inline, and Inline-Block

The `display` property is perhaps the single most important CSS property for understanding layout. It controls *how* an element participates in the page's layout flow.

---

## 8.1 What Is "Flow Layout"?

By default, browsers lay out HTML elements in a natural flow called **normal flow** or **flow layout**. Elements appear in the order they appear in the HTML, from top to bottom and left to right. The `display` property controls how each element behaves in this flow.

There are three core `display` values to understand first: `block`, `inline`, and `inline-block`.

---

## 8.2 `display: block`

Block elements have these characteristics:

1. **They start on a new line** — always. Even if the previous element only takes up a tiny bit of space, a block element forces itself to the next line.
2. **They take up the full width available** — by default, a block element stretches from the left edge to the right edge of its container, even if its content is just one word.
3. **You can set width and height on them** — they respect `width`, `height`, `margin`, and `padding` fully.

**Examples of naturally block elements:** `<div>`, `<p>`, `<h1>`–`<h6>`, `<ul>`, `<li>`, `<header>`, `<section>`, `<article>`, `<footer>`, `<nav>`, `<main>`, `<form>`.

```html
<p>First paragraph.</p>
<p>Second paragraph.</p>
```

Both paragraphs stack vertically, each taking a full line — even if the text is very short.

```css
/* Making an inline element behave as block */
a {
  display: block;
  width: 200px;
  padding: 10px;
  background-color: navy;
  color: white;
  text-align: center;
}
```

Here we change links (which are normally inline) into block-level navigation buttons.

---

## 8.3 `display: inline`

Inline elements have these characteristics:

1. **They flow with text** — they sit in the same line as surrounding text and other inline elements.
2. **They only take up as much width as their content** — they don't stretch to fill their container.
3. **You CANNOT set width or height on them** — these properties are ignored for inline elements.
4. **Vertical margin (top/bottom) has no effect** — horizontal padding works, but it won't push other lines away.

**Examples of naturally inline elements:** `<span>`, `<a>`, `<strong>`, `<em>`, `<img>` (actually inline-block by default), `<label>`, `<code>`.

```html
<p>
  This is a paragraph with <strong>bold text</strong> and a
  <a href="#">link</a> inside. They all flow inline with the text.
</p>
```

The `<strong>` and `<a>` sit inside the `<p>` line — they don't start new lines.

```css
/* Making a block element inline */
li {
  display: inline;   /* List items become horizontal instead of vertical */
}
```

---

## 8.4 `display: inline-block`

`inline-block` is the best of both worlds:

1. **It flows inline like text** — it sits next to other inline or inline-block elements.
2. **But you CAN set width, height, and vertical margins** — it respects all box model properties.

Think of it as: "sits in a line with its neighbors, but behaves like a box."

```css
.nav-item {
  display: inline-block;
  width: 120px;
  padding: 10px 0;
  text-align: center;
  background-color: #eee;
  border: 1px solid #ccc;
  margin-right: 4px;
}
```

```html
<nav>
  <a class="nav-item" href="#">Home</a>
  <a class="nav-item" href="#">About</a>
  <a class="nav-item" href="#">Contact</a>
</nav>
```

Each nav item sits side by side (inline behavior) but has a defined width and padding (block behavior).

---

## 8.5 `display: none`

Setting `display: none` completely removes an element from the page layout. The element is invisible and takes up no space (it's as if it doesn't exist in the HTML).

```css
.hidden-message {
  display: none;
}
```

This is commonly used with JavaScript to show/hide elements:

```javascript
// Show the element
document.querySelector('.hidden-message').style.display = 'block';

// Hide it again
document.querySelector('.hidden-message').style.display = 'none';
```

Note: `display: none` is different from `visibility: hidden`. With `visibility: hidden`, the element is invisible but **still takes up space**. With `display: none`, it takes up no space at all.

---

## 8.6 Practical Comparison

| Property | New line? | Fills width? | Width/Height? | Vertical margin? |
|---|---|---|---|---|
| `block` | Yes | Yes (full) | Yes | Yes |
| `inline` | No | No (content only) | No | No |
| `inline-block` | No | No (content only) | Yes | Yes |

---

## 8.7 A Common Mistake: Centering Inline Elements

You cannot center an inline element with `margin: auto` — that only works for block elements with a set width.

To center **inline content** (like text or inline elements), use `text-align: center` on the **parent**:

```css
.nav {
  text-align: center; /* Centers all inline children */
}

.nav a {
  display: inline-block;
  padding: 10px 20px;
}
```

---

## 📝 Chapter 8 Summary

- `display: block` — fills full width, starts on new line, respects all box properties.
- `display: inline` — flows in text, only as wide as content, ignores width/height.
- `display: inline-block` — flows in text, but respects width, height, and all margins.
- `display: none` — removes element entirely from layout.
- Use `text-align: center` on a parent to center inline children.

### ✏️ Exercise 8

Create a simple navigation bar using `<a>` tags:
1. Make the `<nav>` background dark gray.
2. Make the links `display: inline-block`.
3. Give each link padding of 12px 20px, white text, and no underline.
4. Make each link show a slightly lighter background on hover.
5. Center all the links in the nav bar.

---

---

# Chapter 9 — Floats: Understanding the Old Layout Method

Before Flexbox and Grid, **floats** were the primary way to create multi-column layouts in CSS. You might not use floats for page layouts in modern projects (Flexbox and Grid are far better), but you will encounter floats in older codebases and you should understand how they work. They also have legitimate uses today — such as wrapping text around images.

---

## 9.1 What Does `float` Do?

The `float` property takes an element out of the normal document flow and shifts it to the left or right, allowing content to wrap around it.

The values are:
- `float: left` — Element moves to the left of its container; content flows to its right.
- `float: right` — Element moves to the right; content flows to its left.
- `float: none` — Default. No floating.

---

## 9.2 The Classic Float Example: Text Around an Image

This is the most natural and still valid use of floats:

```html
<article>
  <img class="float-left" src="portrait.jpg" alt="A person">
  <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod
  tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
  veniam, quis nostrud exercitation ullamco...</p>
  <p>Duis aute irure dolor in reprehenderit in voluptate velit esse cillum
  dolore eu fugiat nulla pariatur...</p>
</article>
```

```css
.float-left {
  float: left;
  margin: 0 20px 10px 0; /* Space to the right and below the image */
  width: 200px;
}
```

The image floats left, and the text in the paragraphs flows naturally around the right side of the image. This mimics how magazine layouts work — a very natural use case.

---

## 9.3 The Float Layout Problem: Collapsed Containers

Here's the big problem with floats. When all elements inside a container are floated, the container doesn't know how tall they are — it **collapses to zero height**. This breaks the layout.

```html
<div class="container">
  <div class="left-column">Left column content.</div>
  <div class="right-column">Right column content.</div>
</div>
<footer>Footer — this will overlap the columns!</footer>
```

```css
.left-column {
  float: left;
  width: 60%;
}
.right-column {
  float: right;
  width: 35%;
}
/* The .container now has height: 0 — it collapsed */
```

The footer will jump up and sit next to the floated columns instead of below them. This is the core headache of float-based layouts.

---

## 9.4 The `clear` Property: Stopping Floats

The `clear` property tells an element: "Do not allow floated elements to be beside me — push me below any floats."

```css
footer {
  clear: both; /* Don't allow floats on either side — go below them */
}
```

Values:
- `clear: left` — Clear floats on the left.
- `clear: right` — Clear floats on the right.
- `clear: both` — Clear all floats (most commonly used).

---

## 9.5 The Clearfix Hack

But what about the collapsed container? The cleanest solution is the **clearfix** — a CSS technique that forces the container to expand to wrap its floated children.

```css
/* Apply this class to any container that has floated children */
.clearfix::after {
  content: "";       /* Creates an empty invisible element */
  display: table;    /* Forces it to be a block-like element */
  clear: both;       /* Clears all floats before this element */
}
```

```html
<div class="container clearfix">
  <div class="left-column">Left column content.</div>
  <div class="right-column">Right column content.</div>
</div>
<footer>Now the footer is correctly below the columns.</footer>
```

The `::after` pseudo-element creates an invisible element at the end of the container, which clears the floats — forcing the container to expand to contain its floated children.

---

## 9.6 A Float-Based Two-Column Layout

Here's a complete example of how a two-column layout looked in the old days:

```html
<div class="page-wrapper clearfix">
  <main class="main-content">
    <h1>Main Article</h1>
    <p>This is the main content area...</p>
  </main>
  <aside class="sidebar">
    <h2>Sidebar</h2>
    <p>Related links and info...</p>
  </aside>
</div>
```

```css
* {
  box-sizing: border-box;
}

.page-wrapper {
  max-width: 1000px;
  margin: 0 auto;
}

.main-content {
  float: left;
  width: 65%;
  padding: 20px;
  background-color: white;
}

.sidebar {
  float: right;
  width: 30%;
  padding: 20px;
  background-color: #f5f5f5;
}

.clearfix::after {
  content: "";
  display: table;
  clear: both;
}
```

This works, but you can already see the complexity: managing widths by percentage, clearfixes, potential gaps. Flexbox and Grid solve all of this elegantly.

---

## 9.7 When to Use Floats Today

In modern CSS, use floats **only** for:
- Wrapping text around an image (like the first example — their original purpose).

For everything else — columns, navigation, card layouts — use Flexbox or Grid. They are predictable, powerful, and much easier to work with.

---

## 📝 Chapter 9 Summary

- `float: left` or `float: right` moves an element to the side and lets content wrap around it.
- Floating all children collapses the parent container's height.
- `clear: both` on an element pushes it below any floats.
- The **clearfix** trick (`::after` with `clear: both`) fixes collapsed containers.
- Today, floats are mainly useful for text-around-image layouts. Use Flexbox/Grid for everything else.

### ✏️ Exercise 9

Create an article page with:
1. A floated image on the left side (200px wide, with right and bottom margin).
2. Multiple paragraphs of text that wrap around the image.
3. A footer below the article that uses `clear: both` to sit correctly below the image.

---

---

# Chapter 10 — Flexbox: One-Dimensional Layouts

Flexbox (officially called the CSS Flexible Box Layout) is a modern layout system that makes it dramatically easier to arrange elements in a row or column. It solves problems that floats made painful — centering, equal heights, distributing space — in just a few lines of code.

---

## 10.1 The Core Concept: Flex Container and Flex Items

Flexbox works with two roles:

- **Flex Container** — The parent element. You activate flexbox on it with `display: flex`.
- **Flex Items** — All the **direct children** of the flex container. They become "flex items" automatically.

```html
<div class="container">  <!-- Flex container -->
  <div class="item">A</div>  <!-- Flex item -->
  <div class="item">B</div>  <!-- Flex item -->
  <div class="item">C</div>  <!-- Flex item -->
</div>
```

```css
.container {
  display: flex; /* That's it — now the children are flex items */
}
```

Just adding `display: flex` immediately makes the children sit side by side in a row. No floats, no clearfix, no percentages needed.

---

## 10.2 The Two Axes

Flexbox works along two axes. Understanding them is essential.

- **Main Axis** — The primary direction flex items are placed. By default, this is **horizontal (left to right)**.
- **Cross Axis** — Perpendicular to the main axis. By default, this is **vertical (top to bottom)**.

When `flex-direction` is `row` (default):
- Main axis → horizontal
- Cross axis → vertical

When `flex-direction` is `column`:
- Main axis → vertical
- Cross axis → horizontal

All flexbox alignment properties refer to these axes. Once you understand this, everything clicks.

---

## 10.3 `flex-direction` — Controlling the Direction

```css
.container {
  display: flex;
  flex-direction: row;           /* Default — items in a horizontal row */
  flex-direction: row-reverse;   /* Horizontal, but reversed order */
  flex-direction: column;        /* Items stacked vertically */
  flex-direction: column-reverse;/* Vertical, but reversed order */
}
```

`column` direction is incredibly useful — it turns flexbox into a vertical layout tool, great for sidebars, card bodies, or stacked forms.

---

## 10.4 `justify-content` — Aligning Along the Main Axis

`justify-content` controls how items are distributed **along the main axis** (by default, horizontally).

```css
.container {
  display: flex;
  justify-content: flex-start;    /* Items at the start (default) */
  justify-content: flex-end;      /* Items at the end */
  justify-content: center;        /* Items centered */
  justify-content: space-between; /* First at start, last at end, even gaps between */
  justify-content: space-around;  /* Equal space around each item */
  justify-content: space-evenly;  /* Perfectly equal space between all items and edges */
}
```

### Visual Reference (horizontal row)

```
flex-start:     [A][B][C]_ _ _ _ _ _
flex-end:       _ _ _ _ _ _[A][B][C]
center:         _ _ _[A][B][C]_ _ _
space-between:  [A]_ _ _ _[B]_ _ _ _[C]
space-around:   _[A]_ _ [B]_ _ [C]_
space-evenly:   _ _[A]_ _ [B]_ _ [C]_ _
```

`space-between` is by far the most used — it's perfect for navigation bars, card rows, and toolbars.

---

## 10.5 `align-items` — Aligning Along the Cross Axis

`align-items` controls how items are positioned **along the cross axis** (by default, vertically).

```css
.container {
  display: flex;
  align-items: stretch;     /* Items stretch to fill the container height (default) */
  align-items: flex-start;  /* Items align to the top */
  align-items: flex-end;    /* Items align to the bottom */
  align-items: center;      /* Items vertically centered */
  align-items: baseline;    /* Items aligned by their text baseline */
}
```

### The Magic Centering Trick

`justify-content: center` + `align-items: center` centers an element both horizontally and vertically — something that was extremely difficult before Flexbox:

```css
.hero {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 400px;
  background-color: navy;
}

.hero-text {
  color: white;
  font-size: 2rem;
}
```

```html
<section class="hero">
  <div class="hero-text">Welcome to My Website</div>
</section>
```

The hero text is perfectly centered, both horizontally and vertically, with just three CSS properties on the container.

---

## 10.6 `flex-wrap` — Handling Overflow

By default, flex items try to fit in one line. If there are too many items, they shrink to fit instead of wrapping. Change this with `flex-wrap`:

```css
.container {
  display: flex;
  flex-wrap: nowrap;  /* Default — all items on one line (may shrink) */
  flex-wrap: wrap;    /* Items wrap to the next line when needed */
}
```

`flex-wrap: wrap` is essential for creating card grids that reflow nicely.

---

## 10.7 `gap` — Space Between Items

`gap` is the cleanest way to add space between flex items (and grid items). Unlike margin, it only creates space *between* items, not around the outside.

```css
.container {
  display: flex;
  gap: 16px;          /* Equal gap between all items */
  gap: 16px 24px;     /* row-gap, column-gap */
}
```

**Why use `gap` instead of `margin`?** With `margin`, you'd get extra space after the last item. With `gap`, there's space *between* items only. Much cleaner.

---

## 10.8 Properties on Flex Items (Children)

Most flexbox properties go on the **container**, but a few go on individual **items**.

### `flex-grow` — Growing to Fill Space

`flex-grow` controls how much an item expands to fill available space. The default is `0` (don't grow).

```css
.sidebar {
  flex-grow: 0; /* Fixed size — don't grow */
  width: 250px;
}

.main-content {
  flex-grow: 1; /* Grow to fill all remaining space */
}
```

If you have two items and give one `flex-grow: 1` and another `flex-grow: 2`, the second one gets twice as much of the remaining space.

### `flex-shrink` — Shrinking When There's Not Enough Room

`flex-shrink` controls how much an item shrinks if there isn't enough space. Default is `1` (can shrink).

```css
.logo {
  flex-shrink: 0; /* Never shrink — always keep full size */
  width: 150px;
}
```

### `flex-basis` — The Starting Size

`flex-basis` sets the initial size of a flex item before `grow` or `shrink` is applied.

```css
.item {
  flex-basis: 200px; /* Start at 200px, then grow/shrink as needed */
}

.item {
  flex-basis: auto; /* Use the item's natural size (default) */
}
```

### The `flex` Shorthand

You can combine `flex-grow`, `flex-shrink`, and `flex-basis` into one shorthand:

```css
.item {
  flex: 1;         /* flex-grow: 1, flex-shrink: 1, flex-basis: 0% */
}

.item {
  flex: 0 0 200px; /* Don't grow, don't shrink, always 200px */
}
```

`flex: 1` is the most common usage — it makes all items grow equally to fill available space.

### `align-self` — Overriding Alignment for One Item

`align-self` lets a single item override the `align-items` value set on the container.

```css
.container {
  display: flex;
  align-items: center; /* All items centered vertically */
}

.special-item {
  align-self: flex-end; /* This one goes to the bottom, overriding the container */
}
```

### `order` — Changing Visual Order

Change the visual order of items without changing the HTML.

```css
.first-item {
  order: -1; /* Moves to before items with order: 0 (default) */
}

.last-item {
  order: 1; /* Moves to after items with order: 0 */
}
```

---

## 10.9 Complete Flexbox Reference

| Property | Goes On | Values | Purpose |
|---|---|---|---|
| `display: flex` | Container | — | Activates flexbox |
| `flex-direction` | Container | `row`, `column`, `row-reverse`, `column-reverse` | Main axis direction |
| `justify-content` | Container | `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly` | Main axis alignment |
| `align-items` | Container | `stretch`, `flex-start`, `flex-end`, `center`, `baseline` | Cross axis alignment |
| `flex-wrap` | Container | `nowrap`, `wrap` | Allow wrapping |
| `gap` | Container | `16px`, `16px 24px` | Space between items |
| `flex-grow` | Item | `0`, `1`, `2`... | How much to grow |
| `flex-shrink` | Item | `0`, `1`, `2`... | How much to shrink |
| `flex-basis` | Item | `auto`, `200px`, `50%` | Starting size |
| `flex` | Item | `1`, `0 0 200px` | Shorthand for grow/shrink/basis |
| `align-self` | Item | Same as `align-items` | Override alignment for one item |
| `order` | Item | Any integer | Visual reordering |

---

## 10.10 Real-World Flexbox Examples

### Navigation Bar

```html
<nav class="navbar">
  <div class="logo">MySite</div>
  <ul class="nav-links">
    <li><a href="#">Home</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between; /* Logo on left, links on right */
  align-items: center;            /* Vertically centered */
  padding: 0 32px;
  height: 64px;
  background-color: #1a1a2e;
}

.logo {
  color: white;
  font-size: 1.5rem;
  font-weight: bold;
}

.nav-links {
  display: flex;        /* Nav links are also a flex container */
  gap: 24px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: white;
  text-decoration: none;
  font-size: 0.95rem;
}
```

### Card Row

```html
<div class="card-row">
  <div class="card">Card 1</div>
  <div class="card">Card 2</div>
  <div class="card">Card 3</div>
</div>
```

```css
.card-row {
  display: flex;
  gap: 24px;
  padding: 24px;
}

.card {
  flex: 1;           /* Each card takes equal space */
  padding: 24px;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
}
```

### Centering Anything

```css
.centered-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh; /* Full viewport height */
}
```

---

## 📝 Chapter 10 Summary

- `display: flex` on a parent makes its children flex items arranged in a row.
- **Container properties** control overall layout: `flex-direction`, `justify-content`, `align-items`, `flex-wrap`, `gap`.
- **Item properties** control individual items: `flex-grow`, `flex-shrink`, `flex-basis`, `align-self`, `order`.
- `justify-content` aligns along the **main axis**; `align-items` aligns along the **cross axis**.
- `flex: 1` makes items grow to fill space equally.
- `justify-content: center` + `align-items: center` = perfect centering.

### ✏️ Exercise 10

Build the following using Flexbox:
1. A navigation bar with a logo on the left and 4 links on the right, all vertically centered, with a dark background.
2. A row of 3 equal-width cards, each with a title and paragraph inside.
3. A "hero" section that fills the viewport height and has centered text (both directions).
4. A footer with three sections: left text, centered copyright, right text.

---

---

# Chapter 11 — CSS Grid: Two-Dimensional Layouts

While Flexbox excels at laying out items in **one direction** (a row or a column), CSS Grid is designed for **two-dimensional layouts** — rows **and** columns at the same time. It is the most powerful layout tool in CSS, perfect for full page layouts, dashboard structures, image galleries, and any design that requires precise control over both axes simultaneously.

---

## 11.1 The Core Concept: Grid Container and Grid Items

Just like Flexbox, Grid has two roles:

- **Grid Container** — The parent. Activated with `display: grid`.
- **Grid Items** — The direct children. They are placed into the grid.

```html
<div class="grid-container">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
  <div>Item 4</div>
  <div>Item 5</div>
  <div>Item 6</div>
</div>
```

```css
.grid-container {
  display: grid;
  grid-template-columns: 200px 200px 200px; /* 3 columns, each 200px wide */
}
```

With just two lines, we have a 3-column grid. Items automatically flow into it, filling row by row.

---

## 11.2 Defining Columns and Rows

### `grid-template-columns`

This is the most important grid property. It defines the columns.

```css
/* Three columns, each 200px */
grid-template-columns: 200px 200px 200px;

/* Three equal columns, with fraction units */
grid-template-columns: 1fr 1fr 1fr;

/* A sidebar and main content */
grid-template-columns: 250px 1fr;

/* Three columns: small, big, small */
grid-template-columns: 1fr 2fr 1fr;

/* Four equal columns */
grid-template-columns: repeat(4, 1fr);
```

### `grid-template-rows`

Defines the rows. Often you let the browser create rows automatically, but you can define them explicitly:

```css
grid-template-rows: 80px 1fr 60px; /* Header, content, footer */
```

---

## 11.3 The `fr` Unit — Fractional Units

`fr` (fraction) is a unit unique to CSS Grid. It represents a fraction of the **available free space** in the grid.

```css
grid-template-columns: 1fr 2fr 1fr;
/* Total: 4 fractions
   Column 1 gets 1/4 of the space
   Column 2 gets 2/4 (half) of the space
   Column 3 gets 1/4 of the space */
```

`fr` is like a flexible percentage that automatically adjusts. It's more powerful than percentages because it works with the remaining space after fixed-size columns are calculated.

---

## 11.4 `repeat()` — Saving Time

`repeat(n, size)` lets you define multiple tracks without repeating yourself:

```css
/* Instead of: */
grid-template-columns: 1fr 1fr 1fr 1fr;

/* Write: */
grid-template-columns: repeat(4, 1fr);

/* Mixed: 2 fixed columns + 3 flexible */
grid-template-columns: 200px repeat(3, 1fr);
```

---

## 11.5 `gap` — Space Between Grid Cells

Same as Flexbox:

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;           /* Equal gap between all rows and columns */
  gap: 16px 24px;      /* row-gap column-gap */
}
```

---

## 11.6 Placing Items: Line-Based Placement

Grid has invisible numbered lines that define where columns and rows start and end. You can place items explicitly using these line numbers.

```
Column lines:  1    2    3    4
               |    |    |    |
Row 1:         [  A  ][  B  ][  C  ]
               |    |    |    |
Row 2:         [  D  ][  E  ][  F  ]
               |    |    |    |
Row lines: 1       2       3
```

Use `grid-column` and `grid-row` to place and span items:

```css
.item-a {
  grid-column: 1 / 3; /* Start at column line 1, end at column line 3 (spans 2 columns) */
  grid-row: 1 / 2;    /* Occupies row 1 only */
}

.item-b {
  grid-column: 3 / 4; /* Only the third column */
  grid-row: 1 / 3;    /* Spans two rows */
}
```

### The `span` Keyword

Instead of specifying end line numbers, you can say "span this many tracks":

```css
.header {
  grid-column: 1 / -1; /* From line 1 to the last line — spans full width */
}

.wide-item {
  grid-column: span 2; /* Span 2 columns from wherever it naturally falls */
}
```

`-1` is a very handy shorthand for "the last line" — so `1 / -1` always means "full width" regardless of how many columns you have.

---

## 11.7 `grid-template-areas` — Named Areas

This is one of the most elegant features of CSS Grid. You can name areas of your grid and then assign elements to those areas — making your layout readable and visual.

```css
.page {
  display: grid;
  grid-template-columns: 250px 1fr;
  grid-template-rows: 80px 1fr 60px;
  grid-template-areas:
    "header  header"   /* Row 1: header spans both columns */
    "sidebar content"  /* Row 2: sidebar left, content right */
    "footer  footer";  /* Row 3: footer spans both columns */
  min-height: 100vh;
}

.page-header  { grid-area: header; }
.page-sidebar { grid-area: sidebar; }
.page-content { grid-area: content; }
.page-footer  { grid-area: footer; }
```

```html
<div class="page">
  <header class="page-header">Header</header>
  <aside class="page-sidebar">Sidebar</aside>
  <main class="page-content">Main Content</main>
  <footer class="page-footer">Footer</footer>
</div>
```

Read the `grid-template-areas` value as a visual map of your layout. Each string is a row; each word is a cell. Repeat a name across cells to make it span them. This makes complex layouts incredibly clear and maintainable.

---

## 11.8 `justify-items` and `align-items`

These properties align items **within their cells**:

```css
.grid {
  display: grid;
  justify-items: stretch;  /* Items fill the full cell width (default) */
  justify-items: center;   /* Items centered horizontally in their cell */
  justify-items: start;    /* Items at the start of their cell */
  justify-items: end;      /* Items at the end of their cell */

  align-items: stretch;    /* Items fill the full cell height (default) */
  align-items: center;     /* Items vertically centered in their cell */
  align-items: start;
  align-items: end;
}
```

`place-items` is a shorthand for both:
```css
place-items: center;            /* Center both horizontally and vertically */
place-items: center start;      /* align-items center, justify-items start */
```

### `justify-self` and `align-self` (on items)

Override alignment for an individual item:

```css
.special-item {
  justify-self: end;
  align-self: start;
}
```

---

## 11.9 `justify-content` and `align-content`

While `justify-items` aligns items *within* their cells, `justify-content` aligns the *entire grid* within the container (when the grid is smaller than the container):

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 100px); /* Fixed columns don't fill container */
  justify-content: center;   /* Center the grid tracks */
  justify-content: space-between;
}
```

---

## 11.10 `auto-fill` and `auto-fit` — Automatic Responsive Columns

These values work inside `repeat()` to automatically create as many columns as will fit:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 24px;
}
```

This creates a card grid that:
- Automatically adds as many columns as can fit.
- Each column is at least 250px, and stretches to fill available space.
- No media queries needed — it adjusts automatically.

The `minmax(250px, 1fr)` function means "each column should be at least 250px, and at most 1fr (equally flexible)."

This is one of the most powerful and commonly used Grid patterns.

---

## 11.11 Grid vs. Flexbox — When to Use Which?

A very common question. Here's the practical answer:

| Scenario | Use |
|---|---|
| Items in a single row or column | **Flexbox** |
| Navigation bars | **Flexbox** |
| Centering one item | **Flexbox** |
| Card rows that wrap | Either (Flexbox with wrap, or Grid) |
| Full page layout (header, sidebar, footer) | **Grid** |
| Complex two-dimensional layout | **Grid** |
| When you need precise control over rows AND columns | **Grid** |

**The simplest rule:** If you're thinking in one direction, use Flexbox. If you're thinking in rows AND columns together, use Grid.

In practice, most pages use **both** — Grid for the overall page structure, Flexbox for components within it (navigation bars, card internals, button groups, etc.).

---

## 11.12 Complete Real-World Grid Examples

### Full Page Layout

```css
.page {
  display: grid;
  grid-template-areas:
    "header"
    "main"
    "footer";
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}

@media (min-width: 768px) {
  .page {
    grid-template-areas:
      "header  header"
      "sidebar main"
      "footer  footer";
    grid-template-columns: 260px 1fr;
  }
}
```

### Photo Gallery

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px;
}

.gallery img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 4px;
}
```

### Dashboard

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: auto;
  gap: 16px;
  padding: 16px;
}

.stat-card {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.1);
}

.chart-card {
  grid-column: span 2; /* Charts take twice the space */
}

.full-width-card {
  grid-column: 1 / -1; /* Full width */
}
```

---

## 📝 Chapter 11 Summary

- `display: grid` activates Grid on a container; direct children become grid items.
- `grid-template-columns` and `grid-template-rows` define the grid structure.
- `fr` units distribute **free space** proportionally.
- `repeat(n, size)` saves you from repeating track sizes.
- `grid-column` and `grid-row` place items explicitly; use `span` for spanning.
- `grid-template-areas` provides a visual, named-area approach to layout.
- `auto-fill` with `minmax()` creates flexible, auto-fitting grids.
- Use Flexbox for one-dimensional, Grid for two-dimensional layouts.

### ✏️ Exercise 11

Build two layouts using CSS Grid:

**Layout 1 — Page Structure:**
Create a full-page layout with a header, left sidebar (260px), main content, and footer. The header and footer should span the full width. Use `grid-template-areas`.

**Layout 2 — Card Gallery:**
Create an auto-filling card grid where each card is at least 220px wide, with 20px gaps. Each card should have a title and some text.

---

---

# Chapter 12 — Positioning: Taking Elements Out of the Flow

So far, all elements we've placed follow the normal document flow — they appear in the order of the HTML and push other elements around. CSS **positioning** lets you break out of this flow and place elements precisely on the page.

---

## 12.1 The `position` Property

The `position` property has five values:

| Value | Description |
|---|---|
| `static` | Default. Element is in normal flow. |
| `relative` | Stays in flow but can be offset from its normal position. |
| `absolute` | Removed from flow. Positioned relative to its nearest positioned ancestor. |
| `fixed` | Removed from flow. Positioned relative to the browser window. |
| `sticky` | Hybrid: stays in flow until a scroll threshold, then behaves like fixed. |

Position offsets are applied with: `top`, `right`, `bottom`, `left`.

---

## 12.2 `position: static` — The Default

Every element is `static` by default. It participates in normal flow; `top`, `right`, `bottom`, `left` have no effect.

```css
div {
  position: static; /* This is the default — no need to write it explicitly */
}
```

---

## 12.3 `position: relative` — Offset From Normal Position

The element stays in the flow (its space is preserved), but you can nudge it from where it would naturally be.

```css
.nudged {
  position: relative;
  top: 10px;   /* Move 10px down from where it would normally be */
  left: 20px;  /* Move 20px to the right */
}
```

The important thing: **the element's original space is still occupied**. Other elements don't move — only this element is visually shifted.

`position: relative` is also crucial because it creates a **positioning context** for absolutely positioned children (see below).

---

## 12.4 `position: absolute` — Precise Placement

An absolutely positioned element is **removed from normal flow** — it no longer takes up space, and other elements act as if it doesn't exist.

It is then positioned relative to its **nearest ancestor that has `position: relative` (or any non-static position)**. If no such ancestor exists, it positions relative to the document's initial containing block (the `<html>` element).

```css
/* Parent must be positioned for absolute child to reference it */
.card {
  position: relative; /* Creates a positioning context */
  width: 300px;
  height: 200px;
}

/* Badge in the top-right corner of the card */
.badge {
  position: absolute;
  top: -10px;
  right: -10px;
  background: red;
  color: white;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
}
```

```html
<div class="card">
  <div class="badge">3</div>
  <p>Card content...</p>
</div>
```

The badge sits in the corner of the card, overlapping it, without affecting the card's layout. This is the classic use case for `absolute` positioning.

### Centering with Absolute

A classic technique for centering an absolute element:

```css
.overlay {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%); /* Pull back by half the element's own size */
}
```

---

## 12.5 `position: fixed` — Fixed to the Viewport

A fixed element is removed from the flow and positioned relative to the **browser window**. It **stays in the same place even when you scroll** the page.

```css
.sticky-nav {
  position: fixed;
  top: 0;          /* Sticks to the top of the viewport */
  left: 0;
  right: 0;        /* Stretches full width */
  height: 60px;
  background-color: white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  z-index: 100;    /* Ensures it sits above other elements */
}
```

Common use cases:
- Navigation bars that stay visible as you scroll.
- "Back to top" buttons.
- Chat widgets in the corner.
- Cookie notices.

Because fixed elements are taken out of the flow, you often need to add `padding-top` to the element below them to compensate:

```css
body {
  padding-top: 60px; /* Same as the fixed nav height */
}
```

---

## 12.6 `position: sticky` — Scroll-Triggered Fixed

`sticky` is a hybrid: the element stays in normal flow until you scroll to a certain point, then it "sticks" to the page like a fixed element.

```css
.section-header {
  position: sticky;
  top: 0;           /* Sticks to the top of its scrolling container */
  background: white;
  padding: 12px 0;
  border-bottom: 1px solid #eee;
  z-index: 10;
}
```

Common use cases:
- Table headers that stay visible when scrolling through a long table.
- Section labels that stick as you scroll through content.
- Sidebar navigation that sticks as you scroll.

---

## 12.7 `z-index` — Controlling Stacking Order

When elements overlap (because of positioning), which one appears on top? `z-index` controls the stacking order. Higher values appear on top.

```css
.modal-backdrop {
  position: fixed;
  inset: 0; /* top:0, right:0, bottom:0, left:0 — fills the viewport */
  background: rgba(0, 0, 0, 0.5);
  z-index: 100;
}

.modal {
  position: fixed;
  z-index: 101; /* Must be higher than the backdrop to appear above it */
}

.nav {
  position: fixed;
  top: 0;
  z-index: 50; /* Below modals, but above regular content */
}
```

**Important:** `z-index` only works on elements with a `position` value other than `static`. Setting `z-index` on a static element has no effect.

---

## 12.8 Practical Positioning Examples

### Tooltip

```html
<div class="tooltip-wrapper">
  Hover me
  <span class="tooltip">I am a tooltip!</span>
</div>
```

```css
.tooltip-wrapper {
  position: relative;
  display: inline-block;
  cursor: pointer;
}

.tooltip {
  position: absolute;
  bottom: 100%;    /* Position above the parent */
  left: 50%;
  transform: translateX(-50%); /* Center horizontally */
  background: #333;
  color: white;
  padding: 6px 10px;
  border-radius: 4px;
  white-space: nowrap;
  font-size: 0.8rem;
  display: none;   /* Hidden by default */
}

.tooltip-wrapper:hover .tooltip {
  display: block;  /* Show on hover */
}
```

### Image with Overlay

```css
.image-card {
  position: relative;
  overflow: hidden; /* Clip the overlay to the card's bounds */
}

.image-card img {
  width: 100%;
  display: block;
}

.image-card .overlay {
  position: absolute;
  inset: 0; /* Cover the entire card */
  background: rgba(0, 0, 0, 0.4);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;          /* Hidden by default */
  transition: opacity 0.3s; /* Smooth reveal */
}

.image-card:hover .overlay {
  opacity: 1; /* Reveal on hover */
}
```

---

## 📝 Chapter 12 Summary

| Value | In Flow? | Positioned Relative To |
|---|---|---|
| `static` | Yes | N/A (default) |
| `relative` | Yes (space preserved) | Its own normal position |
| `absolute` | No (removed) | Nearest positioned ancestor |
| `fixed` | No (removed) | Browser viewport |
| `sticky` | Yes (until threshold) | Scroll container |

- Use `position: relative` to create a positioning context for children.
- Use `position: absolute` for badges, tooltips, overlays, and pop-ups.
- Use `position: fixed` for sticky navigation bars and persistent UI.
- Use `position: sticky` for headers that stick while scrolling.
- Control overlap with `z-index` — only works on non-static elements.

### ✏️ Exercise 12

Build the following:
1. A card with a notification badge (red circle with a number) in the top-right corner using `position: absolute`.
2. A fixed navigation bar at the top of the page that stays when you scroll.
3. A profile image with a "hover to view profile" text overlay that fades in on hover.

---

---

# Chapter 13 — Units in CSS: px, %, em, rem, vw, vh

CSS offers many different units for specifying sizes. Choosing the right unit is important for creating flexible, maintainable layouts. Each unit has a specific use case and understanding why helps you make the right choice.

---

## 13.1 Absolute Units: px

**Pixels (`px`)** are fixed units. `1px` is always one screen pixel (more or less — on high-DPI screens it may be adjusted, but for our purposes it's fixed).

```css
h1 {
  font-size: 36px; /* Always 36px regardless of anything else */
  margin-bottom: 24px;
}
```

**When to use `px`:**
- Borders (`border: 1px solid #eee`)
- Fixed-size elements that should never change (icons, logos)
- Box shadows (`box-shadow: 0 2px 8px rgba(0,0,0,0.1)`)

**When NOT to use `px` for font sizes:** `px` for fonts overrides user browser settings that increase text size for accessibility reasons. Use `rem` for font sizes instead.

---

## 13.2 Percentage (`%`)

Percentages are always **relative to the parent element's** corresponding dimension.

```css
.container {
  width: 80%; /* 80% of the parent's width */
}

.half {
  width: 50%; /* Half the parent's width */
}

.full-height {
  height: 100%; /* 100% of the parent's height — parent must have a defined height */
}
```

**When to use `%`:**
- Widths of containers and columns.
- Making elements scale with their parent.
- `padding-top: 56.25%` — A famous trick for responsive aspect ratios.

---

## 13.3 `em` — Relative to Parent Font Size

`em` is relative to the **font size of the current element** (or its nearest parent that has a font size set).

```css
body {
  font-size: 16px; /* Base font size */
}

h1 {
  font-size: 2.5em; /* 2.5 × 16px = 40px */
  margin-bottom: 1em; /* 1 × 40px = 40px (relative to h1's font size) */
}

p {
  font-size: 1em; /* 1 × 16px = 16px */
  margin-bottom: 1.5em; /* 1.5 × 16px = 24px */
}
```

**The compounding problem:** `em` compounds — if you have nested elements each using `em` for font size, the size multiplies at each level.

```css
.parent {
  font-size: 1.2em; /* 1.2 × 16 = 19.2px */
}
.child {
  font-size: 1.2em; /* 1.2 × 19.2 = 23.04px */
}
.grandchild {
  font-size: 1.2em; /* 1.2 × 23.04 = 27.65px — getting large! */
}
```

This compounding behavior makes `em` unreliable for font sizes in complex layouts. `rem` solves this.

**Good uses for `em`:**
- `padding` and `margin` when you want them to scale proportionally with the element's font size.
- Example: `padding: 0.5em 1em` on a button — the button padding grows proportionally if you change the button's font size.

---

## 13.4 `rem` — Relative to Root Font Size

`rem` stands for **Root Em**. It is always relative to the font size of the `<html>` (root) element — never the parent, never compounding.

```css
html {
  font-size: 16px; /* Root font size */
}

h1 {
  font-size: 2.5rem; /* Always 2.5 × 16px = 40px, regardless of nesting */
}

h2 {
  font-size: 2rem; /* Always 32px */
}

p {
  font-size: 1rem; /* Always 16px */
}

small {
  font-size: 0.875rem; /* Always 14px */
}
```

**Why `rem` is the best unit for font sizes:**
- Predictable — never compounds.
- Respects user browser font size settings (accessibility).
- Easy to reason about: just multiply by the base size.

**The standard approach:** Set a base size on `html`, then use `rem` everywhere else.

---

## 13.5 Viewport Units: `vw` and `vh`

Viewport units are relative to the **browser window size**:

- `1vw` = 1% of the viewport **width**
- `1vh` = 1% of the viewport **height**
- `100vw` = 100% of the viewport width (full width)
- `100vh` = 100% of the viewport height (full height)

```css
.hero {
  width: 100vw;   /* Full viewport width */
  height: 100vh;  /* Full viewport height — perfect for full-screen sections */
}

.hero-title {
  font-size: 5vw; /* Font scales with viewport width */
}
```

**Common use cases:**
- `height: 100vh` for full-screen landing sections.
- `min-height: 100vh` to make the page fill at least the full screen.
- Viewport-based font sizes for large display text.

---

## 13.6 `min-width`, `max-width`, `min-height`, `max-height`

These work with any unit and prevent elements from becoming too small or too large:

```css
.container {
  width: 90%;       /* Flexible width */
  max-width: 1200px; /* But never wider than 1200px */
  margin: 0 auto;   /* Centered */
}

.article-content {
  width: 100%;
  max-width: 680px; /* Comfortable reading width */
  margin: 0 auto;
}

img {
  width: 100%;      /* Scale with container */
  max-width: 100%;  /* Never wider than its natural size */
}
```

`max-width` is one of the most commonly used CSS properties — it prevents content from becoming too wide on large screens while still being flexible on smaller ones.

---

## 13.7 Choosing the Right Unit — A Decision Guide

| What you're sizing | Best unit |
|---|---|
| Font sizes | `rem` |
| Padding/margin (scaling with font) | `em` |
| Padding/margin (fixed amounts) | `px` or `rem` |
| Layout widths (flexible) | `%` or `fr` (in Grid) |
| Layout widths (fixed max) | `px` (in `max-width`) |
| Full-screen sections | `vh`, `vw` |
| Borders | `px` |
| Box shadows | `px` |
| Icon sizes | `px` or `em` |

---

## 📝 Chapter 13 Summary

- `px` — Fixed, absolute. Good for borders, shadows, fixed-size elements.
- `%` — Relative to parent. Good for flexible widths.
- `em` — Relative to current element's font size (compounds). Good for padding that should scale with text.
- `rem` — Relative to root font size (never compounds). **Best for font sizes.**
- `vw`/`vh` — Relative to viewport size. Good for full-screen sections.
- `max-width` prevents elements from becoming too wide on large screens.

---

---

# Chapter 14 — Reusable Patterns and CSS Best Practices

Great CSS isn't just CSS that works — it's CSS that is **organized, maintainable, and scalable**. This chapter covers professional patterns and habits that will serve you well as your projects grow.

---

## 14.1 The CSS Reset / Normalize

Different browsers have different default styles. To start from a consistent baseline, many developers use a **CSS reset** at the top of their stylesheet:

```css
/* A minimal, practical CSS reset */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  font-size: 16px;
  scroll-behavior: smooth;
}

body {
  font-family: system-ui, -apple-system, Arial, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #333;
  background-color: #fff;
}

img, video {
  max-width: 100%;
  display: block;
}

ul, ol {
  list-style: none;
}

a {
  text-decoration: none;
  color: inherit;
}

button {
  cursor: pointer;
  border: none;
  background: none;
  font: inherit;
}

input, textarea, select {
  font: inherit;
}
```

Putting this at the top of every project saves you from fighting browser inconsistencies.

---

## 14.2 CSS Custom Properties (Variables)

CSS Variables let you define values once and reuse them everywhere. When you need to change a color or size, you change it in one place and it updates everywhere.

```css
/* Define variables in :root so they're globally available */
:root {
  /* Colors */
  --color-primary: #3a86ff;
  --color-primary-dark: #2563eb;
  --color-text: #333333;
  --color-text-muted: #777777;
  --color-bg: #f8fafc;
  --color-white: #ffffff;
  --color-border: #e2e8f0;

  /* Typography */
  --font-sans: 'Segoe UI', Arial, sans-serif;
  --font-size-sm: 0.875rem;  /* 14px */
  --font-size-base: 1rem;    /* 16px */
  --font-size-lg: 1.25rem;   /* 20px */
  --font-size-xl: 1.5rem;    /* 24px */
  --font-size-2xl: 2rem;     /* 32px */

  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 40px;
  --space-2xl: 64px;

  /* Borders */
  --border-radius: 8px;
  --border-radius-sm: 4px;
  --border-radius-lg: 12px;
  --border-color: #e2e8f0;

  /* Shadows */
  --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.1);
  --shadow-md: 0 4px 16px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 8px 32px rgba(0, 0, 0, 0.15);
}
```

### Using Variables

```css
.button {
  background-color: var(--color-primary);
  color: var(--color-white);
  padding: var(--space-sm) var(--space-md);
  border-radius: var(--border-radius);
  font-size: var(--font-size-base);
}

.button:hover {
  background-color: var(--color-primary-dark);
}

.card {
  background: var(--color-white);
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius);
  padding: var(--space-lg);
  box-shadow: var(--shadow-sm);
}
```

Now if you want to change the primary color of your entire site, you change `--color-primary` in one place. This is the foundation of maintainable CSS.

---

## 14.3 Utility Classes

Utility classes are small, single-purpose classes that do one thing. They're reusable building blocks.

```css
/* Display */
.flex { display: flex; }
.grid { display: grid; }
.hidden { display: none; }

/* Flexbox shortcuts */
.items-center { align-items: center; }
.justify-center { justify-content: center; }
.justify-between { justify-content: space-between; }
.flex-wrap { flex-wrap: wrap; }
.gap-sm { gap: var(--space-sm); }
.gap-md { gap: var(--space-md); }
.gap-lg { gap: var(--space-lg); }

/* Text */
.text-center { text-align: center; }
.text-sm { font-size: var(--font-size-sm); }
.text-lg { font-size: var(--font-size-lg); }
.font-bold { font-weight: bold; }
.text-muted { color: var(--color-text-muted); }

/* Spacing */
.mt-sm { margin-top: var(--space-sm); }
.mt-md { margin-top: var(--space-md); }
.mb-md { margin-bottom: var(--space-md); }
.p-md { padding: var(--space-md); }

/* Width */
.w-full { width: 100%; }
.max-w-container { max-width: 1200px; margin: 0 auto; }
```

This approach is the philosophy behind CSS frameworks like **Tailwind CSS**.

---

## 14.4 Component-Based CSS

Another approach (the traditional one) groups all styles for a component together:

```css
/* ===========================
   BUTTON COMPONENT
   =========================== */

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-sm);
  padding: 0.6rem 1.25rem;
  font-size: var(--font-size-base);
  font-weight: 600;
  border-radius: var(--border-radius);
  cursor: pointer;
  transition: background-color 0.2s, transform 0.1s;
  border: 2px solid transparent;
}

/* Variants */
.btn-primary {
  background-color: var(--color-primary);
  color: var(--color-white);
}

.btn-primary:hover {
  background-color: var(--color-primary-dark);
}

.btn-outline {
  background-color: transparent;
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.btn-outline:hover {
  background-color: var(--color-primary);
  color: var(--color-white);
}

/* Sizes */
.btn-sm {
  padding: 0.35rem 0.75rem;
  font-size: var(--font-size-sm);
}

.btn-lg {
  padding: 0.85rem 1.75rem;
  font-size: var(--font-size-lg);
}
```

Usage:

```html
<button class="btn btn-primary">Get Started</button>
<button class="btn btn-outline btn-lg">Learn More</button>
<button class="btn btn-primary btn-sm">Save</button>
```

---

## 14.5 Organizing Your Stylesheet

A well-organized CSS file is easier to maintain. A common structure:

```css
/* 1. Variables & Reset */

/* 2. Base Styles (body, html, typography) */

/* 3. Layout (containers, grid, sections) */

/* 4. Navigation */

/* 5. Components (cards, buttons, forms) */

/* 6. Page-Specific Styles */

/* 7. Utilities */
```

Or for larger projects, separate files:

```
styles/
├── reset.css
├── variables.css
├── typography.css
├── layout.css
├── components/
│   ├── buttons.css
│   ├── cards.css
│   ├── forms.css
│   └── navigation.css
└── main.css  (imports everything)
```

---

## 14.6 Common CSS Mistakes to Avoid

### 1. Overusing `!important`
When you use `!important` everywhere to fix specificity problems, you create more specificity problems. Restructure your selectors instead.

### 2. Using Too Many ID Selectors
IDs have very high specificity and are hard to override. Prefer classes.

### 3. Hardcoding Too Many Fixed Heights
Fixed heights often break when content changes. Use `min-height` or let content define height naturally.

### 4. Forgetting `box-sizing: border-box`
Always add it to your reset. Without it, layouts break in unpredictable ways.

### 5. Writing Overly Specific Selectors
```css
/* BAD — too specific, hard to override */
#page .main-content section.articles article.card h2 {
  color: navy;
}

/* GOOD — simple class, easy to manage */
.card-title {
  color: navy;
}
```

### 6. Copying Styles Instead of Reusing Classes
When you find yourself copying the same CSS for different elements, create a reusable class.

### 7. Not Using CSS Variables for Repeated Values
If you write the same color 20 times and need to change it, you have 20 things to update. Use a variable.

---

## 14.7 A Full Practical Example — A Complete Web Page

Let's put everything together in a complete, well-structured CSS example.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>CSS Showcase</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container flex justify-between items-center">
      <div class="logo">MySite</div>
      <nav class="nav-links flex gap-md">
        <a href="#">Home</a>
        <a href="#">Work</a>
        <a href="#">About</a>
        <a href="#">Contact</a>
      </nav>
    </div>
  </header>

  <section class="hero flex items-center justify-center">
    <div class="text-center">
      <h1>Build Beautiful Websites</h1>
      <p class="text-muted">Learn HTML, CSS, and JavaScript from the ground up.</p>
      <div class="flex justify-center gap-sm" style="margin-top: 24px;">
        <button class="btn btn-primary">Get Started</button>
        <button class="btn btn-outline">Learn More</button>
      </div>
    </div>
  </section>

  <main class="container" style="padding: 64px 0;">
    <h2 class="text-center" style="margin-bottom: 40px;">Our Features</h2>
    <div class="card-grid">
      <div class="card">
        <h3>Fast</h3>
        <p class="text-muted">Optimized for speed from day one.</p>
      </div>
      <div class="card">
        <h3>Flexible</h3>
        <p class="text-muted">Works across all screen sizes.</p>
      </div>
      <div class="card">
        <h3>Clean</h3>
        <p class="text-muted">Written with best practices in mind.</p>
      </div>
    </div>
  </main>

  <footer class="site-footer text-center">
    <p class="text-muted">© 2024 MySite. All rights reserved.</p>
  </footer>
</body>
</html>
```

```css
/* ==============================
   RESET & VARIABLES
   ============================== */

*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:root {
  --color-primary: #3a86ff;
  --color-primary-dark: #2563eb;
  --color-text: #1a1a2e;
  --color-text-muted: #6b7280;
  --color-bg: #f8fafc;
  --color-white: #ffffff;
  --color-border: #e2e8f0;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --border-radius: 8px;
  --shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
}

/* ==============================
   BASE STYLES
   ============================== */

html { font-size: 16px; }

body {
  font-family: 'Segoe UI', Arial, sans-serif;
  color: var(--color-text);
  background-color: var(--color-bg);
  line-height: 1.6;
}

a {
  color: var(--color-text);
  text-decoration: none;
}

a:hover { color: var(--color-primary); }

/* ==============================
   LAYOUT
   ============================== */

.container {
  width: 90%;
  max-width: 1100px;
  margin: 0 auto;
}

/* ==============================
   UTILITIES
   ============================== */

.flex { display: flex; }
.items-center { align-items: center; }
.justify-center { justify-content: center; }
.justify-between { justify-content: space-between; }
.text-center { text-align: center; }
.text-muted { color: var(--color-text-muted); }
.gap-sm { gap: var(--space-sm); }
.gap-md { gap: var(--space-md); }

/* ==============================
   HEADER
   ============================== */

.site-header {
  position: sticky;
  top: 0;
  background-color: var(--color-white);
  border-bottom: 1px solid var(--color-border);
  padding: 16px 0;
  z-index: 100;
}

.logo {
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--color-primary);
}

.nav-links a {
  font-size: 0.95rem;
  font-weight: 500;
  padding: 6px 12px;
  border-radius: var(--border-radius);
}

.nav-links a:hover {
  background-color: var(--color-bg);
  color: var(--color-primary);
}

/* ==============================
   HERO
   ============================== */

.hero {
  min-height: 85vh;
  text-align: center;
  padding: 40px;
  background: linear-gradient(135deg, #f0f7ff, #e8f2ff);
}

.hero h1 {
  font-size: 3rem;
  font-weight: 800;
  line-height: 1.2;
  letter-spacing: -0.02em;
  margin-bottom: 16px;
}

.hero p {
  font-size: 1.25rem;
  max-width: 500px;
  margin: 0 auto;
}

/* ==============================
   BUTTONS
   ============================== */

.btn {
  display: inline-flex;
  align-items: center;
  padding: 0.65rem 1.4rem;
  font-size: 1rem;
  font-weight: 600;
  border-radius: var(--border-radius);
  cursor: pointer;
  border: 2px solid transparent;
}

.btn-primary {
  background-color: var(--color-primary);
  color: var(--color-white);
}

.btn-primary:hover {
  background-color: var(--color-primary-dark);
  color: var(--color-white);
}

.btn-outline {
  background-color: transparent;
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.btn-outline:hover {
  background-color: var(--color-primary);
  color: var(--color-white);
}

/* ==============================
   CARDS
   ============================== */

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-lg);
}

.card {
  background: var(--color-white);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
  padding: var(--space-lg);
  box-shadow: var(--shadow);
}

.card h3 {
  font-size: 1.2rem;
  margin-bottom: 8px;
}

/* ==============================
   FOOTER
   ============================== */

.site-footer {
  border-top: 1px solid var(--color-border);
  padding: 32px 0;
  margin-top: 64px;
}
```

---

## 📝 Chapter 14 Summary

- Start every project with a CSS reset and `box-sizing: border-box`.
- Use CSS variables for colors, spacing, and typography — change in one place, update everywhere.
- Organize your CSS by component or layer.
- Write utility classes for commonly repeated patterns.
- Avoid over-specificity, `!important`, and hardcoded repeated values.
- The best CSS is code you don't have to touch again.

### ✏️ Exercise 14 — Final Project

Build a complete personal portfolio page using all the CSS you've learned:

1. **Reset** — Add `box-sizing: border-box`, margin/padding reset.
2. **Variables** — Define your color palette, spacing scale, and border-radius.
3. **Header** — Fixed/sticky nav bar with your name and 3–4 nav links.
4. **Hero section** — Full-height with centered name/tagline and two buttons.
5. **Skills section** — Grid of 6 skill cards, each with an icon/emoji, title, and description.
6. **Projects section** — Row of 3 project cards with title, description, and a "View" button.
7. **Footer** — Centered copyright text.

Apply proper typography, the box model, flexbox for components, grid for card layouts, and CSS variables throughout.

---

---

# Chapter 15 — Global Learning Recap

You've reached the end of **Mini-Book 2: CSS in Depth**. Let's take stock of everything you've learned and what you can now do.

---

## What You've Learned

### Fundamentals
- CSS is a styling language that works alongside HTML to control visual appearance.
- CSS rules are written as `selector { property: value; }`.
- Styles can be external (preferred), internal, or inline.
- The **cascade**, **specificity**, and **inheritance** determine which styles apply.

### Selectors
- You can target elements by tag, class (`.`), ID (`#`), attribute, pseudo-class (`:hover`), pseudo-element (`::before`), and combinations.
- Classes are the most flexible and reusable selector.

### Visual Styling
- **Colors** can be named, hex, RGB, RGBA, or HSL.
- **Backgrounds** can be solid colors, images, or gradients.
- **Typography** is controlled with `font-family`, `font-size`, `font-weight`, `line-height`, `letter-spacing`, and more.

### The Box Model
- Every element is a box: **content → padding → border → margin**.
- `box-sizing: border-box` makes width include padding and border.
- `margin: 0 auto` centers block elements.

### Layout Systems
- **`display` property** — `block`, `inline`, `inline-block`, `none`.
- **Floats** — The old way; useful for text-around-image; requires clearfix.
- **Flexbox** — One-dimensional layouts; rows or columns; align and justify items with ease.
- **CSS Grid** — Two-dimensional layouts; define rows and columns; place items precisely; use `grid-template-areas` for named layouts.

### Positioning
- `relative` — Nudge from normal position; creates context for children.
- `absolute` — Removed from flow; positioned inside nearest relative ancestor.
- `fixed` — Sticks to the viewport; great for navigation bars.
- `sticky` — Hybrid; sticks after scrolling past a threshold.
- `z-index` — Controls which element appears on top.

### Units
- `px` — Fixed. Good for borders and small details.
- `%` — Relative to parent. Good for flexible widths.
- `em` — Relative to current font size. Good for proportional spacing.
- `rem` — Relative to root font size. **Best for font sizes.**
- `vw`/`vh` — Relative to viewport. Good for full-screen sections.

### Best Practices
- Use CSS variables for maintainability.
- Write a CSS reset at the top of every project.
- Organize CSS by component or layer.
- Keep selectors simple; prefer classes over IDs.
- Use Flexbox for components, Grid for page structure.

---

## What You Can Now Build

With the CSS skills from this book, you can:

✅ **Style any HTML element** — colors, typography, backgrounds, borders  
✅ **Control spacing** — padding, margin, box model  
✅ **Build navigation bars** — horizontal, with hover states  
✅ **Create card layouts** — with grids or flexbox  
✅ **Build full-page layouts** — header, sidebar, content, footer  
✅ **Center anything** — with flexbox or positioning tricks  
✅ **Create overlays and badges** — with absolute positioning  
✅ **Write maintainable CSS** — with variables, classes, and organization  
✅ **Build reusable button and card components** — with modifier classes  

---

## What Comes Next

You've now mastered the two foundational languages of the web — HTML (Mini-Book 1) and CSS (Mini-Book 2).

In **Mini-Book 3**, you'll learn Web Design Principles & Responsive Design — how to make your pages beautiful on every screen size, how to think about user experience, color theory, typography pairing, and layout patterns.

In **Mini-Book 4**, you'll add **interactivity** with JavaScript — making your pages respond to clicks, validate forms, show/hide elements, and communicate with servers.

You're well on your way to becoming a complete frontend developer. Keep building, keep experimenting, and most importantly — keep writing code.

---

> 💡 **Pro Tip:** The best way to cement CSS knowledge is to **build real things**. Take a webpage you admire, try to recreate its layout and style from scratch using only what you've learned. You'll be surprised how much you can achieve.

---

*End of Mini-Book 2 — CSS in Depth*

---

**Series Navigator:**
- ← Mini-Book 1: HTML Fundamentals
- **→ Mini-Book 2: CSS in Depth (You are here)**
- → Mini-Book 3: Web Design Principles & Responsive Design
- → Mini-Book 4: JavaScript Fundamentals
