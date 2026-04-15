# 🏋️ HTML Fundamentals — Exercise Book
### Companion to Mini-Book 1 · Web Development Crash Course Series

> **How to use this book:** Each exercise has a goal, hints to guide you, and a full solution with explanations. Try solving each exercise yourself first before looking at the solution. The "why" matters as much as the "what."

---

## Chapter 1 — What Is HTML? Tags, Elements & Attributes

---

### Exercise 1.1 — Your First Web Page

**Goal:** Write an HTML page from scratch using your very first elements.

**What you'll build:** A simple "About Me" card with a heading, a short paragraph, and one fun fact.

**Hints:**
- A paragraph uses `<p>...</p>`
- A heading uses `<h1>...</h1>`
- Every opening tag needs a matching closing tag
- Save your file as `about-me.html` and open it in your browser

**Steps:**
1. Open a text editor (VS Code recommended)
2. Type the three elements: `<h1>`, `<p>`, and another `<p>`
3. Put your name in the `<h1>`
4. Write 1–2 sentences about yourself in the first `<p>`
5. Write one fun fact in the second `<p>`
6. Save and open in browser

---

**✅ Solution:**

```html
<h1>Sara Benali</h1>
<p>I'm a student from Constantine who loves building things on the web.</p>
<p>Fun fact: I can solve a Rubik's cube in under 2 minutes.</p>
```

**Why it works like this:**

- `<h1>` is the top-level heading — it tells both the browser and screen readers "this is the most important title on this page." Browsers render it large and bold by default.
- `<p>` wraps a block of text as a paragraph. The browser automatically adds space above and below it, separating it from other paragraphs.
- Every opening tag (`<h1>`, `<p>`) has a closing tag (`</h1>`, `</p>`). The `/` in the closing tag is how the browser knows where the element ends. Without it, everything after the opening tag would be swallowed inside that element.

> 💡 **Intuition:** Think of tags like parentheses in math — you always need to close what you open, in the right order.

---

### Exercise 1.2 — Spot the Attributes

**Goal:** Understand how attributes work by reading and modifying an existing snippet.

**What you'll do:** You are given this snippet. Answer the questions below, then modify it.

```html
<a href="https://www.wikipedia.org" target="_blank">Learn more on Wikipedia</a>
<img src="cat.jpg" alt="A fluffy orange cat sitting on a windowsill" width="300">
```

**Questions to answer (in a comment in your file):**
1. What is the attribute name that tells the link where to go?
2. What does `target="_blank"` do?
3. What does the `alt` attribute do on an image?
4. What is the `width` attribute's value?

**Then modify:**
- Change the link to point to `https://www.mozilla.org`
- Change the link text to "Visit Mozilla"
- Change `width` to `500`

---

**✅ Solution:**

```html
<!-- Answers:
  1. href — it holds the URL (the destination)
  2. target="_blank" opens the link in a new browser tab
  3. alt provides alternative text — shown if image fails to load, and read by screen readers
  4. width="300" — the value is 300 (pixels)
-->

<a href="https://www.mozilla.org" target="_blank">Visit Mozilla</a>
<img src="cat.jpg" alt="A fluffy orange cat sitting on a windowsill" width="500">
```

**Why attributes work this way:**

- Attributes live *inside* the opening tag and give the element extra information. Without `href`, an anchor tag `<a>` would have nowhere to go. Without `src`, an image wouldn't know what image to load.
- The pattern is always: `attribute="value"`. The quotes are required.
- `target="_blank"` is a special value that tells the browser to open a new tab. It's common for links to *external* sites so users don't lose their place on your page.
- `alt` text is critical: if the image file is missing, broken, or the user is blind and using a screen reader, this text is all they get. Make it meaningful.

---

### Exercise 1.3 — Self-Closing vs. Paired Tags

**Goal:** Learn to distinguish self-closing elements from elements that need a closing tag.

**Task:** Sort the following elements into two groups — those that need a closing tag and those that don't. Then write one example of each.

Elements to sort: `<p>`, `<img>`, `<br>`, `<a>`, `<h2>`, `<hr>`, `<strong>`, `<input>`

---

**✅ Solution:**

**Need a closing tag (paired):**
- `<p>...</p>` — wraps content (text)
- `<a>...</a>` — wraps link text or an image
- `<h2>...</h2>` — wraps heading text
- `<strong>...</strong>` — wraps inline text to make it bold/important

**Self-closing (void elements):**
- `<img>` — has no content; it *is* the content
- `<br>` — inserts a line break; nothing goes inside it
- `<hr>` — draws a horizontal line; nothing goes inside it
- `<input>` — is itself a control; content goes in the `value` attribute, not between tags

**Example of each:**

```html
<!-- Paired -->
<p>This is a paragraph with <strong>bold text</strong> inside it.</p>
<a href="/page">Click here</a>

<!-- Self-closing -->
<img src="photo.jpg" alt="Mountain landscape">
<br>
<hr>
<input type="text" placeholder="Type here">
```

**Why the difference exists:**

Self-closing elements are called *void elements*. They have *no content* — they either embed something external (an image, a file) or they insert something invisible (a break, a rule). There's nothing to put between their tags, so they don't have closing tags. Paired elements *wrap* content and that's precisely why they need two tags — to mark where the content starts and ends.

---

## Chapter 2 — Document Structure

---

### Exercise 2.1 — Build a Valid HTML5 Shell

**Goal:** Write the complete, correct structure of an HTML5 document — the "frame" every page must have.

**What you'll build:** A properly structured HTML file for a fictional coffee shop called "Brew & Co."

**Hints:**
- The very first line must be `<!DOCTYPE html>`
- The `<html>` tag needs a `lang` attribute
- `<head>` holds invisible metadata; `<body>` holds visible content
- `<meta charset="UTF-8">` must be the first tag inside `<head>`
- The viewport meta tag makes the page mobile-friendly
- `<title>` becomes the browser tab name

**Steps:**
1. Start with `<!DOCTYPE html>`
2. Add `<html lang="en">` and close it at the bottom
3. Inside `<html>`, add `<head>` with charset, viewport, and title
4. After `</head>`, add `<body>` with a heading and a paragraph
5. Close `</body>` and `</html>`

---

**✅ Solution:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Brew & Co — a cozy coffee shop in the city centre.">
    <title>Brew & Co — Coffee Shop</title>
  </head>
  <body>
    <h1>Welcome to Brew & Co</h1>
    <p>Your favourite neighbourhood coffee shop since 2015.</p>
  </body>
</html>
```

**Why each line is there:**

- `<!DOCTYPE html>` — This is not a tag; it's a declaration. It tells the browser: "render this page using the modern HTML5 rules." Without it, the browser might switch to "quirks mode" — a legacy compatibility mode that can make your page look broken in unexpected ways.
- `<html lang="en">` — Everything in your document is a child of this element. The `lang="en"` attribute helps screen readers pick the right accent/voice, and helps translation tools identify the language.
- `<meta charset="UTF-8">` — Defines how text is encoded. UTF-8 supports virtually every character in the world — Arabic, Chinese, French accents, emojis. Without it, special characters may appear as garbled symbols (like `Ã©` instead of `é`).
- `<meta name="viewport" ...>` — Without this, mobile browsers zoom the page out to fit a desktop-sized view, making text tiny. This line tells mobile browsers: "make this page the same width as the device screen."
- `<title>` — This is the text that appears in the browser tab and in search engine results. Make it descriptive — it's your first impression.
- `<body>` — Everything the user actually *sees* lives here.

---

### Exercise 2.2 — Fix the Broken Structure

**Goal:** Identify and fix errors in a malformed HTML document.

**Broken code (find at least 5 mistakes):**

```html
<html>
  <body>
    <meta charset="UTF-8">
    <title>Broken Page</title>
    <h1>Hello World
    <p>This is a paragraph.</p>
  </body>
  <head>
  </head>
