# JavaScript — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What are the JavaScript primitive types?

**Answer**  
JavaScript has seven immutable primitive types: `string`, `number`, `bigint`, `boolean`, `symbol`, `undefined`, and `null`. Primitives are copied and compared by value rather than by reference, and they have no methods of their own—calling `'abc'.toUpperCase()` works only because the engine temporarily wraps the value in its object counterpart (autoboxing). Everything else, including arrays and functions, is an object.

## 2. How do `null` and `undefined` differ when an object is serialized to JSON?

**Answer**  
`JSON.stringify()` preserves `null` values on object properties (for example, `{ a: null }` becomes `'{"a":null}'`), whereas properties with `undefined` values (or functions/symbols) are omitted completely. Inside arrays, however, `undefined` cannot simply vanish without shifting indices, so it is serialized as `null`. Keep this distinction in mind when designing PATCH payloads where omitting a field means "leave unchanged" and `null` means "clear it."

## 3. What changes if you replace loose equality with strict equality?

**Answer**  
Strict equality (`===`) compares both value and type with zero implicit coercion, so `0 === '0'` and `null === undefined` both evaluate to `false`. Loose equality (`==`) runs complex coercion rules that create surprising truths like `'' == 0` or `[] == false`. Prefer `===` everywhere for predictable comparisons, using `x == null` only as an intentional shorthand to match both `null` and `undefined`.

## 4. How would you explain the difference between let and var?

**Answer**  
`let` is block-scoped (`{ ... }`), forbids duplicate declarations in the same scope, and throws a `ReferenceError` if accessed before initialization (the temporal dead zone). `var` is function-scoped (or global), allows redeclaration, and is hoisted with an initial value of `undefined`. A classic bug with `var` is loop closures sharing a single mutable counter, which `let` solves by creating a fresh binding per iteration.

## 5. How do const bindings and frozen objects differ?

**Answer**  
`const` locks the variable binding so it cannot be reassigned to a different value, but objects or arrays held by it remain completely mutable (`user.name = 'Ada'` still succeeds). `Object.freeze(obj)` prevents adding, deleting, or modifying that object's own properties, though it is shallow—nested objects stay mutable unless frozen recursively. Use `const` for binding safety and `Object.freeze()` (or immutable updates) for value safety.

## 6. What distinguishes function declarations from function expressions?

**Answer**  
A function declaration (`function greet() {}`) is hoisted completely—both name and body—so it can be called earlier in the same scope than where it appears. A function expression (`const greet = function() {}` or an arrow function) is evaluated only when execution reaches that line, so calling it earlier fails (throwing a `ReferenceError` with `let`/`const` or `TypeError` with `var`). Expressions also make passing anonymous callbacks and conditional creation concise.

## 7. When would you choose arrow functions over ordinary functions?

**Answer**  
Use arrow functions for concise callbacks, array pipelines, and inner functions that need to inherit the enclosing lexical `this` (such as inside timers or event handlers inside class methods). Use ordinary functions when you need dynamic `this` bound to the caller (object methods, prototype methods), constructor calls via `new`, the `arguments` object, or generator syntax (`function*`).

## 8. What changes if you replace map with forEach?

**Answer**  
`map()` transforms every element and returns a brand-new array of the same length, leaving the original untouched and allowing method chaining like `.map(...).filter(...)`. `forEach()` executes a callback strictly for side effects, discards every return value, and always returns `undefined`. Swapping `map` for `forEach` when assigning a variable silently produces `undefined`; conversely, using `map` just for side effects allocates an unused array.

## 9. How would you explain the difference between find and filter?

**Answer**  
`find()` scans from the start, stops as soon as the predicate returns truthy, and yields that single matching element (or `undefined` if none match). `filter()` always inspects the entire array and returns a new array containing every matching element (or `[]` if none match). Use `find()` for unique lookups like finding a record by ID so you avoid unnecessary iterations and array allocations.

## 10. How do slice and splice differ?

**Answer**  
`slice(start, end)` is non-mutating: it returns a shallow copy of the selected range (`end` exclusive) without altering the original array. `splice(start, deleteCount, ...items)` mutates the array in place—removing, replacing, or inserting elements—and returns an array of the removed items. In React or Redux state updates, always prefer `slice()` (or `toSpliced()`) over `splice()` to preserve immutability.

## 11. What distinguishes rest parameters from spread syntax?

