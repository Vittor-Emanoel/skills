---
title: Transformações simples inline; helper reutilizável vai para utils
impact: CRITICAL
tags: functions, readability, utils
---

## Transformações inline

`filter`, `map`, `find`, `some`, `reduce` simples e checagens de uma linha são escritos direto onde são usados. Embrulhar cada um numa função com nome (`getActiveUsers`, `mapToOptions`, `readNumber`) espalhado no arquivo do componente obriga o leitor a pular de lugar para ler uma linha.

**Errado:**

```tsx
const readNumber = (value: unknown): number | null =>
  typeof value === 'number' && Number.isFinite(value) ? value : null

const getActiveUsers = (users: User[]) => users.filter((user) => user.active)
const toOptions = (users: User[]) => users.map((user) => ({ value: user.id, label: user.name }))

export function UserSelect({ users }: Props) {
  const options = toOptions(getActiveUsers(users))
}
```

**Certo:**

```tsx
export function UserSelect({ users }: Props) {
  const options = users
    .filter((user) => user.active)
    .map((user) => ({ value: user.id, label: user.name }))
}
```

Uma função só ganha nome e arquivo próprio quando é reutilizada em mais de um lugar ou contém regra de domínio que merece teste. Nesse caso ela vai para `utils/` (ou a camada de domínio), com teste, e nunca fica solta no arquivo do componente. Evite também chamar uma função dentro da outra no meio do JSX ou de um `useMemo` (`a(b(c))`): dê nome ao resultado intermediário.