</html>
```

---

**✅ Solution — Fixed version:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fixed Page</title>
  </head>
  <body>
    <h1>Hello World</h1>
    <p>This is a paragraph.</p>
  </body>
</html>
```

**The 5 mistakes and why they matter:**

1. **Missing `<!DOCTYPE html>`** — Without this, the browser uses quirks mode and the page may render inconsistently.
2. **Missing `lang` attribute on `<html>`** — `<html>` should always declare a language for accessibility.
3. **`<head>` and `<body>` are swapped** — `<head>` must come before `<body>`. Metadata (charset, title) must be processed *before* the browser starts rendering the body content.
4. **`<meta>` and `<title>` are inside `<body>`** — These are metadata elements that belong in `<head>`, not the visible content area.
5. **`<h1>` is not closed** — `<h1>Hello World` is missing its `</h1>`. Browsers try to auto-correct this, but it can cause unpredictable nesting issues.

---

### Exercise 2.3 — Add Comments Like a Pro

**Goal:** Practice using HTML comments to document your code.

**Task:** Take this code and add comments that explain: (a) what each section does, (b) a TODO for something missing, and (c) temporarily hide the second paragraph.

```html
<head>
  <meta charset="UTF-8">
  <title>My Portfolio</title>
</head>
<body>
  <h1>Jane Smith</h1>
  <p>Frontend Developer based in London.</p>
  <p>I love building clean, accessible web experiences.</p>
</body>
```

---

**✅ Solution:**

```html
<head>
  <!-- Document metadata — not visible on page, but used by browser and search engines -->
  <meta charset="UTF-8">
  <!-- TODO: Add viewport meta tag for mobile responsiveness -->
  <title>My Portfolio</title>
</head>
<body>
  <!-- Page heading — displays the author's name prominently -->
  <h1>Jane Smith</h1>

  <!-- Short bio paragraph -->
  <p>Frontend Developer based in London.</p>

  <!-- Temporarily hidden — will re-enable after adding a link to portfolio -->
  <!-- <p>I love building clean, accessible web experiences.</p> -->
</body>
```

**Why comments matter:**

Comments are invisible to users but invaluable to developers. They serve three practical purposes:
- **Documentation:** Future you (or a teammate) can understand what a section is for without reading all the code.
- **TODOs:** Leave yourself reminders about things still to implement.
- **Temporary disabling:** You can "comment out" code to test without deleting it — easy to restore later.

> ⚠️ Never put sensitive information (passwords, API keys) in HTML comments. They are visible in the browser's "View Source."

---

## Chapter 3 — Text Elements: Headings, Paragraphs & Lists

---

### Exercise 3.1 — Heading Hierarchy

**Goal:** Use headings the right way — as structure, not just for visual size.

**Task:** A blog post has the content below. Assign the correct heading level (`h1` through `h4`) to each title. There is only one correct answer per level.

```
Web Development in 2024         ← Main page title
  Frontend Technologies         ← First major section
    HTML & CSS                  ← Subsection of Frontend
    JavaScript Frameworks       ← Subsection of Frontend
  Backend Technologies          ← Second major section
    Node.js                     ← Subsection of Backend
```

---

**✅ Solution:**

```html
<h1>Web Development in 2024</h1>

  <h2>Frontend Technologies</h2>
    <h3>HTML & CSS</h3>
    <h3>JavaScript Frameworks</h3>

  <h2>Backend Technologies</h2>
    <h3>Node.js</h3>
```

**Why this hierarchy is correct:**

- There is exactly **one `<h1>`** because it represents the single main topic of the entire page — like the title of a book.
- `<h2>` marks the main chapters/sections — "Frontend" and "Backend" are both top-level siblings.
- `<h3>` marks sub-topics that belong under the `<h2>` above them.
- We didn't skip any levels (e.g., going from `h1` directly to `h3`). Screen readers and SEO tools rely on this unbroken hierarchy to understand the page structure.

> 💡 **Intuition:** Think of headings like an outline in a Word document. You wouldn't jump from level 1 to level 4 without reason.

**What NOT to do:**

```html
<!-- ❌ Wrong — using h3 just because it "looks the right size" -->
<h3>Web Development in 2024</h3>
<h1>Frontend Technologies</h1>
```

---

### Exercise 3.2 — Recipe Page with Text Elements

**Goal:** Use paragraphs, inline formatting, and all three list types together.

**What you'll build:** A recipe page for "Classic French Omelette" using proper HTML text elements.

**Requirements:**
- An `<h1>` for the recipe name
- A `<p>` description using `<em>` for the adjective "silky" and `<strong>` for "do not overcook"
- An unordered list of ingredients (5+ items)
- An ordered list of steps (4+ steps)
- One `<abbr>` element explaining "tbsp" as "tablespoon"

---

**✅ Solution:**

```html
<h1>Classic French Omelette</h1>

<p>
  A <em>silky</em>, perfectly folded omelette. The golden rule:
  <strong>do not overcook</strong> — it should still be slightly runny inside.
</p>

<h2>Ingredients</h2>
<ul>
  <li>3 large eggs</li>
  <li>1 <abbr title="tablespoon">tbsp</abbr> unsalted butter</li>
  <li>Salt and pepper to taste</li>
  <li>Fresh chives, chopped</li>
  <li>30g grated Gruyère cheese (optional)</li>
</ul>

<h2>Steps</h2>
<ol>
  <li>Crack the eggs into a bowl and whisk vigorously for 30 seconds.</li>
  <li>Heat the butter in a non-stick pan over medium-high heat until it foams.</li>
  <li>Pour in the eggs and stir constantly with a spatula for about 30 seconds.</li>
  <li>Tilt the pan and fold the omelette onto a plate. Serve immediately.</li>
</ol>
```

**Why each element was chosen:**

- `<em>` on "silky" — this is editorial emphasis, like you'd say it with a particular tone. It renders as italic and has *semantic* meaning (emphasis), not just visual.
- `<strong>` on "do not overcook" — this is genuinely important information. It renders as bold and signals *importance*, not just visual styling.
- `<ul>` for ingredients — the order of ingredients doesn't matter; you can combine them in any order you like. Unordered list is correct here.
- `<ol>` for steps — the order is critical. You can't fold the omelette before you pour the eggs. Ordered list communicates this dependency.
- `<abbr>` with `title="tablespoon"` — hovering over "tbsp" shows the full word. This helps readers who don't know the abbreviation, and assistive technologies can read the full term.

---

### Exercise 3.3 — Nested List & Description List

**Goal:** Build a nested list and a description list (glossary).

**Part A — Nested list:** Create a web technologies overview list with 2 top-level categories, each containing 3 sub-items.

**Part B — Description list:** Create a mini HTML glossary with 4 terms: Tag, Element, Attribute, Void Element.

---

**✅ Solution:**

**Part A:**

```html
<h2>Web Technologies</h2>
<ul>
  <li>Frontend
    <ul>
      <li>HTML — structure</li>
      <li>CSS — styling</li>
      <li>JavaScript — interactivity</li>
    </ul>
  </li>
  <li>Backend
    <ul>
      <li>Node.js — JavaScript on the server</li>
      <li>Python — data-heavy applications</li>
      <li>PHP — traditional web server scripting</li>
    </ul>
  </li>
</ul>
```

**Part B:**

```html
<h2>HTML Glossary</h2>
<dl>
  <dt>Tag</dt>
  <dd>A piece of markup enclosed in angle brackets, e.g. <code>&lt;p&gt;</code>. Tags mark the start or end of an element.</dd>

  <dt>Element</dt>
  <dd>The complete unit: an opening tag, its content, and a closing tag together, e.g. <code>&lt;p&gt;Hello&lt;/p&gt;</code>.</dd>

  <dt>Attribute</dt>
  <dd>Extra information added inside an opening tag, written as name="value", e.g. <code>href="https://example.com"</code>.</dd>

  <dt>Void Element</dt>
  <dd>An element that has no content and no closing tag, e.g. <code>&lt;img&gt;</code>, <code>&lt;br&gt;</code>, <code>&lt;hr&gt;</code>.</dd>
</dl>
```

