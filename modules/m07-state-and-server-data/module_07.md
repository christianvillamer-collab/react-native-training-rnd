# Module 07 — State and Server Data

## What this module covers

This module adds a clear state architecture to the TodoApp and makes todo changes feel instant without hiding failures. The app uses TanStack Query for Firestore-backed todo data, Zustand for small client-only UI state, and React Context for the auth session and theme. A service layer owns Firebase access and validates data with Zod at its edges, and an ESLint rule prevents Firebase imports outside services.

## The three state homes

The program uses exactly three homes for state:

| Home | Use it for | In this app |
|---|---|---|
| TanStack Query | Server state (remote source of truth) | Todo list fetched from Firestore, mutations, cache invalidation |
| Zustand | Client state (local UI state) | Selected todo filter, one-shot "Fail next save" demo switch |
| React Context | App-wide session/settings | Auth session (`user`, `initializing`), light/dark theme |

This split avoids duplicating the same data in multiple places. The todo list is not stored in Zustand because Firestore is its source of truth; Query already provides caching, retries, mutation state, and invalidation.

## Service layer and validation edges

All Firebase code lives in `src/services/`. Screens, stores, contexts, and query hooks call service functions instead of importing Firebase SDKs.

`src/services/todoService.ts` exposes typed functions:

- `fetchTodos(uid)`
- `createTodo(uid, input, options?)`
- `updateTodo(uid, todoId, patch, options?)`
- `deleteTodo(uid, todoId, options?)`

Zod validates data at both edges of that boundary:

- **Write edge:** input is parsed before it reaches Firestore. `todoTitleSchema` trims and validates the title. `todoPatchSchema` ensures an update contains a real change.
- **Read edge:** Firestore documents are parsed before they are returned to the app. `todoDocumentSchema` validates the document shape, and `toTodo()` attaches the document id.

This keeps invalid data from silently flowing into UI state and keeps Firestore types from leaking into the rest of the app.

`src/services/storage.ts` wraps AsyncStorage with `getItem/setItem/removeItem` so persistence also goes through the service boundary.

## Optimistic updates with rollback

The todo mutations in `src/api/todoQueries.ts` use TanStack Query's mutation lifecycle:

1. **`onMutate`** — cancel in-flight queries for the todo key, snapshot the current cache, then write an optimistic value into the Query cache.
2. **`mutationFn`** — call the service layer. For the demo, a one-shot Zustand flag can make the service reject after a short delay.
3. **`onError`** — restore the snapshot from `onMutate`, so the UI returns to its previous state.
4. **`onSettled`** — invalidate the todo query so the cache reconciles with Firestore.

Example shape:

```ts
onMutate: async (variables) => {
  await queryClient.cancelQueries({ queryKey: todoQueryKey(uid) });
  const previous = queryClient.getQueryData<Todo[]>(todoQueryKey(uid)) ?? [];
  queryClient.setQueryData<Todo[]>(todoQueryKey(uid), [optimisticTodo, ...previous]);
  return { previous };
},
onError: (_error, _variables, context) => {
  if (context) queryClient.setQueryData(todoQueryKey(uid), context.previous);
},
onSettled: () => queryClient.invalidateQueries({ queryKey: todoQueryKey(uid) }),
```

The rollback is safe because the UI reads from one source (the Query cache), the previous value was captured before the optimistic change, and invalidation refetches the real server state after success or failure.

## Context, Zustand, and app wiring

`App.tsx` composes the providers:

```tsx
<QueryClientProvider client={queryClient}>
  <ThemeProvider>
    <AuthSessionProvider>
      <ErrorBoundary>
        <RootNavigator />
      </ErrorBoundary>
    </AuthSessionProvider>
  </ThemeProvider>
</QueryClientProvider>
```

- `AuthSessionContext` subscribes to Firebase auth through `authService` and exposes the current user.
- `ThemeContext` stores the selected mode and persists it through `storage`.
- `useUiStore` stores the filter and the one-shot fail switch. The filter is persisted; the fail switch is not.
- `HomeScreen` reads todos from Query, reads UI state from Zustand selectors, reads theme from Context, and shows a visible error banner when a mutation fails.

On sign-out, the app clears the Query cache so a later user does not see stale todo data.

## Enforcing the Firebase boundary

`eslint.config.mjs` uses ESLint flat config and `no-restricted-imports`:

```js
{
  files: ['**/*.{ts,tsx}'],
  ignores: ['src/services/**'],
  rules: {
    'no-restricted-imports': [
      'error',
      {
        patterns: [
          { group: ['@react-native-firebase/*'], message: FIREBASE_MESSAGE },
          { group: ['@react-native-async-storage/async-storage'], message: STORAGE_MESSAGE },
        ],
      },
    ],
  },
}
```

The rule means Firebase and direct AsyncStorage imports fail lint anywhere except the service layer. The check is easy to prove: add a temporary Firebase import outside `src/services/`, run `npm run lint`, confirm it fails, then remove it.

## Error handling

`ErrorBoundary` is a React class component placed around the app tree. It catches render errors, logs them, and shows a fallback with a retry action.

Mutation failures are handled separately from render crashes. When a forced save fails, the mutation's `onError` restores the previous Query cache and the screen shows the service error message. The optimistic UI change is visible first, then rolled back.

## Comprehension Questions

1. How would you decide whether a new piece of state in this app belongs in TanStack Query, Zustand, or React Context?
2. What information does an optimistic mutation need to keep so the UI can return to its previous state after a failed save?
3. Why is it useful to validate todo data both before writing to Firestore and after reading from Firestore?
4. What problem does the Firebase import lint rule prevent as the codebase grows?
5. How does TanStack Query's mutation lifecycle help the UI recover after a rejected write?

## Understanding Checklist

- [ ] I can explain where a new piece of state should live and why that home fits it.
- [ ] I can describe the data an optimistic mutation must capture before changing the UI.
- [ ] I can explain the value of validating data at service boundaries in both directions.
- [ ] I can explain how an import-boundary lint rule protects a service-layer architecture.
- [ ] I can describe how mutation lifecycle steps work together when a write fails.
