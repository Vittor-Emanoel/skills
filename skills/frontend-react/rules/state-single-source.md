---
title: Cada dado tem um único dono
impact: CRITICAL
tags: state, props, server-state
---

## Cada dado tem um único dono

Copiar uma prop para `useState` cria duas versões do mesmo dado: a cópia para de acompanhar a prop depois do primeiro render. O mesmo vale para dado do servidor copiado do cache da query para state local, e para guardar o objeto selecionado inteiro em vez do id.

**Errado:**

```tsx
function UserCard({ user }: Props) {
  const [name, setName] = useState(user.name) // congela no primeiro render
}

const { data: users } = useUsers()
const [list, setList] = useState<User[]>([])
useEffect(() => { if (users) setList(users) }, [users])

const [selected, setSelected] = useState<User | null>(null) // fica velho quando users muda
```

**Certo:**

```tsx
function UserCard({ user }: Props) {
  return <span>{user.name}</span>
}

const { data: users = [] } = useUsers()

const [selectedId, setSelectedId] = useState<string | null>(null)
const selected = users.find((u) => u.id === selectedId) ?? null
```

Exceção: state inicializado por prop com nome explícito de valor inicial (`initialValue`, `defaultValue`) para um campo editável, quando o componente deliberadamente se desliga da prop.