**Why these structures:**

- **Nested list:** The inner `<ul>` lives *inside* an `<li>` of the outer `<ul>`. This is the nesting rule — a sub-list is a child of a list item, not a child of the outer `<ul>` directly.
- **`<dl>` (description list):** Perfect for any term→definition pairing — glossaries, FAQs, product specs. `<dt>` is the term, `<dd>` is the definition. One `<dt>` can have multiple `<dd>` children if a term has several meanings.
- `<code>` is used inline to show HTML code literally, because it signals "this is a code snippet" to both browsers (monospace font) and screen readers.

---

## Chapter 4 — Links, Images & Media

---

### Exercise 4.1 — Five Types of Links

**Goal:** Write all five common link types in one HTML snippet.

**Task:** Create a navigation-style section with:
1. An external link to `https://www.bbc.com` (opens in a new tab safely)
2. An internal link to a page called `portfolio.html`
3. An anchor link to a section with id `"contact"` on the same page
4. An email link to `hello@mysite.com`
5. A phone link to `+213 555 00 00`

---

**✅ Solution:**

```html
<nav>
  <!-- 1. External link — opens safely in a new tab -->
  <a href="https://www.bbc.com" target="_blank" rel="noopener noreferrer">BBC News</a>

  <!-- 2. Internal link — goes to another page on the same site -->
  <a href="portfolio.html">My Portfolio</a>

  <!-- 3. Anchor link — jumps to a section on the same page -->
  <a href="#contact">Jump to Contact</a>

  <!-- 4. Email link — opens the user's email client -->
  <a href="mailto:hello@mysite.com">Email Me</a>

  <!-- 5. Phone link — on mobile, this opens the dialer -->
  <a href="tel:+213555000">Call Me</a>
</nav>

<!-- The target section for the anchor link -->
<section id="contact">
  <h2>Contact</h2>
  <p>Reach out anytime!</p>
</section>
```

**Why each link type works this way:**

- **External + `target="_blank"`:** The `rel="noopener noreferrer"` is a security measure. Without it, the newly opened page could access your page through JavaScript (`window.opener`) and potentially redirect it. Always pair `target="_blank"` with this `rel` value.
- **Internal link:** Just the filename (or path) — no `https://` needed. The browser finds it relative to the current page's location.
- **Anchor link (`#contact`):** The `#` symbol means "look for an element with this `id` on the current page." The matching element must have `id="contact"`. This is how "Back to top" buttons and table-of-contents links work.
- **`mailto:`:** The browser hands this off to the operating system, which opens the default email app with the address pre-filled.
- **`tel:`:** On a smartphone, tapping this triggers the phone's dialer. On desktop, it may open Skype or FaceTime. Very useful on mobile sites.

---

### Exercise 4.2 — Image Gallery with Figures

**Goal:** Use `<figure>` and `<figcaption>` to create a proper captioned image gallery.

**Task:** Create a section called "My Travel Gallery" with 3 images. Each image should:
- Use a placeholder URL: `https://picsum.photos/seed/WORD/400/300` (replace WORD with any word)
- Have a descriptive `alt` attribute
- Be wrapped in `<figure>` with a `<figcaption>`
- Use `loading="lazy"` for performance

---

**✅ Solution:**

```html
<section>
  <h1>My Travel Gallery</h1>

  <figure>
    <img 
      src="https://picsum.photos/seed/paris/400/300" 
      alt="Eiffel Tower seen from the Champ de Mars park at dusk"
      width="400" 
      height="300"
      loading="lazy">
    <figcaption>Paris, France — Summer 2023</figcaption>
  </figure>

  <figure>
    <img 
      src="https://picsum.photos/seed/sahara/400/300" 
      alt="Golden sand dunes stretching to the horizon in the Sahara desert"
      width="400" 
      height="300"
      loading="lazy">
    <figcaption>Sahara Desert, Algeria — A breathtaking sunrise</figcaption>
  </figure>

  <figure>
    <img 
      src="https://picsum.photos/seed/ocean/400/300" 
      alt="Clear turquoise water with coral reef visible beneath the surface"
      width="400" 
      height="300"
      loading="lazy">
    <figcaption>Mediterranean Sea — Crystal-clear waters off the coast</figcaption>
  </figure>
</section>
```

**Why these choices:**

- `<figure>` is a semantic container for self-contained media — an image, a diagram, a code block. It's not just for images; it means "this is a unit of content with a caption."
- `<figcaption>` provides the visible caption. It's linked to the `<figure>` semantically, so screen readers know the caption belongs to that image.
- `alt` text describes *what the image shows* — not "image of" (redundant) and not empty (unless decorative). Good alt text is what a sighted person would say if describing the photo to someone on the phone.
- `loading="lazy"` means the browser won't download the image until the user scrolls near it. This speeds up initial page load, especially useful with multiple images.
- `width` and `height` attributes reserve space for the image before it loads, preventing the page from "jumping" as images load — a phenomenon called Cumulative Layout Shift (CLS).

---

### Exercise 4.3 — Embed a Video with Fallback

**Goal:** Use `<video>` correctly with controls, a poster, and fallback text.

**Task:** Create a video player for a hypothetical tutorial video. Include:
- Two source formats (mp4 and webm) for browser compatibility
- The `controls` attribute
- A `poster` image shown before the video plays
- The `muted` attribute (so autoplay is possible if needed)
- A fallback message for browsers that don't support video

---

**✅ Solution:**

```html
<section>
  <h2>HTML Tutorial — Episode 1</h2>

  <video 
    width="640" 
    height="360" 
    controls 
    muted
    poster="thumbnail.jpg">
    
    <source src="tutorial-ep1.mp4" type="video/mp4">
    <source src="tutorial-ep1.webm" type="video/webm">
    
    <!-- Shown only if the browser can't play video at all -->
    <p>
      Your browser doesn't support HTML video. 
      <a href="tutorial-ep1.mp4">Download the video instead</a>.
    </p>
  </video>
</section>
```

**Why multiple sources and why in this order:**

- Different browsers support different video formats. Chrome, Firefox, and Safari all support mp4; webm is an open-source alternative with slightly better compression. By providing both, the browser picks the first one it can play.
- The browser reads `<source>` elements *in order* and stops at the first one it supports. So put your preferred format first (mp4 is the most universally supported).
- `controls` adds the built-in browser play/pause/volume UI. Without it, there are no visible controls — the video can only be controlled via JavaScript.
- `poster` is shown as a "thumbnail" before the user presses play. It makes the video player look professional rather than showing a blank black rectangle.
- The fallback paragraph is only shown if the browser doesn't support `<video>` at all (very rare today, but good practice). It offers a download link as an alternative.

---

## Chapter 5 — Tables

---

### Exercise 5.1 — Build a Basic Data Table

**Goal:** Turn raw data into a proper HTML table with headers.

**Raw data:**

| Language | Creator | Year | Paradigm |
|---|---|---|---|
| Python | Guido van Rossum | 1991 | Multi-paradigm |
| JavaScript | Brendan Eich | 1995 | Multi-paradigm |
| Rust | Graydon Hoare | 2010 | Systems |

**Task:** Create this table with `<thead>` and `<tbody>`, `<th scope="col">` for column headers, and a `<caption>`.

---

**✅ Solution:**

