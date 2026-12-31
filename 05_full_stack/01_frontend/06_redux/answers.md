# Redux — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What problem does a centralized store address?

**Answer**  
A centralized store gives an application a single source of truth for shared state across distant views, eliminating prop drilling and conflicting local copies that drift out of sync. All state transitions funnel through explicit, traceable updates (actions → reducers), making debugging, undo/redo, time-travel inspection, and predictable caching far easier as apps grow.

## 2. What are the roles of actions, reducers and selectors?

**Answer**  
Actions are plain objects describing *what happened* (e.g., `{ type: 'tickets/closed', payload: id }`), reducers are pure functions `(state, action) => nextState` deciding *how state changes*, and selectors are pure functions `(state) => value` extracting or deriving *what components read*. Keeping those three concerns separate makes UI components decoupled from store shape and lets you test business logic independently.

## 3. How does a dispatched action reach a subscribed component?

**Answer**  
Calling `dispatch(action)` passes the action through configured middleware (for logging, thunks, or API listeners), then invokes the root reducer to compute the next state tree. Next, the store notifies all subscribers; `useSelector` hooks re-run their selector against the new state and compare the result with `===`—triggering a component rerender only when its selected slice actually changed.

## 4. Why should a reducer be pure?

**Answer**  
Given the same `(state, action)` inputs, a pure reducer must always return the exact same next state with zero side effects (no API calls, mutations, `Date.now()`, or `Math.random()`). Purity guarantees deterministic updates, unlocks reliable Redux DevTools time-travel replay, makes reference-equality change detection work, and keeps unit tests trivial.

## 5. What is the purpose of the initial state?

**Answer**  
Initial state establishes the store's well-typed baseline structure before any application actions fire (and when Redux runs its internal `@@INIT` check). Defining clear defaults—like empty arrays, `status: 'idle'`, and `error: null`—prevents null-reference crashes in selectors on first render and documents the slice's schema in one place.

## 6. How does Redux Toolkit organize a slice?

**Answer**  
`createSlice()` colocates a feature's `name`, `initialState`, synchronous `reducers`, and `extraReducers` (for async thunks or cross-slice actions) in one file, automatically generating matching action creators and the combined reducer without manual switch-statement boilerplate.

```js
import { createSlice } from '@reduxjs/toolkit';

const ticketsSlice = createSlice({
  name: 'tickets',
  initialState: { items: [], filter: 'all' },
  reducers: {
    filterChanged(state, action) {
      state.filter = action.payload;
    },
    ticketClosed(state, action) {
      const ticket = state.items.find((t) => t.id === action.payload);
      if (ticket) ticket.status = 'closed';
    },
  },
});

export const { filterChanged, ticketClosed } = ticketsSlice.actions;
export default ticketsSlice.reducer;
```

## 7. Why can a Toolkit reducer appear to mutate state safely?

**Answer**  
Redux Toolkit wraps every `createSlice` reducer in **Immer**, which passes a `Proxy` draft instead of the real state object. Writing `state.count += 1` or `state.items.push(item)` records mutations on the draft, and Immer produces a brand-new immutable object via structural sharing. One classic gotcha: either mutate the draft *or* return a new state value—never do both in the same case reducer.

## 8. What work belongs in middleware?

**Answer**  
Middleware sits between `dispatch(action)` and the reducer, making it the right home for cross-cutting concerns and side effects that don't belong inside pure reducers: async workflows, API orchestration, WebSocket bridging, analytics/telemetry, crash reporting, persistence syncing, and structured logging. Use `createListenerMiddleware` or RTK Query for most modern async orchestration before writing custom middleware.

## 9. What is a thunk useful for?

**Answer**  
A thunk is a function dispatched instead of a plain action (`dispatch(fetchTickets(filter))`) that receives `(dispatch, getState)` from thunk middleware. It lets you inspect current state before deciding whether to fetch, run async requests, handle errors, and dispatch follow-up `pending`/`fulfilled`/`rejected` actions cleanly. Redux Toolkit's `createAsyncThunk` standardizes those lifecycle actions out of the box.

## 10. How would you model idle, loading, success and failure states?

**Answer**  
Use an explicit `status` union (`'idle' | 'loading' | 'succeeded' | 'failed'`) paired with `data` and `error` fields rather than overlapping booleans like `isLoading` and `isError` that allow impossible states. Drive transitions via `pending`, `fulfilled`, and `rejected` handlers.

```js
extraReducers: (builder) => {
  builder
    .addCase(fetchTickets.pending, (state) => {
      state.status = 'loading';
      state.error = null;
    })
    .addCase(fetchTickets.fulfilled, (state, action) => {
      state.status = 'succeeded';
      state.data = action.payload;
    })
    .addCase(fetchTickets.rejected, (state, action) => {
      state.status = 'failed';
      state.error = action.error.message ?? 'Request failed';
    });
}
```

## 11. How would you normalize tickets shared by several views?

