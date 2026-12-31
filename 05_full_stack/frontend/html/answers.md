# HTML — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does a browser build from HTML markup?

**Answer**  
The HTML parser tokenizes markup and constructs the Document Object Model (DOM)—a live tree of element, text, and comment nodes that CSS styles and JavaScript manipulates. In parallel, the CSS parser builds the CSSOM, and the browser combines both into a render tree (plus an accessibility tree for assistive technology) to compute layout and paint pixels.

## 2. What purpose does a doctype serve?

**Answer**  
`<!DOCTYPE html>` sits on the first line of a document to tell browsers to render in standards mode rather than legacy quirks mode. Without it, browsers emulate historical layout bugs from the 1990s—such as non-standard box-model sizing and altered vertical alignment—causing subtle, inconsistent rendering across engines. It is not an HTML element and carries no version number in modern HTML.

## 3. How do semantic elements and generic containers differ?

**Answer**  
Semantic elements like `<header>`, `<nav>`, `<main>`, `<article>`, and `<footer>` communicate structural meaning to browsers, screen readers, search engines, and fellow developers, exposing landmark roles automatically. Generic containers (`<div>` and `<span>`) convey no meaning and exist solely for layout or styling hooks. Overusing `<div>` forces teams to bolt on redundant ARIA roles and keyboard logic that native elements provide for free.

## 4. What distinguishes block elements from inline elements?