```html
<table>
  <caption>Popular Programming Languages</caption>

  <thead>
    <tr>
      <th scope="col">Language</th>
      <th scope="col">Creator</th>
      <th scope="col">Year</th>
      <th scope="col">Paradigm</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Python</td>
      <td>Guido van Rossum</td>
      <td>1991</td>
      <td>Multi-paradigm</td>
    </tr>
    <tr>
      <td>JavaScript</td>
      <td>Brendan Eich</td>
      <td>1995</td>
      <td>Multi-paradigm</td>
    </tr>
    <tr>
      <td>Rust</td>
      <td>Graydon Hoare</td>
      <td>2010</td>
      <td>Systems</td>
    </tr>
  </tbody>
</table>
```

**Why each part is needed:**

- `<caption>` is the table's title. It must be the *first* child of `<table>`. Screen readers announce it before reading the table, so users know what data they're about to hear.
- `<thead>` groups the header row(s). Visually it often looks the same, but browsers can use it to repeat column headers when printing a table that spans multiple pages.
- `<tbody>` groups the data rows. Even if it doesn't look different, it signals intent: "these are the data rows, not headers or totals."
- `<th scope="col">` — `<th>` makes a cell a *header cell* (bold, centered by default). `scope="col"` tells screen readers "this header describes everything in this column below it." This is crucial for accessibility: without `scope`, a blind user doesn't know which column they're in.

---

### Exercise 5.2 — colspan and rowspan

**Goal:** Understand how to merge cells across rows and columns.

**Task:** Build a weekly class schedule where Monday has a double period of Math (spanning 2 columns), and the teacher "Mr. Ali" handles both Math slots in a single rowspan cell.

**Desired layout:**

```
| Time     | Monday            | Tuesday |
|----------|-------------------|---------|
| 9-10am   | Math (Mr. Ali)    | English |
| 10-11am  | (continued ↑)     | Science |
```

The "Math (Mr. Ali)" cell spans both rows for Monday. The "9-10am" time cell stays normal.

---

**✅ Solution:**

```html
<table>
  <caption>Weekly Class Schedule</caption>

  <thead>
    <tr>
      <th scope="col">Time</th>
      <th scope="col">Monday</th>
      <th scope="col">Tuesday</th>
    </tr>
  </thead>

  <tbody>
    <!-- First row: Math uses rowspan="2" to cover this row AND the next -->
    <tr>
      <th scope="row">9:00 – 10:00</th>
      <td rowspan="2">Math — Mr. Ali</td>
      <td>English</td>
    </tr>

    <!-- Second row: Math cell is gone because the rowspan above covers it -->
    <tr>
      <th scope="row">10:00 – 11:00</th>
      <!-- No Math cell here — it's covered by the rowspan above -->
      <td>Science</td>
    </tr>
  </tbody>
</table>
```

**How `rowspan` and `colspan` work — the key intuition:**

- `rowspan="2"` means: "this cell should stretch downward to cover 2 rows." Because the cell already "occupies" the slot in the next row, you must **not** add a cell for that slot in the next `<tr>`. If you do, the table breaks — you'd have too many cells.
- Think of it like merging cells in a spreadsheet (Excel/Google Sheets). When you merge A1 and A2 vertically, A2 disappears — you can't put anything else there.
- `colspan` works the same way but horizontally: `colspan="3"` makes a cell stretch across 3 columns, and you remove 2 cells from that row to compensate.
- `scope="row"` on the time cells tells screen readers: "this header describes all cells to my right in this row."

---

### Exercise 5.3 — Complete Pricing Table

**Goal:** Build a realistic pricing table with `<thead>`, `<tbody>`, `<tfoot>`, `colspan`, and `<caption>`.

**Task:** Create a 3-plan pricing table (Free, Pro, Enterprise) with features as rows and plans as columns. Add a footer row with the price total using colspan.

---

**✅ Solution:**

```html
<table>
  <caption>Pricing Plans — Comparison</caption>

  <thead>
    <tr>
      <th scope="col">Feature</th>
      <th scope="col">Free</th>
      <th scope="col">Pro</th>
      <th scope="col">Enterprise</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">Projects</th>
      <td>3</td>
      <td>Unlimited</td>
      <td>Unlimited</td>
    </tr>
    <tr>
      <th scope="row">Storage</th>
      <td>500 MB</td>
      <td>50 GB</td>
      <td>1 TB</td>
    </tr>
    <tr>
      <th scope="row">Collaborators</th>
      <td>1</td>
      <td>10</td>
      <td>Unlimited</td>
    </tr>
    <tr>
      <th scope="row">Priority Support</th>
      <td>No</td>
      <td>Yes</td>
      <td>Yes (24/7)</td>
    </tr>
    <tr>
      <th scope="row">Custom Domain</th>
      <td>No</td>
      <td>Yes</td>
      <td>Yes</td>
    </tr>
  </tbody>

  <tfoot>
    <tr>
      <th scope="row">Monthly Price</th>
      <td>$0 / month</td>
      <td>$12 / month</td>
      <td>$49 / month</td>
    </tr>
  </tfoot>
</table>
```

**Why `<tfoot>` exists:**

- `<tfoot>` marks the *summary* or *totals* row at the bottom. Even though it appears last visually, browsers know it's a footer section — useful when printing (the footer can repeat at the bottom of each printed page, just like `<thead>` can repeat at the top).
- Row headers (`<th scope="row">`) in the first column help screen readers announce what each row represents when they read each cell.

---

## Chapter 6 — Forms and Inputs

---

### Exercise 6.1 — Accessible Login Form

**Goal:** Build a simple login form with proper labels, validation, and accessibility.

**Requirements:**
- Email input with label (linked by `for`/`id`)
- Password input with label
- "Remember me" checkbox
- A submit button using `<button>` (not `<input type="submit">`)
- `required` on both email and password
- `autocomplete` attributes for better UX

---

**✅ Solution:**

```html
<form action="/login" method="post">
  <h2>Log In to Your Account</h2>

  <div>
    <label for="email">Email Address</label>
    <input 
      type="email" 
      id="email" 
      name="email" 
      placeholder="you@example.com"
      required
      autocomplete="email">
  </div>

  <div>
    <label for="password">Password</label>
    <input 
      type="password" 
      id="password" 
      name="password" 
      placeholder="••••••••"
      required
      minlength="8"
      autocomplete="current-password">
  </div>

  <div>
    <input type="checkbox" id="remember" name="remember" value="yes">
    <label for="remember">Remember me for 30 days</label>
  </div>

  <button type="submit">Log In</button>
</form>
```

**Why these choices matter:**

- **`for` and `id` pairing:** The `for` attribute on `<label>` must exactly match the `id` of its input. This creates a programmatic link: clicking the label focuses the input (great UX), and screen readers announce "Email Address, required, edit text" — giving the user full context before they start typing.
- **`type="email"`** — The browser validates that the input looks like an email (has an `@` and a domain). On mobile, it also shows a keyboard with the `@` key prominent.
- **`type="password"`** — Hides the characters as dots. The browser will also offer to save the password if `autocomplete="current-password"` is set.
- **`minlength="8"`** — Prevents the form from submitting if the password is fewer than 8 characters. This is client-side validation; always also validate on the server.
- **`<button type="submit">`** vs `<input type="submit">` — `<button>` is more flexible: you can put icons or styled text inside it. It's the modern preferred approach. Without `type="submit"`, a button inside a form defaults to submit behaviour anyway, but being explicit is good practice.

---

### Exercise 6.2 — Registration Form with Fieldsets

**Goal:** Group form fields semantically using `<fieldset>` and `<legend>`.

**Task:** Build a registration form with two grouped sections:
- Section 1 "Personal Info": first name, last name, date of birth
- Section 2 "Account Setup": email, password, a dropdown for country (at least 3 options), and a radio group for "account type" (Free or Pro)

---

**✅ Solution:**

