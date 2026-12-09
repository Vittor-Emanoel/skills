---
title: Valor inicial caro passa como função
impact: MEDIUM
tags: performance, useState, lazy-init
---

## Inicialização lazy do state

O argumento de `useState` é avaliado em todo render, mesmo que só seja usado no primeiro. Para inicial caro (ler `localStorage`, parse, montar estrutura grande), passe uma função.

**Errado:**

```tsx
const [draft, setDraft] = useState(JSON.parse(localStorage.getItem('draft') ?? '{}'))
const [index] = useState(buildSearchIndex(items))
```

**Certo:**

```tsx
const [draft, setDraft] = useState(() => DraftSchema.parse(readJson('draft') ?? {}))
const [index] = useState(() => buildSearchIndex(items))
```

O mesmo vale para `useRef`: `useRef(new Thing())` cria uma instância a cada render. Inicialize sob demanda (`if (ref.current === null) ref.current = new Thing()`).
