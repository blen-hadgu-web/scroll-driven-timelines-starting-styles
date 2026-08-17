# Scroll-Driven Timelines & Starting-Style Transitions

An interactive editorial layout demonstrating native, hardware-accelerated **CSS Scroll-Driven Animations** (`animation-timeline: scroll()` and `view()`) alongside the cutting-edge **`@starting-style`** declarative transition rule.

This project delivers smooth, 120Hz-ready visual motion calculated directly on the browser's GPU compositor thread—completely eliminating heavy JavaScript scroll listeners and runtime frame drops.

## Live Website

`https://blen-hadgu-web.github.io/scroll-driven-timelines-starting-styles/`

## Public Repository

`https://github.com/blen-hadgu-web/scroll-driven-timelines-starting-styles`

## Project Structure

```text
scroll-driven-timelines-starting-styles/
├── .nojekyll
├── favicon.svg
├── index.html
├── styles.css
├── README.md
└── TESTING-CHECKLIST.md
```

## Run Locally

No package manager, build step, CSS preprocessor, or JavaScript library is required.

1. Download or clone this repository.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Alternatively, launch with VS Code Live Server.

---

## Technical Architecture & Blueprint

### Phase 1: Global Scroll-Tracker Progress Bar

A fixed top progress indicator (`.scroll-tracker`) expands horizontally from `scaleX(0)` to `scaleX(1)` linked directly to the root scroll timeline:

```css
.scroll-tracker {
  position: fixed;
  inset-block-start: 0;
  inset-inline-start: 0;
  inline-size: 100%;
  block-size: 0.35rem;
  background: linear-gradient(
    90deg,
    var(--color-primary),
    var(--color-secondary),
    var(--color-accent)
  );
  transform-origin: 0 50%;
  z-index: 1000;
  pointer-events: none;
}

@supports (animation-timeline: scroll()) {
  .scroll-tracker {
    animation: scale-tracker auto linear both;
    animation-timeline: scroll(root);
  }
}

@keyframes scale-tracker {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}
```

### Phase 2: Scroll-Reveal Image Effects via `view()`

The image container (`.reveal-figure`) fades in and scales smoothly as it crosses into the viewport using a view progress timeline:

```css
@keyframes reveal-image {
  from {
    opacity: 0;
    transform: translateY(2.5rem) scale(0.93);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@supports (animation-timeline: view()) {
  .reveal-figure {
    animation: reveal-image auto linear both;
    animation-timeline: view();
    animation-range: entry 15% cover 35%;
  }
}
```

### Phase 3: Declarative Entrance Transitions with `@starting-style`

The newsletter card (`.signup-widget`) transitions smoothly on initial render from an initial pre-render state without any JavaScript animation classes:

```css
.signup-widget {
  opacity: 1;
  transform: translateY(0) scale(1);
  transition: opacity 0.85s cubic-bezier(0.16, 1, 0.3, 1),
              transform 0.85s cubic-bezier(0.16, 1, 0.3, 1),
              box-shadow 0.3s ease;

  /* Declarative First-Render Starting Style */
  @starting-style {
    opacity: 0;
    transform: translateY(30px) scale(0.96);
  }
}
```

---

## AI Tool & Prompts

**AI tool:** ChatGPT

### AI Prompt Blueprint

> "I need a high-performance CSS stylesheet for this editorial layout [paste HTML]. Set up `.scroll-tracker` as a top-fixed reading progress bar. Animate its `transform: scaleX()` from 0 to 1 as the user scrolls, using `animation-timeline: scroll(root)`. Next, create a scroll-reveal animation for `.reveal-figure` that fades in and scales up as it enters the viewport using `animation-timeline: view()`. Finally, target `.signup-widget` and use the new CSS `@starting-style` rule so that when the component first renders on the page, it transitions smoothly from an initial state of `opacity: 0` and `translateY(30px)` to its fully visible state. Do not use any JavaScript, and optimize animations to utilize compositor-friendly properties."

---

## Technical Audit & Verification

1. **Compositor Efficiency Audit:**
   - Chrome DevTools > Rendering panel > Paint flashing: zero full-page repaints during scrolling.
   - Transitions strictly leverage GPU-composited properties (`transform` and `opacity`).
2. **Accessibility & Reduced-Motion Audit:**
   - When OS-level "Reduce Motion" is enabled, all scroll timelines and transitions are suppressed (`duration: 0s !important`), leaving an accessible, static interface.
3. **`@starting-style` Verification:**
   - On page refresh, `.signup-widget` smoothly slides up and fades in organically without JavaScript or class injections.

---

## Testing

- Test checklist: [`TESTING-CHECKLIST.md`](TESTING-CHECKLIST.md)

---

## Author

**Blen Hadgu**  
GitHub ID: `blenhadgu`  
GitHub Organization: `blen-hadgu-web`
