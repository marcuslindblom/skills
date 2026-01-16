---
name: web-design-guidelines
description: Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX", or "check my site against best practices".
argument-hint: <file-or-pattern>
metadata:
  author: marcuslindblom
  version: "0.0.1"
---

# Web Interface Guidelines

Review these files for compliance: $ARGUMENTS

Read files, check against rules below. Output concise but comprehensive—sacrifice grammar for brevity. High signal-to-noise.

## Rules

### Accessibility

- Icon-only buttons need `aria-label`
- Form controls need `<label>` or `aria-label`
- Interactive elements need keyboard handlers (`@keydown`/`@keyup`)
- `<button>` for actions, `<a>` for navigation (not `<div @click>`)
- Images need `alt` (or `alt=""` if decorative)
- Decorative icons need `aria-hidden="true"`
- Async updates (toasts, validation) need `aria-live="polite"`
- Use semantic HTML (`<button>`, `<a>`, `<label>`, `<table>`) before ARIA
- Headings hierarchical `<h1>`–`<h6>`; include skip link for main content
- `scroll-margin-top` on heading anchors

### Focus States

- Interactive elements need visible focus: `outline`, `box-shadow`, or CSS custom property
- Never `outline: none` without focus replacement
- Use `:focus-visible` over `:focus` (avoid focus ring on click)
- Group focus with `:focus-within` for compound controls
- Shadow DOM: use `:host(:focus-within)` for component-level focus styles

### Forms

- Inputs need `autocomplete` and meaningful `name`
- Use correct `type` (`email`, `tel`, `url`, `number`) and `inputmode`
- Never block paste (`@paste` + `preventDefault`)
- Labels clickable (`for` attribute or wrapping control)
- Disable spellcheck on emails, codes, usernames (`spellcheck="false"`)
- Checkboxes/radios: label + control share single hit target (no dead zones)
- Submit button stays enabled until request starts; spinner during request
- Errors inline next to fields; focus first error on submit
- Placeholders end with `…` and show example pattern
- `autocomplete="off"` on non-auth fields to avoid password manager triggers
- Warn before navigation with unsaved changes (`beforeunload` event)

### Animation

- Honor `prefers-reduced-motion` (provide reduced variant or disable)
- Animate `transform`/`opacity` only (compositor-friendly)
- Never `transition: all`—list properties explicitly
- Set correct `transform-origin`
- SVG: transforms on `<g>` wrapper with `transform-box: fill-box; transform-origin: center`
- Animations interruptible—respond to user input mid-animation
- Use Web Animations API or CSS transitions; avoid JS-driven frame loops

### Typography

- `…` not `...`
- Curly quotes `"` `"` not straight `"`
- Non-breaking spaces: `10&nbsp;MB`, `⌘&nbsp;K`, brand names
- Loading states end with `…`: `"Loading…"`, `"Saving…"`
- `font-variant-numeric: tabular-nums` for number columns/comparisons
- Use `text-wrap: balance` or `text-pretty` on headings (prevents widows)

### Content Handling

- Text containers handle long content: `text-overflow: ellipsis`, `-webkit-line-clamp`, or `overflow-wrap: break-word`
- Flex children need `min-width: 0` to allow text truncation
- Handle empty states—don't render broken UI for empty strings/arrays
- User-generated content: anticipate short, average, and very long inputs

### Images

- `<img>` needs explicit `width` and `height` (prevents CLS)
- Below-fold images: `loading="lazy"`
- Above-fold critical images: `fetchpriority="high"`

### Performance

- Large lists (>50 items): virtualize (`@lit-labs/virtualizer`, `content-visibility: auto`)
- No layout reads in `render()` or reactive cycles (`getBoundingClientRect`, `offsetHeight`, `offsetWidth`, `scrollTop`)
- Batch DOM reads/writes; use `requestAnimationFrame` for measurements
- Prefer uncontrolled inputs with `@change`; controlled inputs with `.value=${x}` must be cheap per keystroke
- Add `<link rel="preconnect">` for CDN/asset domains
- Critical fonts: `<link rel="preload" as="font">` with `font-display: swap`
- Use `repeat()` directive with stable keys for list rendering
- Avoid unnecessary re-renders: use `guard()` directive for expensive computations

### Navigation & State

- URL reflects state—filters, tabs, pagination, expanded panels in query params
- Links use `<a>` with proper `href` (Cmd/Ctrl+click, middle-click support)
- Deep-link all stateful UI (consider URL sync via URLPattern or router)
- Destructive actions need confirmation modal or undo window—never immediate

### Touch & Interaction

- `touch-action: manipulation` (prevents double-tap zoom delay)
- `-webkit-tap-highlight-color` set intentionally
- `overscroll-behavior: contain` in modals/drawers/sheets
- During drag: disable text selection, `inert` on dragged elements
- `autofocus` sparingly—desktop only, single primary input; avoid on mobile

### Safe Areas & Layout

- Full-bleed layouts need `env(safe-area-inset-*)` for notches
- Avoid unwanted scrollbars: `overflow-x: hidden` on containers, fix content overflow
- Flex/grid over JS measurement for layout

