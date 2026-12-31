# Web Accessibility — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a control accessible to a screen reader?

**Answer**  
An interactive control needs four foundations exposed to the accessibility tree: a clear **accessible name** (what it is, e.g., "Delete invoice"), the right **role** (what kind of control it is, e.g., `button`), accurate **state/properties** (e.g., `aria-expanded`, `aria-checked`, `disabled`), and predictable **keyboard operability**. Missing any one leaves screen-reader users unable to understand or trigger the control.

## 2. How does an accessible name differ from a visual placeholder?

**Answer**  
An accessible name (from `<label for>`, visible button text, or `aria-label`) permanently identifies a field in the accessibility tree and stays visible after typing. A `placeholder` is only a transient format hint inside an empty input—it vanishes as soon as users enter text, often fails color contrast, and is not reliably treated as a label by all assistive technologies.

## 3. Why prefer a native button over a clickable div?

**Answer**  
A native `<button>` gives you `button` semantics, automatic Tab focusability, `Enter` and `Space` activation, disabled handling, form submission semantics, and OS high-contrast mode styling with zero extra JavaScript. Recreating all of that on a `<div>` requires `role="button"`, `tabIndex="0"`, keydown handlers (preventing Space scrolling), and manual disabled logic—and teams routinely miss at least one detail.

## 4. How do you check that an entire form works with a keyboard?

**Answer**  
Put the mouse away and walk the complete workflow: `Tab` forward and `Shift+Tab` backward to confirm logical order and visible focus; `Space` to toggle checkboxes/buttons; Arrow keys for radio groups, selects, and tabs; `Enter` to submit; and `Escape` to dismiss popovers or dialogs. Verify you can trigger errors, locate and read them, fix invalid inputs, and submit cleanly with no focus traps.

## 5. What determines the order of keyboard focus?

**Answer**  
By default, keyboard focus follows the **DOM source order** across natively focusable elements (`<a>` with `href`, `<button>`, form controls) and elements given `tabindex="0"`. Using CSS `order`, `flex-direction: row-reverse`, or `position: absolute` rearranges visuals without changing DOM order, creating confusing jumps. Avoid positive `tabindex` values (`1`, `2`, ...), which hijack global navigation and become unmaintainable.

## 6. How would you make focus visible against both light and dark backgrounds?

**Answer**  
Use `:focus-visible` with a double-ring or contrasted outline-and-offset combination—for example, a bright outer ring separated from a dark inner halo—so at least one ring always maintains strong contrast (≥ 3:1 against adjacent colors per WCAG 2.2) regardless of the surface behind the control. Never remove outlines with `outline: none` without an accessible replacement.

```css
:focus-visible {
  outline: 2px solid #0f172a;
  outline-offset: 2px;
  box-shadow: 0 0 0 4px #ffffff;
}
```

## 7. Where should focus move when a modal opens and closes?

**Answer**  
When a modal opens, move focus immediately into the dialog—typically to its first interactive control, its close button, or the dialog heading (`tabindex="-1"`) for long content. While open, keep Tab focus trapped inside the dialog and mark background content `inert` (native `<dialog>.showModal()` handles both automatically). On close, always restore focus to the exact button that opened the modal.

## 8. How would you announce a form submission error?

**Answer**  
On failed submit, either move focus to an error summary (`tabindex="-1"`) listing links to every invalid field or focus the first invalid control directly. Connect each field to its inline message with `aria-invalid="true"` and `aria-describedby`, and use `role="alert"` (or `aria-live="assertive"` sparingly) so screen readers announce the failure immediately without forcing users to hunt for red text.

```html
<div id="form-errors" role="alert" tabindex="-1">
  <h2>Please fix 1 error before continuing</h2>
  <ul><li><a href="#email">Email address is required.</a></li></ul>
</div>

<label for="email">Email</label>
<input id="email" name="email" type="email" aria-invalid="true" aria-describedby="email-error">
<p id="email-error">Email address is required.</p>
```

## 9. How would you make a chart understandable without color?

**Answer**  
Never rely on hue alone to distinguish series or status (such as red vs. green). Pair colors with direct inline data labels, distinct line dash styles, marker shapes, or hatching patterns, ensure adequate non-text contrast (≥ 3:1), and provide a concise key-takeaway summary plus an accessible data table (visible or linked/expandable) so screen-reader and color-blind users get identical precision.

## 10. What information should accompany a complex image?

**Answer**  
For charts, diagrams, or architecture maps, give concise `alt` text stating the image's purpose and headline takeaway (never a 200-word dump crammed into `alt`). Pair it with a structured long description nearby—using `<figure>` + `<figcaption>`, expandable prose, or a linked HTML data table—so sighted and non-sighted users alike can explore the underlying numbers and relationships.

## 11. How should a streaming answer be announced without reading every token?

**Answer**  
Avoid marking a rapidly updating token container as `aria-live="assertive"` (or even raw `polite` per token), which interrupts users nonstop and stutters syllables. Instead, render the visible stream inside a non-live container and update a separate visually hidden `aria-live="polite"` status region only at coarse milestones—such as "Generating answer…", completed paragraphs (optional), and "Response complete"—letting users read the finished text at their own pace.

```html
<!-- Visual stream stays quiet for screen readers -->
<div aria-busy="true">
  <p>{{ streamedMarkdown }}</p>
</div>

<!-- Coarse milestone announcements only -->
<div class="sr-only" aria-live="polite" aria-atomic="true">
  Generating response…
</div>
```

## 12. What changes should a page make for reduced motion preferences?

**Answer**  
Respect `@media (prefers-reduced-motion: reduce)` by disabling or toning down non-essential motion—parallax, auto-playing carousels, bouncing loaders, large sliding transitions—because vestibular motion triggers dizziness and nausea for affected users. Preserve instant or subtle opacity fades and functional state feedback (like focus rings or progress indicators) so usability stays intact.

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

## 13. How would you test a page at high zoom?

**Answer**  
Test browser zoom at **200%** (text/layout readability) and **400%** (equivalent to `320px` CSS width for WCAG 1.4.10 Reflow), checking that text never clips or overlaps, fixed headers/footers don't swallow the viewport, horizontal scrolling is unnecessary (except genuine 2D content like data tables or maps), and menus, modals, and form submissions remain completely operable.

## 14. What kinds of barriers can an automated accessibility check miss?

**Answer**  
Automated linters (like axe or Lighthouse) reliably catch mechanical rules—missing `alt`, low contrast, duplicate IDs—covering roughly 30–40% of real issues. They cannot judge whether `alt` text is *accurate*, whether heading hierarchy makes sense, whether custom widgets have intuitive keyboard flows, whether focus restoration works after closing dialogs, or whether error copy actually helps a user complete the task.