```html
<form action="/register" method="post">
  <h1>Create Your Account</h1>

  <!-- Group 1 -->
  <fieldset>
    <legend>Personal Information</legend>

    <div>
      <label for="first-name">First Name *</label>
      <input type="text" id="first-name" name="first_name" required autocomplete="given-name">
    </div>

    <div>
      <label for="last-name">Last Name *</label>
      <input type="text" id="last-name" name="last_name" required autocomplete="family-name">
    </div>

    <div>
      <label for="dob">Date of Birth</label>
      <input type="date" id="dob" name="dob" autocomplete="bday">
    </div>
  </fieldset>

  <!-- Group 2 -->
  <fieldset>
    <legend>Account Setup</legend>

    <div>
      <label for="email">Email Address *</label>
      <input type="email" id="email" name="email" required autocomplete="email">
    </div>

    <div>
      <label for="password">Password *</label>
      <input type="password" id="password" name="password" required minlength="8" autocomplete="new-password">
    </div>

    <div>
      <label for="country">Country</label>
      <select id="country" name="country">
        <option value="">-- Select your country --</option>
        <option value="dz">Algeria</option>
        <option value="fr">France</option>
        <option value="gb">United Kingdom</option>
        <option value="us">United States</option>
      </select>
    </div>

    <!-- Radio group for account type -->
    <fieldset>
      <legend>Account Type</legend>
      <div>
        <input type="radio" id="free" name="account_type" value="free" checked>
        <label for="free">Free — basic features</label>
      </div>
      <div>
        <input type="radio" id="pro" name="account_type" value="pro">
        <label for="pro">Pro — $12/month, all features</label>
      </div>
    </fieldset>
  </fieldset>

  <button type="submit">Create Account</button>
  <button type="reset">Clear Form</button>
</form>
```

**Why `<fieldset>` and `<legend>` are important:**

- `<fieldset>` draws a visible box around related inputs. More importantly, it creates a semantic group that screen readers announce: "Personal Information group — First Name, edit text. Last Name, edit text..." — giving the user context about why these fields are together.
- `<legend>` is the label for the whole group. Every `<fieldset>` should have one.
- **Radio buttons:** All radio options in the same group must share the same `name` attribute (`name="account_type"`). This tells the browser: "only one of these can be selected at a time." If they had different names, all could be selected simultaneously — no longer radio behaviour.
- The `checked` attribute on the "Free" radio pre-selects it. This is good UX — always pre-select a sensible default so the form can be submitted without the user having to choose.
- The first `<option>` with `value=""` acts as a placeholder. Setting it as the default with no value ensures the user must actively choose — the form won't accidentally submit an empty country.

---

### Exercise 6.3 — Form Validation Attributes

**Goal:** Use HTML's built-in validation to prevent bad data before submission.

**Task:** Create a "feedback" form with these validation rules:
- Name: required, min 2 characters, max 50 characters
- Email: required, must be a valid email format
- Rating: a number between 1 and 10 (required)
- Message: required, at least 20 characters
- Website URL: optional, but if filled must be a valid URL

---

**✅ Solution:**

```html
<form action="/feedback" method="post" novalidate>
  <h2>Leave Your Feedback</h2>

  <div>
    <label for="name">Your Name *</label>
    <input 
      type="text" 
      id="name" 
      name="name"
      required
      minlength="2"
      maxlength="50"
      placeholder="At least 2 characters">
  </div>

  <div>
    <label for="email">Your Email *</label>
    <input 
      type="email" 
      id="email" 
      name="email"
      required
      placeholder="you@example.com">
  </div>

  <div>
    <label for="rating">Rating (1–10) *</label>
    <input 
      type="number" 
      id="rating" 
      name="rating"
      required
      min="1"
      max="10"
      placeholder="Enter a number from 1 to 10">
  </div>

  <div>
    <label for="message">Message *</label>
    <textarea 
      id="message" 
      name="message"
      required
      minlength="20"
      rows="5"
      placeholder="Please write at least 20 characters..."></textarea>
  </div>

  <div>
    <label for="website">Your Website (optional)</label>
    <input 
      type="url" 
      id="website" 
      name="website"
      placeholder="https://yoursite.com">
  </div>

  <button type="submit">Submit Feedback</button>
</form>
```

**How HTML validation works — the key concepts:**

- `required` — The form cannot be submitted if this field is empty. The browser shows a native error tooltip.
- `minlength` / `maxlength` — Work on text inputs and textareas. `minlength` prevents submission if the text is too short; `maxlength` physically stops the user from typing more.
- `min` / `max` — Work on number, date, and range inputs. They constrain the allowed numeric range.
- `type="email"` and `type="url"` — The browser checks the format automatically. No JavaScript needed.
- `novalidate` on the form — This *disables* browser validation. You might add this when you want to handle validation yourself with JavaScript (for custom error styling). Here it's added for demonstration — in a real form, remove it to get the built-in behavior.

> ⚠️ **Critical rule:** HTML validation only runs in the browser. A user can bypass it using browser developer tools or by sending a request directly. *Always also validate on the server side.*

---

## Chapter 7 — Semantic HTML

---

### Exercise 7.1 — Rewrite "Div Soup" with Semantic Elements

**Goal:** Replace meaningless `<div>` tags with proper semantic elements.

**Broken code (div soup):**

```html
<div id="header">
  <div class="logo">TechBlog</div>
  <div class="navigation">
    <div class="nav-item"><a href="/">Home</a></div>
    <div class="nav-item"><a href="/blog">Blog</a></div>
    <div class="nav-item"><a href="/contact">Contact</a></div>
  </div>
</div>

<div id="content">
  <div class="post">
    <div class="post-title">How to Learn HTML Fast</div>
    <div class="post-date">October 12, 2024</div>
    <div class="post-body">
      <div class="intro">Start with the basics...</div>
    </div>
  </div>
  <div class="sidebar">
    <div class="sidebar-title">Related Posts</div>
    <div class="sidebar-item"><a href="#">CSS Basics</a></div>
  </div>
</div>

<div id="footer">
  <div class="copyright">&copy; 2024 TechBlog</div>
</div>
```

---

**✅ Solution:**

```html
<header>
  <a href="/" class="logo">TechBlog</a>
  <nav aria-label="Main navigation">
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/blog">Blog</a></li>
      <li><a href="/contact">Contact</a></li>
    </ul>
  </nav>
</header>

<main>
  <article>
    <header>
      <h1>How to Learn HTML Fast</h1>
      <p>Published on <time datetime="2024-10-12">October 12, 2024</time></p>
    </header>

    <section>
      <p>Start with the basics...</p>
    </section>
  </article>

  <aside>
    <h2>Related Posts</h2>
    <ul>
      <li><a href="#">CSS Basics</a></li>
    </ul>
  </aside>
</main>

<footer>
  <p><small>&copy; 2024 TechBlog. All rights reserved.</small></p>
</footer>
```

**What changed and why:**

- `<div id="header">` → `<header>`: A `<header>` *means* "this is the top section of the page or a content block." A div with an id only means that visually, not semantically.
- `<div class="navigation">` + `<div class="nav-item">` → `<nav><ul><li>`: Navigation belongs in `<nav>`. Navigation items are a *list* — they should be `<ul>` with `<li>` children, because semantically they are a list of choices.
- `<div class="post">` → `<article>`: A blog post is self-contained content — it could be syndicated, shared, or reproduced independently. That's exactly what `<article>` means.
- `<div class="post-title">` → `<h1>`: Titles are headings, not divs.
- `<div class="post-date">` → `<time datetime="...">`: Dates have a specific semantic element.
- `<div class="sidebar">` → `<aside>`: Secondary content related to (but not part of) the main content.
- `<div id="footer">` → `<footer>`: The bottom section of the page.

---

### Exercise 7.2 — Article vs. Section

**Goal:** Understand the difference between `<article>` and `<section>` by applying them correctly.

**Scenario:** You're building a blog page with: (a) a list of blog post cards, (b) each post has a title and excerpt, (c) there's a "Latest Posts" area and a "Featured Posts" area.

**Task:** Write the structural HTML for this, choosing `<article>` or `<section>` at each level and explaining your choice in a comment.

---

**✅ Solution:**

