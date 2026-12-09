---
title: Import direto do arquivo, sem barrel index.ts
impact: HIGH
tags: architecture, imports, bundle
---

## Import direto do arquivo

Barrel files (`index.ts` que re-exporta tudo) carregam módulos inteiros em dev e testes, atrapalham tree-shaking, criam dependências circulares e escondem de onde vem cada coisa. Importe do arquivo que define o símbolo.

**Errado:**

```ts
// components/index.ts
export * from './Button'
export * from './Modal'
export * from './DataTable'

import { Button } from '@/components'
import { Check, X } from 'lucide-react' // sem optimizePackageImports
```

**Certo:**

```ts
import { Button } from '@/components/ui/button'
import { useOrders } from '@/features/orders/queries'
```

Exceção: o entry point público de um pacote do monorepo (o `exports` do `package.json`) é um barrel deliberado e pode existir. Dentro de uma app, não crie novos.
