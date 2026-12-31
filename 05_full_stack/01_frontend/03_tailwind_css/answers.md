# Tailwind CSS — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does utility-first styling mean?

**Answer**  
Utility-first styling builds interfaces by composing small, single-purpose CSS classes (like `flex`, `gap-4`, `rounded-lg`, `text-sm`) directly in markup instead of inventing custom class names in separate stylesheets. It keeps bundle size tiny (unused utilities are excluded), enforces design-system tokens consistently, and eliminates context switching or fear of breaking distant pages when editing CSS.

## 2. How do responsive prefixes apply across viewport sizes?

**Answer**  
Tailwind uses a mobile-first `min-width` breakpoint system: prefixes like `sm:`, `md:`, `lg:`, and `xl:` apply at that viewport width **and every larger width** until overridden by a higher breakpoint. For example, `p-4 md:p-6 lg:p-10` applies `p-4` on phones, `p-6` on tablets, and `p-10` on large desktops. Use `max-md:` explicitly when you need an upper-bound override.

## 3. How do unprefixed utilities behave on small screens?

**Answer**  
Unprefixed utilities are the base styles and apply across *all* viewport sizes starting from `0px` (mobile first). A common mistake is writing `sm:flex` thinking it means "flex on small screens only," when it actually leaves phones unstyled (block) and activates flex only at `≥ 640px`. Always declare the phone layout unprefixed and layer larger screens on top.

## 4. What distinguishes hover, focus and focus-visible variants?

**Answer**  
`hover:` applies while a pointer rests over an element (on touch devices Tailwind wraps it safely or varies by version). `focus:` applies whenever a control receives focus—whether by mouse click, tap, or keyboard. `focus-visible:` matches only when the browser determines a visible focus ring is warranted (typically keyboard navigation), keeping mouse clicks clean without harming keyboard accessibility.

## 5. When would you use an arbitrary value rather than the spacing scale?

**Answer**  
Reach for an arbitrary value (like `top-[13px]` or `grid-cols-[240px_1fr]`) for a genuine one-off exception—such as matching a fixed third-party widget height or an asymmetric grid template. If the same custom value appears in two or more places, promote it to a named theme token instead of scattering magic bracket values across markup.

## 6. How would you build a one-column layout that becomes three columns on wide screens?

**Answer**  
Start with an unprefixed single-column grid (`grid-cols-1`) for mobile and upgrade to three equal tracks at the desired desktop breakpoint (`lg:grid-cols-3`), adding consistent gap spacing.

```html
<div class="grid grid-cols-1 gap-6 lg:grid-cols-3">
  <article class="rounded-lg border p-4">Card 1</article>
  <article class="rounded-lg border p-4">Card 2</article>
  <article class="rounded-lg border p-4">Card 3</article>
</div>
```

## 7. How would you style a child icon when its parent receives focus?

**Answer**  
Mark the interactive parent with `group` and style the child icon using `group-focus:` (or `group-focus-visible:` / `group-focus-within:` when focus lands on an inner control such as an input next to the icon).

```html
<label class="group flex items-center gap-2 rounded-md border px-3 py-2 focus-within:border-blue-600">
  <svg class="h-4 w-4 text-slate-400 group-focus-within:text-blue-600" aria-hidden="true">
    <!-- icon path -->
  </svg>
  <input type="search" class="w-full outline-none" placeholder="Search…" />
</label>
```

## 8. How would you share button variants across React components?

**Answer**  
Encapsulate shared base classes and a static lookup map of **complete literal class strings** inside a reusable `Button` component (or use `cva` / `tailwind-variants`). Static strings keep variant styling consistent across the app and ensure Tailwind's scanner includes every class in production builds.

```jsx
const BASE = 'inline-flex items-center justify-center rounded-md px-4 py-2 text-sm font-medium focus-visible:outline-2 focus-visible:outline-offset-2';

const VARIANTS = {
  primary: 'bg-blue-600 text-white hover:bg-blue-700 focus-visible:outline-blue-600',
  secondary: 'border border-slate-300 bg-white text-slate-900 hover:bg-slate-50 focus-visible:outline-slate-500',
  danger: 'bg-red-600 text-white hover:bg-red-700 focus-visible:outline-red-600',
};

export function Button({ variant = 'primary', className = '', ...props }) {
  return <button className={`${BASE} ${VARIANTS[variant]} ${className}`} {...props} />;
}
```

## 9. Why can constructing partial class names at runtime produce missing styles?

**Answer**  
Tailwind generates CSS at build time by statically scanning source files for complete, unbroken class tokens—it never executes your JavaScript. Dynamic interpolation like `` `bg-${color}-500` `` never contains the literal string `bg-red-500`, so Tailwind never emits that rule in CSS. Always map dynamic values to complete literal strings.

```js
// Bad: Tailwind cannot detect "bg-red-600" or "bg-emerald-600"
const bad = `bg-${isError ? 'red' : 'emerald'}-600`;

// Good: complete static class literals
const TONE_CLASSES = {
  error: 'bg-red-600 text-white',
  success: 'bg-emerald-600 text-white',
};
const good = TONE_CLASSES[isError ? 'error' : 'success'];
```

## 10. How do you investigate conflicting padding utilities?

**Answer**  
Open DevTools Computed Styles to see which rule won and remember that CSS **stylesheet order**—not the order classes appear in `class="..."`—decides ties among equal-specificity utilities (so `px-4 p-2` behaves identically to `p-2 px-4`). Check active responsive prefixes, remove redundant conflicting utilities, or use `tailwind-merge` (`twMerge`) when composing overrideable component props.

## 11. How would you keep design colors consistent across light and dark themes?

**Answer**  
Define semantic CSS custom properties (like `--color-surface` and `--color-text`) for light and dark modes, then map them into Tailwind utilities so components write `bg-surface text-ink` once instead of scattering paired `bg-white dark:bg-slate-900` classes everywhere. Verify WCAG contrast ratios in both themes after switching tokens.

```css
:root {
  --surface: #ffffff;
  --ink: #0f172a;
}

.dark {
  --surface: #0f172a;
  --ink: #f8fafc;
}

@theme inline {
  --color-surface: var(--surface);
  --color-ink: var(--ink);
}
```

## 12. When would a separate CSS rule be clearer than additional utility classes?

**Answer**  
Move to a named CSS rule (keeping utilities for layout) when styling requires complex ancestor/sibling selectors, multi-step `@keyframes`, rich-text prose from a CMS where you don't control markup, intricate print styles, or repeated low-level rules that would turn JSX into an unreadable wall of classes.

## 13. How would you diagnose a class that works locally but is absent from a production build?

**Answer**  
First inspect the built CSS bundle to confirm the missing class was truly purged/omitted. Common causes include dynamically concatenated class names (see Q9), source files outside Tailwind's configured content/source scan paths (such as shared monorepo packages or `.mdx` templates), or bundler minifier/PostCSS order issues. Check the exact file extension and add missing `@source` (v4) or `content` globs (v3).
