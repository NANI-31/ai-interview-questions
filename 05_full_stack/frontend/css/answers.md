# CSS — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes up the CSS box model?

**Answer**  
Every rendered element box consists of four concentric layers from inside out: content, padding, border, and margin. Content holds text or child boxes, padding clears space around content inside the border, the border frames the element, and margin separates it from neighboring boxes. A common pitfall is forgetting that backgrounds paint behind content and padding (and border) but never behind margin, and that adjacent vertical margins can collapse.

## 2. How do content-box and border-box differ?

**Answer**  
With the default `content-box`, declared `width` and `height` size only the content area, so padding and borders add to the element's total rendered size. With `border-box`, declared dimensions include content, padding, and border, making layouts predictable when adding inner spacing. Most stylesheets set `*, *::before, *::after { box-sizing: border-box; }` globally; note that margins are always added outside both box-sizing modes.

## 3. What distinguishes classes from IDs?

**Answer**  
Classes (`.card`) are reusable hooks intended for styling multiple elements, whereas IDs (`#main-nav`) must be unique per document and are best reserved for fragment links, label/ARIA associations, or JS references. In the CSS cascade, a single ID selector (`(1,0,0)`) overrides any number of class selectors (`(0,1,0)`). Prefer classes for styling so components stay composable and avoid specificity wars.

## 4. When would you choose padding over margins?

**Answer**  
Use padding to create breathing room inside an element's border and background—for example, enlarging a button's clickable hit target while keeping its background color contiguous. Use margin to push separate sibling boxes apart outside their borders. A key pitfall is using margin on vertical siblings without accounting for margin collapsing, or expecting padding to collapse (it never does).

## 5. What changes if you replace relative positioning with absolute positioning?

**Answer**  
A `relative` element stays in normal document flow, reserves its original space, and offsets visually from where it would have sat while establishing a containing block for positioned descendants. An `absolute` element is pulled out of normal flow, leaves no gap behind, and positions itself against its nearest positioned ancestor (or the initial containing block). Siblings immediately shift to fill the vacated space, which can cause overlaps if heights aren't accounted for.

## 6. How would you explain the difference between fixed positioning and sticky positioning?

**Answer**  
A `fixed` element is removed from normal flow and anchored to the viewport (unless an ancestor sets `transform`, `filter`, or `perspective`), staying pinned even when scrolled past its parent. A `sticky` element remains in normal flow until scrolling crosses a threshold such as `top: 0`, then pins within its containing block's bounds. Use `sticky` for section headers or table headers that must yield when their section ends.

## 7. How do Flexbox and Grid differ?

**Answer**  
Flexbox is one-dimensional: it distributes items along a single main axis (row or column) and adapts naturally to content size, ideal for navbars, toolbars, and wrapping chip lists. Grid is two-dimensional: it defines explicit rows and columns simultaneously so items align across both axes, ideal for page shells and card matrices. They compose well—use Grid for the macro layout and Flexbox inside individual cells.

## 8. What distinguishes em from rem?

