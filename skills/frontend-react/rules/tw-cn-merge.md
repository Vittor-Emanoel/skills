---
title: Classes condicionais e externas passam por cn()
impact: MEDIUM-HIGH
tags: tailwind, cn, tailwind-merge, clsx
---

## Classes com `cn()`

Concatenar strings de classe deixa `undefined`, `false` e espaços duplos no DOM. E quando o `className` externo conflita com o interno (`px-4` vs `px-2`), quem vence é a ordem no CSS gerado, não a ordem na string. `cn()` (clsx + tailwind-merge) resolve as duas coisas: a última classe vence.

**Errado:**

```tsx
<button className={`px-4 py-2 ${isActive ? 'bg-primary' : ''} ${className}`} />
<button className={'px-4 ' + (disabled && 'opacity-50')} />
```

**Certo:**

```ts
// lib/cn.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'
export const cn = (...inputs: ClassValue[]) => twMerge(clsx(inputs))
```

```tsx
<button className={cn('px-4 py-2', isActive && 'bg-primary', disabled && 'opacity-50', className)} />
```

O `className` vindo de props entra sempre por último, para o consumidor conseguir sobrescrever.
