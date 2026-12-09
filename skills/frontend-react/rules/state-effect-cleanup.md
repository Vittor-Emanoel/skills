---
title: Todo effect assíncrono ou com listener tem cleanup
impact: CRITICAL
tags: state, useEffect, race-condition, cleanup
---

## Todo effect assíncrono ou com listener tem cleanup

Effects rodam de novo quando as deps mudam e rodam duas vezes em dev (StrictMode). Sem cleanup, uma resposta antiga pode sobrescrever a nova (race condition) e listeners, intervals e subscriptions se acumulam.

**Errado:**

```tsx
useEffect(() => {
  fetch(`/api/search?q=${query}`)
    .then((r) => r.json())
    .then(setResults) // resposta de "ab" pode chegar depois de "abc"
}, [query])

useEffect(() => {
  window.addEventListener('resize', onResize)
}, [])
```

**Certo:**

```tsx
useEffect(() => {
  const controller = new AbortController()
  fetch(`/api/search?q=${query}`, { signal: controller.signal })
    .then((r) => r.json())
    .then(setResults)
    .catch((e) => { if (e.name !== 'AbortError') throw e })
  return () => controller.abort()
}, [query])

useEffect(() => {
  window.addEventListener('resize', onResize)
  return () => window.removeEventListener('resize', onResize)
}, [onResize])
```

Para buscar dados, prefira a lib de query (`data-query-library`), que já resolve cancelamento e corrida. Nunca desligue o StrictMode para "consertar" effect que roda duas vezes: o effect está sem cleanup.
