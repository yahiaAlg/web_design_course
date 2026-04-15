# 📘 Mini-Book 1 — HTML Fundamentals
### Web Development Crash Course Series · Book 1 of 4

> **Series:** Web Design & Frontend Development Crash Course  
> **Level:** Beginner → Intermediate  
> **Goal:** Master the structure and semantics of the web with HTML

---

## 📋 Table of Contents

1. [What Is HTML and How Does the Web Work?](#chapter-1)
2. [Document Structure](#chapter-2)
3. [Text Elements — Headings, Paragraphs & Lists](#chapter-3)
4. [Links, Images, and Media](#chapter-4)
5. [Tables](#chapter-5)
6. [Forms and Inputs](#chapter-6)
7. [Semantic HTML](#chapter-7)
8. [Accessibility Basics](#chapter-8)
9. [Best Practices and Common Mistakes](#chapter-9)
10. [Final Project & Global Recap](#chapter-10)

---

<a name="chapter-1"></a>
## Chapter 1 — What Is HTML and How Does the Web Work?

### 1.1 The Big Picture

Every time you open a website, your browser is doing a lot of work behind the scenes. Let's slow that process down and understand what's happening.

When you type `https://www.example.com` into your browser:

1. Your browser sends a **request** to a server somewhere in the world.
2. That server responds by sending back a file — most often an **HTML file**.
3. Your browser **reads** that file and **renders** it visually on your screen.

HTML is the language that tells the browser *what content exists* on a page — headings, paragraphs, images, links, buttons, and so on.

> 💡 **Analogy:** Think of a web page like a house. HTML is the **skeleton** — the walls, rooms, and structure. CSS (covered in Book 2) is the **interior design** — colors, fonts, layout. JavaScript (Book 4) is the **electricity** — the interactive, moving parts.

---

### 1.2 What Is HTML?

**HTML** stands for **HyperText Markup Language**.

- **HyperText** means text that contains links to other texts (hyperlinks).
- **Markup** means you "mark up" plain text with special tags to give it meaning.
- **Language** — it's a formal system with rules, syntax, and structure.

HTML is **not** a programming language. It does not have logic, variables, or calculations. It is a **description language** — it describes what content is and how it should be structured.

---

### 1.3 How HTML Works — Tags and Elements

HTML is made up of **elements**. Each element is written using **tags**.

A tag looks like this:

```html
<tagname>Content goes here</tagname>
```

- The **opening tag** `<tagname>` marks where the element starts.
- The **closing tag** `</tagname>` (note the `/`) marks where it ends.
- Together, they form an **element**.

**Example:**

```html
<p>This is a paragraph of text.</p>
```

Here, `<p>` is the **paragraph element**. The browser knows to display this as a block of text.

Some elements are **self-closing** — they don't have content and don't need a closing tag:

```html
<img src="photo.jpg" alt="A photo">
<br>
<hr>
```

---

### 1.4 Attributes

Tags can carry extra information called **attributes**. They are written inside the opening tag:

```html
<tagname attribute="value">Content</tagname>
```

**Example:**

```html
<a href="https://www.example.com">Visit Example</a>
```

Here:
- `a` is the element (anchor = link)
- `href` is the attribute name
- `"https://www.example.com"` is the attribute value

Most attributes follow the `name="value"` pattern. Attribute values are always enclosed in **double quotes**.

---

### 1.5 Your First HTML File

Let's write your very first web page. Open any text editor (VS Code is recommended) and type:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>Welcome to my first web page.</p>
  </body>
</html>
```

Save it as `index.html`. Then open it in your browser. You should see a heading and a paragraph.

Congratulations — you just wrote your first web page. 🎉

---

### 📝 Chapter 1 — Summary

| Concept | Meaning |
|---|---|
| HTML | Language to structure web content |
| Tag | `<tagname>` marks the start of an element |
| Element | Opening tag + content + closing tag |
| Attribute | Extra info added to a tag (e.g., `href`, `src`) |
| Browser | Reads HTML and displays it visually |

---

### 🏋️ Exercise 1

Create a file called `about-me.html`. Inside it, write:
- A heading with your name
- A paragraph that introduces yourself in 2–3 sentences

Don't worry about making it pretty yet — focus on the structure.

---

<a name="chapter-2"></a>
## Chapter 2 — Document Structure

### 2.1 The Anatomy of an HTML Document

Every valid HTML document follows a specific structure. Think of it as the "frame" that holds everything together.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>
  </head>
  <body>
    <!-- Visible content goes here -->
  </body>
</html>
```

Let's break down each piece.

---

### 2.2 `<!DOCTYPE html>`

```html
<!DOCTYPE html>
```

This is the **document type declaration**. It is not an HTML tag — it's an instruction to the browser.

It tells the browser: *"This document is written in HTML5 — the modern standard."*

**Always place it on the very first line.** Without it, browsers may render your page in an older "quirks mode" which causes inconsistent behaviour.

---

### 2.3 The `<html>` Element

```html
<html lang="en">
  ...
</html>
```

The `<html>` element is the **root element** — everything else in the document lives inside it.

The `lang` attribute specifies the **language** of the document. Use `"en"` for English, `"fr"` for French, `"ar"` for Arabic, etc.

Why does `lang` matter?
- Screen readers use it to choose the correct voice/pronunciation.
- Search engines use it to serve content to the right audiences.
- Browsers can offer automatic translation.

---

### 2.4 The `<head>` Element

The `<head>` is the **invisible section** of your document. It contains **metadata** — information *about* the page that browsers and search engines use, but that is not directly displayed to the user.

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="A beginner guide to HTML">
  <title>HTML Fundamentals</title>
  <link rel="stylesheet" href="style.css">
</head>
```

**Common elements inside `<head>`:**

| Element | Purpose |
|---|---|
| `<meta charset="UTF-8">` | Tells the browser to use UTF-8 character encoding (supports all characters, including accents and symbols) |
| `<meta name="viewport" ...>` | Makes the page responsive on mobile devices |
| `<meta name="description">` | A short description shown in search engine results |
| `<title>` | The tab name shown in the browser |
| `<link>` | Connects external files (like CSS stylesheets) |
| `<script>` | Links to JavaScript files |

> 💡 The `<title>` element is the most visible part of the `<head>` — it appears in the browser tab and in search engine results. Make it descriptive and concise.

---

### 2.5 The `<body>` Element

```html
<body>
  <h1>Welcome</h1>
  <p>This is the visible content of the page.</p>
</body>
```

The `<body>` contains **all the visible content** of the page — every heading, paragraph, image, link, and form that the user sees and interacts with.

There is only ever **one `<body>` element** in a document.

---

### 2.6 HTML Comments

You can add comments to your HTML code that the browser will ignore. Comments help you and other developers understand the code.

```html
<!-- This is a comment. The browser won't display this. -->

<!-- TODO: Add a contact form here -->
<p>Main content goes here.</p>
```

Use comments to:
- Leave notes and reminders
- Temporarily hide elements during development
- Document sections of a large page

---

### 2.7 Nesting and Indentation

HTML elements can be **nested** — placed inside one another. This creates a **parent-child relationship**.

```html
<body>
  <section>
    <h2>About Me</h2>
    <p>I am learning <strong>HTML</strong>.</p>
  </section>
</body>
```

Here:
- `<body>` is the parent of `<section>`
- `<section>` is the parent of `<h2>` and `<p>`
- `<strong>` is a child of `<p>`

**Indentation rules:**
- Each nested child is indented by **2 or 4 spaces** (be consistent).
- Indentation is not required by HTML, but it makes code **much easier to read**.
- Always close tags in the **reverse order** you opened them.

❌ Wrong nesting:
```html
<p><strong>Bold text</p></strong>
```

✅ Correct nesting:
```html
<p><strong>Bold text</strong></p>
```

---

### 📝 Chapter 2 — Summary

| Part | Role |
|---|---|
| `<!DOCTYPE html>` | Declares this is an HTML5 document |
| `<html lang="en">` | Root element; sets the document language |
| `<head>` | Invisible metadata (title, charset, viewport, CSS links) |
| `<body>` | All visible page content |
| `<!-- comment -->` | Notes for developers, ignored by the browser |

---

### 🏋️ Exercise 2

Build a proper HTML document structure from scratch:

1. Create `exercise2.html`
2. Add all required structural elements (`<!DOCTYPE>`, `<html>`, `<head>`, `<body>`)
3. Set the charset to UTF-8
4. Add the viewport meta tag
5. Give the page a meaningful `<title>`
6. Add a heading and two paragraphs inside the body
7. Add at least one HTML comment explaining what a section does

---

<a name="chapter-3"></a>
## Chapter 3 — Text Elements: Headings, Paragraphs, and Lists

### 3.1 Headings

HTML provides **six levels of headings**, from `<h1>` (most important) to `<h6>` (least important).

```html
<h1>Main Page Title</h1>
<h2>Section Title</h2>
<h3>Subsection Title</h3>
<h4>Sub-subsection</h4>
<h5>Minor heading</h5>
<h6>Smallest heading</h6>
```

**Key rules for headings:**
- Use **only one `<h1>`** per page — it represents the main topic.
- Use headings in **logical order** — don't skip from `<h1>` to `<h4>`.
- Headings communicate **document structure**, not just visual size.
- Screen readers and search engines rely on heading hierarchy to understand the page.

> ⚠️ **Common mistake:** Using headings just to make text bigger. If you want larger text for visual reasons, use CSS. Use headings for structure.

---

### 3.2 Paragraphs

The `<p>` element defines a paragraph of text.

```html
<p>HTML is the standard language for creating web pages. It describes the structure of a web page using markup.</p>

<p>Each paragraph is automatically separated from others with vertical spacing.</p>
```

The browser adds spacing above and below each paragraph automatically. You can control this spacing with CSS later.

**Line breaks:** If you need to break a line without starting a new paragraph, use `<br>`:

```html
<p>123 Main Street<br>
Cityville, CA 90210</p>
```

Use `<br>` sparingly — for addresses, poetry, and places where line position matters.

---

### 3.3 Text Formatting Elements

HTML has several elements for giving meaning to inline text:

```html
<p>This is <strong>very important</strong> information.</p>
<p>This word is <em>emphasized</em>.</p>
<p>The formula is E = mc<sup>2</sup>.</p>
<p>Water is H<sub>2</sub>O.</p>
<p>This text is <mark>highlighted</mark>.</p>
<p><del>Old price: $50</del> New price: $30</p>
<p>The answer is <code>console.log("Hello")</code></p>
<p><abbr title="HyperText Markup Language">HTML</abbr> is the web's building block.</p>
```

| Element | Meaning | Renders as |
|---|---|---|
| `<strong>` | Important text | **Bold** |
| `<em>` | Emphasized text | *Italic* |
| `<sup>` | Superscript | E=mc² |
| `<sub>` | Subscript | H₂O |
| `<mark>` | Highlighted text | Highlighted |
| `<del>` | Deleted/struck-through text | ~~Strikethrough~~ |
| `<code>` | Inline code snippet | `monospace font` |
| `<abbr>` | Abbreviation with tooltip | Hover for full term |

> 💡 Use `<strong>` and `<em>` instead of `<b>` and `<i>`. The former carry **semantic meaning** (importance, emphasis), while the latter are purely visual.

---

### 3.4 Unordered Lists

An **unordered list** displays items with bullet points. Use it when the **order doesn't matter**.

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

**Renders as:**
- HTML
- CSS
- JavaScript

`<ul>` = unordered list container  
`<li>` = list item

---

### 3.5 Ordered Lists

An **ordered list** numbers its items automatically. Use it when **sequence matters**.

```html
<ol>
  <li>Download VS Code</li>
  <li>Create a new file</li>
  <li>Write your HTML</li>
  <li>Open in browser</li>
</ol>
```

**Renders as:**
1. Download VS Code
2. Create a new file
3. Write your HTML
4. Open in browser

You can change the starting number with the `start` attribute:

```html
<ol start="5">
  <li>Step five</li>
  <li>Step six</li>
</ol>
```

And the list type with `type`:

```html
<ol type="A">  <!-- A, B, C... -->
<ol type="I">  <!-- I, II, III... -->
<ol type="a">  <!-- a, b, c... -->
```

---

### 3.6 Nested Lists

Lists can be nested inside other lists:

```html
<ul>
  <li>Frontend
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </li>
  <li>Backend
    <ul>
      <li>Node.js</li>
      <li>Python</li>
    </ul>
  </li>
</ul>
```

The inner `<ul>` is nested inside an `<li>` of the outer `<ul>`.

---

### 3.7 Description Lists

A **description list** pairs terms with their definitions. Useful for glossaries, FAQs, or metadata.

```html
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language — the structure of the web.</dd>

  <dt>CSS</dt>
  <dd>Cascading Style Sheets — the styling of the web.</dd>

  <dt>JavaScript</dt>
  <dd>A programming language that adds interactivity to web pages.</dd>
</dl>
```

`<dl>` = description list  
`<dt>` = description term  
`<dd>` = description definition

---

### 3.8 Horizontal Rule and Thematic Break

```html
<p>Section one content.</p>
<hr>
<p>Section two content.</p>
```

`<hr>` draws a horizontal line and signals a **thematic break** between content. It's a self-closing element.

---

### 📝 Chapter 3 — Summary

| Element | Purpose |
|---|---|
| `<h1>`–`<h6>` | Headings (hierarchy of importance) |
| `<p>` | Paragraph of text |
| `<br>` | Line break within text |
| `<strong>` | Bold, important text |
| `<em>` | Italic, emphasized text |
| `<ul>` + `<li>` | Unordered (bullet) list |
| `<ol>` + `<li>` | Ordered (numbered) list |
| `<dl>`, `<dt>`, `<dd>` | Description list (term + definition) |
| `<hr>` | Horizontal rule / thematic break |

---

### 🏋️ Exercise 3

Create a page called `recipes.html` with:
1. An `<h1>` with the title "My Recipe Book"
2. An `<h2>` for "Pasta Carbonara"
3. A `<p>` describing the dish
4. An `<h3>` for "Ingredients" with an **unordered list** of at least 5 items
5. An `<h3>` for "Steps" with an **ordered list** of at least 4 steps
6. Use `<strong>` to highlight at least one important note

---

<a name="chapter-4"></a>
## Chapter 4 — Links, Images, and Media

### 4.1 Hyperlinks — The `<a>` Element

Hyperlinks are the backbone of the web. They connect pages together, both within your site and to external sites.

```html
<a href="https://www.example.com">Visit Example Website</a>
```

`href` = **hypertext reference** — the URL to link to.

**Types of links:**

**External link** (to another website):
```html
<a href="https://www.w3schools.com">W3Schools</a>
```

**Internal link** (to another page on your site):
```html
<a href="about.html">About Me</a>
<a href="contact.html">Contact</a>
```

**Anchor link** (to a section on the same page):
```html
<!-- The link -->
<a href="#chapter-3">Go to Chapter 3</a>

<!-- The target — an element with that ID -->
<h2 id="chapter-3">Chapter 3</h2>
```

**Email link:**
```html
<a href="mailto:hello@example.com">Email Me</a>
```

**Phone link (useful on mobile):**
```html
<a href="tel:+15550001234">Call Us</a>
```

---

### 4.2 Opening Links in a New Tab

```html
<a href="https://www.example.com" target="_blank" rel="noopener noreferrer">
  Open in New Tab
</a>
```

- `target="_blank"` opens the link in a new browser tab.
- `rel="noopener noreferrer"` is a **security best practice** — it prevents the opened page from being able to access your page via JavaScript.

> ⚠️ Always add `rel="noopener noreferrer"` when using `target="_blank"`.

---

### 4.3 Images — The `<img>` Element

```html
<img src="photo.jpg" alt="A person smiling outdoors">
```

The `<img>` element is **self-closing** — it has no content and no closing tag.

**Key attributes:**

| Attribute | Required? | Purpose |
|---|---|---|
| `src` | ✅ Yes | The path or URL of the image file |
| `alt` | ✅ Yes | Alternative text (for accessibility and if image fails to load) |
| `width` | Optional | Sets image width in pixels |
| `height` | Optional | Sets image height in pixels |
| `loading` | Optional | `"lazy"` defers loading until near viewport |

```html
<!-- Local image -->
<img src="images/profile.jpg" alt="Profile picture of Jane" width="200" height="200">

<!-- External image -->
<img src="https://example.com/photo.jpg" alt="A landscape photo">

<!-- Lazy loading for performance -->
<img src="hero-image.jpg" alt="Website hero banner" loading="lazy">
```

---

### 4.4 Writing Good Alt Text

The `alt` attribute provides text that:
1. Displays if the image fails to load
2. Is read by screen readers for visually impaired users
3. Is indexed by search engines

**Good vs. bad alt text:**

```html
<!-- ❌ Bad — no information -->
<img src="dog.jpg" alt="image">

<!-- ❌ Bad — redundant -->
<img src="dog.jpg" alt="Image of a dog photo picture">

<!-- ✅ Good — descriptive and meaningful -->
<img src="dog.jpg" alt="A golden retriever puppy playing in autumn leaves">

<!-- ✅ For decorative images, use empty alt -->
<img src="decorative-divider.svg" alt="">
```

---

### 4.5 Image File Formats

| Format | Best For | Notes |
|---|---|---|
| `.jpg` / `.jpeg` | Photos | Compressed, small file size, slight quality loss |
| `.png` | Graphics, logos, screenshots | Supports transparency, larger file size |
| `.svg` | Icons, logos, illustrations | Vector format, scales perfectly at any size |
| `.webp` | Modern replacement for jpg/png | Better compression, modern browser support |
| `.gif` | Simple animations | Limited colors, mostly replaced by video/CSS |

---

### 4.6 The `<figure>` and `<figcaption>` Elements

To add a **caption** to an image, wrap it in a `<figure>` element:

```html
<figure>
  <img src="grand-canyon.jpg" alt="Aerial view of the Grand Canyon at sunrise">
  <figcaption>The Grand Canyon, photographed at sunrise from the South Rim.</figcaption>
</figure>
```

`<figure>` is a semantic container for self-contained media. `<figcaption>` provides a visible caption. This pairing is excellent for articles, photo galleries, and documentation.

---

### 4.7 Video — The `<video>` Element

```html
<video width="640" height="360" controls>
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  Your browser does not support the video element.
</video>
```

**Key attributes:**

| Attribute | Meaning |
|---|---|
| `controls` | Shows play/pause/volume controls |
| `autoplay` | Plays automatically (use sparingly) |
| `loop` | Repeats the video |
| `muted` | Starts muted (required for autoplay in most browsers) |
| `poster` | An image shown before the video plays |

Multiple `<source>` elements provide fallback formats for browser compatibility.

---

### 4.8 Audio — The `<audio>` Element

```html
<audio controls>
  <source src="podcast.mp3" type="audio/mpeg">
  <source src="podcast.ogg" type="audio/ogg">
  Your browser does not support audio.
</audio>
```

Same concept as `<video>` — provide multiple formats for compatibility.

---

### 4.9 Embedding External Content — `<iframe>`

An `<iframe>` embeds another HTML page or external content (like a Google Map or YouTube video) inside your page:

```html
<!-- YouTube embed -->
<iframe 
  width="560" 
  height="315" 
  src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
  title="YouTube video player"
  allowfullscreen>
</iframe>

<!-- Google Map embed -->
<iframe 
  src="https://maps.google.com/maps?q=Paris&output=embed"
  width="600" 
  height="450"
  loading="lazy"
  title="Map of Paris">
</iframe>
```

> ⚠️ Always add a `title` attribute to `<iframe>` for accessibility. Screen readers use it to describe the embedded content.

---

### 📝 Chapter 4 — Summary

| Element | Purpose |
|---|---|
| `<a href="...">` | Creates a hyperlink |
| `<img src="..." alt="...">` | Embeds an image |
| `<figure>` + `<figcaption>` | Semantic image with caption |
| `<video>` | Embeds a video player |
| `<audio>` | Embeds an audio player |
| `<iframe>` | Embeds external content |

---

### 🏋️ Exercise 4

Create a page called `gallery.html` with:
1. A heading: "My Favourite Places"
2. At least **3 images** (can use placeholder URLs like `https://picsum.photos/400/300`), each:
   - With a meaningful `alt` attribute
   - Wrapped in `<figure>` with a `<figcaption>`
3. A link to an external travel website that **opens in a new tab**
4. An anchor link at the top that jumps to a "Contact" section at the bottom of the page

---

<a name="chapter-5"></a>
## Chapter 5 — Tables

### 5.1 When to Use Tables

HTML tables are for displaying **tabular data** — information that makes sense in rows and columns, like a spreadsheet.

✅ Good uses for tables:
- Comparison charts
- Pricing plans
- Schedules and timetables
- Financial data
- Product specifications

❌ Don't use tables for:
- Page layout (use Flexbox/Grid instead — covered in Book 2)
- Any content that isn't naturally tabular

---

### 5.2 Basic Table Structure

```html
<table>
  <tr>
    <td>Row 1, Cell 1</td>
    <td>Row 1, Cell 2</td>
  </tr>
  <tr>
    <td>Row 2, Cell 1</td>
    <td>Row 2, Cell 2</td>
  </tr>
</table>
```

| Element | Meaning |
|---|---|
| `<table>` | The table container |
| `<tr>` | Table Row |
| `<td>` | Table Data (regular cell) |
| `<th>` | Table Header cell (bold, centered by default) |

---

### 5.3 Table Headers

Use `<th>` for header cells:

```html
<table>
  <tr>
    <th>Name</th>
    <th>Age</th>
    <th>City</th>
  </tr>
  <tr>
    <td>Alice</td>
    <td>28</td>
    <td>London</td>
  </tr>
  <tr>
    <td>Bob</td>
    <td>34</td>
    <td>Paris</td>
  </tr>
</table>
```

The `scope` attribute on `<th>` tells screen readers whether the header applies to a column or row:

```html
<th scope="col">Name</th>    <!-- Column header -->
<th scope="row">Monday</th>  <!-- Row header -->
```

---

### 5.4 Semantic Table Sections

For structured tables, use `<thead>`, `<tbody>`, and `<tfoot>`:

```html
<table>
  <thead>
    <tr>
      <th scope="col">Product</th>
      <th scope="col">Price</th>
      <th scope="col">Stock</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Laptop</td>
      <td>$999</td>
      <td>15</td>
    </tr>
    <tr>
      <td>Mouse</td>
      <td>$29</td>
      <td>82</td>
    </tr>
    <tr>
      <td>Keyboard</td>
      <td>$79</td>
      <td>40</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td>Total Items</td>
      <td>—</td>
      <td>137</td>
    </tr>
  </tfoot>
</table>
```

These sections improve accessibility and also let browsers scroll `<tbody>` independently from a fixed header/footer.

---

### 5.5 Table Caption

Add a visible title to your table with `<caption>`:

```html
<table>
  <caption>Monthly Sales Report — Q3 2024</caption>
  <thead>
    ...
  </thead>
  ...
</table>
```

The `<caption>` must be the **first child** of `<table>`. It is important for accessibility — screen readers announce it before reading the table data.

---

### 5.6 Spanning Rows and Columns

Sometimes a cell needs to span multiple columns or rows.

**`colspan`** — span across multiple columns:

```html
<table>
  <tr>
    <th colspan="3">Full Name</th>
  </tr>
  <tr>
    <td>First</td>
    <td>Middle</td>
    <td>Last</td>
  </tr>
</table>
```

**`rowspan`** — span across multiple rows:

```html
<table>
  <tr>
    <td rowspan="2">Monday</td>
    <td>Math</td>
  </tr>
  <tr>
    <td>English</td>
  </tr>
</table>
```

---

### 5.7 Complete Table Example

```html
<table>
  <caption>Web Technologies Comparison</caption>
  <thead>
    <tr>
      <th scope="col">Technology</th>
      <th scope="col">Type</th>
      <th scope="col">Purpose</th>
      <th scope="col">Difficulty</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>HTML</td>
      <td>Markup</td>
      <td>Structure</td>
      <td>Beginner</td>
    </tr>
    <tr>
      <td>CSS</td>
      <td>Stylesheet</td>
      <td>Design</td>
      <td>Beginner–Intermediate</td>
    </tr>
    <tr>
      <td>JavaScript</td>
      <td>Programming</td>
      <td>Interactivity</td>
      <td>Intermediate</td>
    </tr>
  </tbody>
</table>
```

---

### 📝 Chapter 5 — Summary

| Element | Purpose |
|---|---|
| `<table>` | Table container |
| `<thead>`, `<tbody>`, `<tfoot>` | Semantic sections |
| `<tr>` | Table row |
| `<th>` | Header cell |
| `<td>` | Data cell |
| `<caption>` | Table title |
| `colspan`, `rowspan` | Span multiple columns/rows |

---

### 🏋️ Exercise 5

Create a `schedule.html` file with a weekly class schedule table that:
1. Has a `<caption>`
2. Uses `<thead>`, `<tbody>`, and `<tfoot>`
3. Has days of the week as column headers (using `scope="col"`)
4. Uses at least one `colspan` to represent a longer class
5. Ends the `<tfoot>` with a "Total hours" row

---

<a name="chapter-6"></a>
## Chapter 6 — Forms and Inputs

### 6.1 Why Forms Matter

Forms are how users **send data** to a website or server. They are everywhere:
- Login pages
- Search bars
- Contact forms
- Checkout pages
- Registration forms
- Feedback surveys

Understanding forms in HTML is essential, even though the actual processing of form data typically requires server-side code (like PHP, Node.js, or Python).

---

### 6.2 The `<form>` Element

Every form starts with a `<form>` tag:

```html
<form action="/submit" method="post">
  <!-- Form fields go here -->
</form>
```

**Key attributes:**

| Attribute | Purpose |
|---|---|
| `action` | The URL where the form data is sent |
| `method` | HTTP method: `get` (data in URL) or `post` (data in body) |
| `novalidate` | Disables browser's built-in validation |
| `autocomplete` | `"on"` or `"off"` for autofill |

**`get` vs `post`:**
- `get` — data is appended to the URL (`?name=John&age=25`). Used for search forms.
- `post` — data is sent in the request body (not visible in URL). Used for sensitive or large data.

---

### 6.3 The `<label>` Element

Labels are crucial for accessibility. They associate descriptive text with an input field.

```html
<!-- Method 1: Using 'for' and 'id' (recommended) -->
<label for="username">Username:</label>
<input type="text" id="username" name="username">

<!-- Method 2: Wrapping the input -->
<label>
  Email:
  <input type="email" name="email">
</label>
```

When a label is associated with an input:
- Clicking the label focuses the input (better UX)
- Screen readers announce the label when the input is focused

> ✅ **Every input should have a label.** This is both a usability and accessibility requirement.

---

### 6.4 The `<input>` Element

`<input>` is the most versatile form element. Its behaviour changes based on the `type` attribute.

#### Text Inputs

```html
<!-- Plain text -->
<input type="text" name="username" placeholder="Enter your username">

<!-- Email — validates email format -->
<input type="email" name="email" placeholder="you@example.com">

<!-- Password — hides characters -->
<input type="password" name="password" placeholder="••••••••">

<!-- Number -->
<input type="number" name="age" min="1" max="120">

<!-- Phone number -->
<input type="tel" name="phone" placeholder="+1 555 000 0000">

<!-- URL -->
<input type="url" name="website" placeholder="https://example.com">

<!-- Search box -->
<input type="search" name="query" placeholder="Search...">
```

#### Date and Time Inputs

```html
<!-- Date picker -->
<input type="date" name="birthday">

<!-- Time picker -->
<input type="time" name="meeting-time">

<!-- Date + time -->
<input type="datetime-local" name="appointment">

<!-- Month picker -->
<input type="month" name="month">
```

#### Range and Color

```html
<!-- Slider -->
<input type="range" name="volume" min="0" max="100" value="50">

<!-- Color picker -->
<input type="color" name="theme-color" value="#3498db">
```

#### Checkboxes and Radio Buttons

```html
<!-- Checkboxes — multiple can be selected -->
<fieldset>
  <legend>Select your interests:</legend>

  <input type="checkbox" id="html" name="interests" value="html">
  <label for="html">HTML</label>

  <input type="checkbox" id="css" name="interests" value="css">
  <label for="css">CSS</label>

  <input type="checkbox" id="js" name="interests" value="js">
  <label for="js">JavaScript</label>
</fieldset>

<!-- Radio buttons — only one can be selected -->
<fieldset>
  <legend>Choose your experience level:</legend>

  <input type="radio" id="beginner" name="level" value="beginner">
  <label for="beginner">Beginner</label>

  <input type="radio" id="intermediate" name="level" value="intermediate">
  <label for="intermediate">Intermediate</label>

  <input type="radio" id="advanced" name="level" value="advanced">
  <label for="advanced">Advanced</label>
</fieldset>
```

> 💡 Radio buttons in the same group must share the **same `name`** attribute. Only one can be selected at a time.

#### File Upload

```html
<label for="avatar">Upload profile picture:</label>
<input type="file" id="avatar" name="avatar" accept="image/*">

<!-- Multiple files -->
<input type="file" name="documents" accept=".pdf,.docx" multiple>
```

#### Hidden Input

```html
<!-- Sends data without showing it to the user -->
<input type="hidden" name="user_id" value="12345">
```

#### Submit and Reset Buttons

```html
<input type="submit" value="Send Message">
<input type="reset" value="Clear Form">
```

---

### 6.5 Common Input Attributes

| Attribute | Purpose |
|---|---|
| `name` | The key used when the form is submitted |
| `id` | Links the input to a `<label>` |
| `value` | Default/pre-filled value |
| `placeholder` | Hint text shown when field is empty |
| `required` | Makes the field mandatory |
| `disabled` | Disables the field (not submitted) |
| `readonly` | Shows value but doesn't allow editing |
| `min` / `max` | Min and max values for numbers/dates |
| `minlength` / `maxlength` | Min and max character length |
| `pattern` | A regex the value must match |
| `autofocus` | Automatically focuses this field on load |
| `autocomplete` | Controls browser autofill for this field |

---

### 6.6 The `<textarea>` Element

For multi-line text input:

```html
<label for="message">Your Message:</label>
<textarea 
  id="message" 
  name="message" 
  rows="6" 
  cols="50"
  placeholder="Write your message here..."
  maxlength="500"
  required>
</textarea>
```

`rows` and `cols` set the default visible size. The user can usually resize it manually.

---

### 6.7 The `<select>` Element — Dropdown

```html
<label for="country">Country:</label>
<select id="country" name="country">
  <option value="">-- Select a country --</option>
  <option value="us">United States</option>
  <option value="uk">United Kingdom</option>
  <option value="fr">France</option>
  <option value="dz">Algeria</option>
</select>
```

**Grouped options with `<optgroup>`:**

```html
<select name="language">
  <optgroup label="Frontend">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="js">JavaScript</option>
  </optgroup>
  <optgroup label="Backend">
    <option value="python">Python</option>
    <option value="node">Node.js</option>
  </optgroup>
</select>
```

**Multiple selection:**

```html
<select name="skills" multiple size="4">
  <option value="html">HTML</option>
  <option value="css">CSS</option>
  <option value="js">JavaScript</option>
  <option value="git">Git</option>
</select>
```

---

### 6.8 The `<button>` Element

`<button>` is more flexible than `<input type="submit">` because it can contain HTML:

```html
<!-- Submit button -->
<button type="submit">Send Message</button>

<!-- Reset button -->
<button type="reset">Clear</button>

<!-- General button (doesn't submit the form) -->
<button type="button" onclick="doSomething()">Click Me</button>

<!-- Button with an icon -->
<button type="submit">
  <img src="send-icon.svg" alt=""> Send
</button>
```

> ✅ Always specify the `type` attribute on `<button>`. Without it, the default is `type="submit"`, which can accidentally submit a form.

---

### 6.9 Fieldsets and Legends

Group related inputs together:

```html
<form>
  <fieldset>
    <legend>Personal Information</legend>
    
    <label for="fname">First Name:</label>
    <input type="text" id="fname" name="firstname" required>
    
    <label for="lname">Last Name:</label>
    <input type="text" id="lname" name="lastname" required>
  </fieldset>

  <fieldset>
    <legend>Account Details</legend>
    
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
    
    <label for="pwd">Password:</label>
    <input type="password" id="pwd" name="password" minlength="8" required>
  </fieldset>

  <button type="submit">Create Account</button>
</form>
```

---

### 6.10 Complete Contact Form Example

```html
<form action="/contact" method="post">
  <h2>Contact Us</h2>

  <fieldset>
    <legend>Your Details</legend>

    <div>
      <label for="name">Full Name *</label>
      <input 
        type="text" 
        id="name" 
        name="name"
        placeholder="Jane Smith" 
        required 
        autocomplete="name">
    </div>

    <div>
      <label for="email">Email Address *</label>
      <input 
        type="email" 
        id="email" 
        name="email"
        placeholder="jane@example.com" 
        required 
        autocomplete="email">
    </div>

    <div>
      <label for="phone">Phone (optional)</label>
      <input 
        type="tel" 
        id="phone" 
        name="phone"
        placeholder="+1 555 000 0000"
        autocomplete="tel">
    </div>
  </fieldset>

  <fieldset>
    <legend>Your Message</legend>

    <div>
      <label for="subject">Subject *</label>
      <select id="subject" name="subject" required>
        <option value="">-- Choose a subject --</option>
        <option value="general">General Enquiry</option>
        <option value="support">Technical Support</option>
        <option value="billing">Billing</option>
        <option value="other">Other</option>
      </select>
    </div>

    <div>
      <label for="message">Message *</label>
      <textarea 
        id="message" 
        name="message" 
        rows="6" 
        placeholder="How can we help you?" 
        required
        minlength="20"
        maxlength="2000">
      </textarea>
    </div>

    <div>
      <input type="checkbox" id="newsletter" name="newsletter" value="yes">
      <label for="newsletter">Subscribe to our newsletter</label>
    </div>
  </fieldset>

  <button type="submit">Send Message</button>
  <button type="reset">Clear Form</button>
</form>
```

---

### 📝 Chapter 6 — Summary

| Element / Attribute | Purpose |
|---|---|
| `<form action method>` | Form container |
| `<label for>` | Descriptive label linked to an input |
| `<input type="...">` | Various input controls |
| `<textarea>` | Multi-line text input |
| `<select>` + `<option>` | Dropdown list |
| `<fieldset>` + `<legend>` | Group related inputs |
| `<button type>` | Clickable button |
| `required`, `minlength`, `pattern` | HTML validation attributes |

---

### 🏋️ Exercise 6

Build a complete **registration form** (`register.html`) with:
1. A `<fieldset>` for Personal Info: first name, last name, date of birth
2. A `<fieldset>` for Account: email, password, confirm password
3. A dropdown for "How did you hear about us?"
4. At least 3 checkboxes for user preferences
5. A set of radio buttons for "Account type" (Free / Pro / Enterprise)
6. A `<textarea>` for "Anything else you'd like us to know?"
7. A submit button and a reset button
8. Use `required` on at least 4 fields

---

<a name="chapter-7"></a>
## Chapter 7 — Semantic HTML

### 7.1 What Is Semantic HTML?

**Semantic HTML** means using elements that convey *meaning*, not just visual appearance.

Compare these two approaches:

```html
<!-- ❌ Non-semantic approach -->
<div id="header">
  <div class="nav">...</div>
</div>
<div id="main">
  <div class="post">
    <div class="post-title">Blog Post</div>
    <div class="post-body">...</div>
  </div>
</div>
<div id="footer">...</div>
```

```html
<!-- ✅ Semantic approach -->
<header>
  <nav>...</nav>
</header>
<main>
  <article>
    <h1>Blog Post</h1>
    <p>...</p>
  </article>
</main>
<footer>...</footer>
```

The second version communicates *what* each part of the page is, not just how it looks.

**Why semantics matter:**
1. **Accessibility** — Screen readers understand the page structure
2. **SEO** — Search engines rank content more intelligently
3. **Maintainability** — Other developers (and future you) understand the code instantly
4. **Browser features** — Reader mode, print styles, and more work better

---

### 7.2 Page-Level Structural Elements

#### `<header>`

The top section of a page or section. Typically contains:
- Site logo / brand name
- Main navigation
- Site tagline

```html
<header>
  <a href="/" class="logo">
    <img src="logo.svg" alt="Acme Corp Home">
  </a>
  <nav>
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about">About</a></li>
      <li><a href="/contact">Contact</a></li>
    </ul>
  </nav>
</header>
```

> `<header>` can appear multiple times on a page — once for the site header, and once inside an `<article>` or `<section>`.

---

#### `<nav>`

Marks a **block of navigation links** — the main menu, breadcrumbs, or a sidebar menu.

```html
<!-- Main navigation -->
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/products">Products</a></li>
    <li><a href="/blog">Blog</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>

<!-- Breadcrumb navigation -->
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/products">Products</a></li>
    <li>Laptops</li>
  </ol>
</nav>
```

---

#### `<main>`

Contains the **primary, unique content** of the page. There should be **only one `<main>`** per page. It should not contain content that is repeated across pages (like headers, footers, or sidebars).

```html
<main>
  <h1>About Our Company</h1>
  <p>Founded in 2010, Acme Corp has been...</p>
</main>
```

---

#### `<aside>`

Content that is **related but secondary** to the main content — a sidebar, callout box, related articles, or advertisement.

```html
<main>
  <article>
    <h1>How to Learn HTML</h1>
    <p>Start with the basics...</p>
  </article>

  <aside>
    <h2>Related Articles</h2>
    <ul>
      <li><a href="#">CSS for Beginners</a></li>
      <li><a href="#">JavaScript Basics</a></li>
    </ul>
  </aside>
</main>
```

---

#### `<footer>`

The bottom of a page or section. Typically contains:
- Copyright notice
- Secondary navigation
- Contact info
- Social media links

```html
<footer>
  <p>&copy; 2024 Acme Corp. All rights reserved.</p>
  <nav aria-label="Footer navigation">
    <ul>
      <li><a href="/privacy">Privacy Policy</a></li>
      <li><a href="/terms">Terms of Service</a></li>
    </ul>
  </nav>
</footer>
```

---

### 7.3 Content-Level Structural Elements

#### `<article>`

A **self-contained, independently distributable** piece of content. If you could paste this content somewhere else (another site, an RSS feed) and it would still make sense on its own, it's an `<article>`.

Use for:
- Blog posts
- News articles
- Forum posts
- User comments
- Product cards

```html
<article>
  <header>
    <h2><a href="/post/1">Getting Started with HTML</a></h2>
    <time datetime="2024-09-15">September 15, 2024</time>
    <p>By <a href="/author/jane">Jane Smith</a></p>
  </header>

  <p>HTML is the foundation of every website...</p>
  <p>In this article, we'll cover the basics...</p>

  <footer>
    <p>Tags: <a href="/tags/html">HTML</a>, <a href="/tags/web">Web</a></p>
  </footer>
</article>
```

---

#### `<section>`

A **thematic grouping** of content, typically with a heading. Use `<section>` when the content is part of a larger whole and doesn't stand alone.

```html
<main>
  <section id="about">
    <h2>About Us</h2>
    <p>We are a team of passionate developers...</p>
  </section>

  <section id="services">
    <h2>Our Services</h2>
    <ul>
      <li>Web Design</li>
      <li>Frontend Development</li>
    </ul>
  </section>

  <section id="contact">
    <h2>Contact</h2>
    <form>...</form>
  </section>
</main>
```

> 💡 **`<article>` vs `<section>`:** An article is for self-contained content. A section is for grouping related content within a page. When in doubt: if it can stand alone, use `<article>`; if it's a chapter or part of a whole, use `<section>`.

---

#### `<time>`

Marks up a date or time in a machine-readable format:

```html
<p>Published on <time datetime="2024-09-15">September 15, 2024</time>.</p>
<p>Meeting at <time datetime="14:30">2:30 PM</time>.</p>
<p>Event on <time datetime="2024-12-25T09:00">Christmas morning at 9 AM</time>.</p>
```

The `datetime` attribute provides the machine-readable version; the content is the human-readable version.

---

#### `<address>`

Marks contact information for the nearest `<article>` or the whole document:

```html
<address>
  <p>Contact us at: <a href="mailto:info@acme.com">info@acme.com</a></p>
  <p>123 Main Street, Cityville, CA 90210</p>
</address>
```

---

### 7.4 Full Semantic Page Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tech Blog — HTML Basics</title>
</head>
<body>

  <header>
    <a href="/" class="logo">TechBlog</a>
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/articles">Articles</a></li>
        <li><a href="/about">About</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h1>A Beginner's Guide to HTML</h1>
        <p>By <a href="/authors/jane">Jane Smith</a> · 
           <time datetime="2024-09-15">September 15, 2024</time>
        </p>
      </header>

      <section>
        <h2>What is HTML?</h2>
        <p>HTML stands for HyperText Markup Language...</p>
      </section>

      <section>
        <h2>Core Elements</h2>
        <p>Every HTML document begins with a DOCTYPE declaration...</p>
      </section>

      <footer>
        <p>Filed under: <a href="/tags/html">HTML</a></p>
      </footer>
    </article>

    <aside>
      <section>
        <h2>About the Author</h2>
        <p>Jane is a senior frontend developer with 8 years of experience.</p>
      </section>
      <section>
        <h2>Popular Posts</h2>
        <ul>
          <li><a href="#">CSS Grid in 10 Minutes</a></li>
          <li><a href="#">JavaScript for Beginners</a></li>
        </ul>
      </section>
    </aside>
  </main>

  <footer>
    <address>
      Contact: <a href="mailto:hello@techblog.com">hello@techblog.com</a>
    </address>
    <p><small>&copy; 2024 TechBlog. All rights reserved.</small></p>
  </footer>

</body>
</html>
```

---

### 📝 Chapter 7 — Summary

| Element | Semantic Meaning |
|---|---|
| `<header>` | Top section of page or content block |
| `<nav>` | Navigation links |
| `<main>` | Primary page content (once per page) |
| `<article>` | Self-contained, distributable content |
| `<section>` | Thematic grouping of content |
| `<aside>` | Secondary, related content |
| `<footer>` | Bottom section with meta/contact info |
| `<time>` | A date or time value |
| `<address>` | Contact information |

---

### 🏋️ Exercise 7

Rebuild your `about-me.html` from Exercise 1 using **full semantic HTML**:
1. Add a `<header>` with your name as an `<h1>` and a `<nav>` with at least 3 links
2. Wrap the main content in `<main>`
3. Create at least 2 `<section>` elements (e.g., "About Me" and "My Skills")
4. Add an `<aside>` with "Favourite Resources" links
5. Add a semantic `<footer>` with your email in an `<address>` element

---

<a name="chapter-8"></a>
## Chapter 8 — Accessibility Basics

### 8.1 What Is Web Accessibility?

**Web accessibility** means designing and building websites so that everyone can use them — including people with:

- **Visual impairments** (blindness, low vision, colour blindness)
- **Hearing impairments**
- **Motor impairments** (using keyboard only, switch controls)
- **Cognitive impairments** (dyslexia, learning disabilities)

The standard for web accessibility is **WCAG** (Web Content Accessibility Guidelines). While full WCAG compliance requires CSS and JavaScript as well, HTML is the foundation.

> 💡 Good accessibility also benefits everyone: captions help in noisy environments, keyboard navigation helps power users, clear structure helps all readers.

---

### 8.2 Semantic HTML Is Accessible HTML

The single most impactful thing you can do for accessibility is **use semantic HTML correctly**. Screen readers (software that reads pages aloud to blind users) rely on semantic meaning.

- `<h1>`, `<h2>`, `<h3>`... let users jump between sections
- `<nav>` lets users skip to and from navigation
- `<button>` is announced as a button and can be activated with the keyboard
- `<a>` is announced as a link and behaves correctly with Tab navigation

```html
<!-- ❌ Not accessible — screen reader says "clickable div" -->
<div onclick="openMenu()">Menu</div>

<!-- ✅ Accessible — screen reader says "button, Menu" -->
<button onclick="openMenu()">Menu</button>
```

---

### 8.3 ARIA Attributes

**ARIA** (Accessible Rich Internet Applications) attributes add accessibility information when semantic HTML alone isn't enough.

#### `aria-label`

Provides an accessible name for elements that don't have visible text:

```html
<!-- A close button with only an "×" symbol -->
<button aria-label="Close dialog">×</button>

<!-- An icon-only link -->
<a href="https://twitter.com/..." aria-label="Follow us on Twitter">
  <img src="twitter-icon.svg" alt="">
</a>
```

#### `aria-labelledby`

Points to another element that serves as the label:

```html
<h2 id="cart-heading">Shopping Cart</h2>
<section aria-labelledby="cart-heading">
  <ul>...</ul>
</section>
```

#### `aria-describedby`

Points to an element that provides additional description:

```html
<label for="email">Email</label>
<input type="email" id="email" aria-describedby="email-hint">
<p id="email-hint">We'll send a confirmation to this address.</p>
```

#### `aria-hidden`

Hides decorative elements from screen readers:

```html
<span aria-hidden="true">🎉</span> Congratulations!
```

#### `role`

Overrides or adds semantic role to an element (use sparingly — prefer semantic HTML):

```html
<div role="alert">Your form was submitted successfully!</div>
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">...</div>
```

---

### 8.4 Skip Navigation Links

Long navigation menus can be frustrating for screen reader and keyboard users who must tab through every link to reach the main content. A **skip link** lets them jump straight to the main content:

```html
<a href="#main-content" class="skip-link">Skip to main content</a>

<header>
  <nav>
    <!-- Many navigation links... -->
  </nav>
</header>

<main id="main-content">
  <h1>Welcome</h1>
  ...
</main>
```

The skip link is typically visually hidden but appears on focus (styled with CSS). It's the **first element in the body**.

---

### 8.5 Keyboard Accessibility

All interactive elements — links, buttons, inputs — must be usable with the **keyboard alone** (Tab to navigate, Enter/Space to activate).

```html
<!-- ✅ Naturally keyboard accessible -->
<button>Submit</button>
<a href="/page">Go to page</a>
<input type="text">

<!-- ❌ Not keyboard accessible by default -->
<div onclick="submit()">Submit</div>
```

If you must use a non-semantic element interactively, add `tabindex="0"` and the appropriate role:

```html
<div role="button" tabindex="0" onclick="submit()" onkeypress="submit()">
  Submit
</div>
```

But the better solution is always to use `<button>`.

---

### 8.6 Images and Accessibility

We covered `alt` text in Chapter 4. Here's a summary of rules:

| Image Type | Alt Text Rule |
|---|---|
| Informative image | Describe what the image conveys |
| Decorative image | `alt=""` (empty — screen reader skips it) |
| Functional image (e.g., a logo link) | Describe the function ("Home page") |
| Image of text | Repeat the text in the alt attribute |
| Complex image (chart/graph) | Provide a longer description nearby |

```html
<!-- Informative -->
<img src="chart.png" alt="Bar chart showing a 40% increase in sales in Q3 2024">

<!-- Decorative -->
<img src="divider.svg" alt="">

<!-- Functional -->
<a href="/"><img src="logo.png" alt="Acme Corp — Home"></a>
```

---

### 8.7 Form Accessibility

Forms are one of the most common accessibility failure points. Follow these rules:

1. **Every input must have a `<label>`**
2. **Use `<fieldset>` and `<legend>`** to group related inputs
3. **Provide error messages** that are linked to the field with `aria-describedby`
4. **Don't rely only on colour** to convey errors (also use text and icons)
5. **Mark required fields** — with `required` and a visible indicator

```html
<div>
  <label for="email">
    Email Address <span aria-label="required">*</span>
  </label>
  <input 
    type="email" 
    id="email" 
    name="email" 
    required
    aria-describedby="email-error">
  <p id="email-error" role="alert" aria-live="polite">
    <!-- Error message injected here via JS -->
  </p>
</div>
```

---

### 8.8 Colour and Contrast (HTML Side)

While contrast is mostly a CSS concern, at the HTML level:

- **Don't use colour alone** to convey meaning (e.g., red text for errors — also add an icon or text label)
- Make sure content is still understandable in black and white

```html
<!-- ❌ Colour-only indicator -->
<p style="color: red;">This field is required.</p>

<!-- ✅ Text + colour indicator -->
<p>
  <span aria-hidden="true">⚠️</span>
  <strong>Error:</strong> This field is required.
</p>
```

---

### 8.9 The `lang` Attribute Revisited

If a section of your page is in a different language, mark it:

```html
<p>The French word for web is 
  <span lang="fr">toile</span>.
</p>
```

This helps screen readers switch to the correct voice/accent for that section.

---

### 📝 Chapter 8 — Summary

| Practice | Why It Matters |
|---|---|
| Use semantic HTML | Screen readers understand structure |
| Write good alt text | Images are accessible to blind users |
| Label every form field | Screen readers announce field purpose |
| Ensure keyboard navigation | Users without a mouse can operate the site |
| Use skip links | Keyboard users bypass repetitive navigation |
| Use ARIA sparingly | Adds accessibility where HTML is insufficient |

---

### 🏋️ Exercise 8

Audit the form you built in Exercise 6:
1. Add a **skip link** at the top of the page
2. Ensure every input has a `<label>` with a matching `for`/`id` pair
3. Add `aria-describedby` to at least two inputs pointing to helper text
4. Add an `aria-label` to the submit button to make it more descriptive
5. Make sure `required` fields are visually marked with an asterisk `*`

---

<a name="chapter-9"></a>
## Chapter 9 — Best Practices and Common Mistakes

### 9.1 The Golden Rules of HTML

Following a set of core principles will keep your HTML clean, maintainable, and professional.

---

#### Rule 1: Separate Structure from Presentation

HTML is for **structure and meaning**. CSS is for **appearance**.

```html
<!-- ❌ Mixing structure with appearance -->
<p><font size="5" color="red">Warning!</font></p>

<!-- ✅ Pure structure -->
<p class="warning">Warning!</p>
<!-- Then style .warning in CSS -->
```

Never use deprecated HTML attributes like `font`, `bgcolor`, `align`, `border` (on non-table elements), or `center`. These are presentation concerns that belong in CSS.

---

#### Rule 2: Use Lowercase for Tags and Attributes

While HTML is not case-sensitive, lowercase is the universal convention and standard:

```html
<!-- ❌ Inconsistent and non-standard -->
<P CLASS="intro">Hello</P>

<!-- ✅ Lowercase convention -->
<p class="intro">Hello</p>
```

---

#### Rule 3: Always Quote Attribute Values

```html
<!-- ❌ Unquoted (works sometimes, but fragile) -->
<img src=photo.jpg alt=A photo>

<!-- ✅ Always use double quotes -->
<img src="photo.jpg" alt="A photo">
```

---

#### Rule 4: Always Close Your Tags

```html
<!-- ❌ Unclosed tags cause unpredictable rendering -->
<p>First paragraph
<p>Second paragraph

<!-- ✅ Always close tags -->
<p>First paragraph</p>
<p>Second paragraph</p>
```

Self-closing tags (`<img>`, `<br>`, `<hr>`, `<input>`) are the exceptions.

---

#### Rule 5: Validate Your HTML

Use the **W3C HTML Validator**: [https://validator.w3.org](https://validator.w3.org)

Paste your HTML or provide a URL to check for errors. A valid document renders more consistently across browsers and is generally more accessible.

---

### 9.2 Common Mistakes to Avoid

#### Mistake 1: Skipping `alt` on Images

```html
<!-- ❌ -->
<img src="product.jpg">

<!-- ✅ -->
<img src="product.jpg" alt="Blue ceramic coffee mug on a wooden table">
```

This is both a usability failure and an HTML validation error.

---

#### Mistake 2: Using `<br>` for Spacing

```html
<!-- ❌ Using <br> to create visual space -->
<p>Section one</p>
<br><br><br>
<p>Section two</p>

<!-- ✅ Use CSS margin/padding for spacing -->
<p>Section one</p>
<p>Section two</p>
```

---

#### Mistake 3: Putting Block Elements Inside Inline Elements

```html
<!-- ❌ Invalid — block element inside inline element -->
<span>
  <p>This is invalid.</p>
</span>

<!-- ✅ Correct nesting -->
<div>
  <p>This is valid.</p>
</div>
```

**Block elements** (like `<p>`, `<div>`, `<h1>`, `<ul>`) start on a new line and take full width.  
**Inline elements** (like `<span>`, `<a>`, `<strong>`, `<em>`) flow within text.

Block elements **cannot** be placed inside inline elements.

---

#### Mistake 4: Using `<table>` for Page Layout

Tables are for data, not layout. Use CSS Flexbox or Grid (covered in Book 2).

---

#### Mistake 5: Missing the Viewport Meta Tag

```html
<!-- ❌ Missing viewport — page looks tiny on mobile -->
<head>
  <title>My Site</title>
</head>

<!-- ✅ Always include viewport meta -->
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Site</title>
</head>
```

---

#### Mistake 6: Overusing `<div>` and `<span>`

```html
<!-- ❌ Div soup — no semantic meaning -->
<div id="header">
  <div class="nav-container">
    <div class="nav-list">
      <div class="nav-item"><a href="/">Home</a></div>
    </div>
  </div>
</div>

<!-- ✅ Semantic and clean -->
<header>
  <nav>
    <ul>
      <li><a href="/">Home</a></li>
    </ul>
  </nav>
</header>
```

`<div>` and `<span>` are generic containers with no semantic meaning. Use them only when no semantic element fits.

---

#### Mistake 7: Empty Links and Buttons

```html
<!-- ❌ Accessibility failure — no descriptive text -->
<a href="/products"><img src="arrow.svg"></a>
<button><img src="icon.svg"></button>

<!-- ✅ Always provide accessible text -->
<a href="/products">
  <img src="arrow.svg" alt="Browse products">
</a>
<button aria-label="Search">
  <img src="icon.svg" alt="">
</button>
```

---

### 9.3 HTML Best Practices Checklist

Use this checklist when reviewing your HTML:

- [ ] `<!DOCTYPE html>` is the first line
- [ ] `<html>` has a `lang` attribute
- [ ] `<meta charset="UTF-8">` is in the `<head>`
- [ ] Viewport meta tag is present
- [ ] `<title>` is descriptive and present
- [ ] Only one `<h1>` per page
- [ ] Headings are in logical, sequential order
- [ ] All `<img>` have `alt` attributes
- [ ] All form inputs have `<label>` elements
- [ ] All tags are properly closed and nested
- [ ] Semantic elements are used (header, nav, main, footer, etc.)
- [ ] No inline styles or deprecated attributes
- [ ] Passes W3C HTML Validation

---

### 📝 Chapter 9 — Summary

The most impactful best practices are:
- Use semantic elements over `<div>` soup
- Always include `alt` on images
- Always include `<label>` on form fields
- Separate structure (HTML) from presentation (CSS)
- Validate with the W3C Validator
- Never use tables for layout

---

<a name="chapter-10"></a>
## Chapter 10 — Final Project & Global Recap

### 🏗️ Final Project — Personal Portfolio Page

Put everything you've learned together by building a complete, semantic, accessible personal portfolio page.

**Requirements:**

#### Structure
- [ ] Full document structure with `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>`
- [ ] Appropriate `<meta>` tags (charset, viewport, description)
- [ ] Meaningful `<title>`

#### Navigation & Sections
- [ ] `<header>` with your name/brand and a `<nav>` with anchor links to each section
- [ ] `<main>` containing:
  - A "Hero" `<section>` with your name (`<h1>`), role/tagline, and a call-to-action link
  - An "About" `<section>` with a `<p>` bio, an `<img>` (with good alt text), and maybe a `<figure>`
  - A "Skills" `<section>` with an unordered list of your skills
  - A "Projects" `<section>` with at least 3 `<article>` elements, each with a heading, description, and a link
  - A "Contact" `<section>` with a full form (name, email, message, submit)
- [ ] `<footer>` with copyright and social/email links

#### Accessibility
- [ ] Skip-to-main-content link
- [ ] All images have descriptive `alt` text
- [ ] All form fields have `<label>` elements
- [ ] External links have `target="_blank"` + `rel="noopener noreferrer"`

#### Code Quality
- [ ] Consistent indentation
- [ ] No deprecated HTML attributes
- [ ] Passes W3C validation

---

### ✅ Global Recap — What You Now Know

Congratulations on completing **Mini-Book 1: HTML Fundamentals**! Here is everything you've mastered:

---

#### 🏗️ Foundation

You understand that HTML is the **skeleton of the web** — a markup language that describes structure and meaning. You know how browsers request and render HTML files, and you understand the role of tags, elements, and attributes.

---

#### 📄 Document Structure

You can build a **complete, valid HTML5 document** from scratch — with the doctype declaration, the `<html>` root element with a language attribute, a well-populated `<head>` with charset, viewport, title, and metadata, and a properly structured `<body>`.

---

#### 📝 Text & Content

You can work with **all core text elements**: headings (with proper hierarchy), paragraphs, line breaks, and inline formatting like `<strong>`, `<em>`, `<code>`, and `<mark>`. You can build **unordered, ordered, and description lists** and nest them correctly.

---

#### 🔗 Media & Links

You can create **hyperlinks** of all types — external, internal, anchor, email, and phone. You can embed **images** with proper alt text, wrap them in `<figure>` / `<figcaption>`, embed **video** and **audio** with fallback formats, and embed external content with `<iframe>`.

---

#### 📊 Tables

You can build **structured, accessible data tables** using `<thead>`, `<tbody>`, `<tfoot>`, `<caption>`, `<th>` with `scope`, and the `colspan` / `rowspan` attributes. You know when to use (and not use) tables.

---

#### 📋 Forms

You can build **complete, accessible forms** with `<form>`, every type of `<input>`, `<textarea>`, `<select>`, `<button>`, `<fieldset>`, and `<legend>`. You understand HTML validation attributes (`required`, `minlength`, `pattern`) and the difference between `get` and `post`.

---

#### 🏛️ Semantic HTML

You can structure a full page using semantic elements: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`, `<time>`, and `<address>`. You understand the difference between `<article>` and `<section>`, and why semantics matter for SEO, accessibility, and maintainability.

---

#### ♿ Accessibility

You understand the fundamentals of web accessibility. You can add ARIA attributes (`aria-label`, `aria-describedby`, `aria-hidden`), implement skip links, write effective alt text, and build keyboard-accessible forms.

---

#### ✨ Best Practices

You know the golden rules: separate structure from presentation, validate your HTML, use semantic elements over `<div>` soup, and follow a quality checklist before shipping a page.

---

### 🔜 What's Next?

You've built the **skeleton** of the web. In **Mini-Book 2 — CSS in Depth**, you'll learn how to:

- Apply colours, fonts, and backgrounds
- Master the Box Model
- Build real-world layouts with **Flexbox** and **CSS Grid**
- Add smooth transitions and animations
- Make your designs responsive with relative units

Your HTML knowledge forms the foundation for everything that follows. The better your HTML, the easier your CSS — and your whole frontend journey — will be.

---

> _"HTML is the structure. CSS is the beauty. JavaScript is the soul. Master the structure first."_

---

## 📚 Quick Reference Card

### Structural Elements
| Element | Purpose |
|---|---|
| `<!DOCTYPE html>` | HTML5 declaration |
| `<html lang="en">` | Root element |
| `<head>` | Document metadata |
| `<body>` | Visible content |
| `<header>` | Top of page or section |
| `<nav>` | Navigation links |
| `<main>` | Primary content (one per page) |
| `<article>` | Self-contained content |
| `<section>` | Thematic content group |
| `<aside>` | Secondary content |
| `<footer>` | Bottom of page or section |

### Text Elements
| Element | Purpose |
|---|---|
| `<h1>`–`<h6>` | Headings (hierarchy) |
| `<p>` | Paragraph |
| `<strong>` | Important (bold) |
| `<em>` | Emphasized (italic) |
| `<br>` | Line break |
| `<hr>` | Thematic break |
| `<ul>` / `<ol>` / `<li>` | Lists |
| `<dl>` / `<dt>` / `<dd>` | Description list |

### Media & Links
| Element | Purpose |
|---|---|
| `<a href>` | Hyperlink |
| `<img src alt>` | Image |
| `<figure>` / `<figcaption>` | Media with caption |
| `<video>` | Video player |
| `<audio>` | Audio player |
| `<iframe>` | Embedded content |

### Forms
| Element | Purpose |
|---|---|
| `<form action method>` | Form container |
| `<input type>` | Input field |
| `<label for>` | Input label |
| `<textarea>` | Multi-line text |
| `<select>` / `<option>` | Dropdown |
| `<fieldset>` / `<legend>` | Input group |
| `<button type>` | Button |

---

*End of Mini-Book 1 — HTML Fundamentals*  
*Next: Mini-Book 2 — CSS in Depth* 🎨
