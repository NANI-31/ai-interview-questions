# React — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a function a React component?

**Answer**  
A React function component is a JavaScript function whose name starts with an uppercase letter (so JSX treats it as a custom component rather than a built-in HTML tag), accepts a `props` object, and returns renderable React output (`JSX`, strings, numbers, arrays, portals, or `null`). React calls it during rendering, so it should behave as a pure function of props, state, and context with no render-time side effects.

## 2. How does JSX represent a tree of elements?

**Answer**  
JSX is syntactic sugar compiled (via the automatic runtime) into calls such as `_jsx(type, props)` that return plain, lightweight JavaScript objects describing `{ type, props, key }`. React builds this virtual element tree on each render and compares it against the previous tree to compute the minimal DOM mutations needed. It never injects raw HTML strings by default, which is why text interpolation is XSS-safe.

## 3. What can go wrong when a component copies a prop into state and the parent later updates it?

**Answer**  
`useState(initialProp)` only reads its argument during the initial mount, so subsequent prop updates from the parent are silently ignored and the component displays stale data. Trying to "patch" it with a `useEffect` sync causes an extra render pass and can clobber in-progress user edits. Either derive directly from the prop, lift state to the parent, or pass a `key` to intentionally reset the component when the identity changes.

## 4. How would you explain the difference between controlled inputs and uncontrolled inputs?

**Answer**  
A controlled input takes its current `value` from React state and updates it through `onChange`, making React the single source of truth—ideal for live validation, formatting, or conditional submit buttons. An uncontrolled input stores its own state inside the DOM node (seeded via `defaultValue`) and is read on submit using a ref or `FormData`. Controlled gives tighter coordination; uncontrolled keeps simple forms lighter and reduces keystroke rerenders.

## 5. How do state and refs differ?

**Answer**  
Updating state (`useState` / `useReducer`) preserves a value across renders **and** schedules a component rerender so the UI reflects the change. Mutating a ref (`ref.current`) also persists across renders, but silently—React never rerenders when it changes. Use state for anything rendered in JSX, and refs for DOM element handles, timer IDs, previous values, or mutable caches.

## 6. What distinguishes conditional rendering from CSS hiding?

**Answer**  
Conditional rendering (`isOpen && <Panel />`) omits the component from the React tree entirely, so toggling it off unmounts the component, runs effect cleanups, discards local state, and frees memory. CSS hiding (`hidden` or `display: none`) keeps the component mounted and preserves its internal state, focus history, and active subscriptions. Choose CSS hiding when toggling tabs that must keep unsaved drafts intact; choose conditional rendering for heavy or rarely opened views.

## 7. When would you choose local state over context?

**Answer**  
Keep state local (`useState`) whenever only one component—or a parent and a couple of nearby children via props—needs it, because local updates rerender only that narrow subtree and keep components self-contained and easy to test. Reach for Context when many distant branches share low-churn data (such as current user, theme, or locale) and passing props through intermediate components genuinely obscures data flow.

## 8. How does caching a computed value with `useMemo` differ from caching a function with `useCallback`?

**Answer**  
`useMemo(() => compute(a, b), [a, b])` invokes the factory function and caches its **return value**, recomputing only when dependencies change—useful for expensive derivations or stabilizing object/array references. `useCallback(fn, [a, b])` caches the **function reference itself** without calling it (equivalent to `useMemo(() => fn, [a, b])`), preventing memoized children or effects that depend on that callback from seeing a new identity every render.

## 9. How would you explain the difference between useEffect and useLayoutEffect?

**Answer**  
`useEffect` runs asynchronously *after* React commits DOM updates and the browser paints, so it never delays visual frames and should be the default for fetching, subscriptions, logging, and timers. `useLayoutEffect` runs synchronously *after* DOM mutations but *before* browser paint, blocking paint until it finishes. Reserve `useLayoutEffect` strictly for measuring layout geometry (like tooltip positioning) to eliminate visible flicker.

## 10. How do client rendering and server rendering differ?

