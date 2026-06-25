# Frontend Performance Checklist (reference)

The item-by-item lookup table for the `frontend-performance` skill. Read this in Step 3 to
map a plan's decisions to the items they touch. This is a reference for the model, not the
user — keep findings drawn from it short.

Each item carries two labels:

- **Impact** — `high` (matters for almost every app) or `situational` (matters only in
  specific cases). Use it to rank findings.
- **Overdoing it** — how the fix gets taken too far. Always surface it.

A `Verify` note means the call depends on runtime data — defer it to measurement rather than
asserting a number at planning time. Keep findings short.

## Contents

- **0. Measure first** — 1. Profile before optimizing
- **1. Rendering** — 2. Unnecessary re-renders · 3. Selective memoization · 4. Stable
  references · 5. State low in the tree · 6. Virtualize long lists · 7. Defer non-urgent updates
- **2. Network** — 8. Shape API responses · 9. Eliminate redundant calls · 10.
  Debounce/throttle · 11. Prefetch likely-next · 12. Paginate / infinite scroll
- **3. Memory / state** — 13. Only UI-needed data in memory · 14. Clean up on unmount
- **4. Bundle / load** — 15. Code-split & lazy-load · 16. Eliminate dead code · 17. Optimize
  images & assets
- **5. Visual stability & perceived speed** — 18. Stable layout (CLS) · 19. Loading states &
  optimistic updates

---

## 0. Measure first

### 1. Profile to find the real bottleneck before optimizing
**Impact: high**

- **Problem:** Optimizing before measuring burns time shaving milliseconds off something
  nobody noticed while the real bottleneck sits untouched.
- **Fix:** Record a slow interaction in the profiler and let the data pick the starting point,
  not your gut. Fix the biggest offender, then measure again.
- **Overdoing it:** Measuring forever and never shipping. Find the biggest offender, fix it,
  move on.
- **Verify:** Lighthouse for an overall score, the framework profiler (e.g. React DevTools
  Profiler) for render cost, and the Network/Performance tabs for the rest.

---

## 1. Rendering

### 2. Minimize unnecessary re-renders
**Impact: high**

- **Problem:** When a component re-renders, so do its children, even if nothing they show
  changed. One careless state update near the top repaints half the screen on every keystroke.
- **Fix:** The usual culprits are state placed too high (→ item 5) and props that change
  identity every render (→ item 4). Most rendering problems trace back here — get it right first.
- **Overdoing it:** Wrapping everything in optimizations to "prevent" renders you never
  confirmed were happening. A re-render is only a problem if it's slow or frequent.

### 3. Memoize selectively, not everything
**Impact: situational**

- **Problem:** `React.memo` / `useMemo` / `useCallback` look like free speed, so people reach
  for them everywhere — but memoizing isn't free. Each adds a comparison and holds memory; on
  cheap components the check costs more than the render it avoids.
- **Fix:** Memoize the expensive stuff and the things that re-render constantly. Leave the rest
  alone. When the **React Compiler** is enabled (React 19+), the default flips: let the compiler
  memoize and write idiomatic code — hand-written `React.memo`/`useMemo`/`useCallback` become the
  exception, not the rule.
- **Overdoing it:** Memoizing every component on principle — the classic mistake. Harder to
  read and often slightly slower. With the compiler on, manual memoization layered on top is
  itself the anti-pattern.

### 4. Keep stable references for object / array / function props
**Impact: high**

- **Problem:** `{}` is never equal to another `{}`. An inline object, array, or arrow function
  passed as a prop looks "new" every render, so the child re-renders for no reason — and it
  quietly breaks any memoization you set up.
- **Fix:** Pull these values out, or wrap them in `useMemo` / `useCallback` so they stay stable
  between renders. (With the **React Compiler** on, reference stability is handled automatically —
  manual wrapping for it is usually unnecessary.)
- **Overdoing it:** Wrapping primitive props (strings, numbers, booleans) — they're compared by
  value, so there's nothing to stabilize.

