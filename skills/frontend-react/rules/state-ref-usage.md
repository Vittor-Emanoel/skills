---
title: useRef para DOM e valores que não aparecem na tela
impact: CRITICAL
tags: useRef, state, rendering
---

## useRef no lugar certo

`ref` serve para dois casos: acessar um nó do DOM (focar, medir, rolar) e guardar um valor mutável que não afeta o que é renderizado (id de timer, instância de lib, valor anterior para comparar em handler). Mudar `ref.current` não re-renderiza, então um valor exibido na tela guardado em ref fica desatualizado.

**Errado:**

```tsx
const count = useRef(0)
return <button onClick={() => count.current++}>{count.current}</button>

const isFirstRender = useRef(true)
useEffect(() => {
  if (isFirstRender.current) {
    isFirstRender.current = false
    return
  }
  save(values)
}, [values])

const latestFilters = useRef(filters)
latestFilters.current = filters
```

**Certo:**

```tsx
const [count, setCount] = useState(0)
return <button onClick={() => setCount((c) => c + 1)}>{count}</button>

function handleChange(next: Values) {
  setValues(next)
  save(next)
}

const inputRef = useRef<HTMLInputElement>(null)
function handleEdit() {
  inputRef.current?.focus()
}
```

Não leia nem escreva `ref.current` durante o render, apenas em handlers e effects. Um ref usado para "pular o primeiro render" ou para tirar algo das deps de um effect é sinal de que a lógica pertence a um handler (`state-events-in-handlers`).