**Answer**  
Both use `...`, but they operate in opposite directions depending on position. Rest syntax (`function sum(...nums)` or `const [first, ...rest] = arr`) appears on the receiving side to collect remaining arguments or elements into a real array (or object). Spread syntax (`Math.max(...nums)` or `[...a, ...b]`) appears on the producing side to expand an iterable or copy enumerable own properties into a new call, array, or object.

## 12. How do class methods relate to JavaScript's prototype chain?

**Answer**  
JavaScript classes are syntactic sugar over prototype-based inheritance. Instance methods declared inside a `class` body are placed on `ClassName.prototype`, not duplicated on each instance, so every instance shares one function reference via prototype lookup. Only properties assigned to `this` inside the constructor (or arrow class fields like `handleClick = () => {}`) create per-instance copies, trading extra memory for bound `this`.

## 13. What changes if you replace ES modules with CommonJS modules?

**Answer**  
ES modules (`import`/`export`) are statically analyzable—enabling tree-shaking, top-level `await`, and asynchronous loading—and expose live read-only bindings so importers see updates exported later. CommonJS (`require`/`module.exports`) loads synchronously at runtime, supports dynamic conditional requires easily, and copies exported values at the moment of `require` (though mutated object references still reflect changes). Mixing the two in Node.js requires careful attention to package `"type"` and default-export interop.

## 14. How would you explain the difference between promises and callbacks?

**Answer**  
A callback is a function you pass into an API to be invoked later, which quickly nests deeply ("callback hell") and splits error handling across ad-hoc conventions like `(err, result)`. A Promise is a returned object representing a single eventual fulfillment or rejection; it guarantees settlement happens at most once, composes flatly via `.then()`/`async`/`await`, and funnels errors cleanly through `.catch()` or `try`/`catch`.

## 15. How do Promise.all and Promise.allSettled differ?

**Answer**  
`Promise.all()` fails fast: it resolves to an array of values only if every promise succeeds, and rejects immediately with the first rejection reason (though remaining promises keep running). `Promise.allSettled()` waits until every promise completes and never rejects, returning `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }` objects. Use `all` for interdependent prerequisites and `allSettled` for independent batch jobs where partial results still matter.

## 16. What distinguishes debouncing from throttling?

**Answer**  
Debouncing delays execution until a quiet period passes with no new triggers, resetting the timer on every event—ideal for search autocomplete or resize-end recalculations. Throttling caps execution to at most once per fixed interval even under continuous activity—ideal for scroll progress updates or mousemove tracking. If a user types nonstop for ten seconds, a debounced handler runs zero times until they pause, whereas a throttled handler fires steadily.

## 17. What is the temporal dead zone?

**Answer**  
The temporal dead zone (TDZ) is the runtime period between entering a block scope and the line where a `let`, `const`, or `class` declaration finishes initializing. Even though the binding is known to the scope (so it shadows outer variables of the same name), reading or assigning it during the TDZ throws a `ReferenceError`—unlike `var`, which silently evaluates to `undefined`.

## 18. How does lexical scoping enable closures?

**Answer**  
Lexical scoping resolves variable references based on where a function is written in source code, not where it is called. When an inner function references bindings from an outer scope and escapes (via a return value, callback, or listener), the engine preserves that outer lexical environment alive in memory, forming a closure. This powers private state, factory functions, and React hooks, though unintended closures can cause memory leaks or stale reads.

## 19. What does `typeof null` return?

**Answer**  
`typeof null` returns `'object'`, a famous historical bug from JavaScript's first implementation where type tags encoded `000` for objects and `null` was represented as the all-zero pointer. Changing it later would break too much existing web code, so it remains permanent. Always test for null explicitly with `value === null` rather than trusting `typeof value === 'object'`.

## 20. Why does `[] === []` behave as it does?

**Answer**  
`[] === []` evaluates to `false` because JavaScript compares objects (including arrays and functions) by reference identity, not by structural contents. Each array literal allocates a distinct object in memory, so strict equality checks whether both operands point to the exact same instance. To compare array contents, check lengths and element equality (or use a deep-equal helper).

## 21. How does `??` handle zero compared with `||`?

**Answer**  
The nullish coalescing operator (`??`) falls back only when the left side is `null` or `undefined`, so `0 ?? 10` returns `0` (and `'' ?? 'default'` returns `''`). The logical OR operator (`||`) falls back on any falsy value—including `0`, `''`, `false`, and `NaN`—so `0 || 10` wrongly returns `10`. Prefer `??` for numeric counts, prices, and booleans where falsy values are valid inputs.

## 22. What happens to `this` when a method is passed as a bare callback?