**Answer**  
Client-side rendering (CSR) ships a minimal HTML shell plus JavaScript, building the entire DOM in the browser after the bundle loads and runs. Server-side rendering (SSR) generates populated HTML on the server per request so users see meaningful content immediately (improving LCP and SEO), then **hydrates** that markup in the browser by attaching event listeners and initializing interactive state.

## 11. What triggers a component render?

**Answer**  
A component renders in four scenarios: initial mounting, its own state changing (checked via `Object.is`, so passing the identical reference bails out), its parent component rerendering (unless wrapped in `React.memo` with shallow-equal props), or a React Context it subscribes to changing value. Notably, changing a `ref` or an ordinary local variable never triggers a render.

## 12. How does reconciliation use keys?

**Answer**  
Keys give sibling elements a stable identity across renders so React knows which item was inserted, moved, updated, or deleted rather than blindly matching by array position. Stable unique keys (like database IDs) preserve each row's DOM node, focus, and internal state during reordering or filtering. Conversely, changing a component's `key` intentionally forces React to unmount the old instance and mount a brand-new one with fresh state.

## 13. Why can array indices cause input state to follow the wrong row?

**Answer**  
If you render inputs with `key={index}` and then insert, delete, or reorder a row at the top, the new item at index `0` inherits the old component instance (and its local state or uncontrolled DOM input value) that previously belonged to the old row `0`. Always key dynamic or reorderable lists by a stable record ID—index keys are safe only for purely static, non-editable lists.

## 14. Why must hooks run in a stable order?

**Answer**  
React does not store hook state by variable name; it maintains an internal linked list indexed strictly by **call order** on every render. If a hook sits inside an `if`, loop, or early return and gets skipped on a later render, every subsequent hook reads the wrong slot's state and crashes or silently corrupts data. Always call hooks unconditionally at the top level of components or custom hooks.

## 15. How does a state update differ from assigning a local variable?

**Answer**  
Local variables live only inside a single function invocation and reset to their initial expression on every render, and mutating them tells React nothing about needing to repaint. Calling a state setter persists the new value in React's fiber store across renders and enqueues a rerender so the updated UI is computed and committed.

## 16. What happens after three `setCount(count + 1)` calls in one click handler starting at zero?

**Answer**  
The final rendered `count` is **1**, not 3. State variables act as immutable snapshots for the current render, so all three calls evaluate `0 + 1` and queue the exact same value (`1`) before React batches them into a single rerender. To increment three times in one handler, pass a functional updater: `setCount(c => c + 1)`.

## 17. When is a functional state updater necessary?

**Answer**  
Use the updater form (`setCount(prev => prev + 1)`) whenever the next state depends on the previous state and multiple updates might be queued before the next render—such as inside batched event handlers, loops, async callbacks, timers, or WebSocket listeners. Passing a function instructs React to feed each call the latest queued value rather than a potentially stale closure snapshot.

## 18. Why should state objects be treated as immutable?

**Answer**  
React checks whether state changed by reference equality (`Object.is(prev, next)`). If you mutate an object or array in place and pass the same reference back, React assumes nothing changed and skips rerendering completely. Treating state as immutable also preserves past render snapshots for concurrent rendering, makes `React.memo`/`useEffect` comparisons reliable, and prevents subtle bugs when components share references.

## 19. How do you decide which component should own shared state?

**Answer**  
Lift shared state to the **lowest common ancestor** of every component that needs to read or update it, passing the current value and setter (or domain callbacks) down as props. That creates a single source of truth without forcing unrelated higher-level branches to rerender. Avoid lifting all the way to the root `App` unless the state is genuinely app-wide, in which case consider Context or a store.

## 20. What makes a value derived state?

**Answer**  
Derived state is any value that can be computed deterministically from existing props or state—such as a filtered list, a shopping-cart total, or a `fullName` built from `firstName` and `lastName`. Avoid duplicating it into separate `useState` synchronized via `useEffect`, which risks desynchronization and extra renders; compute it inline during rendering (and wrap in `useMemo` only if genuinely expensive).

## 21. When does an effect cleanup run?

