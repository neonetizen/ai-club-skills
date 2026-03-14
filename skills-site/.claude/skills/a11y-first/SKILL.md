---
name: a11y-first
description: Enforce accessibility best practices when building or reviewing any HTML, CSS, or frontend code. Use this skill whenever creating web pages, forms, navigation, modals, interactive components, or any UI that a user will interact with. Trigger on any frontend HTML/CSS work.
---

# Accessibility-First Development

Accessibility is not a checklist item to bolt on at the end — it's a design constraint that improves the experience for everyone, including keyboard users, screen reader users, people on slow connections, and people on mobile devices.

The legal risk is also real: WCAG non-compliance has resulted in lawsuits. Build it right the first time.

## Semantic HTML First

Before reaching for ARIA, ask: is there a native HTML element that does this already?

| Instead of | Use |
|---|---|
| `<div onclick="...">` | `<button>` |
| `<div role="navigation">` | `<nav>` |
| `<div role="main">` | `<main>` |
| `<div role="header">` | `<header>` |
| `<span>` as a heading | `<h1>`–`<h6>` |
| `<div>` for a list | `<ul>` / `<ol>` |
| Custom checkbox | `<input type="checkbox">` styled with CSS |

Native elements come with keyboard interaction, focus management, and screen reader announcements for free. Custom ARIA is a fallback for when native won't work, not a first choice.

## Document Structure

Every page must have:
- One `<h1>` per page — it's the primary heading, not a style choice
- Logical heading order: `h1 → h2 → h3`, never skip levels (h1 → h3 is wrong)
- `<main>` landmark wrapping the primary content
- `<nav>` for navigation regions (can have multiple — use `aria-label` to distinguish)
- `lang` attribute on `<html>`: `<html lang="en">`
- A meaningful `<title>` tag — not just "Home" or the site name

## Color and Contrast

- **Body text**: minimum 4.5:1 contrast ratio against background (WCAG AA)
- **Large text** (18pt+ or 14pt+ bold): minimum 3:1
- **UI components** (buttons, inputs, focus rings): minimum 3:1
- Never convey information through color alone — also use text, icons, or pattern
- Check your palette at build time, not after. Tools: axe-core, browser DevTools accessibility panel

Recommended way to declare accessible colors with CSS variables:
```css
:root {
  --color-text: #1a1a1a;       /* 14.7:1 on white */
  --color-surface: #ffffff;
  --color-accent: #0055cc;     /* 6.2:1 on white */
  --color-muted: #5c5c5c;      /* 7.0:1 on white */
}
```

## Keyboard Navigation

Every interactive element must be:
- **Reachable by Tab** — if it's clickable, it must be focusable
- **Operable by keyboard** — buttons activate with Enter/Space, links with Enter
- **Visible when focused** — never `outline: none` without a custom focus style

```css
/* Good: custom focus style that's visible */
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 3px;
  border-radius: 2px;
}

/* Bad: removes focus entirely */
* { outline: none; }
```

Skip links are required on pages with navigation before the main content:
```html
<a href="#main-content" class="skip-link">Skip to main content</a>
```

## Images and Media

- All `<img>` elements need an `alt` attribute (empty string `alt=""` is correct for decorative images)
- Alt text describes the **meaning**, not the appearance: "Team working around a whiteboard" not "image of people"
- SVGs used inline should have `<title>` and/or `aria-label` when they convey meaning
- Decorative SVGs: `aria-hidden="true"`
- Videos need captions; audio needs transcripts

```html
<!-- Informative image -->
<img src="diagram.png" alt="Architecture diagram showing the three-tier service layout">

<!-- Decorative image -->
<img src="squiggle.png" alt="">

<!-- Icon button -->
<button aria-label="Close dialog">
  <svg aria-hidden="true">...</svg>
</button>
```

## Forms

- Every `<input>` needs a `<label>` — using `placeholder` as a label is not accessible
- Use `for`/`id` pairing or wrap input inside the label
- Group related fields with `<fieldset>` and `<legend>` (especially radio/checkbox groups)
- Mark required fields with `aria-required="true"` and indicate it visually (not just with red color)
- Error messages must be associated with the field: `aria-describedby`

```html
<label for="email">Email address <span aria-hidden="true">*</span></label>
<input
  type="email"
  id="email"
  name="email"
  aria-required="true"
  aria-describedby="email-error"
>
<span id="email-error" role="alert" class="error-message">
  Please enter a valid email address
</span>
```

## Interactive Components

### Modals / Dialogs
- Move focus into the modal when it opens
- Trap focus inside the modal while it's open (Tab cycles within the dialog only)
- Return focus to the trigger element when it closes
- Escape key must close the modal
- Use `role="dialog"` + `aria-modal="true"` + `aria-labelledby`

### Menus and Dropdowns
- Use `aria-expanded` on the trigger button
- Use `aria-haspopup="true"` if it's a menu
- Support arrow key navigation within the menu

### Loading States
- Use `aria-live="polite"` for async content updates
- Use `aria-busy="true"` on containers that are loading
- Never show a spinner with no accessible text equivalent

## Motion and Animation

Always respect the user's motion preference:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

This is especially important for scroll animations, parallax, and auto-playing content.

## Quick Self-Check

Before marking any component complete:
- [ ] Can I tab through every interactive element in logical order?
- [ ] Is every interactive element visible when focused?
- [ ] Does every image have meaningful alt text (or empty alt for decorative)?
- [ ] Does every form input have a visible, associated label?
- [ ] Do headings follow a logical hierarchy starting from h1?
- [ ] Does the page have a `<main>` landmark?
- [ ] Does text meet 4.5:1 contrast against its background?
- [ ] Is information conveyed by more than just color?
- [ ] Is `prefers-reduced-motion` respected?
- [ ] Run axe-core or Lighthouse accessibility audit — fix any critical or serious issues
