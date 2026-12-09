---
title: Export nomeado
impact: HIGH
tags: architecture, exports, refactoring
---

## Export nomeado

Com `export default`, cada import escolhe um nome, então o mesmo componente aparece com nomes diferentes pelo código e renomear não propaga. Export nomeado mantém um nome único, que busca e refactor encontram.

**Errado:**

```tsx
export default function ({ order }: Props) { ... }

import Row from './OrderRow'
import OrderItem from './OrderRow'
```

**Certo:**

```tsx
export function OrderRow({ order }: Props) { ... }

import { OrderRow } from './OrderRow'
```

Exceção: quando o framework ou a API exige default export (`lazy(() => import(...))` sem wrapper, arquivos de rota do Next/Expo Router, configs). Para `lazy`, mapeie: `lazy(() => import('./Reports').then((m) => ({ default: m.Reports })))`.