### 5. Keep state as low in the component tree as possible
**Impact: high**

- **Problem:** State held too high re-renders a whole branch that didn't care about the update.
- **Fix:** Push state down to the smallest component that needs it, so the update stays local.
  Often the simplest, highest-impact rendering fix.
- **Overdoing it:** Splitting state so aggressively you thread the same value through ten
  components anyway. If many parts need it, shared state is the right call.

### 6. Virtualize long lists
**Impact: situational**

- **Problem:** Rendering 10,000 rows builds 10,000 DOM nodes even though the user sees ~20. The
  page gets heavy, scrolling stutters, memory climbs.
- **Fix:** Render only the rows in view and recycle them on scroll (react-window, TanStack
  Virtual). The win scales with list size.
- **Overdoing it:** Virtualizing a list of ~30 items — added complexity, no gain. The browser
  was fine.
- **Verify:** The win depends on real list size — confirm collections are actually large before
  committing to it.

### 7. Defer expensive, non-urgent updates
**Impact: situational**

- **Problem:** When an urgent update (the letter just typed) runs alongside a heavy one (the
  filtered results), the urgent one waits on the slow one and typing feels sticky.
- **Fix:** Mark the heavy update low-priority (`useTransition`, `useDeferredValue`) so the UI
  stays responsive. Matters most in search-as-you-type and live-filter screens.
- **Overdoing it:** Reaching for it on a simple, fast app where nothing was blocking in the
  first place.

---

## 2. Network

### 8. Shape API responses to what the UI needs
**Impact: high**

- **Problem:** An endpoint that returns a giant object when the screen needs four fields costs
  you twice — bigger download and more data sitting in memory. Under-fetching is just as bad:
  five calls because one response was missing pieces.
- **Fix:** Work with the backend so the response matches the view, or fetch only the fields you
  use (GraphQL, field-selection params).
- **Overdoing it:** A hyper-specific endpoint for every tiny variation of a screen. Find a
  sensible middle ground.

### 9. Eliminate redundant API calls
**Impact: high**

- **Problem:** The same data gets fetched again and again — once per component, per remount, per
  re-render. Wasteful, and the app feels slow for no reason.
- **Fix:** A data-fetching layer (TanStack Query, SWR, RTK Query) handles most of this with
  caching and request deduplication — ask twice, it makes one call. Batch related requests too.
  Recommend the layer the repo already uses.
- **Overdoing it:** Caching things that change every second and then showing stale data. Match
  cache lifetime to how fresh the data needs to be.

### 10. Debounce / throttle user-triggered calls
**Impact: high**

- **Problem:** Firing a request on every keystroke means a ten-letter search makes ten calls —
  the user only cares about the last. Stale responses can also land out of order and flicker.
- **Fix:** Debounce (wait for a pause before sending) or throttle (cap how often a call fires).
- **Overdoing it:** Debouncing so long (800ms+) the UI feels laggy, or debouncing local in-memory
  filtering that should feel instant.
- **Verify:** Watch the Network tab while typing or scrolling. If requests fire on every event,
  it isn't wired up.

### 11. Prefetch data for likely-next views
**Impact: situational**

- **Problem:** A spinner on the next screen when you already knew the user was heading there
  (hovering a link, opening a wizard, on page one of a list).
- **Fix:** Fetch that data quietly in the background so the next screen feels instant. A
  perceived-speed win more than a raw one.
- **Overdoing it:** Prefetching everything "just in case" — you burn the user's bandwidth (and
  maybe their data plan) loading screens they never visit.

### 12. Paginate or infinite-scroll instead of fetching everything
**Impact: high**

- **Problem:** Loading all 5,000 records up front means a slow first load, a heavy payload, and
  a lot of data the user never scrolls to.
- **Fix:** Fetch a page at a time and load more as they go. The first screen appears far sooner
  and you only pay for what's viewed.
- **Overdoing it:** Page sizes so small the user paginates constantly, or eager infinite-scroll
  that fetches ahead faster than they read.

---

## 3. Memory and state