**Answer**  
Passing `obj.method` as a bare callback (such as `setTimeout(obj.method, 0)`) detaches the function from `obj`, so it executes without its original receiver. In strict mode (including ES modules and classes), `this` becomes `undefined`; in sloppy mode, it defaults to the global object. Preserve the receiver using `.bind(obj)` or wrapping it in an arrow function like `() => obj.method()`.

## 23. How do `call`, `apply` and `bind` differ?

**Answer**  
All three explicitly set a function's `this` value. `call(ctx, a, b)` invokes the function immediately with comma-separated arguments; `apply(ctx, [a, b])` invokes it immediately with an array-like argument list (largely superseded by `call(ctx, ...args)`); and `bind(ctx, a)` does not invoke it immediately, instead returning a new permanently bound function suitable for callbacks or partial application.

## 24. How does destructuring handle a property whose value is null?

**Answer**  
Destructuring default values trigger exclusively when the extracted value is strictly `undefined`, never when it is `null`. So `const { name = 'Guest' } = { name: null }` assigns `null` to `name`, ignoring `'Guest'`. If `null` should also fall back to a default, follow destructuring with nullish coalescing (`const displayName = name ?? 'Guest'`) or normalize the object beforehand.

## 25. When would object spread leave a shared reference?

**Answer**  
Object spread (`{ ...user }`) performs a shallow copy of only own enumerable top-level properties. Any nested object, array, `Map`, or `Date` property copies only its pointer, so mutating `copy.profile.role` mutates `user.profile.role` too. Copy each modified nesting level explicitly or use `structuredClone()` when you need a deep clone of structured data (noting it cannot clone functions or DOM nodes).

## 26. Why can `[2, 10, 1].sort()` surprise you?

**Answer**  
With no comparator function, `Array.prototype.sort()` converts elements to strings and compares them by UTF-16 code units, so `'10'` precedes `'2'` and `[2, 10, 1].sort()` returns `[1, 10, 2]`. It also mutates the array in place. Pass a numeric comparator like `(a, b) => a - b` (or use `toSorted((a, b) => a - b)` to avoid mutation) when sorting numbers.

## 27. How does event delegation work with dynamically inserted elements?

**Answer**  
Instead of binding listeners to each child item individually, attach a single listener to a stable parent container and rely on event bubbling to catch interactions from both existing and future elements. Inside the handler, call `event.target.closest(selector)` (and ensure the matched element sits inside `event.currentTarget`) to handle nested icons or text nodes inside buttons cleanly while minimizing memory usage.

## 28. What order do a synchronous log, a resolved promise callback and a zero-delay timer run in?

**Answer**  
They run as **synchronous → promise microtask → timer macrotask**. The event loop empties the entire call stack first, drains the entire microtask queue (`Promise.then`, `queueMicrotask`) before painting or yielding, and only then picks up the next task such as `setTimeout(..., 0)`.

```js
console.log('1: sync');

setTimeout(() => console.log('3: timer task'), 0);

Promise.resolve().then(() => console.log('2: microtask'));
// Output: 1: sync, 2: microtask, 3: timer task
```

## 29. Why does `forEach` with an async callback finish early?

**Answer**  
`forEach()` invokes each callback synchronously and completely ignores the Promise it returns, so code after the loop runs before any `await` inside the callback resolves—and rejections become unhandled. Use `for (const item of items) { await work(item); }` when operations must run sequentially, or `await Promise.all(items.map(work))` when they can run concurrently.

## 30. How do exceptions propagate through a promise chain?

**Answer**  
Any synchronous `throw` inside a `.then()` handler or a returned rejected promise converts the next promise in the chain into a rejected state, skipping all subsequent fulfillment handlers until it hits a `.catch()` (or a two-argument `.then(onFulfilled, onRejected)`). If a `.catch()` returns a value normally without rethrowing, the chain recovers and downstream `.then()` handlers execute again.

## 31. How would you count repeated words using a Map?

**Answer**  
A `Map` avoids prototype-key collisions (such as counting `'constructor'` or `'toString'`) that break plain objects. Normalize casing if needed and increment counts with nullish coalescing so missing keys start cleanly at zero.

```js
function countWords(words) {
  const counts = new Map();
  for (const raw of words) {
    const word = raw.toLowerCase();
    counts.set(word, (counts.get(word) ?? 0) + 1);
  }
  return counts;
}
```

## 32. How would you write code to group objects by category without modifying the input?

**Answer**  
Use `Object.groupBy()` in modern runtimes (or a `Map`-based loop when targeting older environments or non-string keys). Both build fresh group arrays without mutating the source array or its items.