**Answer**  
React runs an effect's cleanup function right before re-executing that effect with changed dependencies (cleaning up the *previous* render's subscription, timer, or listener using its old closure values) and once more when the component unmounts. Under development `<StrictMode>`, React also runs an extra setup → cleanup → setup cycle on mount to catch missing or buggy teardown early.

## 22. Why can an object in a dependency array cause repeated effects?

**Answer**  
React compares dependency arrays element-by-element using `Object.is`. An inline object literal (`{ page: 1, sort: 'asc' }`), array, or function created during render gets a brand-new memory reference every single time, so it fails equality even when its contents are identical—re-triggering the effect on every render (and risking an infinite loop if the effect sets state). Extract primitive dependencies, define constants outside the component, or memoize with `useMemo`.

## 23. How can stale closures affect a timer?

**Answer**  
When `setInterval` or `setTimeout` is created inside an effect with `[]` dependencies, its callback closes over the initial render's state and props forever—so `setCount(count + 1)` repeatedly writes `1` instead of ticking upward. Fix it with a functional updater (`setCount(c => c + 1)`), by adding the changing value to the dependency array (recreating the timer), or by reading a ref updated on commit.

## 24. Why might an effect run an extra time in development?

**Answer**  
React `<StrictMode>` intentionally mounts, runs effect cleanups, and remounts components once in development builds (never in production) to surface non-idempotent side effects—such as missing `AbortController` cancellation, leaked event listeners, or duplicate subscriptions. If double-running breaks a component, fix the cleanup logic rather than removing `<StrictMode>` or papering over it with a `hasRun` ref.

## 25. How do you prevent a slow earlier search from overwriting later results?

**Answer**  
Inside the search `useEffect`, create an `AbortController` (or a local `let cancelled = false` flag), pass `signal` to `fetch`, and abort/flip the flag in the cleanup function. When the promise settles, ignore `AbortError` and commit state only if the request is still active—preventing out-of-order network responses from flashing stale results under the newer query.

## 26. What does an error boundary catch?

**Answer**  
An error boundary (implemented as a class component with `getDerivedStateFromError` / `componentDidCatch`, or a library like `react-error-boundary`) catches unexpected JavaScript errors thrown during rendering, lifecycle methods, and constructors of its descendant tree. It does **not** catch errors inside event handlers, `setTimeout`/promises, server-side rendering, or errors thrown inside the error boundary itself—handle those with `try`/`catch` and error state.

## 27. What approach would you take to build a controlled form with field-level errors?

**Answer**  
Store field values, touched flags, and error messages in state; validate fields on blur/change (once touched) and validate everything on submit. Connect each error message programmatically via `aria-invalid` and `aria-describedby`, and use `noValidate` on `<form>` so custom error UX replaces inconsistent browser bubbles cleanly.

```jsx
function SignupForm({ onSubmit }) {
  const [values, setValues] = useState({ email: '', password: '' });
  const [errors, setErrors] = useState({});

  function validate(v) {
    const next = {};
    if (!v.email.includes('@')) next.email = 'Enter a valid email address.';
    if (v.password.length < 8) next.password = 'Use at least 8 characters.';
    return next;
  }

  function handleChange(e) {
    const { name, value } = e.target;
    setValues((prev) => ({ ...prev, [name]: value }));
    setErrors((prev) => ({ ...prev, [name]: undefined }));
  }

  function handleSubmit(e) {
    e.preventDefault();
    const nextErrors = validate(values);
    setErrors(nextErrors);
    if (Object.keys(nextErrors).length === 0) onSubmit(values);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        name="email"
        type="email"
        value={values.email}
        onChange={handleChange}
        aria-invalid={Boolean(errors.email)}
        aria-describedby={errors.email ? 'email-err' : undefined}
      />
      {errors.email && <p id="email-err" role="alert">{errors.email}</p>}

      <label htmlFor="password">Password</label>
      <input
        id="password"
        name="password"
        type="password"
        value={values.password}
        onChange={handleChange}
        aria-invalid={Boolean(errors.password)}
        aria-describedby={errors.password ? 'pw-err' : undefined}
      />
      {errors.password && <p id="pw-err" role="alert">{errors.password}</p>}

      <button type="submit">Create account</button>
    </form>
  );
}
```