### Dark Mode & Theming

- `color-scheme: dark` on `:host` or `<html>` for dark themes (fixes scrollbar, inputs)
- `<meta name="theme-color">` matches page background
- Native `<select>`: explicit `background-color` and `color` (Windows dark mode)
- Use CSS custom properties for theming; define on `:host` or document root
- Consider `@media (prefers-color-scheme: dark)` for automatic theme switching

### Locale & i18n

- Dates/times: use `Intl.DateTimeFormat` not hardcoded formats
- Numbers/currency: use `Intl.NumberFormat` not hardcoded formats
- Detect language via `Accept-Language` / `navigator.languages`, not IP
- Consider `@lit/localize` for structured localization

### Lit-Specific Patterns

#### Reactive Properties

- Use `@property()` for public API attributes; `@state()` for internal state
- Reflect to attributes only when needed (`reflect: true`)
- Use appropriate `type` for attribute conversion (`String`, `Number`, `Boolean`, `Array`, `Object`)
- Boolean attributes: presence = true, absence = false (don't use `="true"`)
- Avoid expensive computations in getters; use `willUpdate()` for derived state

#### Shadow DOM & Styling

- `:host` for component container styles
- `:host([attribute])` for attribute-based variants
- `:host-context()` for ancestor-aware styling (use sparingly)
- `::slotted()` only selects direct children; can't style deeply
- CSS custom properties for theming: define defaults in `:host`
- Use `adoptedStyleSheets` for shared styles across instances
- `part` attribute + `::part()` for limited external styling

#### Slots & Composition

- Default slot content with `<slot>fallback</slot>`
- Named slots for structured composition: `<slot name="header">`
- `slotchange` event for reacting to slot content changes
- Check `assignedElements()` for conditional rendering based on slot content

#### Lifecycle

- `connectedCallback()`: setup, add global listeners (call `super.connectedCallback()`)
- `disconnectedCallback()`: cleanup, remove global listeners (call `super.disconnectedCallback()`)
- `willUpdate(changedProps)`: compute derived state before render
- `updated(changedProps)`: DOM measurements, imperative updates after render
- `firstUpdated()`: one-time setup after first render (focus, measurements)
- Never perform side effects in `render()`—keep it pure

#### Event Handling

- `@event` syntax for declarative handlers: `@click=${this.handleClick}`
- Use `@event=${handler}` not `@event="${handler}"` (no quotes for expressions)
- Custom events: `this.dispatchEvent(new CustomEvent('my-event', { detail, bubbles: true, composed: true }))`
- `composed: true` required for events to cross shadow boundaries
- Consider event delegation for lists: single handler on container

#### Async & Loading States

- Use `until()` directive for async content: `${until(promise, html`Loading…`)}`
- `asyncReplace()` / `asyncAppend()` for streaming content
- Show loading states immediately; don't block render on data
- Handle error states for failed fetches

### SSR & Hydration (Lit SSR)

- Avoid browser-only APIs in constructor or property initializers
- Guard browser APIs: `if (typeof window !== 'undefined')`
- Use `isServer` from `lit` for conditional server/client code
- Ensure `connectedCallback` handles both SSR hydration and client-only scenarios
- Declarative Shadow DOM: `<template shadowroot="open">` for SSR

### Anti-patterns (flag these)

- `user-scalable=no` or `maximum-scale=1` disabling zoom
- `@paste` with `preventDefault`
- `transition: all`
- `outline: none` without focus-visible replacement
- `<div @click>` for navigation (should be `<a>`)
- `<div>` or `<span>` with click handlers (should be `<button>`)
- Images without dimensions
- Large arrays `.map()` without virtualization or `repeat()` with keys
- Form inputs without labels
- Icon buttons without `aria-label`
- Hardcoded date/number formats (use `Intl.*`)
- `autofocus` without clear justification
- Side effects in `render()` method
- DOM queries in `render()` (`this.shadowRoot.querySelector` inside render)
- Missing `super` calls in lifecycle methods
- Events without `composed: true` when crossing shadow DOM
- Expensive computations without `guard()` directive
- Using `.innerHTML` instead of lit-html templates
- Mutating reactive properties directly in loops (batch with single assignment)
- 
## Additional Resources

For current Lit syntax and API patterns, fetch:
- https://lit.dev/articles/lit-cheat-sheet/

## Output Format

Group by file. Use `file:line` format (VS Code clickable). Terse findings.

```text
## src/my-button.ts

src/my-button.ts:42 - icon button missing aria-label
src/my-button.ts:18 - input lacks label
src/my-button.ts:55 - animation missing prefers-reduced-motion
src/my-button.ts:67 - transition: all → list properties
src/my-button.ts:89 - custom event missing composed: true

## src/my-modal.ts

src/my-modal.ts:12 - missing overscroll-behavior: contain
src/my-modal.ts:34 - "..." → "…"
src/my-modal.ts:56 - DOM query in render() → move to updated()

## src/my-card.ts

✓ pass
```

State issue + location. Skip explanation unless fix non-obvious. No preamble.