```html
<main>

  <!-- SECTION: a thematic grouping of content — "Featured Posts" is part of the 
       larger blog page, not standalone content. It needs the rest of the page 
       to make sense. -->
  <section id="featured">
    <h2>Featured Posts</h2>

    <!-- ARTICLE: each blog post card is self-contained. You could take this card 
         and paste it on another page, an RSS feed, or a newsletter and it would 
         still make complete sense on its own. -->
    <article>
      <h3><a href="/post/1">A Beginner's Guide to HTML</a></h3>
      <p>HTML is the foundation of every website. In this post, we'll cover the core concepts...</p>
      <p><time datetime="2024-10-01">October 1, 2024</time> · by Jane Smith</p>
    </article>

    <article>
      <h3><a href="/post/2">CSS Grid vs Flexbox — When to Use Which</a></h3>
      <p>Both are layout tools, but they serve different purposes. Here's how to choose...</p>
      <p><time datetime="2024-10-05">October 5, 2024</time> · by Ahmed Raza</p>
    </article>
  </section>

  <!-- SECTION: another thematic group on the same page -->
  <section id="latest">
    <h2>Latest Posts</h2>

    <article>
      <h3><a href="/post/3">JavaScript Promises Explained Simply</a></h3>
      <p>Async code doesn't have to be confusing. Let's break down Promises step by step...</p>
      <p><time datetime="2024-10-10">October 10, 2024</time> · by Sara Benali</p>
    </article>
  </section>

</main>
```

**The mental model for `<article>` vs `<section>`:**

Ask yourself: "Can this content stand alone?" 
- If **yes** — it could be on its own page, in an RSS feed, in a tweet card — use `<article>`.
- If **no** — it only makes sense as part of this page — use `<section>`.

A blog post card ✅ stands alone → `<article>`. "Latest Posts" ❌ only makes sense in context of this blog page → `<section>`.

---

## Chapter 8 — Accessibility Basics

---

### Exercise 8.1 — Improve Image Accessibility

**Goal:** Write correct `alt` text for different types of images.

**Task:** For each image scenario below, write the correct `<img>` tag with proper `alt` text.

1. A photo of a sunset used to illustrate an article about photography
2. A decorative swirl/divider between sections
3. A company logo that is also a link to the homepage
4. A bar chart showing that sales grew 35% in Q3
5. An image of the text "Sale — 50% off everything"

---

**✅ Solution:**

```html
<!-- 1. Informative photo — describe what it shows -->
<img src="sunset.jpg" alt="A vibrant orange and pink sunset over the ocean horizon">

<!-- 2. Decorative — empty alt so screen readers skip it entirely -->
<img src="divider-swirl.svg" alt="">

<!-- 3. Functional (logo as link) — describe the *destination*, not the image -->
<a href="/">
  <img src="logo.png" alt="Acme Corp — Home">
</a>

<!-- 4. Complex image (chart) — describe the DATA it conveys, not its appearance -->
<img src="q3-chart.png" alt="Bar chart showing Q3 sales increased by 35% compared to Q2">

<!-- 5. Image of text — repeat the exact text in the alt attribute -->
<img src="sale-banner.jpg" alt="Sale — 50% off everything">
```

**The reasoning behind each rule:**

1. **Informative images:** Describe what a sighted person would see — the subject, the scene, the mood. Don't say "image of a sunset" (the word "image" is redundant; screen readers already announce it as an image).
2. **Decorative images:** `alt=""` (not missing — *intentionally empty*) tells screen readers to skip the image completely. A missing `alt` means the screen reader might read the filename ("divider-swirl-final-v2.svg") which is useless.
3. **Functional images (links):** The purpose of this image is navigation. The alt text should describe *where the link goes*, not what the logo looks like.
4. **Complex images:** A screen reader user can't see the chart. Describe the *insight* the chart communicates — the 35% increase — not its visual appearance.
5. **Images of text:** Repeat the text exactly. The user needs to read what the image says.

---

### Exercise 8.2 — Add ARIA to a Navigation

**Goal:** Use ARIA attributes to make navigation more accessible.

**Scenario:** A page has two navigation blocks — a main menu and a footer menu. Without ARIA, a screen reader user doesn't know which nav they're in. Also add a skip link.

**Task:** Add the correct ARIA attributes and a skip-to-content link.

---

**✅ Solution:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Accessible Page</title>
</head>
<body>

  <!-- Skip link — FIRST element in body, before the nav -->
  <!-- Visually hidden via CSS in production, but appears on keyboard focus -->
  <a href="#main-content" style="position:absolute; left:-9999px; top:auto;">
    Skip to main content
  </a>

  <header>
    <!-- aria-label distinguishes this nav from other navs on the page -->
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/blog">Blog</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- id="main-content" is the target for the skip link -->
  <main id="main-content">
    <h1>Welcome to Our Site</h1>
    <p>Main content here.</p>
  </main>

  <footer>
    <!-- Different aria-label for the footer nav -->
    <nav aria-label="Footer navigation">
      <ul>
        <li><a href="/privacy">Privacy Policy</a></li>
        <li><a href="/terms">Terms of Service</a></li>
      </ul>
    </nav>
  </footer>

</body>
</html>
```

**Why ARIA labels and skip links matter:**

- **`aria-label` on `<nav>`:** When there are multiple `<nav>` elements, screen reader users see a list of all navigation landmarks on the page. Without labels, they see "navigation, navigation" — unhelpful. With labels, they see "Main navigation, Footer navigation" — clear and useful.
- **Skip link:** A keyboard user (someone who can't use a mouse, or a screen reader user) must press Tab repeatedly to get through every navigation link. On a site with 10 nav links, that's 10 Tabs before they reach the content. A skip link lets them jump instantly. It's the #1 most impactful accessibility feature for keyboard users.
- The skip link is **visually hidden** (using CSS `left: -9999px`) but still exists in the DOM — it appears when focused via keyboard. This is a standard CSS technique called "visually hidden but not `display:none`" because `display:none` would hide it from keyboard users too.

---

### Exercise 8.3 — Make a Form Accessible

**Goal:** Identify and fix accessibility issues in a form.

**Broken form:**

```html
<form>
  <input type="text" placeholder="Your name">
  <input type="email" placeholder="Email">
  <div onclick="submitForm()">Submit</div>
  <input type="text" id="phone">
  <span>📞 Phone number (include country code)</span>
</form>
```

**Find and fix 4 accessibility problems.**

---

**✅ Solution:**

```html
<form action="/contact" method="post">

  <!-- Fix 1: Add a label linked to the input via for/id -->
  <div>
    <label for="name">Your Name *</label>
    <input type="text" id="name" name="name" required autocomplete="name">
    <!-- Removed: placeholder is not a substitute for a label -->
  </div>

  <!-- Fix 2: Same issue — placeholder is a hint, not a label -->
  <div>
    <label for="email">Email Address *</label>
    <input type="email" id="email" name="email" required autocomplete="email">
  </div>

  <!-- Fix 3: Replace the clickable <div> with a proper <button> -->
  <button type="submit">Submit</button>
  <!-- A <div> with onclick is NOT keyboard accessible. 
       A <button> works with Enter/Space and is announced as "button" by screen readers. -->

  <!-- Fix 4: Link the label to its input correctly — label BEFORE input -->
  <div>
    <label for="phone">
      Phone Number
      <span aria-hidden="true">📞</span>
      <small>(include country code)</small>
    </label>
    <input type="tel" id="phone" name="phone" autocomplete="tel"
           aria-describedby="phone-hint">
    <p id="phone-hint">Example: +213 555 00 00</p>
  </div>

