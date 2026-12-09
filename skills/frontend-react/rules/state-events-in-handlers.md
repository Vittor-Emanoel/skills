---
title: Lógica de interação no handler; effect só sincroniza com sistema externo
impact: CRITICAL
tags: state, useEffect, events
---

## Lógica de interação no handler

O que acontece *porque o usuário fez algo* vai no event handler. `useEffect` serve para manter o componente sincronizado com algo fora do React (DOM imperativo, websocket, lib de terceiros, `document.title`). Um effect que reage a um state setado por um clique é um handler disfarçado: roda depois do render, dispara também em mount e re-mount, e esconde a causa.

**Errado:**

```tsx
const [submitted, setSubmitted] = useState(false)

useEffect(() => {
  if (submitted) {
    api.post('/orders', order)
    toast.success('Order sent')
  }
}, [submitted])

return <button onClick={() => setSubmitted(true)}>Send</button>
```

**Certo:**

```tsx
async function handleSubmit() {
  await api.post('/orders', order)
  toast.success('Order sent')
}

return <button onClick={handleSubmit}>Send</button>
```

Cadeias de effects (effect A seta state que dispara effect B) são o mesmo problema: calcule tudo no handler.