**Answer**  
`rem` always scales relative to the root `<html>` element's computed font size, providing predictable, globally consistent spacing and typography. `em` scales relative to the element's own font size (or its parent's when setting `font-size` itself), which compounds when nested elements each apply fractional `em` values. Use `rem` for layout and type scale, and reserve `em` for component-local proportions like icon sizing or button padding.

## 9. How do `display: none` and `visibility: hidden` affect layout and accessibility?

**Answer**  
`display: none` removes the element from the layout tree entirely so it occupies zero space, while `visibility: hidden` keeps its reserved box blank in the layout. Both hide the element from screen readers and remove it from keyboard tab order by default. A subtle quirk is that a descendant of a `visibility: hidden` parent can opt back in with `visibility: visible`, which is impossible under `display: none`.

## 10. What changes if you replace transitions with keyframe animations?

**Answer**  
Transitions smoothly interpolate properties from one state to another only when triggered by a state change (such as `:hover` or toggling a class), running once per change. `@keyframes` animations define explicit intermediate stops, can start automatically on mount, and support looping, direction alternation, and independent playback control. Use transitions for simple UI state feedback and keyframes for multi-step, looping, or entrance choreography.

## 11. How would you explain the difference between media queries and container queries?

**Answer**  
Media queries (`@media`) evaluate characteristics of the global viewport or user device, such as screen width, orientation, or `prefers-reduced-motion`. Container queries (`@container`) evaluate the size or style of a designated ancestor (`container-type: inline-size`), letting a component adapt based on the slot it occupies rather than the whole window. Use container queries for reusable widgets like cards placed in both sidebars and main columns.

## 12. How do origin, specificity and source order determine the winning style?

**Answer**  
CSS resolves competing declarations through the cascade in priority order: origin and `!important` (author, user, user-agent, with reversed order for `!important`), inline styles, cascade layers (`@layer`), selector specificity (`(ID, class/attr/pseudo-class, element/pseudo-element)`), and finally source order where the later declaration wins. A common misconception is thinking specificity beats everything, when a single unlayered rule beats any layered rule regardless of selector weight.

## 13. Which properties inherit by default?

**Answer**  
Typography and text-related properties—such as `color`, `font-family`, `font-size`, `line-height`, `text-align`, and `visibility`—inherit automatically from parent to child. Box-model and layout properties—such as `margin`, `padding`, `border`, `width`, `background`, and `display`—do not inherit so every descendant doesn't accidentally copy a container's framing. Form controls like `<input>` and `<button>` are a classic gotcha because browser user-agent styles override font inheritance unless you set `font: inherit`.

## 14. What creates a new stacking context?

**Answer**  
A stacking context isolates the z-index ordering of an element and all its descendants relative to the rest of the page. Beyond the root `<html>` element, common triggers include a positioned element with a non-`auto` `z-index`, flex/grid items with a non-`auto` `z-index`, `opacity` less than `1`, `transform`, `filter`, `clip-path`, `mix-blend-mode`, `will-change`, or `isolation: isolate`. Unintentional stacking contexts from `transform` or `opacity` are a frequent source of z-index bugs.

## 15. Why can a large z-index fail to bring a menu forward?

**Answer**  
`z-index` values are only compared among siblings within the same stacking context, never globally across the document. If a dropdown menu sits inside a header whose stacking context has `z-index: 1` (or was created by `opacity` or `transform`), setting `z-index: 9999` on the menu still leaves it trapped behind a sibling main section at `z-index: 2`. Fix it by elevating the ancestor's context or rendering the menu in a portal/top layer (`popover` or `<dialog>`).

## 16. How do flex-grow and flex-shrink share available space?

**Answer**  
When free space remains on the main axis, `flex-grow` distributes it proportionally to each item's grow factor (default `0`, meaning items don't expand). When items exceed the container, `flex-shrink` distributes the negative overflow proportionally to each item's shrink factor multiplied by its `flex-basis` (default `1`). Because `flex-shrink` weights by base size, wider items shed more pixels than narrow ones unless you set `flex-shrink: 0` or adjust `flex-basis`.

## 17. Why might a flex child overflow its container?

**Answer**  
Flex items default to `min-width: auto` (and `min-height: auto` in columns), meaning the browser refuses to shrink an item below its intrinsic minimum content size—such as a long unbroken URL or wide code block. Adding `min-width: 0` on the flex child (plus `overflow-wrap: anywhere` or `text-overflow: ellipsis` where needed) lets it shrink properly. In nested flex layouts, every intermediate flex item along the chain may need `min-width: 0`.

## 18. What does `minmax()` accomplish in a grid?

**Answer**  
`minmax(min, max)` constrains a grid track so it never shrinks below `min` or expands beyond `max`, allowing fluid resizing within safe bounds. For example, `minmax(200px, 1fr)` keeps a sidebar at least `200px` wide while letting it grow to share leftover space, and `minmax(0, 1fr)` avoids the `auto` minimum overflow pitfall common with bare `1fr`. Always ensure `min` doesn't exceed `max` (CSS resolves that conflict in favor of `min`).

## 19. How do custom properties respond to scope changes?

**Answer**  
CSS custom properties (`--color-accent`) participate in the cascade and inherit dynamically down the DOM tree, so declaring a new value on a closer ancestor overrides it for that entire subtree at runtime. Unlike Sass variables compiled away at build time, changing a custom property via a class, media query, or JavaScript immediately updates every descendant referencing `var(--color-accent)`. A common pitfall is forgetting that computed values resolve where `var()` is used, so overriding a component token on a child won't retroactively update a parent's derived variable.

## 20. How would you center a card horizontally and vertically?

**Answer**  
Use CSS Grid with `place-items: center` on a parent that has an explicit height (or `min-height: 100dvh` for full-viewport centering, which handles mobile browser chrome better than `100vh`). Add safe padding so the card never touches viewport edges on narrow screens.

