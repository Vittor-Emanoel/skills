---
title: Import direto do arquivo, sem barrel index.ts
impact: HIGH
tags: architecture, imports, bundle
---

## Import direto do arquivo

Barrel files (`index.ts` que re-exporta tudo) carregam módulos inteiros em dev e testes, atrapalham tree-shaking, criam dependências circulares e escondem de onde vem cada coisa. Importe do arquivo que define o símbolo.

**Errado:** `components/index.ts` re-exportando tudo

```ts
export * from './Button'
export * from './Modal'
export * from './DataTable'

import { Button } from '@/components'
```

**Certo:**

```ts
import { Button } from '@/components/ui/button'
import { useOrders } from '@/app/hooks/useOrders'
```

Um `index.tsx` que *é* o componente da pasta (`pages/Login/index.tsx`) não é barrel, e o mesmo vale para um objeto de serviço que agrupa funções explicitamente (`authService = { signin, signup }`). O problema é o `export *`. Exceção: o entry point público de um pacote do monorepo (o `exports` do `package.json`) é um barrel deliberado e pode existir. Dentro de uma app, não crie novos.