**Answer**  
Store each ticket once in an `entities` dictionary keyed by `id`, alongside ordered `ids` arrays (and ID lists per view/filter). Updating a ticket updates a single object so every view reflects it immediately with zero duplication. `createEntityAdapter` generates this structure and CRUD helpers automatically.

```js
import { createEntityAdapter, createSlice } from '@reduxjs/toolkit';

const ticketsAdapter = createEntityAdapter();
const initialState = ticketsAdapter.getInitialState({
  openIds: [],
  myIds: [],
});

const ticketsSlice = createSlice({
  name: 'tickets',
  initialState,
  reducers: {
    ticketsReceived: ticketsAdapter.upsertMany,
    ticketUpdated: ticketsAdapter.updateOne,
  },
});
```

## 12. Why can a selector returning a fresh object cause extra renders?

**Answer**  
`useSelector` defaults to strict reference equality (`===`) to decide whether a component needs to rerender. If a selector returns a freshly allocated object or array every time (like `state => ({ a: state.a, b: state.b })` or `state.items.filter(...)`), the new reference always fails `===` even when its contents are identical—forcing a rerender on *every* unrelated store dispatch. Memoize with `createSelector`, select primitives separately, or pass `shallowEqual`.

## 13. How does a memoized selector determine when to recompute?

**Answer**  
Reselect's `createSelector` runs its lightweight input selectors first and compares each output against the cached previous input values (by default with `===`). Only when at least one input reference changes does it re-run the expensive output combiner; otherwise it immediately returns the cached result reference. Note the default cache size is `1`—if two components pass different arguments, each needs its own selector instance or a larger cache.

```js
import { createSelector } from '@reduxjs/toolkit';

const selectItems = (state) => state.tickets.items;
const selectFilter = (state) => state.tickets.filter;

export const selectVisibleTickets = createSelector(
  [selectItems, selectFilter],
  (items, filter) =>
    filter === 'all' ? items : items.filter((t) => t.status === filter)
);
```

## 14. How would you ignore an outdated response for a previous filter?

**Answer**  
Store the latest `activeRequestId` (Redux Toolkit's `createAsyncThunk` provides `action.meta.requestId` automatically) or active filter key in slice state. Record it on `pending`, and on `fulfilled`/`rejected` update `data` and `error` *only* if `action.meta.requestId === state.activeRequestId`. Pair with thunk cancellation (`promise.abort()`) to also save network bandwidth.

## 15. What belongs in component state instead of Redux?

**Answer**  
Keep ephemeral, view-local UI state inside React `useState`—such as controlled form drafts, dropdown open/closed flags, hover states, focus tracking, and animation triggers—whenever no distant component needs it and persistence isn't required. Putting every keystroke in Redux adds unnecessary boilerplate, blurs domain events, and can hurt performance on large trees.

## 16. Why are promises and DOM references awkward in the store?

**Answer**  
Redux assumes state and actions are plain serializable values so persistence (`localStorage`), server-side state hydration, Redux DevTools inspection, and time-travel replay work reliably. Promises, functions, class instances, `Map`/`Set`, and DOM nodes cannot serialize cleanly to JSON, break equality checks, and leak memory references into snapshots—Redux Toolkit's serializability middleware warns about them by default.

## 17. How would you undo an optimistic ticket update after an API failure?

**Answer**  
Before applying the optimistic edit, save the previous value keyed by ticket ID alongside the `mutationId` (`action.meta.requestId`). On rejection, revert *only* if that ticket's pending `mutationId` still matches—so a failed earlier request doesn't accidentally overwrite a newer edit the user made afterward.

```js
// In extraReducers:
.addCase(updateStatus.pending, (state, action) => {
  const { id, status } = action.meta.arg;
  const ticket = state.entities[id];
  if (!ticket) return;
  state.pending[id] = { requestId: action.meta.requestId, prevStatus: ticket.status };
  ticket.status = status;
})
.addCase(updateStatus.fulfilled, (state, action) => {
  const pending = state.pending[action.meta.arg.id];
  if (pending?.requestId === action.meta.requestId) {
    delete state.pending[action.meta.arg.id];
  }
})
.addCase(updateStatus.rejected, (state, action) => {
  const { id } = action.meta.arg;
  const pending = state.pending[id];
  if (pending?.requestId === action.meta.requestId && state.entities[id]) {
    state.entities[id].status = pending.prevStatus;
    delete state.pending[id];
  }
})
```

## 18. How would you test a reducer without rendering a UI?

**Answer**  
Because reducers are pure functions, call them directly with a known starting state and action creator result, assert the returned state, and confirm the original state object remained untouched. No React mounting, mocking, or DOM environment is needed.

```js
import reducer, { ticketClosed } from './ticketsSlice';

test('ticketClosed marks the target ticket closed without mutating input', () => {
  const initial = { items: [{ id: '1', status: 'open' }], filter: 'all' };
  const next = reducer(initial, ticketClosed('1'));

  expect(next.items[0].status).toBe('closed');
  expect(initial.items[0].status).toBe('open');
});
```
