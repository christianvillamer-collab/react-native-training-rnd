# M07 Write-Up — State and Server Data

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

I extended the M06 TodoApp (`/Users/ve250412/Desktop/React-native-training/TodoApp`) with the M07
state split and a rollback demo.

- **Service layer + Zod edges:** `src/services/todoService.ts` owns all Firestore access. It defines
  `todoSchema`/`todoDocumentSchema` (read edge) and validates input with Zod before writes
  (`todoTitleSchema`, `todoPatchSchema`). It exposes typed functions: `fetchTodos`, `createTodo`,
  `updateTodo`, `deleteTodo`. Each mutation accepts an optional `{ forceFailure?: boolean }` used by
  the demo.
- **TanStack Query (server state):** `src/api/todoQueries.ts` provides `useTodosQuery`,
  `useCreateTodo`, `useUpdateTodo`, `useDeleteTodo`. Query key is `['todos', uid]`. Mutations use
  `onMutate` for optimistic cache updates, `onError` to restore the snapshot, and `onSettled` to
  invalidate/refetch.
- **Zustand (client state):** `src/store/uiStore.ts` holds `filter` (`all|active|completed`) and a
  one-shot `failNextSave` switch, with selectors (`useTodoFilter`, `useFailNextSave`, etc.). The
  filter is persisted with `zustand/middleware` `persist` + a small AsyncStorage wrapper
  (`src/services/storage.ts`); `failNextSave` is intentionally not persisted.
- **Context (app-wide settings/session):** `src/context/AuthSessionContext.tsx` owns the Firebase
  auth subscription/user + initializing state. `src/context/ThemeContext.tsx` owns light/dark theme,
  toggles it, and persists the choice through `src/services/storage.ts`.
- **Error boundary:** `src/components/ErrorBoundary.tsx` wraps the app in `App.tsx` and renders a
  retry fallback when a real render error is thrown.
- **Firebase import boundary:** `eslint.config.mjs` uses `no-restricted-imports` to block
  `@react-native-firebase/*` imports outside `src/services/**` (and also blocks direct
  `@react-native-async-storage/async-storage` outside services).
- **UI wiring:** `App.tsx` mounts `QueryClientProvider`, `ThemeProvider`, `AuthSessionProvider`, and
  `ErrorBoundary`. `RootNavigator.tsx` reads auth session from Context. `HomeScreen.tsx` uses Query
  hooks for CRUD, Zustand selectors for filter/fail switch, theme Context for colors/toggle, and
  shows a dismissible error banner on failure. On sign-out it clears the Query cache.

## Why it's built this way (key decisions)

- **Optimistic update and rollback (specific):** Each mutation in `src/api/todoQueries.ts` follows
  the same pattern. In `onMutate` it calls `queryClient.cancelQueries({ queryKey: ['todos', uid] })`
  so an in-flight refetch can't overwrite the optimistic state, snapshots
  `queryClient.getQueryData<Todo[]>(['todos', uid]) ?? []`, then writes an optimistic cache value with
  `queryClient.setQueryData` (prepend a temp todo for create, map for toggle/update, filter for
  delete). It returns `{ previous }` as context. In `onError` it restores that snapshot with
  `setQueryData(todoQueryKey(uid), context.previous)` so the UI returns to the exact pre-mutation
  state. In `onSettled` it calls `invalidateQueries` so the cache reconciles with Firestore (or stays
  rolled back after the forced failure because the server never changed).
- **Forced failure proof:** The UI has a one-shot "Fail next save" switch stored in Zustand.
  `consumeFailNextSave()` returns the flag and resets it. The mutation passes
  `{ forceFailure: consumeFailNextSave() }` to the service. In `todoService.ts`, `rejectIfForced()`
  waits ~600ms then throws `"Simulated save failure..."` before the Firestore write. The delay makes
  the optimistic UI visible before rollback. The banner shows the mapped error message.
- **Service layer interface / Zod location:** The service is the only module importing
  `@react-native-firebase/firestore`. Its interface is plain async functions with app-level types
  (`Todo`, `TodoPatch`) and no Firestore types leaking out. Zod sits at both edges: input is parsed
  before writing (`parseWithMessage(todoTitleSchema, ...)` / `todoPatchSchema`) and documents read
  from Firestore are parsed with `todoDocumentSchema` in `toTodo()` before being returned to Query.
  Invalid data becomes a normal error instead of silently flowing into UI state.
- **Firebase-behind-services enforcement:** `eslint.config.mjs` (flat config) applies
  `no-restricted-imports` to `**/*.{ts,tsx}` except `src/services/**` with patterns
  `@react-native-firebase/*` (message points to `src/services/**`) and
  `@react-native-async-storage/async-storage` (message points to `src/services/storage.ts`). I proved
  it by adding a temporary file outside services importing Firestore/AsyncStorage: `npm run lint`
  exited 1 with two `no-restricted-imports` errors; removing the file made lint pass.
- **State split decision:** I kept server todos in TanStack Query, not Zustand, because the Resolved
  rule says server data belongs to Query and there must be no fourth home. Duplicating the list in a
  Zustand CRUD store would create two sources of truth. Zustand keeps only client UI state (filter,
  demo switch). Context keeps auth session and theme because they are app-wide settings/session.

## How to build it (teach it to the next trainee)

1. **Install deps (JS-only).** In the TodoApp repo: `npm install zustand @tanstack/react-query zod` and
   `npx expo install @react-native-async-storage/async-storage`. Add ESLint packages and scripts
   (`lint`: `eslint .`, `typecheck`: `tsc --noEmit`). Because AsyncStorage is native, rebuild the dev
   client after adding it (disposable prebuild copy, then `npx expo run:ios` / `run:android`).