## 28. How would you implement a reusable hook for fetching paginated records?

**Answer**  
Accept primitive parameters (`page`, `pageSize`, `query`), track `{ data, total, loading, error }`, and abort stale requests whenever parameters change or the component unmounts. Ignoring `AbortError` and guarding on `!controller.signal.aborted` prevents race conditions when users paginate rapidly.

```jsx
function usePaginatedRecords(page, query, pageSize = 20) {
  const [state, setState] = useState({
    data: [],
    total: 0,
    loading: true,
    error: null,
  });

  useEffect(() => {
    const controller = new AbortController();
    const params = new URLSearchParams({ page, pageSize, q: query });

    setState((prev) => ({ ...prev, loading: true, error: null }));

    fetch(`/api/records?${params}`, { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((json) => {
        if (!controller.signal.aborted) {
          setState({ data: json.items, total: json.total, loading: false, error: null });
        }
      })
      .catch((err) => {
        if (err.name !== 'AbortError' && !controller.signal.aborted) {
          setState((prev) => ({ ...prev, loading: false, error: err.message }));
        }
      });

    return () => controller.abort();
  }, [page, query, pageSize]);

  return state;
}
```

## 29. How would you write code to update one ticket in an array without mutating the original?

**Answer**  
Use a functional updater with `Array.prototype.map()`, returning a shallow clone only for the matching ticket ID and reusing untouched ticket objects verbatim so memoized rows avoid unnecessary rerenders.

```jsx
function updateTicketStatus(setTickets, id, status) {
  setTickets((prev) =>
    prev.map((ticket) => (ticket.id === id ? { ...ticket, status } : ticket))
  );
}
```

## 30. How would you preserve form state across tab changes?

**Answer**  
Either lift the draft state into the parent above the tabs (so unmounting inactive tab panels loses nothing) or keep tab panels mounted and hide inactive ones with the `hidden` attribute—preserving uncontrolled DOM values, focus, and scroll position too. Lifting state is usually cleaner when multiple tabs validate or submit together.

```jsx
function TabbedForm() {
  const [tab, setTab] = useState('profile');
  const [draft, setDraft] = useState({ name: '', bio: '' });

  return (
    <>
      <div hidden={tab !== 'profile'}>
        <ProfileTab draft={draft} onChange={setDraft} />
      </div>
      <div hidden={tab !== 'bio'}>
        <BioTab draft={draft} onChange={setDraft} />
      </div>
    </>
  );
}
```

## 31. How could you reset a detail panel when the selected document changes?

**Answer**  
Pass `key={document.id}` directly to the detail panel component. Whenever `document.id` changes, React automatically unmounts the old instance and mounts a fresh one, resetting all local state, form drafts, and scroll/expansion state in one line without brittle `useEffect` resets.

```jsx
<DocumentDetailPanel key={selectedDoc.id} doc={selectedDoc} />
```

## 32. What approach would you take to focus an input after opening a dialog?

**Answer**  
Attach a ref to the input inside the dialog and call `inputRef.current?.focus()` inside a `useEffect` keyed on `isOpen` (after the dialog mounts in the DOM). For modal UX, also restore focus to the trigger button when the dialog closes—or use the native `<dialog>` element's `showModal()`.

```jsx
function SearchDialog({ isOpen, onClose }) {
  const inputRef = useRef(null);

  useEffect(() => {
    if (isOpen) inputRef.current?.focus();
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <div role="dialog" aria-modal="true" aria-label="Search">
      <input ref={inputRef} type="search" placeholder="Search docs..." />
      <button type="button" onClick={onClose}>Close</button>
    </div>
  );
}
```

## 33. How would you render partial streaming answers without losing prior text?

