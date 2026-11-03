# React Component Profiling: From 10s to 150ms

## Abstract

A real-world performance war story from confac, itenium's React/Redux back-office app, where rendering a screen took 6 seconds and ended at 150ms. Pretty much everything that could hurt performance did. Using the React Profiler's flamegraph and ranked views, we pick off the easy targets first: a 10MB non-tree-shakable holiday package, nested loops, and an auth check hitting sessionStorage for every component. Then the meaty part: stopping full-list re-renders with reselect's createSelector, useMemo and memo. Finally, alternatives for when that is not enough: pagination, virtualization, Web Workers, useDeferredValue, the `<Profiler />` component and console.time. Works as a 15-minute lightning talk, a 45-minute talk or a hands-on workshop.

## Elevator pitch

6 seconds to render 100 invoices. A React Profiler war story from a real back-office app: third-party packages, I/O and re-renders, fixed with createSelector, useMemo and memo.

## Outline

- confac: what it is, how it grew, why it got slow
- Using the React Profiler: flamegraph, ranked, commits
- Part 1, easy pickings: /invoices (date-holidays package, nested loops, sessionStorage I/O)
- Part 2, the meaty part: projectMonths re-rendering everything; IFeature caching with createSelector, useMemo, memo
- Part 3, going beyond: Web Worker, `<Profiler />`, console.time, useCallback, useDebugValue
- Not covered ("sold out"): pagination, partial loads, debouncing, virtualization, Suspense/useDeferredValue
- Take-aways: depend on as little as possible, cache expensive calculations, distrust 3rd-party performance