```css
.stage {
  display: grid;
  place-items: center;
  min-height: 100dvh;
  padding: 1rem;
}

.card {
  width: min(100%, 28rem);
}
```

## 21. How would you write code to build a responsive grid that adapts to card width?

**Answer**  
Combine `repeat(auto-fit, ...)` with `minmax(min(100%, 16rem), 1fr)` so columns automatically wrap as viewport width shrinks. Wrapping the minimum in `min(100%, 16rem)` prevents horizontal overflow on screens narrower than `16rem`.

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1.5rem;
}
```

## 22. How would you keep a footer at the bottom on short pages without covering content?

**Answer**  
Make the page shell a vertical flex container with `min-height: 100dvh` and let `<main>` grow with `flex: 1`. On short pages the footer sticks to the bottom edge; on long pages it flows naturally below the content without overlapping.

```css
.page {
  display: flex;
  flex-direction: column;
  min-height: 100dvh;
}

.page > main {
  flex: 1;
}
```

## 23. How could you truncate a long label while keeping its full accessible name?

**Answer**  
Keep the full text in the DOM and clip it visually with `white-space: nowrap`, `overflow: hidden`, and `text-overflow: ellipsis`. When the label sits inside a flex or grid item, also set `min-width: 0` on the item so it is allowed to shrink and trigger truncation.

```css
.label {
  display: block;
  max-width: 100%;
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

## 24. What approach would you take to keep a table header visible while rows scroll?

**Answer**  
Wrap the table in a bounded scrolling container and apply `position: sticky; top: 0` to `<th>` cells (not `<thead>`, which has inconsistent support across browsers). Give the header cells an opaque background and `z-index` so scrolled row content does not bleed through, and avoid `border-collapse: collapse` if borders detach while scrolling.

```css
.table-wrap {
  max-height: 24rem;
  overflow-y: auto;
}

.table-wrap table {
  border-collapse: separate;
  border-spacing: 0;
}

.table-wrap th {
  position: sticky;
  top: 0;
  z-index: 1;
  background: var(--surface, #fff);
}
```

## 25. How would you prevent layout shifts when images load?

**Answer**  
Reserve the image's space before it downloads by setting intrinsic `width` and `height` HTML attributes alongside responsive CSS (`max-width: 100%; height: auto`), or by declaring an explicit `aspect-ratio` with `object-fit: cover` for cropped containers. Modern browsers compute the aspect ratio immediately from those attributes to prevent Cumulative Layout Shift (CLS).

```css
img.media {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

## 26. How would you write code to implement a dark theme with shared color variables?

**Answer**  
Define semantic tokens (`--surface`, `--text`, `--border`) on `:root`, then override only those tokens inside a `prefers-color-scheme: dark` media query and/or an explicit `[data-theme="dark"]` attribute selector. Components reference only the semantic tokens, so switching themes updates the whole UI without duplicating layout rules.

```css
:root {
  color-scheme: light;
  --surface: #ffffff;
  --text: #111827;
  --border: #d1d5db;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    color-scheme: dark;
    --surface: #0f172a;
    --text: #f8fafc;
    --border: #334155;
  }
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --surface: #0f172a;
  --text: #f8fafc;
  --border: #334155;
}

body {
  background: var(--surface);
  color: var(--text);
}
```

## 27. Why might a sticky element fail inside an overflow container?

**Answer**  
An ancestor with `overflow: hidden`, `auto`, `scroll`, or `clip` either turns into the sticky element's nearest scroll container (ignoring outer window scrolling) or clips it before it can travel. A sticky element also fails if it lacks a directional inset (`top`, `bottom`, `left`, or `right`), or if its parent is the same height as the element itself, leaving zero scroll room. Inspect every ancestor up to the intended scroller for `overflow` and confirm the parent has enough height.

## 28. How would you investigate a horizontal scrollbar visible only on narrow screens?

**Answer**  
In DevTools, compare `document.documentElement.scrollWidth` against `clientWidth` and run a quick console snippet to flag every element where `el.getBoundingClientRect().right > window.innerWidth`. Common culprits include fixed pixel widths, unbreakable long strings or URLs, negative margins, `100vw` combined with a vertical scrollbar, or flex/grid children missing `min-width: 0`. Avoid slapping `overflow-x: hidden` on `body` as a band-aid, because it hides real clipping and breaks `position: sticky`.
