---
title: Rotas e componentes pesados com lazy
impact: MEDIUM
tags: performance, bundle, code-splitting, lazy
---

## Code splitting por rota

Importar todas as páginas e libs pesadas no topo coloca tudo no bundle inicial, mesmo o que o usuário talvez nunca abra. Carregue rotas e componentes pesados (editor rich text, gráficos, mapa, PDF) sob demanda.

**Errado:**

```tsx
import { ReportsPage } from '@/features/reports/ReportsPage'
import { Chart } from 'heavy-chart-lib'
```

**Certo:**

```tsx
const ReportsPage = lazy(() =>
  import('@/features/reports/ReportsPage').then((m) => ({ default: m.ReportsPage })),
)

<Suspense fallback={<PageSkeleton />}>
  <ReportsPage />
</Suspense>
```

Se o router oferece lazy nativo (`lazy` do React Router, `createLazyFileRoute` do TanStack Router), use o dele. Pré-carregue no hover ou focus do link que leva à rota. Libs de analytics e monitoramento carregam depois da interação inicial.