**Answer**  
In normal flow, block-level elements (such as `<div>`, `<p>`, `<section>`) start on a new line, expand to fill the available inline width, and respect all four margins and padding. Inline elements (such as `<span>`, `<a>`, `<strong>`) flow within a line of text, size to their content, and ignore top/bottom `width`, `height`, and vertical margin layout pushes. CSS `display` can override these defaults, though HTML content-model nesting rules still apply (for example, don't wrap `<p>` inside `<span>`).

## 5. When would you choose links over buttons?

**Answer**  
Use `<a href="...">` when activating the control navigates to another URL, jumps to an in-page fragment, or downloads a resource—users expect middle-click, right-click "open in new tab," and URL previews. Use `<button>` for in-page actions that change application state or submit forms, such as opening a dialog or deleting a row. Remember that `<button>` activates on both `Enter` and `Space`, while `<a>` activates only on `Enter`.

## 6. Why can a form field's current DOM value differ from its original HTML value attribute?

**Answer**  
The HTML `value` attribute (`input.getAttribute('value')`) represents the control's initial default value from the markup, whereas the DOM `value` property (`input.value`) holds the live current value in memory. As soon as a user types or JavaScript assigns `input.value`, the two diverge; calling `form.reset()` restores the live property back to the attribute's default.

## 7. How would you explain the difference between ordered lists and unordered lists?

**Answer**  
Use `<ol>` when item sequence carries meaning—such as checkout steps, recipes, or ranked search results—so changing the order changes the message. Use `<ul>` when grouping peer items whose order is incidental, such as navigation links or feature bullets. Never pick `<ol>` versus `<ul>` purely for bullet aesthetics; control markers via CSS `list-style` while keeping the HTML semantics accurate.

## 8. How do defer and async for external scripts differ?

**Answer**  
Both download external scripts in parallel with HTML parsing without blocking it. A `defer` classic script waits until parsing finishes and executes in exact document order right before `DOMContentLoaded`, making it safe for scripts that depend on the DOM or each other. An `async` script executes immediately upon download, interrupting parsing in unpredictable order—best only for independent scripts like analytics tags.

## 9. How do you organize headings within a page?

**Answer**  
Use a clear, descriptive `<h1>` for the page's primary topic and nest `<h2>` through `<h6>` sequentially to reflect the document outline without skipping levels for styling. Screen-reader users jump directly between headings to scan a page, so jumping from `<h1>` to `<h4>` breaks navigation clarity. Always decouple heading level from visual size using CSS classes.

## 10. What does the viewport meta tag control?

**Answer**  
`<meta name="viewport" content="width=device-width, initial-scale=1">` instructs mobile browsers to match the CSS layout viewport width to the device's logical width rather than zooming out to a ~980px virtual desktop canvas. Without it, responsive media queries never trigger reliably on phones and text renders tiny. Avoid `user-scalable=no` or `maximum-scale=1`, which block pinch-to-zoom and harm accessibility.

## 11. How do labels associate with form controls?

**Answer**  
Associate a `<label>` explicitly by matching its `for` attribute to the control's unique `id`, or implicitly by wrapping the control inside the `<label>`. Explicit `for`/`id` pairing is generally more robust across assistive technologies and flexible CSS grid layouts, and clicking either label enlarges the hit target and focuses the input.

```html
<!-- Explicit (preferred for layout flexibility and broad AT support) -->
<label for="email">Work email</label>
<input id="email" name="email" type="email" autocomplete="email" required>

<!-- Implicit -->
<label>
  <input type="checkbox" name="remember"> Keep me signed in
</label>
```

## 12. What is the default behavior of a button inside a form?

**Answer**  
A `<button>` placed inside a `<form>` (or linked via the `form` attribute) defaults to `type="submit"`, so clicking it or pressing `Enter` in a text input triggers form submission and a full page navigation unless prevented. Always specify `type="button"` on non-submit actions like "Cancel," "Show password," or step controls to avoid accidental submits.

## 13. How do disabled fields differ from readonly fields on submission?

**Answer**  
A `disabled` control is excluded from form submission entirely, removed from keyboard tab order, dimmed by default, and cannot be focused or edited. A `readonly` control remains focusable, selectable, and **is submitted** with the form, while still preventing user edits—though `readonly` only works on text-like inputs and `<textarea>`, not checkboxes, radios, or `<select>`. Choose `readonly` when the server still needs the field's value in the payload.

## 14. What determines whether a field is sent with a form?

**Answer**  
A form control is only included in the submitted payload if it is "successful": it must have a non-empty `name` attribute, must not be `disabled` (nor sit inside a disabled `<fieldset>`), and must satisfy type-specific rules—checkboxes and radios must be `checked`, `<select>` options must be selected, and only the clicked submit button sends its own `name`/`value`. A common bug is omitting `name` on an input with an `id`, causing empty payloads.

## 15. Why use a fieldset and legend for grouped inputs?

**Answer**  
Wrapping related controls (such as radio buttons, checkboxes, or address fields) in `<fieldset>` with a leading `<legend>` exposes the group's shared label to screen readers as users move between options. Adding `disabled` to `<fieldset>` also disables all descendant controls at once, except those inside its first `<legend>`.

```html
<fieldset>
  <legend>Preferred contact method</legend>
  <label><input type="radio" name="contact" value="email" checked> Email</label>
  <label><input type="radio" name="contact" value="phone"> Phone</label>
</fieldset>
```

## 16. How do you mark column and row headers in a table?

**Answer**  
Use `<th>` cells with `scope="col"` for column headers and `scope="row"` for row headers, organized inside `<thead>` and `<tbody>` with a descriptive `<caption>`. For complex tables with merged headers spanning multiple levels, pair `id` attributes on headers with `headers="..."` references on `<td>` cells so screen readers announce every associated header accurately.

```html
<table>
  <caption>Quarterly revenue ($k)</caption>
  <thead>
    <tr>
      <th scope="col">Region</th>
      <th scope="col">Q1</th>
      <th scope="col">Q2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">North America</th>
      <td>420</td>
      <td>485</td>
    </tr>
  </tbody>
</table>
```

## 17. How would you provide alternate image resolutions for different screens?

**Answer**  
Use `srcset` with width descriptors (`w`) alongside `sizes` so the browser picks the smallest sharp candidate for the rendered slot and device pixel ratio. For art direction—serving a different crop or aspect ratio on mobile versus desktop—use `<picture>` with `<source media="...">` and always include a fallback `<img>` with `alt`, `width`, and `height`.

```html
<picture>
  <source media="(max-width: 600px)" srcset="hero-crop-600.webp 600w, hero-crop-1200.webp 1200w" sizes="100vw">
  <img
    src="hero-1200.webp"
    srcset="hero-800.webp 800w, hero-1200.webp 1200w, hero-1600.webp 1600w"
    sizes="(max-width: 1024px) 100vw, 800px"
    width="1200"
    height="675"
    alt="Analytics dashboard showing monthly sign-ups"
  >
</picture>
```

## 18. When should an image have empty alternative text?

**Answer**  
Set `alt=""` on purely decorative images (flourishes, background textures, spacers) or icons/images whose exact meaning is already repeated in adjacent visible text, so screen readers skip them cleanly. Never omit the `alt` attribute altogether—omitting it causes many screen readers to read the raw image filename or URL aloud, creating jarring noise.

## 19. What is the purpose of native form validation if the server also validates input?

**Answer**  
Native HTML constraints (`required`, `type="email"`, `minlength`, `pattern`) provide instant, accessible feedback right in the browser, preventing avoidable round trips and lowering form abandonment. However, client-side validation is strictly a UX enhancement—anyone can bypass it via DevTools or `curl`—so server-side validation remains mandatory for security, authorization, and data integrity.

## 20. How would you troubleshoot an unexpected page reload after a form submission?

**Answer**  
First check whether the triggering button defaults to `type="submit"` instead of `type="button"`, or whether a JavaScript submit handler throws an error before calling `event.preventDefault()`. Also confirm the listener is attached to the form's `submit` event (not just a button `click`, which misses `Enter`-key submissions) and inspect the Network tab with "Preserve log" enabled to see the exact GET/POST request triggered.