```js
// Modern ES2024 (returns a null-prototype object)
const grouped = Object.groupBy(items, (item) => item.category);

// Portable fallback (also safe for prototype key names like "constructor")
function groupByCategory(items) {
  const groups = Object.create(null);
  for (const item of items) {
    (groups[item.category] ??= []).push(item);
  }
  return groups;
}
```

## 33. How would you implement a debounce function with cancellation?

**Answer**  
Close over a timer ID, clear any pending timer on each call, and forward both `this` and the latest arguments via `apply`. Expose a `cancel()` method to clear pending work on unmount or reset, preventing leaked callbacks after teardown.

```js
function debounce(fn, delay) {
  let timerId;

  function debounced(...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      timerId = undefined;
      fn.apply(this, args);
    }, delay);
  }

  debounced.cancel = () => {
    clearTimeout(timerId);
    timerId = undefined;
  };

  return debounced;
}
```

## 34. How could you execute asynchronous jobs with a concurrency limit of three?

**Answer**  
Spin up `Math.min(limit, tasks.length)` async workers that pull the next index from a shared counter and store each result at its original index. This keeps exactly three jobs in flight at a time, preserves output order, and handles empty or short lists cleanly.

```js
async function runWithConcurrency(tasks, limit = 3) {
  const results = new Array(tasks.length);
  let nextIndex = 0;

  async function worker() {
    while (nextIndex < tasks.length) {
      const i = nextIndex++;
      results[i] = await tasks[i]();
    }
  }

  const workerCount = Math.min(limit, tasks.length);
  await Promise.all(Array.from({ length: workerCount }, worker));
  return results;
}
```

## 35. What approach would you take to cancel an outdated search request when the query changes?

**Answer**  
Store the active `AbortController`, abort it before issuing a new `fetch` with a fresh signal, and ignore `AbortError` rejections. Guard state updates with `controller.signal.aborted` so a response that races in right after abort never overwrites newer results.

```js
let activeController;

async function search(query, onResults) {
  activeController?.abort();
  const controller = new AbortController();
  activeController = controller;

  try {
    const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    if (!controller.signal.aborted) onResults(data);
  } catch (err) {
    if (err.name !== 'AbortError') throw err;
  }
}
```

## 36. How would you detect a circular reference during object traversal?

**Answer**  
Track only the current recursion stack in a `WeakSet` (adding on entry and deleting on exit) so true cycles are caught immediately without misclassifying shared non-cyclic references (DAG diamonds) as circular.

```js
function hasCycle(node, active = new WeakSet()) {
  if (node === null || typeof node !== 'object') return false;
  if (active.has(node)) return true;

  active.add(node);
  try {
    for (const value of Object.values(node)) {
      if (hasCycle(value, active)) return true;
    }
    return false;
  } finally {
    active.delete(node);
  }
}
```

## 37. How would you write code to update one nested value without mutating other state?

**Answer**  
Copy each object along the path you modify with spread syntax, leaving untouched sibling branches as shared references (structural sharing). That keeps updates cheap while guaranteeing React or Redux sees new references along the changed path.

```js
const nextState = {
  ...state,
  user: {
    ...state.user,
    profile: {
      ...state.user.profile,
      name: newName,
    },
  },
};
```

## 38. Why might an event listener keep a removed DOM subtree alive?

**Answer**  
If a listener attached to a long-lived target (like `window`, `document`, or a shared event bus) closes over a variable referencing a detached DOM node, the garbage collector cannot reclaim that node—or the entire tree it belongs to—until the listener is removed. Always pair `addEventListener` with `removeEventListener` (or pass an `AbortController` `signal` for single-call cleanup) during component teardown.

## 39. How do long microtask chains affect rendering?

**Answer**  
The browser will not proceed to `requestAnimationFrame`, layout, paint, or user input handling until the microtask queue is completely empty. A function that recursively schedules new resolved promises or `queueMicrotask()` calls starves the rendering pipeline and freezes the tab even without blocking synchronously. Break heavy work across macrotasks or `scheduler.yield()` so frames stay responsive.

## 40. When would you move work to a Web Worker?

**Answer**  
Offload sustained CPU-bound tasks—such as parsing multi-megabyte CSV/JSON files, image or audio processing, client-side search indexing, or cryptography—when they threaten the 16ms frame budget and freeze interactions. Avoid workers for tiny operations where message-passing and structured-clone serialization overhead exceeds the compute savings, and use transferable objects (`ArrayBuffer`) when sending large binary payloads.