</form>
```

**The 4 problems explained:**

1. **Missing labels (name and email):** `placeholder` text disappears as soon as the user starts typing. Once it's gone, the user might forget what the field is for. Worse, screen readers may not announce placeholder text at all. Every input needs a visible `<label>`.
2. **`<div onclick="">` as a button:** A `<div>` has no keyboard role. A Tab-navigating user will never land on it, and a screen reader won't announce it as interactive. `<button>` is keyboard-accessible, focusable, and activatable with Enter or Space by default.
3. **Label/input disconnection:** The original had `id="phone"` on the input, but no `<label for="phone">` — just a `<span>` floating nearby. Visual proximity doesn't create the programmatic link. Only `for`/`id` does.
4. **Emoji in labels:** The 📞 emoji would be read aloud by screen readers as "telephone receiver emoji" — disruptive. Adding `aria-hidden="true"` hides it from screen readers while keeping it visible. The `aria-describedby` links a hint paragraph to the input for extra context.

---

## Chapter 9 — Best Practices & Common Mistakes

---

### Exercise 9.1 — HTML Code Review

**Goal:** Practice identifying common HTML mistakes in a real-world snippet.

**Code to review:**

```html
<html>
<head>
<title>My Blog</title>
</head>
<body>
  <h1>Welcome to My Blog</h1>
  <h3>Latest Posts</h3>
  <h1>Post 1: Learning HTML</h1>
  <p>Today I learned about <b>tags</b> and <i>attributes</i>.</p>
  
  <img src="photo.jpg">
  
  <table>
    <tr><td>Name</td><td>Age</td></tr>
    <tr><td>Sara</td><td>24</td></tr>
  </table>
  
  <a href="page2.html" target="_blank">Next Page</a>
</body>
</html>
```

**Find at least 6 mistakes and rewrite the corrected version.**

---

**✅ Solution — Corrected:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Blog — Sara's Web Learning Journey</title>
</head>
<body>
  <header>
    <h1>Welcome to My Blog</h1>
  </header>

  <main>
    <h2>Latest Posts</h2>

    <article>
      <h3>Post 1: Learning HTML</h3>
      <p>Today I learned about <strong>tags</strong> and <em>attributes</em>.</p>
    </article>

    <figure>
      <img src="photo.jpg" alt="A screenshot of my first HTML code in VS Code">
    </figure>

    <table>
      <thead>
        <tr>
          <th scope="col">Name</th>
          <th scope="col">Age</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Sara</td>
          <td>24</td>
        </tr>
      </tbody>
    </table>

    <a href="page2.html" target="_blank" rel="noopener noreferrer">Next Page</a>
  </main>
</body>
</html>
```

**The 6+ mistakes:**

| # | Mistake | Fix | Why |
|---|---|---|---|
| 1 | Missing `<!DOCTYPE html>` | Add it as first line | Without it, browser may use quirks mode |
| 2 | `<html>` has no `lang` | Add `lang="en"` | Required for accessibility and SEO |
| 3 | Missing `<meta charset>` and `viewport` | Add both | Character encoding and mobile support |
| 4 | Two `<h1>` elements | Second one → `<h3>` | Only one `<h1>` per page |
| 5 | `<h1>` then `<h3>` (skipped `<h2>`) | Use `<h2>` for "Latest Posts" | Heading hierarchy must not skip levels |
| 6 | `<b>` and `<i>` instead of `<strong>` and `<em>` | Use `<strong>` and `<em>` | `<b>` and `<i>` are visual only; `<strong>` and `<em>` carry semantic meaning |
| 7 | `<img>` missing `alt` | Add descriptive alt text | Required for accessibility |
| 8 | Table has no `<thead>`, `<tbody>`, or `<th>` | Add proper table structure | Accessibility and semantics |
| 9 | `target="_blank"` without `rel="noopener noreferrer"` | Add the rel attribute | Security vulnerability |

---

### Exercise 9.2 — Build the Best-Practice Checklist Page

**Goal:** Apply every best practice from the chapter in one complete, self-contained HTML page.

**Task:** Build a topic of your choice (e.g., "My Favourite Books" or "A Recipe" or "A Mini Portfolio") that passes *every item* on the Chapter 9 checklist. The solution below uses "Top 3 Books."

---

**✅ Solution:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Sara's top 3 recommended books on web development and design.">
  <title>My Top 3 Books — Sara Benali</title>
</head>
<body>

  <!-- Skip link for keyboard accessibility -->
  <a href="#main-content" style="position:absolute;left:-9999px">Skip to main content</a>

  <header>
    <h1>Sara's Reading List</h1>
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/blog">Blog</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main id="main-content">
    <section>
      <h2>My Top 3 Books on Web Development</h2>
      <p>These are the books that shaped how I think about building for the web.</p>

      <article>
        <h3>1. Don't Make Me Think — Steve Krug</h3>
        <figure>
          <img 
            src="https://picsum.photos/seed/book1/200/300" 
            alt="Book cover: Don't Make Me Think by Steve Krug — blue cover with bold white title"
            width="200" 
            height="300"
            loading="lazy">
          <figcaption>A timeless guide to web usability.</figcaption>
        </figure>
        <p>
          Krug's core argument: good design should be <strong>obvious and self-explanatory</strong>. 
          Users shouldn't have to think — the interface should just work.
        </p>
        <p>
          <a href="https://www.amazon.com/dp/0321965515" target="_blank" rel="noopener noreferrer">
            Find on Amazon ↗
          </a>
        </p>
      </article>

      <article>
        <h3>2. HTML & CSS — Jon Duckett</h3>
        <figure>
          <img 
            src="https://picsum.photos/seed/book2/200/300" 
            alt="Book cover: HTML and CSS by Jon Duckett — black and white minimalist design"
            width="200" 
            height="300"
            loading="lazy">
          <figcaption>Beautifully designed, beginner-friendly reference.</figcaption>
        </figure>
        <p>
          The most <em>visual</em> introduction to HTML and CSS I've encountered. 
          Every concept has a full-page illustration.
        </p>
      </article>

      <article>
        <h3>3. Eloquent JavaScript — Marijn Haverbeke</h3>
        <figure>
          <img 
            src="https://picsum.photos/seed/book3/200/300"
            alt="Book cover: Eloquent JavaScript — purple background with circuit-like illustration"
            width="200" 
            height="300"
            loading="lazy">
          <figcaption>A deep dive into JavaScript fundamentals. Available free online.</figcaption>
        </figure>
        <p>
          Not just syntax — it teaches you <strong>how to think like a programmer</strong>. 
          Available free at <a href="https://eloquentjavascript.net" target="_blank" rel="noopener noreferrer">eloquentjavascript.net ↗</a>.
        </p>
      </article>
    </section>
  </main>

  <footer id="contact">
    <address>
      <p>Questions? Reach me at <a href="mailto:sara@example.com">sara@example.com</a></p>
    </address>
    <p><small>&copy; <time datetime="2024">2024</time> Sara Benali. All rights reserved.</small></p>
  </footer>

</body>
</html>
```

**Checklist — all items satisfied:**

- ✅ `<!DOCTYPE html>` is the first line
- ✅ `<html>` has `lang="en"`
- ✅ `<meta charset="UTF-8">` in `<head>`
- ✅ Viewport meta tag present
- ✅ `<title>` is descriptive
- ✅ Only one `<h1>` per page
- ✅ Headings in logical order (h1 → h2 → h3)
- ✅ All `<img>` have `alt` attributes
- ✅ No form here, but if there were, all inputs would have `<label>`
- ✅ All tags properly closed and nested
- ✅ Semantic elements used: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`, `<address>`, `<time>`
- ✅ No inline styles (except the skip link — fine for demonstration)
- ✅ External links have `rel="noopener noreferrer"`

---

## Chapter 10 — Final Project

---

### Exercise 10.1 — Personal Portfolio Page

**Goal:** Combine everything from all 9 chapters into one complete, semantic, accessible HTML page.

**Requirements checklist:**

**Structure:**
- `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>`
- Charset, viewport, and description meta tags
- Meaningful `<title>`