2. **Add the lint boundary first.** Create `eslint.config.mjs` with `typescript-eslint` +
   `@eslint/js` + `react-hooks` flat config. Add a `no-restricted-imports` rule for
   `**/*.{ts,tsx}` ignoring `src/services/**` that blocks `@react-native-firebase/*`. Run lint and make
   sure the existing code passes (Firebase imports should already be only in services).
3. **Move Firebase behind a typed service.** In `src/services/todoService.ts`, keep the Firestore
   imports, but expose plain functions (`fetchTodos`, `createTodo`, `updateTodo`, `deleteTodo`). Define
   Zod schemas for the todo document and inputs. Parse input before writes; parse Firestore docs before
   returning them. Add a small `forceFailure` option that delays then throws before a write (this is
   the rollback demo hook).
4. **Add a storage wrapper.** Create `src/services/storage.ts` that wraps AsyncStorage
   `getItem/setItem/removeItem`. Extend the lint rule to block direct AsyncStorage imports outside
   services. This keeps persistence behind the same boundary.
5. **Create the three state homes.** 
   - Zustand: `src/store/uiStore.ts` with `create()` + `persist`. Store only client state (filter,
     `failNextSave`). Export selectors. Persist the filter, not the one-shot fail switch.
   - Context: `AuthSessionContext` subscribes to `subscribeToAuthChanges` and provides `{user,
     initializing}`. `ThemeContext` provides `{mode, colors, toggleTheme}` and persists the mode.
   - TanStack Query: create a `QueryClient` in `App.tsx` (reasonable `staleTime`, `retry` for queries;
     `retry: 0` for mutations so rollback is visible).
6. **Wire providers.** In `App.tsx`, wrap with `QueryClientProvider` -> `ThemeProvider` ->
   `AuthSessionProvider` -> `ErrorBoundary` -> `RootNavigator`. Update `RootNavigator` to read auth
   from Context instead of owning local auth state.
7. **Build optimistic mutations.** In `src/api/todoQueries.ts`, use `useQuery` for
   `fetchTodos(uid)`. For each mutation use `onMutate`: cancel queries for the key, snapshot previous
   data, `setQueryData` optimistically, return `{ previous }`. Use `onError` to restore
   `context.previous`. Use `onSettled` to invalidate the query key. Read `consumeFailNextSave()` from
   the Zustand store inside `mutationFn` so the armed demo fails once.
8. **Update the screen.** `HomeScreen` reads todos from `useTodosQuery`, renders filtered data from
   Zustand's filter selector, calls mutations, and shows a visible error banner from query/mutation
   errors. Add the "Fail next save" control and theme toggle. On sign-out, call `queryClient.clear()`.
9. **Add an error boundary.** Create a class component with `getDerivedStateFromError` /
   `componentDidCatch` and a reset button. Place it around the real app tree in `App.tsx`.
10. **Prove the boundary and rollback.** Run `npm run lint` and `npm run typecheck`. Temporarily add a
    Firebase import outside `src/services/` and confirm lint fails, then remove it. In the running app,
    arm "Fail next save", perform an action, watch the optimistic change roll back, and capture the
    error banner as checkpoint evidence.

## Concepts worth explaining

- **The three-way state split:** Server state is data whose source of truth is remote (todos in
  Firestore). TanStack Query owns it because it handles caching, retries, invalidation, and mutation
  lifecycle. Client state is UI-only state that the server does not know about (the selected filter,
  the demo fail switch); Zustand is a small predictable store for that, with selectors so components
  only re-render for the slice they use. App-wide session/settings (auth session, theme) fit Context
  because they are cross-cutting values provided once near the root. The rule "no fourth home" prevents
  copying the same data into multiple places and then debugging which copy is stale.
- **What makes an optimistic update safe to roll back:** The mutation saves a snapshot of the previous
  cache before changing it, applies the optimistic change to the same Query cache key, and restores the
  snapshot in `onError`. Cancelling in-flight queries in `onMutate` prevents a race where an older fetch
  overwrites the optimistic value. `onSettled` invalidates the query so success reconciles with the
  server and failure refetches the real server state. The UI reads from one source (the Query cache),
  so rollback is just putting the old value back.

## What tripped me up

- **Zustand CRUD vs. Query server state:** The lab text says "Build the to-do Zustand store: create,
  read, update, delete", but the Resolved section says server data belongs to TanStack Query. I kept
  CRUD in Query and used Zustand only for client UI state to avoid duplicating server truth.
- **AsyncStorage is native:** Adding `@react-native-async-storage/async-storage` means the existing
  M06 dev client must be rebuilt. JS-only code won't load correctly until the native module is present.
- **Lint rule scope:** I first scoped the Firebase rule to `src/**/*`, then widened it to `**/*.{ts,tsx}`
  (still ignoring `src/services/**`) so even root files like `App.tsx` can't bypass the boundary.
- **Theme persistence race:** Loading theme from AsyncStorage is async; without a "hydrated" guard the
  default theme could be written back before the stored value loads. I added a hydration flag before
  persisting.

## Checkpoint evidence

Forced save failure demo (user-verified on iOS dev build): armed "Fail next save", performed a todo
action, saw the optimistic UI change immediately, then the item rolled back after ~600ms and a red
error banner displayed `Simulated save failure: the server rejected this change.`

Screenshot: _add screenshot here_ (e.g. `modules/m07-state-and-server-data/rollback-error.png`).

## What I'd do differently

- Capture the rollback screenshot/GIF during the first demo run and save it in the module folder.
- Consider moving the fail-switch into a small dev-only debug panel to keep production UI clean.
- Add a tiny unit/integration test around the service validation and mutation rollback logic once the
  course reaches the testing module.