**Answer**  
Append each incoming chunk using a functional state updater (`prev => prev + chunk`) so fast back-to-back events never overwrite each other with a stale closure snapshot. Tag or abort streams with an `AbortController` so starting a new prompt never interleaves old chunks into the new answer.

```jsx
async function streamAnswer(url, signal, setAnswer) {
  setAnswer('');
  const res = await fetch(url, { signal });
  if (!res.ok || !res.body) throw new Error(`HTTP ${res.status}`);

  const reader = res.body.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { value, done } = await reader.read();
    if (done) break;
    const chunk = decoder.decode(value, { stream: true });
    if (!signal.aborted) {
      setAnswer((prev) => prev + chunk);
    }
  }
}
```

## 34. How would you write code to split a large dashboard into lazily loaded components?

**Answer**  
Use `React.lazy()` with dynamic `import()` at module scope (never inside the component body, which would recreate the lazy wrapper every render) and wrap the panel in `<Suspense>` plus an error boundary to handle failed chunk fetches gracefully.

```jsx
import { lazy, Suspense } from 'react';

const RevenueChart = lazy(() => import('./RevenueChart'));

export function Dashboard({ showChart }) {
  return (
    <main>
      <h1>Overview</h1>
      {showChart && (
        <ErrorBoundary fallback={<p>Could not load chart.</p>}>
          <Suspense fallback={<p>Loading chart…</p>}>
            <RevenueChart />
          </Suspense>
        </ErrorBoundary>
      )}
    </main>
  );
}
```

## 35. How would you test a component that moves from loading to an empty result?

**Answer**  
Control the fetch promise explicitly with a deferred resolver so you can assert the loading state deterministically before resolution, then resolve with an empty array and await the empty message while asserting the loading indicator disappears.

```jsx
test('shows empty state after loading finishes', async () => {
  let resolveFetch;
  const pending = new Promise((res) => { resolveFetch = res; });
  vi.spyOn(globalThis, 'fetch').mockReturnValueOnce(pending);

  render(<TicketList />);
  expect(screen.getByRole('status')).toHaveTextContent(/loading/i);

  resolveFetch(new Response(JSON.stringify([]), { status: 200 }));

  expect(await screen.findByText(/no tickets found/i)).toBeInTheDocument();
  expect(screen.queryByRole('status')).not.toBeInTheDocument();
});
```

## 36. How can context changes cause unnecessary renders?

**Answer**  
Every consumer calling `useContext(Ctx)` rerenders whenever the Provider's `value` reference changes by `Object.is`—even if that consumer only reads an unchanged property of a bundled context object. Passing an inline literal `value={{ user, theme }}` creates a new object every render. Split unrelated or high-frequency data into separate contexts (or state vs. dispatch contexts) and wrap object values in `useMemo`.

## 37. When does memoization cost more than rerendering?

**Answer**  
`React.memo`, `useMemo`, and `useCallback` are not free: they allocate memory for cached closures/values and execute dependency comparisons on every render. On lightweight components, simple calculations, or components whose props change on almost every render anyway, memoization adds complexity and overhead with zero payoff. Profile first and memoize measured bottlenecks, expensive trees, or referential dependencies.

## 38. How would you profile a slow filter affecting thousands of rows?

**Answer**  
Record an interaction in the React DevTools Profiler (plus browser Performance flame chart) to separate JavaScript filter time from React reconciliation and DOM paint time. Verify with production builds rather than slower dev builds, then measure one fix at a time: `useDeferredValue`/`useTransition` for typing responsiveness, `useMemo` on filtering, `React.memo` on rows, or list virtualization (windowing) when thousands of DOM nodes are mounted.

## 39. What causes a hydration mismatch?

**Answer**  
A hydration mismatch occurs when the initial HTML rendered on the server differs from the first tree React produces on the client. Common causes include `Date.now()` / locale-formatted timestamps, `Math.random()`, reading `window`/`localStorage` during render, browser extensions altering the DOM, or invalid HTML nesting (like `<p>` inside `<p>`) that the browser auto-corrects. Defer browser-only differences into `useEffect` or ensure identical deterministic inputs.
