# Testing & Quality Assurance Checklist

**Project:** Scroll-Driven Timelines & Starting-Style Transitions  
**Lab:** Week 07 Lab — Scroll Timelines & Starting Styles  
**Author:** Blen Hadgu  

---

## 1. Global Scroll Progress Tracker

- [ ] `.scroll-tracker` is fixed at the very top of the viewport (`z-index: 1000`).
- [ ] At scroll position 0px (top of page), the progress bar is at `scaleX(0)`.
- [ ] As the user scrolls down the article, the progress bar smoothly expands horizontally in direct proportion to scroll depth.
- [ ] At the bottom of the page, the progress bar reaches `scaleX(1)` (100% width).
- [ ] **Compositor Acceleration:** Verify in DevTools that `animation-timeline: scroll(root)` runs on the compositor thread.

## 2. Scroll-Reveal Image View Timeline

- [ ] `.reveal-figure` starts with `opacity: 0` and subtle scale-down when below the fold.
- [ ] As `.reveal-figure` scrolls into view (between `entry 15%` and `cover 35%`), it smoothly scales to `1.0` and fades to full opacity.
- [ ] Hovering over the image triggers a subtle, smooth scale micro-interaction (`scale(1.03)`).
- [ ] **Zero JavaScript:** Verify that no scroll event listeners or IntersectionObserver scripts are running.

## 3. Declarative `@starting-style` Entrance Transition

- [ ] Refresh the page (`F5` or `Ctrl+R`):
  - `.signup-widget` enters smoothly from an initial pre-render state of `opacity: 0` and `translateY(30px)`.
  - The transition completes smoothly into `opacity: 1` and `translateY(0)`.
- [ ] Inspect `.signup-widget` in DevTools: confirm `@starting-style` block is recognized and applied by the browser.
- [ ] Confirm no JavaScript animation classes were injected.

## 4. Compositor Efficiency & Paint Flashing

- [ ] Open Chrome DevTools > More tools > **Rendering**.
- [ ] Check **Paint flashing**.
- [ ] Scroll through the page and hover over the signup button and image.
- [ ] Verify that scrolling does NOT trigger full-screen green paint rectangles.

## 5. Keyboard Navigation & Interactive Parity

- [ ] Press **Tab** key to navigate into the email input field and "Join Feed" button.
- [ ] High-contrast focus indicators (`:focus` and `:focus-visible`) appear clearly on interactive controls.
- [ ] Clicking the "Join Feed" button provides tactile active feedback (`scale(0.98)`).

## 6. Reduced-Motion Compliance (`prefers-reduced-motion`)

- [ ] Enable OS-level "Reduce Motion".
- [ ] Refresh the page:
  - All scroll animations and transitions are immediately disabled (`duration: 0s !important`).
  - The top scroll progress bar is cleanly hidden (`display: none !important`).
  - The layout remains 100% readable, accessible, and static.

## 7. Deployment & Submission Verification

- [ ] GitHub repository visibility is set to **Public**.
- [ ] GitHub Pages deploys from `main` branch and `/(root)` directory.
- [ ] Live URL loads cleanly in an Incognito / Private browsing window.