### 13. Keep only the data the UI needs in memory
**Impact: high**

- **Problem:** State accumulates — old API responses, results from a closed modal, data from an
  unviewed tab. None of it is on screen, all of it sits in memory, and over a long session the
  tab gets sluggish.
- **Fix:** Clear state once the UI no longer needs it, and lean on the data layer's cache
  instead of hoarding copies in component state.
- **Overdoing it:** Throwing away data you're about to need again, forcing a re-fetch and a
  spinner seconds later.

### 14. Clean up subscriptions, listeners, and timers on unmount
**Impact: high**

- **Problem:** Every listener, interval, timeout, or subscription that isn't stopped when the
  component unmounts keeps running — holding memory, sometimes firing on components that no
  longer exist. Invisible at first, then the app slowly grinds down.
- **Fix:** Return a cleanup function from effects and undo whatever you set up.
- **Overdoing it:** Re-subscribing on every render because the effect deps churn — cleanup that
  runs constantly is its own cost.
- **Verify:** Heap snapshots in the Memory tab before/after opening and closing a screen a few
  times. If memory only climbs, something isn't being cleaned up.

---

## 4. Bundle and load time

### 15. Code-split and lazy-load (route-first)
**Impact: high**

- **Problem:** By default everything ships in one big file the user must download before
  anything appears — including the admin dashboard they'll never open.
- **Fix:** Break the bundle into pieces loaded on demand; split by route first (the biggest,
  easiest win). One of the highest-impact items for most apps. Use the repo's router conventions.
- **Overdoing it:** Splitting into dozens of tiny chunks that each need their own request,
  creating a loading waterfall slower than the bundle you started with.

### 16. Eliminate dead code (tree shaking, dependency audit)
**Impact: situational**

- **Problem:** Codebases collect weight — a date library pulled in for one function, a UI kit
  where you use three components, code paths nobody calls.
- **Fix:** Tree shaking drops unused exports automatically, but only if you import what you need
  rather than the whole package. A bundle analyzer usually turns up one or two surprisingly large
  dependencies to trim or swap.
- **Overdoing it:** Chasing every last kilobyte or hand-rolling replacements for well-supported
  deps — engineering time worth more than the few KB saved.
- **Verify:** Run a bundle analyzer (webpack-bundle-analyzer, vite-bundle-visualizer). The big
  blocks are where to look first.

### 17. Optimize images and assets
**Impact: high**

- **Problem:** Images are usually the heaviest thing on a page; an unoptimized one can dwarf the
  whole JS bundle. A heavy font file can hold up text appearing at all.
- **Fix:** Modern formats (WebP, AVIF); serve sizes that match how the image is displayed (don't
  ship a 4000px photo into a 400px box); lazy-load anything below the fold. Mind fonts too.
- **Overdoing it:** Compressing images so hard they look muddy. Faster isn't worth ugly.

---

## 5. Visual stability and perceived speed

### 18. Keep layout stable; avoid content shift (CLS)
**Impact: high**

- **Problem:** Elements that load without space reserved for them shove the page around — you go
  to tap a button, an image loads above it, everything shifts, you tap the wrong thing.
- **Fix:** Set explicit dimensions on images and media, and reserve room for late content (ads,
  embeds, async banners). Measured as CLS, a Core Web Vital.
- **Overdoing it:** Reserving so much space for content that never arrives you ship large permanent
  gaps or over-tall skeletons.
- **Verify:** Lighthouse reports a CLS score and points to the elements doing the shifting.

### 19. Use loading states and optimistic updates to mask latency
**Impact: situational**

- **Problem:** Some delay is unavoidable, but a blank page with a spinner feels slower than it
  is.
- **Fix:** A skeleton screen reads as faster because the user sees structure and progress.
  Optimistic updates go further — show the action as done instantly and reconcile with the server
  in the background. Doesn't make the network faster; stops the wait from feeling like one.
- **Overdoing it:** Optimistic updates on actions that often fail, leaving users staring at a
  "success" that quietly rolled back.
