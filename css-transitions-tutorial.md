# CSS Transitions: A Complete Beginner's Tutorial

> **Who is this for?** Someone comfortable with basic CSS who wants to add smooth, polished motion to their interfaces — without jumping straight into full animations. By the end, you'll understand every transition property deeply, know which properties are safe to animate, and have a library of real-world patterns ready to use.

---

## Table of Contents

1. [What Are Transitions and Why Do They Matter](#1-what-are-transitions-and-why-do-they-matter)
2. [How Transitions Work — The Mental Model](#2-how-transitions-work)
3. [The Four Transition Properties](#3-the-four-transition-properties)
4. [`transition-property` — What to Animate](#4-transition-property)
5. [`transition-duration` — How Long](#5-transition-duration)
6. [`transition-timing-function` — The Shape of Motion](#6-transition-timing-function)
7. [`transition-delay` — When to Start](#7-transition-delay)
8. [The `transition` Shorthand](#8-the-transition-shorthand)
9. [Triggering Transitions](#9-triggering-transitions)
10. [Transitioning Multiple Properties](#10-transitioning-multiple-properties)
11. [What You Can and Cannot Transition](#11-what-you-can-and-cannot-transition)
12. [Performance — The GPU Trick](#12-performance)
13. [Transition Direction — Different In and Out](#13-transition-direction)
14. [Common Real-World Patterns](#14-common-real-world-patterns)
15. [Transitions vs Animations — When to Use What](#15-transitions-vs-animations)
16. [Tips, Tricks & Gotchas](#16-tips-tricks--gotchas)
17. [Quick Reference Cheat Sheet](#17-quick-reference-cheat-sheet)

---

## 1. What Are Transitions and Why Do They Matter

Without transitions, CSS changes are **instant** — a button changes color the millisecond your cursor touches it. That works, but it feels abrupt and mechanical.

```
Without transition:   ON ─────────────────────────── OFF
                         (snap)

With transition:      ON ──────────────────────────── OFF
                         (gradual change over time)
```

Transitions let you define **how** a CSS property moves from one value to another over time. They make interfaces feel:

- **Responsive** — the UI acknowledges your interaction
- **Polished** — abrupt changes feel like bugs; smooth changes feel intentional
- **Trustworthy** — motion guides the eye and communicates what just happened

> **The golden rule of UI transitions:** Motion should be fast enough to not slow users down (~150–300ms), but present enough to be felt. Invisible motion is wasted code; sluggish motion is an obstacle.

---

## 2. How Transitions Work

A transition needs **three things**:

1. A **starting state** (an initial CSS value)
2. An **ending state** (a different CSS value on a trigger)
3. A **transition definition** that says how to get between them

```css
/* 1. Starting state */
.button {
  background-color: steelblue;

  /* 3. Transition definition */
  transition: background-color 300ms ease;
}

/* 2. Ending state */
.button:hover {
  background-color: darkblue;
}
```

When you hover the button, the browser smoothly interpolates every frame between `steelblue` and `darkblue` over `300ms`.

### The Key Mental Model

Think of a transition as instructions attached to an element that say:

> *"Whenever any of my specified CSS properties change — for any reason — instead of snapping, take [duration] to smoothly slide there using [easing]."*

The transition lives on the **element itself**, not on the trigger (`:hover`, class change, etc.). This matters, as you'll see in [Section 13](#13-transition-direction).

---

## 3. The Four Transition Properties

Every transition is fully described by four properties:

| Property | Controls | Default |
|---|---|---|
| `transition-property` | *What* to animate | `all` |
| `transition-duration` | *How long* | `0s` (instant) |
| `transition-timing-function` | *The shape* of the motion | `ease` |
| `transition-delay` | *When* to start | `0s` |

The only required one is `transition-duration` — without a duration greater than `0`, nothing moves. Everything else has a (sometimes surprising) default.

---

## 4. `transition-property`

Specifies which CSS property (or properties) should be transitioned.

```css
/* Transition only background-color */
transition-property: background-color;

/* Transition only transform */
transition-property: transform;

/* Transition both */
transition-property: background-color, transform;

/* Transition everything that changes */
transition-property: all;
```

### `all` — Convenient but Dangerous

`all` sounds appealing — just transition everything! But it has real costs:

```css
/* ❌ Avoid in production */
.box {
  transition: all 300ms ease;
}
```

**Problems with `all`:**
- Accidentally transitions properties you never intended to animate (like `height` when content changes, or `display` which can't be transitioned)
- Hurts performance — the browser checks every property for changes
- Can cause bizarre visual glitches

```css
/* ✅ Be explicit — only list what you need */
.box {
  transition-property: background-color, transform, opacity;
}
```

> **💡 Tip:** Always name specific properties. It forces you to think about what's actually changing, and your transitions will be faster and more predictable.

---

## 5. `transition-duration`

How long the transition takes, in seconds (`s`) or milliseconds (`ms`).

```css
transition-duration: 300ms;   /* 300 milliseconds */
transition-duration: 0.3s;    /* Same thing */
transition-duration: 1s;      /* 1 full second */
transition-duration: 0s;      /* Instant (default — no animation) */
```

### Choosing the Right Duration

Duration is feel. Too fast and the transition is invisible. Too slow and it's frustrating.

| Type of change | Recommended range | Why |
|---|---|---|
| Color, opacity, shadow | 150–200ms | Small, subtle changes |
| Transform (scale, translate) | 200–350ms | Physical movement needs more time |
| Size (width, height) | 250–400ms | Structural changes feel heavier |
| Page transitions | 300–500ms | High-level context shifts |
| Anything over 500ms | ⚠️ Use sparingly | Starts to feel sluggish |

```css
/* Fast: micro-interactions */
.button { transition-duration: 150ms; }

/* Medium: structural changes */
.card { transition-duration: 250ms; }

/* Slow: deliberate, meaningful change */
.modal { transition-duration: 400ms; }
```

> **💡 Tip:** When in doubt, start at `200ms` and adjust by feel. Users are impatient — err on the side of faster.

---

## 6. `transition-timing-function`

This is the most expressive property. It controls the **shape of the motion** — whether it starts fast and slows down, maintains constant speed, bounces, etc.

### The Keyword Values

```css
transition-timing-function: ease;         /* Default. Starts fast, slows at end */
transition-timing-function: linear;       /* Constant speed throughout */
transition-timing-function: ease-in;      /* Starts slow, ends fast */
transition-timing-function: ease-out;     /* Starts fast, ends slow */
transition-timing-function: ease-in-out;  /* Slow start, fast middle, slow end */
transition-timing-function: step-start;   /* Jumps to end value instantly */
transition-timing-function: step-end;     /* Stays at start, jumps at end */
```

### Visualizing the Curves

```
linear:        /          (constant — mechanical, robotic)

ease:         _/          (fast start, eases out — default, natural)

ease-in:      _/          (slow start → fast end — like falling)
              /

ease-out:    _             (fast start → slow end — like braking)
            /

ease-in-out: S-shape      (slow → fast → slow — smooth and polished)
```

### Which to Choose?

- **`ease-out`** — Best for elements **entering** the screen (they arrive gracefully)
- **`ease-in`** — Best for elements **leaving** the screen (they accelerate away)
- **`ease-in-out`** — Best for elements that **move within** the screen
- **`linear`** — Best for **continuous/looping** things (spinners, progress bars)
- **`ease`** — Good general default for hover effects

### Custom Curves with `cubic-bezier()`

Every keyword is secretly a cubic bezier curve. You can define your own:

```css
transition-timing-function: cubic-bezier(x1, y1, x2, y2);
```

The values `x1, y1` and `x2, y2` are the two control points of a bezier curve. Both x values must be between 0 and 1.

```css
/* Some useful custom curves */

/* Snappy — fast start, sharp ease */
transition-timing-function: cubic-bezier(0.25, 0.46, 0.45, 0.94);

/* Bouncy — overshoots slightly */
transition-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1);

/* Material Design standard */
transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);

/* iOS / Apple-feel */
transition-timing-function: cubic-bezier(0.25, 0.1, 0.25, 1);
```

> **💡 Tip:** Use [cubic-bezier.com](https://cubic-bezier.com) or Chrome DevTools' easing curve editor (click the wave icon next to a timing function) to visually craft and preview custom curves.

### `steps()` — Discrete Motion

`steps()` divides the transition into a set number of discrete jumps instead of a smooth curve. Great for sprite animations or typewriter effects.

```css
/* 4 equal steps, jumping at the end of each interval */
transition-timing-function: steps(4, end);

/* 1 step — equivalent to step-end */
transition-timing-function: steps(1, end);
```

---

## 7. `transition-delay`

Waits before starting the transition. Same time units as duration.

```css
transition-delay: 0s;      /* Start immediately (default) */
transition-delay: 100ms;   /* Wait 100ms, then start */
transition-delay: 0.5s;    /* Wait half a second */
```

### Staggered Effects

Delay is the key to **staggered** transitions — where multiple elements animate one after another:

```css
.menu-item:nth-child(1) { transition-delay: 0ms;   }
.menu-item:nth-child(2) { transition-delay: 50ms;  }
.menu-item:nth-child(3) { transition-delay: 100ms; }
.menu-item:nth-child(4) { transition-delay: 150ms; }
```

Each menu item starts 50ms after the previous one, creating a cascading effect.

### Negative Delays

A negative delay starts the transition partway through, as if it already began:

```css
transition-delay: -200ms;
/* A 500ms transition with -200ms delay plays like the first 200ms already happened */
```

---

## 8. The `transition` Shorthand

Write all four properties in one line:

```css
transition: [property] [duration] [timing-function] [delay];
```

```css
/* Full example */
transition: background-color 300ms ease-out 100ms;
/*          ↑ property       ↑ dur  ↑ easing  ↑ delay */
```

### Shorthand Rules

- **Order matters:** duration always comes before delay (both are time values)
- Timing function and delay are optional (defaults: `ease` and `0s`)
- Property is optional too (defaults to `all` — but you should be explicit)

```css
/* Minimal — just duration (property defaults to 'all', easing to 'ease') */
transition: 200ms;

/* Common — property + duration */
transition: opacity 200ms;

/* Common — property + duration + easing */
transition: transform 300ms ease-out;

/* Full control */
transition: transform 300ms ease-out 50ms;
```

> **⚠️ Gotcha:** When there are two time values, the **first** is always duration and the **second** is always delay.
> ```css
> transition: opacity 300ms 100ms; /* 300ms duration, 100ms delay */
> transition: opacity 100ms 300ms; /* 100ms duration, 300ms delay — reversed! */
> ```

---

## 9. Triggering Transitions

Transitions don't care *how* a property changes — any change triggers them. Common triggers:

### CSS Pseudo-Classes

```css
/* Hover */
.button:hover { background: darkblue; }

/* Focus (keyboard navigation, accessibility!) */
.input:focus { border-color: blue; box-shadow: 0 0 0 3px rgba(0,100,255,0.3); }

/* Active (click/tap) */
.button:active { transform: scale(0.97); }

/* Checked (checkboxes, radio buttons) */
.toggle:checked + .slider { background: green; }

/* Disabled */
.button:disabled { opacity: 0.5; }
```

### JavaScript Class Toggling

The most powerful trigger — JavaScript adds/removes a class, CSS transitions handle the animation:

```javascript
// JavaScript just adds/removes a class
element.classList.add('is-open');
element.classList.toggle('is-visible');
```

```css
/* CSS defines both states and the transition */
.menu {
  transform: translateX(-100%);
  transition: transform 300ms ease-out;
}

.menu.is-open {
  transform: translateX(0);
}
```

This pattern keeps animation logic in CSS where it belongs, and behavior logic in JS.

### Attribute Changes

```css
/* details element open/close */
details > summary { transition: color 200ms; }

/* :valid/:invalid on form inputs */
.input { transition: border-color 200ms; }
.input:valid   { border-color: green; }
.input:invalid { border-color: red; }
```

---

## 10. Transitioning Multiple Properties

Pass a comma-separated list to transition several properties with different settings:

```css
.card {
  transition:
    transform    250ms ease-out,
    box-shadow   250ms ease-out,
    background   150ms ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(0,0,0,0.15);
  background: white;
}
```

Each property gets its own duration, easing, and delay. This gives you fine-grained control — the color might change faster than the movement.

### Formatting Tip

For multiple transitions, use one per line for readability:

```css
/* ❌ Hard to read */
transition: transform 250ms ease-out, box-shadow 250ms ease-out, opacity 150ms;

/* ✅ Easy to scan */
transition:
  transform   250ms ease-out,
  box-shadow  250ms ease-out,
  opacity     150ms ease;
```

---

## 11. What You Can and Cannot Transition

Not all CSS properties can be smoothly interpolated. The browser can only transition properties that have a clear numerical "in-between" value.

### ✅ Properties That Transition Well

These are the **safe, performant** ones (GPU-accelerated — see Section 12):

```css
transform: translateX() translateY() scale() rotate() skew()
opacity: 0 → 1
```

These transition fine but are **not GPU-accelerated** (cause layout or paint):

```css
/* Colors */
color, background-color, border-color, outline-color, box-shadow

/* Sizing (causes layout recalculation — use sparingly) */
width, height, max-width, max-height, min-width, min-height
padding, margin, border-width

/* Position (causes layout — prefer transform) */
top, right, bottom, left

/* Visual */
border-radius, font-size, letter-spacing, line-height
filter (blur, brightness, contrast, etc.)
clip-path
```

### ❌ Properties That Cannot Be Transitioned

These snap instantly, no matter what you do:

```css
display: none → block         /* Can't interpolate — use opacity + visibility instead */
visibility: hidden → visible  /* Can't interpolate values... mostly */
font-family                   /* No in-between font */
background-image              /* Different images have no midpoint */
position: static → absolute   /* Can't interpolate position values */
overflow: hidden → visible    /* Can't interpolate */
```

### The `display: none` Problem

You can't transition `display`, but you can fake it with `opacity` and `visibility` together:

```css
.dropdown {
  opacity: 0;
  visibility: hidden;  /* hidden = not focusable, not clickable */
  transition:
    opacity    250ms ease,
    visibility 250ms;   /* visibility transitions discretely at end */
}

.dropdown.is-open {
  opacity: 1;
  visibility: visible;
}
```

This fades the element in/out while also removing it from accessibility and pointer events when fully hidden.

> **💡 Tip:** `visibility` is discrete — it jumps. But by transitioning it alongside `opacity`, you get: fade-in (opacity and visibility both transition together), fade-out (opacity fades first, then visibility snaps to hidden at the end).

---

## 12. Performance

This is the most practically important section. Poorly chosen transitions can make your page feel janky and slow.

### How Browsers Render

Every time a CSS property changes, the browser may need to do one or more of these:

1. **Layout** (reflow) — recalculate element sizes and positions
2. **Paint** — redraw pixels onto layers
3. **Composite** — combine layers and send to screen

Layout is expensive (affects everything). Paint is moderately expensive. Composite is cheap (done by the GPU).

```
Layout  →  Paint  →  Composite
(slow)     (medium)   (fast ⚡)
```

### The GPU-Accelerated Properties

Only two properties trigger **only compositing** — they're free to animate:

```css
transform: ...   /* Move, scale, rotate — no layout, no paint */
opacity: ...     /* Fade — no layout, no paint */
```

Animate these as much as you want — even on low-powered devices.

### Properties to Avoid Animating

```css
/* Triggers LAYOUT (most expensive — recalculates entire page) */
width, height, padding, margin, top, left, border-width, font-size

/* Triggers PAINT (moderately expensive) */
color, background-color, box-shadow, border-radius, outline
```

This doesn't mean never use them — it means use them thoughtfully, and test on real devices.

### The Replacement Strategy

| Instead of animating... | Animate this instead |
|---|---|
| `width` / `height` | `transform: scaleX()` / `scaleY()` |
| `top` / `left` | `transform: translateX()` / `translateY()` |
| `margin` | `transform: translate()` |
| `font-size` (for scale effect) | `transform: scale()` |

```css
/* ❌ Causes layout recalculation on every frame */
.button:hover { width: 120px; } /* was 100px */

/* ✅ GPU-only, silky smooth */
.button:hover { transform: scaleX(1.2); }
```

### `will-change` — Hinting to the Browser

Tell the browser in advance that a property will animate, so it can prepare a GPU layer:

```css
.animated-element {
  will-change: transform, opacity;
}
```

**Use sparingly!** `will-change` consumes GPU memory. Applying it to many elements can hurt performance rather than help it.

```css
/* ✅ Apply only on elements you know will animate */
.card {
  will-change: transform;  /* Only if this card definitely animates */
}

/* ❌ Don't do this */
* { will-change: transform; } /* Destroys performance */
```

---

## 13. Transition Direction — Different In and Out

Because transitions live on the element (not the trigger), you can define **different transitions for entering and leaving** a state.

```css
/* The "base" transition — used when LEAVING hover (mouse-out) */
.button {
  background: steelblue;
  transition: background 600ms ease-in; /* Slow fade back */
}

/* The "hover" transition — used when ENTERING hover (mouse-over) */
.button:hover {
  background: darkblue;
  transition: background 150ms ease-out; /* Quick snap in */
}
```

When hovering **in**: the `:hover` rule's transition is used → quick (150ms).  
When hovering **out**: the base rule's transition is used → slow (600ms).

This asymmetry is a classic UI polish trick — elements react quickly to your action but return gracefully.

### Practical Pattern: Removing Transition on Exit

```css
.tooltip {
  opacity: 0;
  transition: opacity 200ms ease-out; /* Fades IN */
}

.tooltip.is-visible {
  opacity: 1;
  transition: opacity 0ms; /* Disappears instantly */
}
```

The tooltip appears smoothly but vanishes instantly — useful when you don't want the fading-out tooltip to occlude other elements.

---

## 14. Common Real-World Patterns

### Pattern 1: Button Hover Effect

```css
.button {
  background: steelblue;
  color: white;
  padding: 10px 24px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition:
    background   200ms ease,
    transform    150ms ease,
    box-shadow   200ms ease;
}

.button:hover {
  background: #1a6fa8;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}

.button:active {
  transform: translateY(0px);
  box-shadow: none;
  transition-duration: 80ms; /* Snappy feedback on click */
}
```

---

### Pattern 2: Smooth Focus Ring for Inputs

```css
.input {
  border: 2px solid #ccc;
  border-radius: 6px;
  padding: 10px;
  outline: none;
  box-shadow: 0 0 0 0px rgba(0, 100, 255, 0);
  transition:
    border-color 200ms ease,
    box-shadow   200ms ease;
}

.input:focus {
  border-color: royalblue;
  box-shadow: 0 0 0 3px rgba(65, 105, 225, 0.3);
}
```

> The trick: `box-shadow` starts at `0px` spread, `0` opacity, and grows to `3px` spread, `0.3` opacity. This prevents a jarring jump.

---

### Pattern 3: Slide-In Navigation Menu

```css
.nav-menu {
  position: fixed;
  top: 0;
  left: 0;
  height: 100%;
  width: 280px;
  background: white;
  transform: translateX(-100%); /* Hidden off-screen */
  transition: transform 350ms cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 4px 0 24px rgba(0,0,0,0.15);
}

.nav-menu.is-open {
  transform: translateX(0);
}

/* Overlay behind the menu */
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  opacity: 0;
  visibility: hidden;
  transition:
    opacity    350ms ease,
    visibility 350ms;
}

.overlay.is-open {
  opacity: 1;
  visibility: visible;
}
```

---

### Pattern 4: Card Lift on Hover

```css
.card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  transition:
    transform    250ms ease-out,
    box-shadow   250ms ease-out;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 16px 32px rgba(0,0,0,0.12);
}
```

---

### Pattern 5: Smooth Accordion / Expand-Collapse

```css
/* Note: height: 0 → height: auto cannot be transitioned directly */
/* Use max-height as a workaround */

.accordion-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 400ms ease;
}

.accordion.is-open .accordion-content {
  max-height: 500px; /* Set higher than the content will ever be */
}
```

> **⚠️ Caveat:** The `max-height` trick works, but the easing feels slightly off because the transition goes from 0 to 500px but the content might only be 200px — the "ease-out" deceleration happens in the invisible range. For precise control, use JavaScript to calculate and set the actual `height`.

---

### Pattern 6: Toggle / Switch

```css
.switch-track {
  width: 48px;
  height: 28px;
  background: #ccc;
  border-radius: 14px;
  transition: background 200ms ease;
  position: relative;
  cursor: pointer;
}

.switch-thumb {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 22px;
  height: 22px;
  background: white;
  border-radius: 50%;
  transition: transform 200ms cubic-bezier(0.34, 1.56, 0.64, 1); /* Slight bounce */
  box-shadow: 0 1px 4px rgba(0,0,0,0.2);
}

.switch-track.is-on {
  background: #4caf50;
}

.switch-track.is-on .switch-thumb {
  transform: translateX(20px);
}
```

---

### Pattern 7: Underline Link Hover

```css
.link {
  text-decoration: none;
  color: royalblue;
  background-image: linear-gradient(royalblue, royalblue);
  background-size: 0% 2px;
  background-position: 0 100%;
  background-repeat: no-repeat;
  transition: background-size 250ms ease-out;
}

.link:hover {
  background-size: 100% 2px;
}
```

This draws an underline that slides in from the left on hover — much more interesting than `text-decoration`.

---

### Pattern 8: Staggered List Entrance

```css
.list-item {
  opacity: 0;
  transform: translateY(16px);
  transition:
    opacity   350ms ease-out,
    transform 350ms ease-out;
}

.list-item.is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger each item */
.list-item:nth-child(1) { transition-delay: 0ms;   }
.list-item:nth-child(2) { transition-delay: 80ms;  }
.list-item:nth-child(3) { transition-delay: 160ms; }
.list-item:nth-child(4) { transition-delay: 240ms; }
.list-item:nth-child(5) { transition-delay: 320ms; }
```

---

### Pattern 9: Smooth Color Theme Switch

```css
body {
  background-color: white;
  color: #111;
  transition:
    background-color 400ms ease,
    color            400ms ease;
}

body.dark-mode {
  background-color: #1a1a2e;
  color: #e0e0e0;
}
```

Add `dark-mode` to `<body>` via JavaScript and the entire page smoothly transitions.

---

### Pattern 10: `clip-path` Reveal

```css
.image {
  clip-path: inset(0 100% 0 0); /* Completely hidden (clipped from right) */
  transition: clip-path 600ms cubic-bezier(0.4, 0, 0.2, 1);
}

.image.is-visible {
  clip-path: inset(0 0% 0 0); /* Fully revealed */
}
```

---

## 15. Transitions vs Animations

Both create motion, but they serve different purposes.

| | `transition` | `@keyframes` animation |
|---|---|---|
| **Trigger** | Requires a state change | Can play automatically |
| **Direction** | A→B only | Can go A→B→C→D→A |
| **Loops** | Cannot loop | Can loop infinitely |
| **Control** | Limited (play/reverse) | Full (pause, delay, fill-mode) |
| **Complexity** | Simple two-state | Any complexity |
| **Use case** | UI feedback, hover, toggle | Loading spinners, sequences, attention |

### The Rule of Thumb

- **User triggers it?** → Use a transition
- **Plays on its own / loops / has multiple steps?** → Use `@keyframes` animation

```css
/* Transition: responds to user hover */
.button { transition: background 200ms; }
.button:hover { background: darkblue; }

/* Animation: plays automatically, no trigger needed */
@keyframes spin {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}
.spinner { animation: spin 1s linear infinite; }
```

---

## 16. Tips, Tricks & Gotchas

### ✅ Always Think About Accessibility

Some users have vestibular disorders and get physically ill from motion. Respect their system preference:

```css
/* Your normal transitions */
.button {
  transition: transform 250ms ease-out;
}

/* Disable motion for users who prefer it */
@media (prefers-reduced-motion: reduce) {
  .button {
    transition: none;
  }
}

/* Or globally: */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    transition-duration: 0.01ms !important;
    animation-duration:  0.01ms !important;
  }
}
```

> This is not optional. Motion can make your UI inaccessible. Always include a `prefers-reduced-motion` override.

### ⚠️ You Can't Transition From or To `auto`

```css
/* ❌ Does NOT work */
.box {
  height: 0;
  transition: height 300ms;
}
.box.open {
  height: auto; /* 'auto' is not a calculable value — no transition */
}
```

**Workarounds:**
1. Use `max-height` (Pattern 5 above) — simple but timing is imprecise
2. Use JavaScript to read `scrollHeight` and set explicit pixel height
3. Use CSS Grid trick:

```css
/* CSS Grid expand trick */
.wrapper {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 300ms ease;
}

.wrapper.is-open {
  grid-template-rows: 1fr;
}

.content {
  overflow: hidden; /* Required for the grid trick */
}
```

This is currently the cleanest pure-CSS solution for height: auto transitions.

### ⚠️ Transitions Don't Fire on Page Load

Transitions only trigger when a property **changes** after the element is rendered. If you apply a class to an element before it's painted, no transition occurs.

```javascript
// ❌ Applied before paint — no transition
element.classList.add('is-visible');

// ✅ Delay by one frame to ensure transition fires
requestAnimationFrame(() => {
  element.classList.add('is-visible');
});
```

### ✅ `transition: none` to Prevent Unwanted Transitions

Sometimes you need to instantly set a value (like repositioning an element before it animates in):

```css
.slider {
  transition: transform 400ms ease;
}

/* Temporarily disable transition to jump without animating */
.slider.no-transition {
  transition: none;
}
```

```javascript
slider.classList.add('no-transition');
slider.style.transform = 'translateX(-200%)'; // Jump instantly
slider.offsetHeight; // Force a reflow (flush the change)
slider.classList.remove('no-transition');
slider.style.transform = 'translateX(0)'; // Now this transition fires
```

### ✅ Chaining Transitions with Delay

Use delay to create sequential motion without JavaScript:

```css
.icon    { transition: transform 300ms ease 0ms; }
.label   { transition: opacity  200ms ease 100ms; } /* Starts after icon moves */
.counter { transition: opacity  200ms ease 200ms; } /* Starts last */
```

### ⚠️ `box-shadow` Performs Poorly at Scale

`box-shadow` triggers repaint on every frame. For hover effects on many cards, prefer faking depth with `filter: drop-shadow()` (which is composited) or the `opacity` trick:

```css
/* Trick: put shadow on ::after and fade it in */
.card { position: relative; }

.card::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  box-shadow: 0 16px 32px rgba(0,0,0,0.2);
  opacity: 0;
  transition: opacity 250ms ease; /* Opacity is GPU-accelerated! */
}

.card:hover::after {
  opacity: 1;
}
```

### ✅ Use DevTools to Debug Transitions

In Chrome DevTools:
1. Open the **Animations** panel (three-dot menu → More tools → Animations)
2. Trigger your transition
3. See the timing, easing, and duration visualized
4. Slow transitions down to 10% speed to inspect them frame-by-frame

---

## 17. Quick Reference Cheat Sheet

### The Four Properties

```css
transition-property:        background-color, transform;
transition-duration:        300ms;
transition-timing-function: ease-out;
transition-delay:           0ms;

/* Shorthand: property duration timing-function delay */
transition: background-color 300ms ease-out 0ms;

/* Multiple, one per line */
transition:
  transform  250ms ease-out,
  opacity    200ms ease,
  box-shadow 250ms ease-out;
```

### Timing Functions

```css
ease          /* Default. Fast start, slow end */
linear        /* Constant speed */
ease-in       /* Slow start, fast end */
ease-out      /* Fast start, slow end — use for entering elements */
ease-in-out   /* Slow-fast-slow — use for moving within screen */

cubic-bezier(0.4, 0, 0.2, 1)    /* Material Design */
cubic-bezier(0.34, 1.56, 0.64, 1) /* Bouncy */
```

### Safe Properties (GPU-accelerated)

```css
transform: translate, scale, rotate, skew
opacity
```

### The `display: none` Alternative

```css
/* Fade out + remove from accessibility */
.element {
  opacity: 0;
  visibility: hidden;
  transition: opacity 250ms ease, visibility 250ms;
}
.element.is-visible {
  opacity: 1;
  visibility: visible;
}
```

### Height: auto Workaround (Grid)

```css
.wrapper {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 300ms ease;
}
.wrapper.is-open { grid-template-rows: 1fr; }
.content { overflow: hidden; }
```

### Accessibility

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    transition-duration: 0.01ms !important;
    animation-duration:  0.01ms !important;
  }
}
```

### Duration Guidelines

```
150–200ms → Colors, opacity, small UI hints
200–350ms → Movement, transforms
250–400ms → Size changes, structural layout
300–500ms → Page-level, deliberate changes
> 500ms   → ⚠️ Likely too slow for most UI
```

### Patterns You'll Use 80% of the Time

```css
/* Button hover */
transition: background 200ms ease, transform 150ms ease;

/* Fade in/out */
transition: opacity 250ms ease, visibility 250ms;

/* Slide in from side */
transform: translateX(-100%); transition: transform 350ms ease-out;

/* Card lift */
transition: transform 250ms ease-out, box-shadow 250ms ease-out;

/* Focus ring */
transition: box-shadow 200ms ease, border-color 200ms ease;

/* Color theme */
transition: background-color 400ms ease, color 400ms ease;
```

---

## What to Practice Next

1. **Button with three states** — default, hover, active — each with different transitions
2. **Input focus ring** — smooth border and shadow on `:focus`
3. **Slide-in menu** — off-screen by default, slides in when a class is toggled via JavaScript
4. **Staggered list** — 5 items that fade+slide in one after another with `transition-delay`
5. **Dark mode toggle** — transition `background-color` and `color` on `<body>` smoothly
6. **The `prefers-reduced-motion` test** — enable it in your OS and verify all your transitions disable properly

Master these six and you'll have an intuitive feel for when and how to add motion that enhances rather than distracts. ✨