**Sections (inside `<main>`):**
- Hero section: `<h1>` with your name, tagline, CTA link
- About section: bio paragraph, image with `<figure>`
- Skills section: unordered list of 5+ skills
- Projects section: 3 `<article>` elements with title, description, and link
- Contact section: complete form (name, email, message, submit)

**Semantic structure:**
- `<header>` with `<nav>` linking to each section
- `<main>` wrapping all sections
- `<footer>` with copyright and email link

**Accessibility:**
- Skip-to-content link
- All images have descriptive `alt` text
- All form fields have `<label>` elements
- External links use `rel="noopener noreferrer"`

---

**✅ Solution:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Sara Benali — Frontend Developer based in Constantine, Algeria.">
  <title>Sara Benali — Frontend Developer</title>
</head>
<body>

  <!-- Skip link -->
  <a href="#main-content" style="position:absolute;left:-9999px;top:auto;width:1px;height:1px;overflow:hidden">
    Skip to main content
  </a>

  <!-- ===== HEADER ===== -->
  <header>
    <a href="/">Sara Benali</a>
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- ===== MAIN CONTENT ===== -->
  <main id="main-content">

    <!-- Hero Section -->
    <section id="hero" aria-label="Introduction">
      <h1>Sara Benali</h1>
      <p>Frontend Developer · Building clean, accessible, and beautiful web experiences.</p>
      <a href="#projects">View My Work</a>
    </section>

    <!-- About Section -->
    <section id="about">
      <h2>About Me</h2>
      <figure>
        <img 
          src="https://picsum.photos/seed/sara/300/300" 
          alt="Sara Benali smiling, with a laptop and coffee on a desk behind her"
          width="300" 
          height="300"
          loading="lazy">
        <figcaption>That's me — fuelled by coffee and curiosity.</figcaption>
      </figure>
      <p>
        I'm a self-taught frontend developer from Constantine, Algeria. I started 
        learning HTML in 2023 and haven't stopped since. I'm passionate about 
        accessibility and building things that work for everyone.
      </p>
      <p>
        When I'm not coding, you'll find me reading, hiking in the mountains, 
        or experimenting with new recipes.
      </p>
    </section>

    <!-- Skills Section -->
    <section id="skills">
      <h2>My Skills</h2>
      <ul>
        <li>HTML5 — semantic, accessible markup</li>
        <li>CSS3 — Flexbox, Grid, custom properties</li>
        <li>JavaScript — DOM manipulation, fetch API</li>
        <li>Git & GitHub — version control and collaboration</li>
        <li>Accessibility — WCAG guidelines, ARIA</li>
        <li>Responsive Design — mobile-first approach</li>
      </ul>
    </section>

    <!-- Projects Section -->
    <section id="projects">
      <h2>Projects</h2>

      <article>
        <h3>Recipe Book App</h3>
        <p>
          A simple web app to browse and save recipes. Built with HTML, CSS, and 
          vanilla JavaScript. Focused on clean layout and keyboard accessibility.
        </p>
        <a href="https://github.com/sara/recipe-app" target="_blank" rel="noopener noreferrer">
          View on GitHub ↗
        </a>
      </article>

      <article>
        <h3>Weather Dashboard</h3>
        <p>
          A live weather app using the OpenWeather API. Features current conditions, 
          5-day forecast, and a location search with autocomplete.
        </p>
        <a href="https://sara-weather.netlify.app" target="_blank" rel="noopener noreferrer">
          Live Demo ↗
        </a>
      </article>

      <article>
        <h3>This Portfolio</h3>
        <p>
          My personal portfolio page — hand-coded in HTML with zero frameworks. 
          Passes WCAG 2.1 AA accessibility standards and W3C HTML validation.
        </p>
        <a href="https://github.com/sara/portfolio" target="_blank" rel="noopener noreferrer">
          View Source ↗
        </a>
      </article>
    </section>

    <!-- Contact Section -->
    <section id="contact">
      <h2>Get In Touch</h2>
      <p>I'm open to freelance projects, collaborations, and job opportunities.</p>

      <form action="/contact" method="post">
        <fieldset>
          <legend>Send Me a Message</legend>

          <div>
            <label for="contact-name">Full Name *</label>
            <input 
              type="text" 
              id="contact-name" 
              name="name"
              required
              autocomplete="name"
              placeholder="Your full name">
          </div>

          <div>
            <label for="contact-email">Email Address *</label>
            <input 
              type="email" 
              id="contact-email" 
              name="email"
              required
              autocomplete="email"
              placeholder="you@example.com">
          </div>

          <div>
            <label for="contact-subject">Subject</label>
            <select id="contact-subject" name="subject">
              <option value="">-- Choose a subject --</option>
              <option value="freelance">Freelance Project</option>
              <option value="job">Job Opportunity</option>
              <option value="collab">Collaboration</option>
              <option value="hello">Just Saying Hello</option>
            </select>
          </div>

          <div>
            <label for="contact-message">Message *</label>
            <textarea 
              id="contact-message" 
              name="message"
              required
              minlength="20"
              rows="6"
              placeholder="Tell me about your project or idea...">
            </textarea>
          </div>

        </fieldset>

        <button type="submit">Send Message</button>
        <button type="reset">Clear</button>
      </form>
    </section>

  </main>

  <!-- ===== FOOTER ===== -->
  <footer>
    <address>
      <p>
        &copy; <time datetime="2024">2024</time> Sara Benali · 
        <a href="mailto:sara@example.com">sara@example.com</a>
      </p>
    </address>
    <nav aria-label="Footer navigation">
      <ul>
        <li>
          <a href="https://github.com/sara" target="_blank" rel="noopener noreferrer">
            GitHub ↗
          </a>
        </li>
        <li>
          <a href="https://linkedin.com/in/sara" target="_blank" rel="noopener noreferrer">
            LinkedIn ↗
          </a>
        </li>
      </ul>
    </nav>
  </footer>

</body>
</html>
```

**What this final project demonstrates:**

Every chapter shows up here:
- **Ch. 1** — Tags, elements, attributes throughout
- **Ch. 2** — Complete, valid document structure with proper `<head>`
- **Ch. 3** — Headings in correct hierarchy, paragraph text, unordered list
- **Ch. 4** — Images with alt text, `<figure>`, external links with `rel`
- **Ch. 5** — (Add a table in the Skills section if you want to practice)
- **Ch. 6** — Complete accessible form with `<fieldset>`, `<label>`, validation
- **Ch. 7** — Full semantic structure: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<address>`, `<time>`
- **Ch. 8** — Skip link, ARIA labels, descriptive alt text, all form inputs labeled
- **Ch. 9** — All checklist items satisfied, no div soup, no `<b>`/`<i>`, no missing attributes

---

## 📌 Quick Reference — Common Mistakes Summary

| Mistake | Wrong | Right |
|---|---|---|
| Missing DOCTYPE | `<html>` | `<!DOCTYPE html>` |
| No lang attribute | `<html>` | `<html lang="en">` |
| Skipping heading levels | `<h1>` then `<h4>` | `<h1>` then `<h2>` |
| Multiple `<h1>` | Two `<h1>` per page | Only one `<h1>` |
| No alt on images | `<img src="...">` | `<img src="..." alt="...">` |
| `<b>` and `<i>` for meaning | `<b>Important</b>` | `<strong>Important</strong>` |
| No label on inputs | `<input placeholder="Name">` | `<label>` + `<input id="">` |
| `<div>` for buttons | `<div onclick="...">` | `<button>` |
| Unsafe blank target | `target="_blank"` | `+ rel="noopener noreferrer"` |
| Table for layout | `<table>` to position content | Use CSS Flexbox/Grid |
| Div soup | `<div id="header">` | `<header>` |

---

*End of Exercise Book — Mini-Book 1: HTML Fundamentals*  
*Well done for completing it! Move on to Mini-Book 2: CSS in Depth 🎨*
