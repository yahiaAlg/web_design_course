# CSS Animations: A Complete Beginner's Tutorial

> **Who is this for?** Someone who has read the transitions tutorial (or understands basic CSS) and wants to go further — creating multi-step motion, looping effects, and complex sequences that run without user interaction. By the end, you'll understand every animation property deeply and have a full library of real-world patterns to build from.

---

## Table of Contents

1. [Transitions vs Animations — Where We Left Off](#1-transitions-vs-animations)
2. [How CSS Animations Work — The Mental Model](#2-how-css-animations-work)
3. [`@keyframes` — Defining the Motion](#3-keyframes)
4. [The Eight Animation Properties](#4-the-eight-animation-properties)
5. [`animation-name` — Connecting to Keyframes](#5-animation-name)
6. [`animation-duration` — How Long One Cycle Takes](#6-animation-duration)
7. [`animation-timing-function` — Shape of Motion](#7-animation-timing-function)
8. [`animation-delay` — When to Start](#8-animation-delay)
9. [`animation-iteration-count` — How Many Times](#9-animation-iteration-count)
10. [`animation-direction` — Which Way to Play](#10-animation-direction)
11. [`animation-fill-mode` — What Happens Outside the Animation](#11-animation-fill-mode)
12. [`animation-play-state` — Pause and Resume](#12-animation-play-state)
13. [The `animation` Shorthand](#13-the-animation-shorthand)
14. [Running Multiple Animations](#14-running-multiple-animations)
15. [Triggering Animations with Classes](#15-triggering-animations-with-classes)
16. [Performance — Same Rules, Higher Stakes](#16-performance)
17. [Common Real-World Patterns](#17-common-real-world-patterns)
18. [Accessibility — `prefers-reduced-motion`](#18-accessibility)
19. [Tips, Tricks & Gotchas](#19-tips-tricks--gotchas)
20. [Quick Reference Cheat Sheet](#20-quick-reference-cheat-sheet)

---

## 1. Transitions vs Animations

Before diving in, let's be precise about when to reach for each tool.

| | Transition | Animation |
|---|---|---|
| **Requires a trigger?** | Yes — a state change | No — plays automatically |
| **States** | Two (A → B) | Unlimited (A → B → C → ...) |
| **Loops** | No | Yes (`infinite` or N times) |
| **Plays on page load?** | No | Yes |
| **Can pause/resume?** | No | Yes |
| **Direction control** | Reverses automatically | Full control |
| **Code location** | One property on element | `@keyframes` block + property |

**The rule:**
- User interaction triggers it → **transition**
- Plays automatically, loops, or has multiple steps → **animation**

---

## 2. How CSS Animations Work

A CSS animation has two separate pieces that you write in different places:

**Piece 1 — The `@keyframes` rule:** Defines *what* changes and *when* during one cycle.

**Piece 2 — The `animation` properties:** Applied to an element, these say *how* to play the keyframes (duration, speed, loops, etc.).

```css
/* Piece 1: Define the motion */
@keyframes slide-in {
  from { transform: translateX(-100%); }
  to   { transform: translateX(0);     }
}

/* Piece 2: Apply it to an element */
.banner {
  animation: slide-in 500ms ease-out;
}
```

When the browser renders `.banner`, it immediately starts playing the `slide-in` keyframes over `500ms`.

### The Timeline Mental Model

Think of `@keyframes` as a timeline from `0%` to `100%`. You place CSS property values at points along that timeline, and the browser smoothly interpolates between them:

```
0% ─────────── 50% ─────────── 100%
│              │                │
opacity: 0    opacity: 1       opacity: 0
translateY(20px)  translateY(0)  translateY(-10px)
```

---

## 3. `@keyframes`

The `@keyframes` rule defines the steps of your animation.

### Basic Syntax

```css
@keyframes animation-name {
  from { /* starting state */ }
  to   { /* ending state */   }
}
```

`from` is an alias for `0%`, `to` is an alias for `100%`.

### Using Percentages

For more than two steps, use percentages:

```css
@keyframes pulse {
  0%   { transform: scale(1);    }
  50%  { transform: scale(1.05); }
  100% { transform: scale(1);    }
}
```

### Multiple Properties at Once

Each keyframe can change as many properties as you want:

```css
@keyframes entrance {
  0% {
    opacity: 0;
    transform: translateY(30px) scale(0.95);
    filter: blur(4px);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
    filter: blur(0px);
  }
}
```

### Multiple Stops on One Line

Comma-separate keyframe selectors to apply the same state to multiple points:

```css
@keyframes blink {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0; }
}
```

This is cleaner than repeating the same declaration.

### Keyframes Don't Need to Be Contiguous

You can leave gaps — the browser interpolates across them:

```css
@keyframes bounce {
  0%   { transform: translateY(0);    }
  /* 1%–59% is interpolated automatically */
  60%  { transform: translateY(-20px); }
  /* 61%–79% is interpolated automatically */
  80%  { transform: translateY(-10px); }
  100% { transform: translateY(0);    }
}
```

### `@keyframes` Placement

`@keyframes` can be defined anywhere in your CSS — before or after the rule that uses it. It's common to group them at the bottom of your stylesheet.

### Naming Conventions

```css
/* ✅ Descriptive names — say what the animation does */
@keyframes fade-in       { }
@keyframes slide-up      { }
@keyframes spin          { }
@keyframes shake         { }
@keyframes pulse         { }

/* ❌ Vague names */
@keyframes animation1    { }
@keyframes myAnim        { }
```

---

## 4. The Eight Animation Properties

CSS animations have **eight** properties (transitions only have four):

| Property | Controls | Default |
|---|---|---|
| `animation-name` | Which `@keyframes` to use | `none` |
| `animation-duration` | How long one cycle takes | `0s` |
| `animation-timing-function` | Shape of motion | `ease` |
| `animation-delay` | Wait before starting | `0s` |
| `animation-iteration-count` | How many times to play | `1` |
| `animation-direction` | Which way to play | `normal` |
| `animation-fill-mode` | State outside the animation | `none` |
| `animation-play-state` | Running or paused | `running` |

The minimum required are `animation-name` and `animation-duration`. Without a duration greater than `0s`, nothing moves.

---

## 5. `animation-name`

Points to a `@keyframes` rule by its name.

```css
@keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
@keyframes fade { from { opacity: 0; } to { opacity: 1; } }

.spinner { animation-name: spin; }
.hero    { animation-name: fade; }
```

Setting `animation-name: none` removes any animation:

```css
.paused-element { animation-name: none; } /* Disables the animation entirely */
```

---

## 6. `animation-duration`

How long one full cycle of the animation takes.

```css
animation-duration: 300ms;   /* 0.3 seconds */
animation-duration: 1s;      /* 1 second */
animation-duration: 2.5s;    /* 2.5 seconds */
```

### Duration Guidelines for Animations

| Animation type | Range | Notes |
|---|---|---|
| Micro feedback (shake, flash) | 200–400ms | Fast and snappy |
| Entrance / exit | 300–600ms | Deliberate but not slow |
| Attention (pulse, bounce) | 600ms–1.2s | Room to breathe |
| Looping ambient (float, breathe) | 2–6s | Slow and peaceful |
| Loading spinner | 0.8–1.2s per loop | Fast enough to feel active |

---

## 7. `animation-timing-function`

Identical to `transition-timing-function`. Controls the speed curve *within each keyframe interval*.

```css
animation-timing-function: ease;          /* Default */
animation-timing-function: linear;        /* Constant — great for spinners */
animation-timing-function: ease-in;
animation-timing-function: ease-out;
animation-timing-function: ease-in-out;
animation-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1); /* Bouncy */
animation-timing-function: steps(8, end); /* Discrete steps */
```

### Per-Keyframe Timing

You can set the timing function *inside* a keyframe to change how the motion moves between that step and the next:

```css
@keyframes bounce {
  0%   { transform: translateY(0);     animation-timing-function: ease-in; }
  50%  { transform: translateY(-40px); animation-timing-function: ease-out; }
  100% { transform: translateY(0);     }
}
```

This makes the ball accelerate going up (`ease-in` from 0→50%) and decelerate landing (`ease-out` from 50→100%). Far more natural than a single timing function for the whole animation.

### `steps()` for Sprite Animations

`steps()` creates frame-by-frame animation — essential for sprite sheets:

```css
@keyframes walk {
  from { background-position: 0px; }
  to   { background-position: -800px; } /* 8 frames × 100px each */
}

.character {
  width: 100px;
  height: 100px;
  background-image: url('sprite-sheet.png');
  animation: walk 0.8s steps(8) infinite;
}
```

---

## 8. `animation-delay`

Waits before the animation starts. Same units as duration.

```css
animation-delay: 0s;      /* Start immediately (default) */
animation-delay: 500ms;   /* Wait 500ms, then start */
animation-delay: 2s;      /* Wait 2 seconds */
```

### Negative Delays — Starting Mid-Animation

A negative delay starts the animation as if it already began playing:

```css
animation-delay: -1s;
/* A 3s animation with -1s delay plays as if 1 second has already passed */
/* You join the animation 1/3 of the way through */
```

This is extremely useful for **staggered looping animations** that should feel like they're already in progress when the page loads:

```css
.wave-dot:nth-child(1) { animation-delay: 0s;    }
.wave-dot:nth-child(2) { animation-delay: -0.4s; }  /* Already 0.4s in */
.wave-dot:nth-child(3) { animation-delay: -0.8s; }  /* Already 0.8s in */
```

Without negative delay, all dots start together on page load and look robotic. With negative delay, they appear to already be in motion — natural and fluid.

---

## 9. `animation-iteration-count`

How many times the animation plays.

```css
animation-iteration-count: 1;        /* Default — plays once */
animation-iteration-count: 3;        /* Plays three times */
animation-iteration-count: infinite; /* Loops forever */
animation-iteration-count: 0.5;      /* Plays half the animation, stops */
animation-iteration-count: 2.5;      /* 2 full cycles + half a cycle */
```

### When to Use `infinite`

Use `infinite` for ambient effects that should run continuously:
- Loading spinners
- Pulsing indicators ("live" dots)
- Floating/breathing backgrounds
- Scrolling marquees

**Avoid** `infinite` for:
- Entrance animations (play once and stop)
- Attention-seeking effects (shake, bounce) — run once or a few times only

---

## 10. `animation-direction`

Controls which way the keyframes play — forward, backward, or alternating.

```css
animation-direction: normal;            /* Default: 0% → 100% each cycle */
animation-direction: reverse;           /* 100% → 0% each cycle */
animation-direction: alternate;         /* 0%→100%, then 100%→0%, then 0%→100%... */
animation-direction: alternate-reverse; /* 100%→0%, then 0%→100%, then... */
```

### `alternate` — The Smooth Loop Trick

`alternate` is the key to smooth loops. Without it, a looping animation jumps back to the start each cycle:

```css
/* ❌ Jumps at the end of each cycle */
@keyframes move {
  from { transform: translateX(0);     }
  to   { transform: translateX(100px); }
}
.box { animation: move 1s linear infinite; }
/* Plays: 0→100px, SNAP back to 0, 0→100px, SNAP... */

/* ✅ Smooth back-and-forth */
.box { animation: move 1s linear infinite alternate; }
/* Plays: 0→100px, 100px→0, 0→100px, ... no snapping */
```

### Visualizing All Four Directions

```
normal:            0% ──────────► 100%   (repeats from 0%)
reverse:           100% ◄────────── 0%   (repeats from 100%)
alternate:         0% ──► 100% ◄── 0%   (smooth back-and-forth)
alternate-reverse: 100% ◄── 0% ──► 100% (starts reversed, then alternates)
```

---

## 11. `animation-fill-mode`

This is the property beginners struggle with most. It controls what CSS values the element holds **before** the animation starts and **after** it ends.

By default (`fill-mode: none`), the animation plays and the element snaps back to its pre-animation styles. This is often not what you want.

```css
animation-fill-mode: none;      /* Default: element returns to original styles */
animation-fill-mode: forwards;  /* Holds the final keyframe (100%) after ending */
animation-fill-mode: backwards; /* Applies the first keyframe (0%) during delay */
animation-fill-mode: both;      /* Applies both forwards and backwards rules */
```

### `forwards` — The Most Common

Without `forwards`, a fade-in animation is useless — the element fades in, then snaps back to invisible:

```css
@keyframes fade-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}

/* ❌ Fades in, then snaps back to whatever opacity was before */
.element { animation: fade-in 500ms ease-out; }

/* ✅ Fades in and STAYS visible */
.element { animation: fade-in 500ms ease-out forwards; }
```

`forwards` makes the element **retain the final keyframe values** after the animation completes.

### `backwards` — For Delayed Animations

Without `backwards`, there's a jarring "before" state during the delay period:

```css
@keyframes slide-in {
  from { transform: translateX(-50px); opacity: 0; }
  to   { transform: translateX(0);     opacity: 1; }
}

/* Without backwards: element is VISIBLE for 500ms, then suddenly
   becomes invisible and slides in */
.element {
  animation: slide-in 400ms ease-out 500ms;
}

/* With backwards: element starts at the FROM state during the delay
   (invisible and offset), then smoothly animates */
.element {
  animation: slide-in 400ms ease-out 500ms backwards;
}
```

### `both` — Usually What You Want

`both` combines `forwards` and `backwards`. Use it as your default whenever delay or a one-shot animation is involved:

```css
.element {
  animation: slide-in 400ms ease-out 200ms both;
  /*                                         ↑ applies from-state during delay,
                                               holds to-state after completion */
}
```

### Visualizing Fill Mode

```
With delay of 500ms and duration of 400ms:

Timeline: |──500ms delay──|──400ms anim──|────after────|

fill-mode: none
           [original CSS]  [0%→→→→→100%] [original CSS] ← snaps back

fill-mode: forwards
           [original CSS]  [0%→→→→→100%] [holds 100%]   ← holds end

fill-mode: backwards
           [holds 0%]      [0%→→→→→100%] [original CSS] ← starts at from

fill-mode: both
           [holds 0%]      [0%→→→→→100%] [holds 100%]   ← best of both
```

---

## 12. `animation-play-state`

Pauses and resumes the animation in place.

```css
animation-play-state: running; /* Default */
animation-play-state: paused;  /* Freezes the animation at its current position */
```

### Pause on Hover

A common UX pattern — pause a rotating carousel or auto-playing animation when the user hovers:

```css
.carousel {
  animation: scroll 20s linear infinite;
}

.carousel:hover {
  animation-play-state: paused; /* Pause exactly where it is */
}
```

Unlike removing the animation entirely, `paused` keeps the element in its current animated state and resumes from the same point when hover ends.

### Controlling with JavaScript

```javascript
element.style.animationPlayState = 'paused';
element.style.animationPlayState = 'running';

// Or via class
element.classList.add('is-paused');
```

```css
.is-paused { animation-play-state: paused; }
```

---

## 13. The `animation` Shorthand

All eight properties in one declaration:

```css
animation: [name] [duration] [timing-function] [delay] [iteration-count] [direction] [fill-mode] [play-state];
```

```css
/* Full example */
animation: slide-in 400ms ease-out 200ms 1 normal both running;

/* Minimal — name and duration only */
animation: fade-in 300ms;

/* Common — name, duration, easing, fill-mode */
animation: fade-in 300ms ease-out forwards;

/* Looping — name, duration, timing, iteration, direction */
animation: spin 1s linear infinite;

/* With delay and fill */
animation: slide-up 500ms ease-out 100ms both;
```

### Order Matters for Time Values

Like transitions, when two time values appear, the **first is always duration** and the **second is always delay**:

```css
animation: fade-in 300ms 500ms; /* 300ms duration, 500ms delay */
animation: fade-in 500ms 300ms; /* 500ms duration, 300ms delay — different! */
```

### Shorthand Tips

You can omit any value that matches its default — but be careful with order:

```css
/* These are equivalent */
animation: spin 1s linear 0s infinite normal none running;
animation: spin 1s linear infinite;
```

---

## 14. Running Multiple Animations

Comma-separate to apply several animations simultaneously:

```css
.element {
  animation:
    fade-in   300ms ease-out forwards,
    slide-up  300ms ease-out forwards,
    pulse     2s    ease-in-out 300ms infinite;
}
```

Each gets its own full set of properties. The element fades in, slides up, and pulses — all at once (though the pulse waits 300ms for the entrance to finish).

### Staggered Entrance of Multiple Elements

```css
/* Same animation, different delays per element */
.item { animation: fade-up 500ms ease-out both; }

.item:nth-child(1) { animation-delay: 0ms;   }
.item:nth-child(2) { animation-delay: 100ms; }
.item:nth-child(3) { animation-delay: 200ms; }
.item:nth-child(4) { animation-delay: 300ms; }
.item:nth-child(5) { animation-delay: 400ms; }
```

For long dynamic lists (unknown number of items), use CSS custom properties set by JavaScript:

```javascript
items.forEach((item, i) => {
  item.style.setProperty('--delay', `${i * 100}ms`);
});
```

```css
.item {
  animation: fade-up 500ms ease-out both;
  animation-delay: var(--delay, 0ms);
}
```

---

## 15. Triggering Animations with Classes

Animations start immediately when an element is rendered with `animation-name` set. To control *when* they start, conditionally apply the animation via a class:

```css
/* No animation by default */
.box { opacity: 0; }

/* Animation only when this class is present */
.box.is-animating {
  animation: fade-in 400ms ease-out forwards;
}
```

```javascript
// Trigger from JS
element.classList.add('is-animating');
```

### Replaying an Animation

Once an animation completes, it won't replay just because you add the class again. To replay:

```javascript
// Method 1: Remove class, force reflow, re-add class
element.classList.remove('is-animating');
void element.offsetWidth; // Forces a reflow — flushes the class removal
element.classList.add('is-animating');

// Method 2: Use the Web Animations API
element.getAnimations().forEach(anim => {
  anim.cancel();
  anim.play();
});
```

### The `animation` Event API

CSS animations fire JavaScript events you can listen to:

```javascript
element.addEventListener('animationstart',     (e) => console.log('Started', e.animationName));
element.addEventListener('animationend',       (e) => console.log('Ended',   e.animationName));
element.addEventListener('animationiteration', (e) => console.log('Loop',    e.animationName));
```

`animationend` is particularly useful — remove an entrance animation class after it completes so the element returns to normal CSS control:

```javascript
element.addEventListener('animationend', () => {
  element.classList.remove('is-animating');
});
```

---

## 16. Performance

The same GPU rules from the transitions tutorial apply — with even higher stakes because animations run continuously.

### The Golden Rule

**Animate only `transform` and `opacity`.** Everything else risks dropping frames.

```css
/* ✅ GPU-composited — smooth on any device */
@keyframes float {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(-12px); }
}

@keyframes fade {
  from { opacity: 0; }
  to   { opacity: 1; }
}

/* ❌ Triggers layout on every frame — janky on low-end devices */
@keyframes expand {
  from { width: 100px; }
  to   { width: 200px; }
}
```

### `will-change` for Animations

For elements with continuously looping animations, `will-change` hints to the browser to promote them to their own GPU layer upfront:

```css
.spinner {
  will-change: transform;
  animation: spin 1s linear infinite;
}
```

Remove `will-change` after the animation ends (if applicable):

```javascript
element.addEventListener('animationend', () => {
  element.style.willChange = 'auto';
});
```

### Checking for Dropped Frames

In Chrome DevTools:
1. Open **Performance** panel
2. Click Record, trigger your animation, stop recording
3. Look for red bars above the frames — those are dropped frames (jank)
4. **Rendering** tab → check "Paint flashing" to see what's repainting

---

## 17. Common Real-World Patterns

### Pattern 1: Fade In (Page / Section Entrance)

```css
@keyframes fade-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}

.page-content {
  animation: fade-in 600ms ease-out both;
}
```

---

### Pattern 2: Slide Up Entrance (Cards, Modals, Toasts)

```css
@keyframes slide-up {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  animation: slide-up 400ms ease-out both;
}
```

---

### Pattern 3: Loading Spinner

```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.spinner {
  width: 32px;
  height: 32px;
  border: 3px solid rgba(0, 0, 0, 0.1);
  border-top-color: royalblue;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}
```

---

### Pattern 4: Pulsing / Breathing Effect (Live Indicator, CTA)

```css
@keyframes pulse {
  0%, 100% { transform: scale(1);    opacity: 1;   }
  50%       { transform: scale(1.08); opacity: 0.8; }
}

.live-dot {
  width: 10px;
  height: 10px;
  background: #e74c3c;
  border-radius: 50%;
  animation: pulse 1.5s ease-in-out infinite;
}
```

---

### Pattern 5: Ripple Ring (Radar / Sonar)

```css
@keyframes ripple {
  0% {
    transform: scale(1);
    opacity: 0.6;
  }
  100% {
    transform: scale(2.5);
    opacity: 0;
  }
}

.beacon {
  position: relative;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: royalblue;
}

.beacon::before,
.beacon::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: royalblue;
  animation: ripple 2s ease-out infinite;
}

.beacon::after {
  animation-delay: -1s; /* Already 1s in — offset for constant rhythm */
}
```

---

### Pattern 6: Shake / Error Feedback

```css
@keyframes shake {
  0%, 100% { transform: translateX(0);    }
  15%       { transform: translateX(-8px); }
  30%       { transform: translateX(8px);  }
  45%       { transform: translateX(-6px); }
  60%       { transform: translateX(6px);  }
  75%       { transform: translateX(-4px); }
  90%       { transform: translateX(4px);  }
}

.input.has-error {
  animation: shake 500ms ease-out;
  border-color: #e74c3c;
}
```

---

### Pattern 7: Skeleton Loading Screen

```css
@keyframes shimmer {
  from { background-position: -200% 0; }
  to   { background-position:  200% 0; }
}

.skeleton {
  background: linear-gradient(
    90deg,
    #f0f0f0 25%,
    #e0e0e0 50%,
    #f0f0f0 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s linear infinite;
  border-radius: 4px;
}

.skeleton-title {
  height: 24px;
  width: 60%;
  margin-bottom: 12px;
}

.skeleton-text {
  height: 14px;
  width: 100%;
  margin-bottom: 8px;
}
```

---

### Pattern 8: Typewriter Effect

```css
@keyframes typing {
  from { width: 0; }
  to   { width: 24ch; } /* Match character count */
}

@keyframes blink-cursor {
  0%, 100% { border-right-color: transparent; }
  50%       { border-right-color: #333; }
}

.typewriter {
  white-space: nowrap;
  overflow: hidden;
  border-right: 2px solid #333;
  width: 0;
  animation:
    typing        3s    steps(24) 500ms forwards,
    blink-cursor  0.7s  step-end  infinite;
}
```

---

### Pattern 9: Floating / Levitating (Ambient Loop)

```css
@keyframes float {
  0%, 100% { transform: translateY(0)   rotate(-1deg); }
  50%       { transform: translateY(-14px) rotate(1deg);  }
}

.floating-icon {
  animation: float 4s ease-in-out infinite;
  will-change: transform;
}
```

---

### Pattern 10: Staggered List Entrance

```css
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.list-item {
  animation: fade-up 400ms ease-out both;
}

.list-item:nth-child(1)  { animation-delay: 0ms;   }
.list-item:nth-child(2)  { animation-delay: 80ms;  }
.list-item:nth-child(3)  { animation-delay: 160ms; }
.list-item:nth-child(4)  { animation-delay: 240ms; }
.list-item:nth-child(5)  { animation-delay: 320ms; }
```

---

### Pattern 11: Attention — Bounce on Entry

```css
@keyframes bounce-in {
  0%   { transform: scale(0.3);  opacity: 0; }
  50%  { transform: scale(1.05); opacity: 1; }
  70%  { transform: scale(0.95); }
  85%  { transform: scale(1.02); }
  100% { transform: scale(1);    }
}

.modal {
  animation: bounce-in 500ms cubic-bezier(0.34, 1.56, 0.64, 1) both;
}
```

---

### Pattern 12: Scroll-Triggered Reveal (with Intersection Observer)

```css
@keyframes reveal {
  from {
    opacity: 0;
    transform: translateY(32px);
    filter: blur(4px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0);
  }
}

.reveal-on-scroll {
  opacity: 0; /* Hidden by default */
}

.reveal-on-scroll.is-visible {
  animation: reveal 600ms ease-out both;
}
```

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('is-visible');
      observer.unobserve(entry.target); // Only animate once
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.reveal-on-scroll').forEach(el => observer.observe(el));
```

---

### Pattern 13: Progress Bar

```css
@keyframes progress {
  from { width: 0%; }
  to   { width: var(--progress, 70%); }
}

.progress-bar {
  height: 8px;
  background: royalblue;
  border-radius: 4px;
  animation: progress 1s ease-out both;
}
```

```html
<div class="progress-bar" style="--progress: 75%"></div>
```

---

### Pattern 14: CSS Counter / Odometer (Number Count-Up)

```css
@keyframes count-up {
  from { counter-increment: count 0;    }
  to   { counter-increment: count 100; }
}

/* Note: For precise number animations, use JavaScript's
   requestAnimationFrame or a library — CSS counters are limited.
   But for visual effect, filter: blur pulse works great: */

@keyframes number-entrance {
  0%   { transform: translateY(100%); opacity: 0; }
  60%  { transform: translateY(-5%); }
  100% { transform: translateY(0);    opacity: 1; }
}

.stat-number {
  animation: number-entrance 600ms ease-out both;
}
```

---

## 18. Accessibility

Animations can be beautiful — or they can be a serious problem for users with vestibular disorders, epilepsy, or attention-sensitive conditions. Always respect motion preferences.

### `prefers-reduced-motion`

This media query detects the user's OS-level "Reduce Motion" setting:

```css
/* Default: animations on */
.spinner {
  animation: spin 1s linear infinite;
}

/* When user prefers reduced motion: disable or substitute */
@media (prefers-reduced-motion: reduce) {
  .spinner {
    animation: none;
    /* Or replace with a simple opacity pulse: */
    opacity: 0.5;
  }
}
```

### The Global Reset

The safest approach — include this in every project:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration:        0.01ms !important;
    animation-iteration-count: 1      !important;
    transition-duration:       0.01ms !important;
    scroll-behavior:           auto   !important;
  }
}
```

This disables all motion globally. The `0.01ms` (instead of `0s`) ensures `animationend` events still fire, so JS that depends on them doesn't break.

### Motion-Safe Variant

Alternatively, put your animations inside a `prefers-reduced-motion: no-preference` query. This "opt-in to motion" approach is safer — if the query isn't supported, no animation plays:

```css
@media (prefers-reduced-motion: no-preference) {
  .hero {
    animation: slide-up 500ms ease-out both;
  }
}
```

### What to Keep Even for Reduced Motion

Not all motion is bad. Users with reduced motion preferences still benefit from:
- Instant opacity changes (no transform/movement)
- Non-looping, single-frame state changes
- Slow, subtle transitions under ~100ms

```css
@media (prefers-reduced-motion: reduce) {
  .button:hover {
    transition: background-color 100ms ease; /* Keep color, remove movement */
  }
  .spinner {
    animation: fade-pulse 2s ease infinite; /* Gentle pulse instead of spin */
  }
}

@keyframes fade-pulse {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.5; }
}
```

> **This is not optional.** Spinning, bouncing, and flashing content can cause physical symptoms in sensitive users. Always include `prefers-reduced-motion` support.

---

## 19. Tips, Tricks & Gotchas

### ✅ Use `both` as Your Default `fill-mode`

For almost any one-shot animation (entrance, exit, attention), `animation-fill-mode: both` is the right default. It prevents the jarring before-and-after flash:

```css
.animated-element {
  animation: fade-up 400ms ease-out both; /* Just always add 'both' */
}
```

### ⚠️ Animations Override Transitions

If an element has both a `transition` and an `animation` changing the same property, the animation wins:

```css
.box {
  transition: transform 200ms; /* This will be overridden... */
  animation: slide-in 400ms forwards; /* ...by this, while it runs */
}
```

After the animation ends (and `fill-mode: forwards` holds the value), the transition takes back over.

### ⚠️ `display: none` Kills Animations

You cannot animate an element with `display: none` — it's not rendered. Use `opacity` + `visibility` instead, or toggle `display` after the animation completes via `animationend`:

```javascript
element.addEventListener('animationend', () => {
  element.style.display = 'none';
});
element.style.animation = 'fade-out 300ms ease forwards';
```

### ✅ `animation-composition` (Modern)

A newer property that controls how multiple animations that affect the same property combine:

```css
animation-composition: replace;   /* Default: later animations replace earlier */
animation-composition: add;       /* Values are added together */
animation-composition: accumulate; /* Accumulates across iterations */
```

### ✅ Debugging Animations in DevTools

**Chrome DevTools Animations Panel:**
1. Open DevTools → three-dot menu → More tools → **Animations**
2. Trigger your animation
3. See the full timeline, duration, delay, easing
4. Drag the scrubber to inspect any frame
5. Change playback speed to 10% or 25% for slow-motion inspection
6. Click the refresh icon to replay captured animations

### ✅ Variable-Driven Animations

CSS custom properties work inside `@keyframes`, enabling flexible, reusable animations:

```css
@keyframes slide {
  from { transform: translateX(var(--from, -100px)); }
  to   { transform: translateX(var(--to,  0px));     }
}

.slide-left  { --from: -200px; animation: slide 400ms ease-out both; }
.slide-right { --from:  200px; animation: slide 400ms ease-out both; }
.slide-up    { --from: -200px; animation: slide 400ms ease-out both; }
```

> **⚠️ Note:** Custom properties inside `@keyframes` are resolved at the time the animation runs, on the element itself — so you can set them on the element and they'll be picked up by the keyframes.

### ⚠️ The Animation Restart Problem

Adding a class that triggers an already-running animation won't restart it. Use the reflow trick:

```javascript
element.classList.remove('animate');
void element.offsetHeight; // Force reflow
element.classList.add('animate');
```

### ✅ Easing Per-Keyframe is Powerful

Don't forget you can set `animation-timing-function` inside individual keyframes — it controls the easing from that keyframe to the *next* one:

```css
@keyframes realistic-bounce {
  0%   { transform: translateY(0);    animation-timing-function: ease-in;   }
  40%  { transform: translateY(-60px); animation-timing-function: ease-out;  }
  70%  { transform: translateY(0);    animation-timing-function: ease-in;   }
  85%  { transform: translateY(-20px); animation-timing-function: ease-out;  }
  100% { transform: translateY(0); }
}
```

### ✅ Separate Choreography from Styling

Keep `@keyframes` rules in a dedicated `animations.css` file in large projects. Separating choreography from component styles makes both easier to maintain.

```
styles/
  components/
    button.css
    card.css
  animations.css   ← all @keyframes live here
  base.css
```

### ⚠️ Too Many Simultaneous Animations

Having dozens of elements all animating simultaneously (especially looping) can degrade performance — even with `transform`-only animations. Use `IntersectionObserver` to only animate elements in the viewport:

```javascript
const observer = new IntersectionObserver(entries => {
  entries.forEach(el => {
    el.target.style.animationPlayState =
      el.isIntersecting ? 'running' : 'paused';
  });
});
```

---

## 20. Quick Reference Cheat Sheet

### The `@keyframes` Syntax

```css
@keyframes name {
  from  { /* 0% state */   }
  50%   { /* mid state */  }
  to    { /* 100% state */ }
}

/* Multiple selectors for same state */
@keyframes name {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0; }
}
```

### The Eight Properties

```css
animation-name:             fade-in;
animation-duration:         400ms;
animation-timing-function:  ease-out;
animation-delay:            200ms;
animation-iteration-count:  1;           /* or infinite */
animation-direction:        normal;      /* reverse | alternate | alternate-reverse */
animation-fill-mode:        both;        /* none | forwards | backwards | both */
animation-play-state:       running;     /* paused */
```

### The Shorthand

```css
/* name | duration | easing | delay | iterations | direction | fill | play-state */
animation: fade-in 400ms ease-out 200ms 1 normal both running;

/* Common patterns */
animation: fade-in  400ms ease-out both;           /* One-shot entrance */
animation: spin     1s    linear   infinite;        /* Looping */
animation: slide-up 500ms ease-out 100ms both;     /* Delayed entrance */
animation: pulse    2s    ease-in-out infinite alternate; /* Breathing */
```

### Fill Mode Visual Guide

```
fill-mode: none       → Original → [animates] → Original  (snaps back)
fill-mode: forwards   → Original → [animates] → Holds 100%
fill-mode: backwards  → Holds 0% → [animates] → Original
fill-mode: both       → Holds 0% → [animates] → Holds 100% ← use this
```

### Direction Visual Guide

```
normal:            0% ──────────► 100%  (each loop)
reverse:           100% ◄────────── 0%  (each loop)
alternate:         0% ──► 100% ◄── 0%  ← smooth loops, use this
alternate-reverse: 100% ◄── 0% ──► 100%
```

### GPU-Safe Properties

```css
transform: translate, scale, rotate, skew  /* Always use these */
opacity                                     /* Always use these */

/* Avoid animating: width, height, top, left, margin, padding, font-size */
```

### Accessibility

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration:        0.01ms !important;
    animation-iteration-count: 1      !important;
    transition-duration:       0.01ms !important;
  }
}
```

### Patterns You'll Use 80% of the Time

```css
/* Fade in */
@keyframes fade-in { from { opacity: 0; } to { opacity: 1; } }
animation: fade-in 400ms ease-out both;

/* Slide up */
@keyframes slide-up {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
animation: slide-up 400ms ease-out both;

/* Spinner */
@keyframes spin { to { transform: rotate(360deg); } }
animation: spin 0.8s linear infinite;

/* Pulse */
@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50%       { transform: scale(1.05); }
}
animation: pulse 1.5s ease-in-out infinite;

/* Shimmer skeleton */
@keyframes shimmer {
  from { background-position: -200% 0; }
  to   { background-position:  200% 0; }
}
```

---

## What to Practice Next

1. **Spinner** — build a loading spinner with a `spin` keyframe and `linear infinite`
2. **Entrance sequence** — create a hero section where the heading, subtext, and button each slide up with a staggered `animation-delay`
3. **Skeleton screen** — build a fake loading card using the shimmer pattern
4. **Scroll reveal** — combine `IntersectionObserver` with a `fade-up` animation
5. **Shake validation** — add a `shake` animation that fires when a form submits with empty fields
6. **Reduced motion** — enable "Reduce Motion" in your OS settings and verify your page degrades gracefully

Master these six and you'll have both the technical skill and the design intuition to add animation that genuinely improves your interfaces — rather than just showing off. 🎬
